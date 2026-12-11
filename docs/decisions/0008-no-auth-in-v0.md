# 0008: No authentication in v0

**Context.** v0 proves the policy and audit logic. It runs only on a laptop.

**Decision.** No authentication or authorization on the API in v0.

**Why.** Keeps v0 focused and runnable in minutes. Adding auth later does not change the data model or the decision logic.

**Trade off.** Anyone who can reach the API can change policies, and agents identify themselves by sending an id that is not verified. Never deploy v0 beyond localhost. Production needs separate identities for admins and agents (for example Entra ID with managed identities for agents), admin roles that separate who writes policies from who approves them, and the agent id taken from the verified token rather than the request body.
