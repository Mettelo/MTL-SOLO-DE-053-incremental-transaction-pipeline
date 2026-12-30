# Success outcomes and measurement contract

**Business decision:** Approve the local incremental proof only when complete accepted batches reconcile identically to the full rebuild; otherwise rework duplicate/watermark policy.

**Tested scope:** One orders fact, three chronological non-overlapping batches from the existing Jaffle Shop order data, one replay, one controlled duplicate/invalid fixture. No requirement for multi-table warehouse.

| Metric | Formula / interpretation | Success target or reporting obligation |
|---|---|---|
| K1 — Key discrepancy | Symmetric difference of incrementally loaded and full-build accepted order IDs. | 0. |
| K2 — Monetary discrepancy | Incremental minus full sum of order_total in source currency units; use exact decimal/integer arithmetic. | 0 in source units. |
| K3 — Replay effect | Difference in fact count and sum before/after reprocessing same batch. | 0 records and 0 source units; no uncontrolled duplication. |
| K4 — Batch ledger balance | Raw = accepted + rejected/excluded for each batch; define duplicates explicitly. | All three batches + replay reconcile; record actual duration, no speed target. |

## Worked calculation (illustrative only)
Batch A 100 records, B 40, C 30 (no rejects) => 170 facts; replay B => still 170. Full rebuild on identical slices => 170. Illustrative only.

## Completion versus usefulness
Hard gates: source rights/provenance, required outputs, no fabricated results, test integrity, correct calculations, reproducibility and business recommendation. Proposed prototype performance targets (accuracy, coverage, forecast improvement) test a hypothesis; a miss requires a candid documented outcome, not a manipulated result. No claim of production performance or savings without measured evidence.

Record each K1–K4 in `outputs/metrics.csv` or equivalent with metric_id, scope, method, numerator, denominator, value, unit, target, status, evidence_path. Use blank/NA only where a ratio is undefined or a metric unsupported; state reason. Do not count unavailable data as zero.