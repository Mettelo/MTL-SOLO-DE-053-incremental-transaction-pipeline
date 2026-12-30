# Getting started — Incremental Transaction Processing Pipeline

This guide is designed for a participant who has completed a course or bootcamp and is starting their first independently delivered professional project. It provides a path, not a completed solution.

## Before you start

- Read the [main README](../README.md) and [business case](BUSINESS_CONTEXT.md).
- Basic prerequisites: familiarity with files, Git/GitHub, and the tools named below. It is fine to learn one unfamiliar tool during the assignment.
- Create your own delivery repository; preserve the specification and document the master commit you used. Keep data local and never publish secrets.
- Python, DuckDB and SQL are sufficient; dbt is optional. Use decimal values for monetary reconciliation rather than floating point.
- For Python work, create an isolated environment (`python -m venv .venv`); activate it on your OS, install the packages your chosen method requires and record tested versions in `requirements.txt` or equivalent. For GUI tools, record product/version and save an editable project file.
- Learning references: [DuckDB CSV import](https://duckdb.org/docs/stable/data/csv/overview.html) · [dbt incremental models](https://docs.getdbt.com/docs/build/incremental-models).

## Milestone 1 — First working session (30–90 minutes, excluding large downloads/installation)

1. Open the [dbt Jaffle Shop repository](https://github.com/dbt-labs/jaffle-shop) and its [seed data directory](https://github.com/dbt-labs/jaffle-shop/tree/main/seeds/jaffle-data). Locate the raw orders CSV, select it and use **Raw / Download raw file**. Download only orders for the core challenge.
2. If seed data availability changes, use the official [Jaffle Shop data generator](https://github.com/dbt-labs/jaffle-shop-generator) following its README; record generator version and settings. These are synthetic transactions.
3. Save the CSV locally. Inspect headers to identify order ID, order timestamp, customer/store identifiers and monetary columns. Establish three non-overlapping date ranges from the actual data and record each in `config/batch_manifest.csv`.

1. Confirm your file can be opened (or queried) and inspect the first few rows or records.
2. Write down the field names, units, source date, data grain and apparent quality issues. Record source provenance in the [data source documentation](../data/README.md).
3. Confirm your first checkpoint: **You can open the raw orders CSV, identify a candidate unique order ID and timestamp, and calculate an independent source row count.** If this fails, resolve it before building.

## Milestone 2 — Decide the scope and success measures (day 1–2)

Write `docs/01-discovery/requirements.md` in your own repository. In plain language, record the decision, stakeholder, scope, inputs, outputs and how you will verify them.

- Decision: Approve the local incremental proof only when complete accepted batches reconcile identically to the full rebuild; otherwise rework duplicate/watermark policy.
- Bounded scope: One orders fact, three chronological non-overlapping batches from the existing Jaffle Shop order data, one replay, one controlled duplicate/invalid fixture. No requirement for multi-table warehouse.
- Required questions:
  - Can new orders be loaded without rebuilding the entire fact table?
  - Does replaying an already processed batch leave the table unchanged?
  - Do final order counts, unique keys and monetary totals agree with an independent full rebuild?
- Record KPI definitions before analysis, using [success metrics](SUCCESS_METRICS.md). Freeze sample/split choices before scoring where applicable.

## Milestone 3 — Build and investigate (days 2–5, extend within timebox if needed)

### Step 1: Profile and design
Examine key uniqueness, nulls, timestamp and money types. Define one row per order, date ranges and rejection rules.

### Step 2: Build batch A
Create staging and a clean orders fact in local DuckDB or equivalent; log source, accepted and rejected counts.

### Step 3: Load B and C
Implement incremental insert/merge logic with a batch ledger. Save before/after counts and money totals for each run.

Save reproducible code, queries or editable report files and intermediate evidence. Keep a short log of decisions and issues; don't copy an existing fully completed solution.

## Milestone 4 — Validate the result (days 5–7)

Replay batch B and inject a clearly marked duplicate/invalid fixture. Build a separate full reference table from the same accepted input; reconcile keys and money exactly.

Run and record these project-specific checks:

- **T1 Duplicate ID:** Fixture same order ID repeated with identical contents. Expected: One fact row; duplicate/replay recorded.
- **T2 Invalid record:** Null ID or malformed timestamp fixture. Expected: Quarantined with reason; valid batch records still traceable.
- **T3 Boundary:** Orders at exact adjacent date boundary. Expected: Each belongs to exactly one batch; half-open intervals recommended.
- **T4 Replay:** Re-run second batch unchanged. Expected: No increase in rows/sum.
- **T5 Full reconciliation:** Build reference independently from frozen source batches. Expected: Key set, counts and sum match, no floating tolerance for integer cents.

A failure is a finding, not something to hide. Record exact observations, remediation and retest or mark the check blocked with an explanation. Keep source facts, fixtures and assumptions visibly separate.

## Milestone 5 — Communicate and submit (final days)

Write commands for next load, replay and failed run recovery; show why the result is reliable, not just that code runs.

- D1: `config/batch_manifest.csv`, `docs/01-discovery/requirements.md` — three half-open dated batches, grain and inputs.
- D2: `src/load.py`, `sql/staging.sql`, `sql/fct_orders.sql` (or dbt equivalent) — executable initial and incremental load, reject handling.
- D3: `outputs/batch_runs.csv`, `outputs/reconciliation.csv` — actual loads, replay and reference full rebuild.
- D4: `tests/` + `docs/03-validation/test_results.csv` — T1–T5 including independent SQL query results.
- D5: `docs/04-handover/runbook.md` + `recommendation.md` — next batch, replay, failed load, cost/performance trade-offs.
- D6: complete the final submission and contribution record, with reviewer access.

Re-run from your documented setup, confirm links open, and apply the [assessment rubric](ASSESSMENT_RUBRIC.md). Submit following the [submission guide](../submission/SUBMISSION_GUIDE.md).

## Common difficulties

If source ID or fields differ, document the observed mapping. A repeat with identical input must not duplicate orders. Keep invalid injected fixtures separate from the unmodified source.

If a publisher changes a download, document the original link, observed change and approved alternative before continuing. The source links are provider pointers, not a guarantee that every environment can download or restore the data. Do not manufacture missing source records.

## Worked interpretation (illustrative, not project output)

Batch A 100 records, B 40, C 30 (no rejects) => 170 facts; replay B => still 170. Full rebuild on identical slices => 170. Illustrative only.

Your submission should contain your own observed values and a clear decision based on them.
