# S4: Authorize a tool call

**As an** AI agent (or the gateway in front of it)
**I want** to ask agent-control before every tool call
**So that** only permitted calls run, and every decision has a clear reason

## Request and response

`POST /authorize`

```json
{
  "agentId": "…",
  "tool": "send_email",
  "arguments": { "recipient_domain": "example.com", "subject": "Your enrollment summary" }
}
```

```json
{
  "decision": "allow",
  "reason": "Allowed by policy 3f2a…: email drafter may send to test domains",
  "policyId": "3f2a…",
  "auditEventId": "9c1d…"
}
```

`decision` is one of `allow`, `deny` or `require_approval`. The response is `200 OK` for every decision, including deny. Only a malformed request (missing agentId or tool, arguments not an object) returns `400`.

## Decision rules, checked in this order

| # | Situation | Decision | Reason says |
|---|---|---|---|
| 1 | Agent id unknown | deny | Agent not registered |
| 2 | Agent disabled | deny | Agent is disabled |
| 3 | Tool unknown | deny | Tool not registered |
| 4 | Tool disabled | deny | Tool is disabled |
| 5 | Any matching policy has effect deny | deny | Denied by policy {id} |
| 6 | Any matching policy has effect require_approval | require_approval | Approval required by policy {id} |
| 7 | Any matching policy has effect allow | allow | Allowed by policy {id} |
| 8 | Policies exist for this agent and tool but constraints did not match | deny | Arguments did not meet constraints of policy {id} |
| 9 | No policy for this agent and tool | deny | No policy allows this call (default deny) |

A policy "matches" when its agent and tool match the call and its constraints are met (see S3).

## Acceptance criteria

1. **Allow.** Given an active agent, an active tool and an allow policy, the decision is `allow` with that policy id.
2. **Default deny.** Given no policy for the agent and tool, the decision is `deny` with a default deny reason.
3. **Disabled agent.** Given an allow policy but a disabled agent, the decision is `deny`.
4. **Disabled tool.** Given an allow policy but a disabled tool, the decision is `deny`.
5. **Unknown agent or tool.** The decision is `deny`, not an error, and it is still audited.
6. **Most restrictive wins.** Given both an allow and a deny policy that match, the decision is `deny`. Given allow and require_approval, the decision is `require_approval`.
7. **Constraints.** Given an allow policy limited to `example.com`, a call with `recipient_domain: "real-company.com"` is denied, and the reason names the policy.
8. **Every call audited.** Every authorize call, whatever the decision, writes exactly one audit event, and the response includes its id.
9. **No raw arguments stored.** The audit event holds a SHA 256 hash of the arguments, not the arguments themselves. The same arguments in a different key order give the same hash.
10. **Fails closed.** If the decision or the audit write fails, the caller gets an error and never an allow.
11. **Fast enough to sit in the call path.** With the demo seed data on a laptop, p95 latency for `/authorize` is under 50 ms over 1,000 calls. The measured number goes in the README.

## Out of scope

The approval workflow behind require_approval (v1). Budgets and kill switch (v1). Caching of decisions.
