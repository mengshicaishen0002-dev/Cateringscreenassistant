# v2.10.361
- Second scan lane ("offer-fast-b"). When a structural wake arrives while the primary lane is still unwinding a scan that the wake has already superseded (current UI generation > the running scan's), the replacement scan starts immediately on the second lane instead of queueing behind that unwinding (field logs: SCAN_QUEUE wait=20ms). A superseded scan can only return: every claim path is gated by scanCurrent/scanStillCurrent. FastScanQueue "running" is now a counter so one lane finishing cannot mark the other idle. Applies to Accept and Reject alike. Diag: SCAN_QUEUE now shows lane=A|B.
- DIAG: Reject decision stage rejectIdentity split into rejectPre / rejectIdent / rejectBind / rejectIdentity.
- tools/check_scan_lanes.py: pins + counter test.
