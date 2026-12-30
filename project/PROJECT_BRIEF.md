# Project Brief — MTL-IND-DE-003

## 1. Business context
Daily reporting repeatedly reloads all orders into analytical tables. The growing transaction history wastes processing time and reruns risk duplicates. A local proof of incremental behaviour is needed before rollout.

## 2. Problem statement
Build a tested incremental order-fact refresh that processes new dated batches safely and reconciles to a full-load reference.

## 3. Primary user and decision
Analytics engineer supporting a fictional café chain's reporting team.

Can a subsequent batch and repeat run update a reporting table without duplicating historical transactions or changing its totals?

## 4. Data scope and grain
dbt Labs Jaffle Shop (fictional order transaction data) — [source](https://github.com/dbt-labs/jaffle-shop).

Use the Jaffle Shop README seed data / long-term dataset download links or generate using https://github.com/dbt-labs/jaffle-shop-generator. Use raw_orders.csv and optionally raw_order_items.csv only if needed. The README lists raw_orders fields and direct S3 links. Split one fixed dataset into an initial dated period and at least two successive daily/weekly batches. Clearly label batch replay as simulation; no new business records need be invented.

raw_orders: id, customer, ordered_at, store_id, subtotal, tax_paid, order_total. One row per order; confirm currency units from the source and preserve source values.

## 5. Required work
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

## 6. Technology and delivery constraints
Python, DuckDB, SQL, dbt Core optional, Git. Use free/local tooling for the core. Record versions and local setup instructions, keep raw inputs unchanged, make configuration portable and limit data to the specified scope. Explain any deviations before interpreting results.

## 7. Out of scope
No enterprise cloud orchestration, CDC guarantees, streaming or full BI system. Batch replay is a simulation using dated sample orders.

## 8. Definition of success
- Order IDs are unique/non-null and timestamp parsing failures visible.
- Same batch replay introduces no duplicate orders or inflated totals.
- Incremental result matches full rebuild for identical source slices.
- Local setup and test commands work without paid infrastructure; source batch manifest recorded.
A new reviewer can follow your instructions to obtain the same permitted data/subset, reproduce the evidence and understand its relevance to the decision. See [acceptance criteria](ACCEPTANCE_CRITERIA.md).

## 9. Suggested timeline
Days 1–2: source and discovery; days 3–5: implementation; days 6–8: validation and analysis; remaining time: documentation and submission. Keep total effort within 7–10 days.
