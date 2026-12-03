# v2.10.407 (433) — stage 1 allocation and contention cleanup

Base: supplied v2.10.406 source. No intentional changes to order filters, payment/distance/city rules, query order/budgets, gesture sequences, retry timing, or transaction proof requirements.

* Root prefetch: replace whole queue purge with targeted cancellation/removal of the previous pending task from its owner's executor, including reset. Keep the existing publication lock and generation/epoch fences. Running Binder operations remain non-interruptible; wider lock restructuring is deferred.
* Raw image visual probe: distinguish an actual successful negative result from throttled, unrun, invalid or failed probes. Reuse only same-frame, same-crop, strong-only misses in the direct-first path. Keep early-fade, extended bounds and Bitmap fallback checks. Reuse the capture-thread row scratch array.
* ROI: reuse the native Canvas and crop rectangle, remove padded/exact bitmap aliasing. Preserve native bitmap copy/crop (no experimental row-copy replacement). A padded ROI still has two copies.
* Reject cached pixels: retain one compatible spare array and explicitly borrow the published array during comparison; neither published nor borrowed memory is reused by the writer. Pixel equality and age/owner guards unchanged.
* Burst trace: best-effort tryLock on writers and snapshots; under contention drop only diagnostics, expose cumulative traceDropped or BUSY. No change to transaction state. The trace may be incomplete.
* Regression: add trace contention tests and expand the pixel/row-buffer tests. Full Android build and handset measurements are required to validate performance.

Stage 2 (408): after logs, evaluate shared reader scheduling, wait ordering, remaining root lock work and alternative padded ROI copy. No promised latency savings without device measurements.
