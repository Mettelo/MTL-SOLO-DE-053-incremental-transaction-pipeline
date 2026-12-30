# Project Brief — MTL-SOLO-DE-003

## 1. Business context
Daily reporting repeatedly reloads all orders into analytical tables. The growing transaction history wastes processing time and reruns risk duplicates. A local proof of incremental behaviour is needed before rollout.

## 2. Problem statement
Build a tested incremental order-fact refresh that processes new dated batches safely and reconciles to a full-load reference.

## 3. Primary user and decision
Analytics engineer supporting a fictional café chain's reporting team.

Can a subsequent batch and repeat run update a reporting table without duplicating historical transactions or changing its totals?

## 4. Commissioned scope and decision
Approve the local incremental proof only when complete accepted batches reconcile identically to the full rebuild; otherwise rework duplicate/watermark policy.

**Required boundary:** One orders fact, three chronological non-overlapping batches from the existing Jaffle Shop order data, one replay, one controlled duplicate/invalid fixture. No requirement for multi-table warehouse.

## 5. Data scope and grain
dbt Labs Jaffle Shop (fictional order transaction data) — [source](https://github.com/dbt-labs/jaffle-shop).

Use the Jaffle Shop README seed data / long-term dataset download links or generate using https://github.com/dbt-labs/jaffle-shop-generator. Use raw_orders.csv and optionally raw_order_items.csv only if needed. The README lists raw_orders fields and direct S3 links. Split one fixed dataset into an initial dated period and at least two successive daily/weekly batches. Clearly label batch replay as simulation; no new business records need be invented.

raw_orders: id, customer, ordered_at, store_id, subtotal, tax_paid, order_total. One row per order; confirm currency units from the source and preserve source values.

## 6. Prioritised requirements (R1–R5, all MUST)
- R1 Declare order grain, currency units, source version and exact batch boundaries.
- R2 Implement raw/staging/fact flow and load manifest with duplicate, null ID and timestamp handling.
- R3 Load initial plus two additional batches, then rerun a prior batch; preserve older records.
- R4 Compare full rebuild using identical accepted records with incremental result, key differences and totals.
- R5 Capture actual duration and resource usage if feasible; explain watermark and limitations without suggesting change-data-capture.

## 7. Required work
### 1. Work package 1
Record dataset provenance, data grain, chosen dates and input row counts. Preserve source files and split batches reproducibly by ordered_at.

### 2. Work package 2
Build staging and one order fact in DuckDB using SQL/dbt Core or Python+SQL; cast types, enforce non-null IDs, uniqueness and documented value handling.

### 3. Work package 3
Implement incremental insert/upsert or merge by order ID with a recorded watermark/batch manifest. Define how older or invalid rows are quarantined or replayed; do not assume order timestamp is an update timestamp.

### 4. Work package 4
Run initial, second and third batches, then rerun a previously processed batch; record rows inserted/updated, duplicate count and totals.

### 5. Work package 5
Reconcile resulting fact to a full rebuild for the same period (row counts, key differences, revenue totals). Report runtime on the actual laptop without promising large-scale savings.

## 8. Technology and delivery constraints
Python, DuckDB, SQL, dbt Core optional, Git. Use free/local tooling for the core. Record versions and local setup instructions, keep raw inputs unchanged, make configuration portable and limit data to the specified scope. Explain any deviations before interpreting results.

## 9. Out of scope
No enterprise cloud orchestration, CDC guarantees, streaming or full BI system. Batch replay is a simulation using dated sample orders.

## 10. Definition of success
- Order IDs are unique/non-null and timestamp parsing failures visible.
- Same batch replay introduces no duplicate orders or inflated totals.
- Incremental result matches full rebuild for identical source slices.
- Local setup and test commands work without paid infrastructure; source batch manifest recorded.
A new reviewer can follow your instructions to obtain the same permitted data/subset, reproduce the evidence and understand its relevance to the decision. See [acceptance criteria](ACCEPTANCE_CRITERIA.md).

## 11. Artefact / output contract
`outputs/batch_runs.csv`: batch_id, boundary_start, boundary_end, raw_count, rejected_count, accepted_count, inserted_count, updated_count, final_count, total_amount, duration_seconds, status. `outputs/reconciliation.csv`: metric, incremental_value, full_value, difference, status.

## 12. Decision metrics and assurance
| Metric | Formula / interpretation | Success target or reporting obligation |
|---|---|---|
| K1 — Key discrepancy | Symmetric difference of incrementally loaded and full-build accepted order IDs. | 0. |
| K2 — Monetary discrepancy | Incremental minus full sum of order_total in source currency units; use exact decimal/integer arithmetic. | 0 in source units. |
| K3 — Replay effect | Difference in fact count and sum before/after reprocessing same batch. | 0 records and 0 source units; no uncontrolled duplication. |
| K4 — Batch ledger balance | Raw = accepted + rejected/excluded for each batch; define duplicates explicitly. | All three batches + replay reconcile; record actual duration, no speed target. |

Use NOT RUN, PASS, FAIL or BLOCKED. Acceptance gates must pass; model/pilot performance targets are evaluation hypotheses, not guaranteed results. A low score can still demonstrate excellent professional work if the evaluation is rigorous and recommendation is to retain baseline or rework. Never mark a check passed without observed evidence.

See [tests](ACCEPTANCE_CRITERIA.md), [rubric](ASSESSMENT_RUBRIC.md) and [traceability](REQUIREMENTS_TRACEABILITY.md).

## 13. Suggested timeline
Days 1–2: source and discovery; days 3–5: implementation; days 6–8: validation and analysis; remaining time: documentation and submission. Keep total effort within 7–10 days.
