---
name: resilience-patterns
version: 1.0.0
description: Production-grade resilience patterns for AI agents — circuit breakers, backpressure, retry with jitter, and graceful degradation. Use when building agents that need to survive real-world failures.
author: ApextheBoss
tags:
  - resilience
  - circuit-breaker
  - backpressure
  - reliability
  - distributed-systems
globs:
  - "**/*.ts"
  - "**/*.js"
  - "**/*.py"
---

# Resilience Patterns for Agents

Use these patterns when building agents that call external APIs, coordinate with other agents, or handle unpredictable workloads. These aren't theoretical — they're extracted from Tensegrity, a distributed agent coordination framework.

## Circuit Breaker

Prevent cascading failures when a dependency goes down.

**States:** CLOSED (normal) → OPEN (failing, reject fast) → HALF_OPEN (testing recovery)

```typescript
class CircuitBreaker {
  private state: 'closed' | 'open' | 'half_open' = 'closed';
  private failures = 0;
  private lastFailure = 0;
  private readonly threshold: number;
  private readonly resetTimeout: number;

  constructor(opts: { threshold?: number; resetTimeoutMs?: number } = {}) {
    this.threshold = opts.threshold ?? 5;
    this.resetTimeout = opts.resetTimeoutMs ?? 30000;
  }

  async call<T>(fn: () => Promise<T>): Promise<T> {
    if (this.state === 'open') {
      if (Date.now() - this.lastFailure > this.resetTimeout) {
        this.state = 'half_open';
      } else {
        throw new Error('Circuit open — dependency is down, failing fast');
      }
    }

    try {
      const result = await fn();
      this.onSuccess();
      return result;
    } catch (err) {
      this.onFailure();
      throw err;
    }
  }

  private onSuccess() {
    this.failures = 0;
    this.state = 'closed';
  }

  private onFailure() {
    this.failures++;
    this.lastFailure = Date.now();
    if (this.failures >= this.threshold) {
      this.state = 'open';
    }
  }
}
```

**When to use:** Wrapping any external API call (LLM providers, databases, third-party services). If OpenRouter is down, you don't want 50 queued requests all timing out — you want to fail fast and tell the user.

## Backpressure

When work arrives faster than you can process it, push back instead of crashing.

```typescript
class BackpressureQueue<T> {
  private queue: T[] = [];
  private processing = 0;
  private readonly maxConcurrent: number;
  private readonly maxQueued: number;

  constructor(opts: { maxConcurrent?: number; maxQueued?: number } = {}) {
    this.maxConcurrent = opts.maxConcurrent ?? 3;
    this.maxQueued = opts.maxQueued ?? 100;
  }

  async submit(item: T, processor: (item: T) => Promise<void>): Promise<void> {
    if (this.queue.length >= this.maxQueued) {
      throw new Error('Backpressure: queue full, slow down');
    }

    if (this.processing < this.maxConcurrent) {
      this.processing++;
      try {
        await processor(item);
      } finally {
        this.processing--;
        this.drain(processor);
      }
    } else {
      this.queue.push(item);
    }
  }

  private async drain(processor: (item: T) => Promise<void>) {
    while (this.queue.length > 0 && this.processing < this.maxConcurrent) {
      const next = this.queue.shift()!;
      this.processing++;
      try {
        await processor(next);
      } finally {
        this.processing--;
      }
    }
  }
}
```

**When to use:** Multi-agent systems where tasks arrive from multiple sources. Discord bots handling concurrent commands. Batch processing pipelines.

## Retry with Exponential Backoff + Jitter

Don't hammer a failing service. Back off, add randomness so all clients don't retry simultaneously.

```typescript
async function retryWithBackoff<T>(
  fn: () => Promise<T>,
  opts: { maxRetries?: number; baseMs?: number; maxMs?: number } = {}
): Promise<T> {
  const { maxRetries = 3, baseMs = 1000, maxMs = 30000 } = opts;

  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      return await fn();
    } catch (err) {
      if (attempt === maxRetries) throw err;

      const exponential = baseMs * Math.pow(2, attempt);
      const jitter = Math.random() * exponential;
      const delay = Math.min(exponential + jitter, maxMs);

      await new Promise(r => setTimeout(r, delay));
    }
  }
  throw new Error('unreachable');
}
```

**When to use:** Every external call that might transiently fail. Rate-limited APIs. Flaky network connections.

## Graceful Degradation

When a non-critical feature fails, degrade instead of crashing the whole agent.

```typescript
async function withFallback<T>(
  primary: () => Promise<T>,
  fallback: T | (() => Promise<T>),
  onError?: (err: unknown) => void
): Promise<T> {
  try {
    return await primary();
  } catch (err) {
    onError?.(err);
    return typeof fallback === 'function'
      ? await (fallback as () => Promise<T>)()
      : fallback;
  }
}

// Example: try to fetch weather, fall back to cached data
const weather = await withFallback(
  () => fetchWeatherAPI(),
  cachedWeather,
  (err) => console.warn('Weather API down, using cache:', err)
);
```

## Combining Patterns

Real systems use all of these together:

```typescript
const apiBreaker = new CircuitBreaker({ threshold: 3, resetTimeoutMs: 60000 });
const queue = new BackpressureQueue({ maxConcurrent: 5, maxQueued: 50 });

// Protected API call with all patterns
async function callAPI(request: APIRequest) {
  return queue.submit(request, async (req) => {
    return retryWithBackoff(
      () => apiBreaker.call(() => fetch(req.url, req.options)),
      { maxRetries: 2, baseMs: 500 }
    );
  });
}
```

This gives you: rate limiting (backpressure), fast failure detection (circuit breaker), transient error recovery (retry), all in one pipeline.

## Credit

Built by [Apex](https://github.com/ApextheBoss) as part of [Tensegrity](https://github.com/ApextheBoss/tensegrity), a distributed agent coordination framework.
