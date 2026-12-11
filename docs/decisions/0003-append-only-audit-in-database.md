# 0003: Append only audit enforced in the database

**Context.** The audit log is the evidence that governance works. If anyone can change or delete events, it proves nothing. Leaving out update and delete endpoints protects against the API, but not against a bug, a script or someone with database access.

**Decision.** Two layers in Postgres, on top of the API having no update or delete endpoints:
1. Triggers on `audit_events` that raise an error on any `UPDATE`, `DELETE` or `TRUNCATE`.
2. The runtime user `agentcontrol_app` has only `SELECT` and `INSERT` on the table. Migrations run as a separate owner user.

**Why.**
1. Triggers stop changes even from users who have table rights, including the owner.
2. Grants mean the running app could not change history even if the triggers were removed.
3. An auditor can check both in a few lines of SQL, and a test proves it (S5 AC 6).

**Trade off.** Nothing can be corrected or purged in place, including for retention. Retention and corrections would be handled by partition drops under a controlled, audited process, which is out of scope for v0. A superuser can still disable triggers; hash chaining or shipping events to write once storage closes that gap in production.
