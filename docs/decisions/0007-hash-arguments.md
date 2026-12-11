# 0007: Store a hash of the arguments, never the raw values

**Context.** Tool arguments can hold personal data, such as an email address or a member question. The audit log keeps everything forever (0003), so storing raw arguments would create a permanent store of personal data that cannot be purged.

**Decision.** Store a SHA 256 hash of the arguments in canonical JSON (keys sorted, no extra whitespace). Same arguments in a different key order give the same hash.

**Why.**
1. Proves what was sent: anyone holding the original arguments can recompute the hash and match the event.
2. Holds no personal data, which keeps the audit log out of privacy deletion requests.

**Trade off.** You cannot read the arguments from the audit log during an investigation. Production could add a separate, access controlled, time limited store of raw arguments if investigators need them. Short or predictable values could be guessed by hashing candidates; a keyed hash (HMAC) closes that in production.
