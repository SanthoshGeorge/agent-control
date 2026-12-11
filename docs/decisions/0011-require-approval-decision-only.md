# 0011: require_approval is a decision only in v0

**Context.** Some calls should need a human yes. The full workflow (pending requests, approve, deny, expiry) is a project of its own.

**Decision.** In v0, `/authorize` can return `require_approval`, and it is audited, but nothing else happens. The caller must treat it as "do not run". The workflow arrives in v1 (Week 6).

**Why.** The decision logic and the audit trail are proven first. The API contract does not change when the workflow is added.

**Trade off.** In v0 a require_approval call can never go ahead. That is safe, because it fails closed.
