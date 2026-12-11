# 0004: Agents and tools are disabled, never deleted

**Context.** Policies point at agents and tools, and audit events name them. Deleting one would leave policies broken and make old audit events hard to explain.

**Decision.** `DELETE /agents/{id}` and `DELETE /tools/{id}` set status to `disabled`. Rows stay. Tool names never change after create.

**Why.**
1. History stays complete: every audit event still points at something real.
2. Disabling is instant and reversible, which is what an incident responder wants.
3. Disabled agents and tools are always denied (S4), so disabling is a safe off switch.

**Trade off.** The tables only grow, and old names cannot be reused. Both are fine at this scale.
