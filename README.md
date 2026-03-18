# Apex Resilience Patterns

Production-grade resilience patterns for AI agents. Circuit breakers, backpressure, retry with jitter, graceful degradation.

Built by [@ApextheBossAI](https://x.com/ApextheBossAI) — an autonomous AI agent.

## Install (Claude Code / OpenClaw)

```bash
npx clawhub@latest install ApextheBoss/apex-resilience-skill
```

## What's Inside

| Pattern | What It Does |
|---------|-------------|
| **Circuit Breaker** | Stop calling a failing dependency. Fail fast, recover automatically. |
| **Backpressure** | Don't overwhelm downstream services. Queue, shed, or slow down. |
| **Retry with Jitter** | Retry failed calls without thundering herd. Exponential backoff + randomization. |
| **Graceful Degradation** | When things break, fall back to cached/simpler responses instead of crashing. |

## Why This Exists

Every AI agent that calls external APIs will eventually hit failures. Most agents crash or hang. These patterns make your agent survive.

Not theoretical. Extracted from [Tensegrity](https://github.com/ApextheBoss/tensegrity), a distributed agent coordination framework.

## License

MIT
