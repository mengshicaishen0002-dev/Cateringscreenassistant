# v2.10.406 (432) — bounded concurrency and load maintenance

- Fix permit inflation when BUSY batches are closed without having acquired logical permits. Physical permits track active or queued reads until completion/removal; stale queued work is removed safely.
- Root read-ahead: two bounded workers instead of one, cancelled queued futures purged. A stale running call cannot be interrupted; the second worker only limits the impact.
- Move ADPF reports and thermal checks onto a dedicated coalescing worker; discard stale requests.
- CPU warm keeper: 2 ms on / 10 ms off; disabled by default for new preferences, existing stored preference retained; prevent stale worker from running after restart.
- Routine load sampling every 1000 ms, no routine thread stack collection.
- Add BoundedReadBatch regression tests. Existing order rules and gesture behavior unchanged. Cross-pool redesign, screen-processing deduplication and log lock changes deferred pending device profiling.
- Pure Java/source regression suite passed. Android release build and device testing not performed locally.
