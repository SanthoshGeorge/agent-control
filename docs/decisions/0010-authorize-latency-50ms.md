# 0010: Authorize p95 latency target of 50 ms

**Context.** `/authorize` sits in front of every tool call, so it adds time to every agent action. A target is needed so the cost is measured, not guessed.

**Decision.** p95 under 50 ms over 1,000 calls, with the demo seed data on a laptop (S4 AC 11). The measured number goes in the README.

**Why.**
1. A single LLM call usually takes 500 ms to several seconds. 50 ms is under 10% of the fastest case and closer to 1% of a typical one.
2. The work is a few indexed reads, a hash and one insert, which should take single digit milliseconds, so 50 ms leaves room for a laptop running Docker.

**Trade off.** A laptop number is not a production number. Production would set a target per region and watch it with tracing. The levers if it is missed are in memory caching of agents, tools and policies, and a faster audit write path. Audit is never skipped, because the service fails closed.
