# Decisions

One short note per real choice, so the "why" is written down. Each note has the same parts: context, decision, why, and trade off.

| # | Decision |
|---|---|
| [0001](0001-postgres-in-docker.md) | Postgres in Docker |
| [0002](0002-ef-core-with-migrations.md) | EF Core with migrations for data access |
| [0003](0003-append-only-audit-in-database.md) | Append only audit enforced in the database |
| [0004](0004-disable-not-delete.md) | Agents and tools are disabled, never deleted |
| [0005](0005-policies-can-be-deleted.md) | Policies can be deleted; audit keeps the policy id |
| [0006](0006-most-restrictive-wins.md) | Most restrictive matching policy wins |
| [0007](0007-hash-arguments.md) | Store a hash of the arguments, never the raw values |
| [0008](0008-no-auth-in-v0.md) | No authentication in v0 |
| [0009](0009-policies-reference-registered-items.md) | Policies must reference registered agents and tools |
| [0010](0010-authorize-latency-50ms.md) | Authorize p95 latency target of 50 ms |
| [0011](0011-require-approval-decision-only.md) | require_approval is a decision only in v0 |
