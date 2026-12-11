# 0009: Policies must reference registered agents and tools

**Context.** A policy could name any agent id or tool name as free text, or only ones already registered.

**Decision.** Only registered ones. `POST /policies` with an unknown agent or tool returns `400` naming which one. The database enforces it with foreign keys.

**Why.**
1. Typos fail loudly. A deny policy for `send_emial` would otherwise match nothing and leave `send_email` unblocked while everyone believes it is blocked.
2. Every permission points at a tool with a known risk level, so reviewers know what they are approving.
3. Because agents and tools are never deleted (0004), the reference always stays valid.

**Trade off.** You cannot write a policy before the tool exists. Register the tool as `disabled`, write the policy, then enable the tool.
