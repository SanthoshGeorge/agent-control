# 0001: Postgres in Docker

**Context.** agent-control needs a relational store for agents, tools, policies and an audit log, and it must run from the README in under 10 minutes at no cost.

**Decision.** Postgres 17 in a Docker container, started by `docker compose up` together with the API.

**Why.**
1. Relational data with foreign keys and check constraints fits this model exactly.
2. Postgres supports triggers and per table permissions, which make the audit log append only at the database level (0003).
3. `jsonb` stores policy constraints without an extra table.
4. Free, and the same engine runs as a managed service on Azure, AWS and GCP, so it stays portable.

**Trade off.** No managed backups or high availability locally. Production would use a managed Postgres service (see the README production section).
