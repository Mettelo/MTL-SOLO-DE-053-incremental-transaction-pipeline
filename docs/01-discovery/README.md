# Discovery and requirements

Build a tested incremental order-fact refresh that processes new dated batches safely and reconciles to a full-load reference.

Approve the local incremental proof only when complete accepted batches reconcile identically to the full rebuild; otherwise rework duplicate/watermark policy.

Record source freeze, exact fields and data grain, declared scope: One orders fact, three chronological non-overlapping batches from the existing Jaffle Shop order data, one replay, one controlled duplicate/invalid fixture. No requirement for multi-table warehouse.

- R1 Declare order grain, currency units, source version and exact batch boundaries.
- R2 Implement raw/staging/fact flow and load manifest with duplicate, null ID and timestamp handling.
- R3 Load initial plus two additional batches, then rerun a prior batch; preserve older records.
- R4 Compare full rebuild using identical accepted records with incremental result, key differences and totals.
- R5 Capture actual duration and resource usage if feasible; explain watermark and limitations without suggesting change-data-capture.

Deliver D1 with source manifest, requirements and documented assumptions before model or implementation selection.