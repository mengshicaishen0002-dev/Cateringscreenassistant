# v2.10.358
Speed (claim path), no change to any correctness check:
- Accept read: node recycling after the read (late-readiness node, numeric query results, unpublished witnesses, root copy) moves to a low-priority helper thread; only the pending-query permit release stays inline. Saves the cleanup slice of the ~12ms between "numbers read" and RULE_READY.
- dryRun is cached in a volatile (kept in sync by a SharedPreferences listener) instead of reading SharedPreferences on the claim hot path (its lock can be held by a concurrent decision-log apply()).
- DIAG: READ_TAIL now splits numeric→verified / verified→snapshotBuilt / snapshotBuilt→cleanupDone; DISPATCH_CLAIM_PHASE safety shows neg/conflict/seq/loop sub-times.
