# 0002: EF Core with migrations for data access

**Context.** The API is .NET 10. It needs data access and a repeatable way to create and change the schema.

**Decision.** Entity Framework Core with the Npgsql provider. Schema changes go through EF Core migrations checked into git. Database objects EF Core cannot model (the audit triggers and grants) go into migrations as raw SQL.

**Why.**
1. Familiar to most .NET teams, so the code is easy to review.
2. Migrations put every schema change in git, reviewed in a pull request like any other code. That is change control evidence.
3. The queries here are simple lookups and inserts, where EF Core is fast enough.

**Trade off.** Less control over SQL than Dapper. If the authorize path ever misses its latency target (0010), that one query can move to hand written SQL without changing the rest.
