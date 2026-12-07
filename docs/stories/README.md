# Stories: agent-control v0

Gate one of the AI-DLC. These stories define "done" before any code is written. Every pull request for v0 is checked against them.

| ID | Story | Depends on |
|---|---|---|
| [S1](S1-register-agent.md) | Register an agent | |
| [S2](S2-register-tool.md) | Register a tool with a risk level | |
| [S3](S3-set-policy.md) | Set a policy | S1, S2 |
| [S4](S4-authorize-tool-call.md) | Authorize a tool call | S1, S2, S3 |
| [S5](S5-query-audit-log.md) | Query the audit log | S4 |

## Rules that apply to every story

1. **Default deny.** If no policy allows a call, it is denied.
2. **Disabled agents are always denied**, whatever the policies say.
3. **Every authorize call is audited**, including denials and calls with unknown agents or tools.
4. **The audit log is append only.** No endpoint can change or delete an audit event, and the database refuses it too.
5. **Synthetic data only.** No real people, companies or personal data in seeds or tests.

## Design choices to confirm at review

These are my proposed answers. Approve them or change them before code starts. Each becomes a note in `docs/decisions/`.

1. **Agents and tools are disabled, never deleted.** Audit events point at them, so deleting would break the history.
2. **Policies can be deleted.** The audit event keeps the policy id, so old decisions stay explainable. Auditing changes to policies themselves comes in v1.
3. **Most restrictive policy wins.** If several policies match a call, deny beats require approval, and require approval beats allow.
4. **`require_approval` is only a decision in v0.** The approval workflow (pending requests, approve, deny, expiry) arrives in v1.
5. **Raw arguments are never stored.** The audit log keeps a SHA 256 hash of the arguments, so it can prove what was sent without holding personal data.
6. **No authentication in v0.** The API runs locally. Who may call it is covered in the "What I'd do in production" section and in later versions.

## Out of scope for v0

Approval workflow, cost budgets, kill switch, admin authentication, auditing of admin changes, MCP gateway, UI.
