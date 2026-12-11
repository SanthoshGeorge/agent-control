# 0005: Policies can be deleted; audit keeps the policy id

**Context.** Permissions change often. Keeping every old policy as a disabled row would clutter the policy list and make it harder to see what is allowed today.

**Decision.** `DELETE /policies/{id}` removes the row. Audit events store `policy_id` without a foreign key, so the id stays after the policy is gone.

**Why.**
1. The policy list shows only what is in force, which makes access reviews simpler.
2. Old decisions stay traceable to the policy id that made them.

**Trade off.** After deletion you can see which policy decided, but not what it said. v1 adds auditing of policy changes, which records the policy contents at each change.
