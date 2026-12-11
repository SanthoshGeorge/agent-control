# 0006: Most restrictive matching policy wins

**Context.** More than one policy can match the same call, for example a broad allow and a narrow deny.

**Decision.** deny beats require_approval, and require_approval beats allow. No policy means deny.

**Why.**
1. Fails safe: adding a policy can only make the system stricter if it is a deny, never looser by accident.
2. Easy to explain to an auditor in one sentence. There is no priority number to reason about.
3. Matches how AWS IAM and most cloud access models treat an explicit deny.

**Trade off.** No way to carve out an allow exception inside a deny. If that need appears, it is better met with a narrower deny than with policy priorities.
