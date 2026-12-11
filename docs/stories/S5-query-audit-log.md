# S5: Query the audit log

**As an** auditor or platform owner
**I want** to search every authorization decision
**So that** I can answer "what did this agent try to do, and what did we let it do?" with evidence

## Data (one row per authorize call)

| Field | Notes |
|---|---|
| id | GUID |
| timestamp | UTC, set by the service |
| agentId | As sent by the caller, even if unknown |
| agentName | Copied at decision time, empty if unknown |
| tool | As sent by the caller |
| argumentsHash | SHA 256 of the arguments in canonical JSON |
| decision | allow, deny or require_approval |
| reason | The same reason returned to the caller |
| policyId | The deciding policy, empty if none |

## Acceptance criteria

1. **Query.** `GET /audit` returns events newest first.
2. **Filters.** I can filter by `agentId`, `tool`, `decision`, `from` and `to` (UTC timestamps), and combine them. Bad filter values (for example a decision of "maybe") return `400`.
3. **Paging.** `limit` defaults to 50, maximum 500. The response includes a way to get the next page.
4. **One event.** `GET /audit/{id}` returns one event or `404`.
5. **Append only in the API.** There is no `PUT`, `PATCH` or `DELETE` on audit events. Trying returns `405 Method Not Allowed`.
6. **Append only in the database.** A direct SQL `UPDATE` or `DELETE` on the audit table is rejected by the database. A test proves it.
7. **Evidence is complete.** After the demo seed runs, `GET /audit` shows the allow, deny and require_approval decisions with their reasons.

## Out of scope

Export to CSV or a SIEM. Retention rules. Tamper evidence with hash chaining (a good v1 or production item).
