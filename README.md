# Incremental Transaction Processing Pipeline

**MTL-SOLO-DE-053 · Mettelo Solo Project · Data Engineering / Analytics Engineering · Intermediate · 7–10 days · One participant**

## 1. What you are building

Daily reporting repeatedly reloads all orders into analytical tables. The growing transaction history wastes processing time and reruns risk duplicates. A local proof of incremental behaviour is needed before rollout.

Your task: **Build a tested incremental order-fact refresh that processes new dated batches safely and reconciles to a full-load reference.**

**Who needs your work?** Analytics engineer supporting a fictional café chain's reporting team. At the end, your evidence should help them answer: Can a subsequent batch and repeat run update a reporting table without duplicating historical transactions or changing its totals?

This is a bounded, simulated professional assignment using published data. You are not expected to build a production system, and you do not need a team or a paid service.

## 2. Start here: get the data

**Download first:** [Data download and access guide](data/DOWNLOAD_GUIDE.md) — direct file links, alternate publisher routes, exact file choices, large-file handling and first data check.

- [Recommended one-year raw_orders CSV (8.84 MB)](https://raw.githubusercontent.com/dbt-labs/jaffle-shop/main/seeds/jaffle-data/raw_orders.csv)
- [Official six-year orders CSV (larger alternative)](https://dbt-tutorial-public.s3.us-west-2.amazonaws.com/long_term_dataset/raw_orders.csv)



**Dataset:** [dbt Labs Jaffle Shop (fictional order transaction data)](https://github.com/dbt-labs/jaffle-shop).

1. Open the [dbt Jaffle Shop repository](https://github.com/dbt-labs/jaffle-shop) and its [seed data directory](https://github.com/dbt-labs/jaffle-shop/tree/main/seeds/jaffle-data). Locate the raw orders CSV, select it and use **Raw / Download raw file**. Download only orders for the core challenge.
2. If seed data availability changes, use the official [Jaffle Shop data generator](https://github.com/dbt-labs/jaffle-shop-generator) following its README; record generator version and settings. These are synthetic transactions.
3. Save the CSV locally. Inspect headers to identify order ID, order timestamp, customer/store identifiers and monetary columns. Establish three non-overlapping date ranges from the actual data and record each in `config/batch_manifest.csv`.

**What to look for:** raw_orders: id, customer, ordered_at, store_id, subtotal, tax_paid, order_total. One row per order; confirm currency units from the source and preserve source values.

**Data scope:** One orders fact, three chronological non-overlapping batches from the existing Jaffle Shop order data, one replay, one controlled duplicate/invalid fixture. No requirement for multi-table warehouse.

**Licence and attribution:** Jaffle Shop repository and dbt-labs/jaffle-shop-generator publish Apache-2.0. Verify exact seed/download file terms before redistribution; retain notices for copied licensed code. Use source links and local copies by default. Record the exact file, version, acquisition date, licence, hash where applicable and original source in your source manifest. Keep raw files locally; do not automatically publish them. See the [data guide](data/README.md) and [source register](data/SOURCE_REGISTER.md).

## 3. Questions your work must answer

1. Can new orders be loaded without rebuilding the entire fact table?
2. Does replaying an already processed batch leave the table unchanged?
3. Do final order counts, unique keys and monetary totals agree with an independent full rebuild?

These questions guide the analysis or build; the final recommendation should answer each with measured evidence, not assumed results.

## 4. How to complete the project

| Stage | What to do |
|---|---|
| 1. Profile and design | Examine key uniqueness, nulls, timestamp and money types. Define one row per order, date ranges and rejection rules. |
| 2. Build batch A | Create staging and a clean orders fact in local DuckDB or equivalent; log source, accepted and rejected counts. |
| 3. Load B and C | Implement incremental insert/merge logic with a batch ledger. Save before/after counts and money totals for each run. |
| 4. Test replay | Replay batch B and inject a clearly marked duplicate/invalid fixture. Build a separate full reference table from the same accepted input; reconcile keys and money exactly. |
| 5. Document operations | Write commands for next load, replay and failed run recovery; show why the result is reliable, not just that code runs. |

**First checkpoint:** You can open the raw orders CSV, identify a candidate unique order ID and timestamp, and calculate an independent source row count.

**Tools:** Python, DuckDB and SQL are sufficient; dbt is optional. Use decimal values for monetary reconciliation rather than floating point. If you are new to the tools, start with the [guided walkthrough](project/GETTING_STARTED.md), which includes setup, checkpoints and troubleshooting. Learn the relevant concepts using [DuckDB CSV import](https://duckdb.org/docs/stable/data/csv/overview.html) · [dbt incremental models](https://docs.getdbt.com/docs/build/incremental-models).

## 5. What you must submit

- **D1:** `config/batch_manifest.csv`, `docs/01-discovery/requirements.md` — three half-open dated batches, grain and inputs.
- **D2:** `src/load.py`, `sql/staging.sql`, `sql/fct_orders.sql` (or dbt equivalent) — executable initial and incremental load, reject handling.
- **D3:** `outputs/batch_runs.csv`, `outputs/reconciliation.csv` — actual loads, replay and reference full rebuild.
- **D4:** `tests/` + `docs/03-validation/test_results.csv` — T1–T5 including independent SQL query results.
- **D5:** `docs/04-handover/runbook.md` + `recommendation.md` — next batch, replay, failed load, cost/performance trade-offs.
- **D6:** `submission/FINAL_SUBMISSION.md` and `CONTRIBUTIONS.md` — final commit/tag, evidence links, run instructions and assistance disclosure.

The [deliverables guide](project/DELIVERABLES.md) specifies the contents and evidence required for each deliverable. An editable report or runnable code is required where specified; screenshots alone are not enough.

## 6. How you know you have finished

- Order IDs are unique/non-null and timestamp parsing failures visible.
- Same batch replay introduces no duplicate orders or inflated totals.
- Incremental result matches full rebuild for identical source slices.
- Local setup and test commands work without paid infrastructure; source batch manifest recorded.
- All five specified validation tests have recorded results (pass, fail or blocked with evidence).
- All required metrics have measured values and denominators, and the recommendation follows the evidence.
- Another person can reproduce the work from your instructions.

**Metrics to report:** Key discrepancy; Monetary discrepancy; Replay effect; Batch ledger balance. See [success metrics and targets](project/SUCCESS_METRICS.md) for exact formulas and proposed decision thresholds. A model that misses a proposed target can still be a good submission if evidence is honest and the decision is justified; do not invent results.

**Illustrative example (not actual data):** Batch A 100 records, B 40, C 30 (no rejects) => 170 facts; replay B => still 170. Full rebuild on identical slices => 170. Illustrative only.

## 7. Where to find the detailed instructions

| Read when | Document |
|---|---|
| Before you begin | [Guided walkthrough](project/GETTING_STARTED.md) • [Business case study](project/BUSINESS_CONTEXT.md) |
| Planning your work | [Project brief](project/PROJECT_BRIEF.md) • [Requirements and traceability](project/REQUIREMENTS_TRACEABILITY.md) • [Repository structure](project/REPOSITORY_STRUCTURE.md) |
| Building | [Local build guide](project/LOCAL_BUILD_GUIDE.md) • [Deliverables](project/DELIVERABLES.md) |
| Testing your work | [Success metrics](project/SUCCESS_METRICS.md) • [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md) |
| Before submitting | [Assessment rubric](project/ASSESSMENT_RUBRIC.md) • [Submission guide](submission/SUBMISSION_GUIDE.md) |

## 8. Submit your own work

This is the master challenge repository. Create your own delivery repository named `MTL-SOLO-DE-053-<your-handle>` (or equivalent), follow the repository structure, invite your designated Mettelo reviewer, complete the [final submission template](submission/FINAL_SUBMISSION.md), tag `v1.0-mettelo-submission` and submit its URL. Follow the [solo contribution standard](CONTRIBUTIONS.md); declare assistance and do not commit credentials, environments or large raw files.

**Scope boundary:** No enterprise cloud orchestration, CDC guarantees, streaming or full BI system. Batch replay is a simulation using dated sample orders.

---
**Mettelo — Built for What’s Next**
