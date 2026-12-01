# v2.10.359
Claim-path speed, no change to any correctness check:
- CardText conflict/identity memos were ThreadLocal, so the same card text was re-parsed on the reader thread, the scan thread (dispatchClaim safety) and the accept-click thread (preflight guard). They are now a small process-wide ring keyed by exact text (pure functions), so later threads reuse the first result.
- Idle warm-up: while the Offers page is EMPTY, a MIN-priority daemon thread runs the claim-path text functions on synthetic cards (uncached compute* only, no shared state touched) about every 0.8s.
- Not done: pre-building the gesture (saves <1ms; bounds are only known together with the numbers).
