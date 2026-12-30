# MTL-SOLO-DE-053 — Incremental Transaction Processing Pipeline

**Mettelo Solo Project** | Data Engineering / Analytics Engineering | Intermediate | 7–10 days | 1 participant

## Challenge
Daily reporting repeatedly reloads all orders into analytical tables. The growing transaction history wastes processing time and reruns risk duplicates. A local proof of incremental behaviour is needed before rollout.

Build a tested incremental order-fact refresh that processes new dated batches safely and reconciles to a full-load reference.

## Business decision
Can a subsequent batch and repeat run update a reporting table without duplicating historical transactions or changing its totals?

## Commissioned decision and success outcomes
Approve the local incremental proof only when complete accepted batches reconcile identically to the full rebuild; otherwise rework duplicate/watermark policy.

**Bounded delivery:** One orders fact, three chronological non-overlapping batches from the existing Jaffle Shop order data, one replay, one controlled duplicate/invalid fixture. No requirement for multi-table warehouse.

| Metric | Formula / interpretation | Success target or reporting obligation |
|---|---|---|
| K1 — Key discrepancy | Symmetric difference of incrementally loaded and full-build accepted order IDs. | 0. |
| K2 — Monetary discrepancy | Incremental minus full sum of order_total in source currency units; use exact decimal/integer arithmetic. | 0 in source units. |
| K3 — Replay effect | Difference in fact count and sum before/after reprocessing same batch. | 0 records and 0 source units; no uncontrolled duplication. |
| K4 — Batch ledger balance | Raw = accepted + rejected/excluded for each batch; define duplicates explicitly. | All three batches + replay reconcile; record actual duration, no speed target. |

These are assignment-level evidence requirements and illustrative pilot targets, not promised performance. The success of the submission is shown by reproducible results, executed checks and a justified decision even if a prototype does not exceed its target.

## Core objectives
1. Record dataset provenance, data grain, chosen dates and input row counts. Preserve source files and split batches reproducibly by ordered_at.
2. Build staging and one order fact in DuckDB using SQL/dbt Core or Python+SQL; cast types, enforce non-null IDs, uniqueness and documented value handling.
3. Implement incremental insert/upsert or merge by order ID with a recorded watermark/batch manifest. Define how older or invalid rows are quarantined or replayed; do not assume order timestamp is an update timestamp.
4. Run initial, second and third batches, then rerun a previously processed batch; record rows inserted/updated, duplicate count and totals.
5. Reconcile resulting fact to a full rebuild for the same period (row counts, key differences, revenue totals). Report runtime on the actual laptop without promising large-scale savings.

## Official / published dataset
[dbt Labs Jaffle Shop (fictional order transaction data)](https://github.com/dbt-labs/jaffle-shop)

Jaffle Shop repository and dbt-labs/jaffle-shop-generator publish Apache-2.0. Verify exact seed/download file terms before redistribution; retain notices for copied licensed code. Use source links and local copies by default.

Raw data is sourced from the provider using the acquisition instructions, not bundled in this specification repo. Use the specified manageable subset. Source metadata must be captured before analysis.

## Required artefacts (D1–D6)
- **D1:** `config/batch_manifest.csv`, `docs/01-discovery/requirements.md` — three half-open dated batches, grain and inputs.
- **D2:** `src/load.py`, `sql/staging.sql`, `sql/fct_orders.sql` (or dbt equivalent) — executable initial and incremental load, reject handling.
- **D3:** `outputs/batch_runs.csv`, `outputs/reconciliation.csv` — actual loads, replay and reference full rebuild.
- **D4:** `tests/` + `docs/03-validation/test_results.csv` — T1–T5 including independent SQL query results.
- **D5:** `docs/04-handover/runbook.md` + `recommendation.md` — next batch, replay, failed load, cost/performance trade-offs.
- **D6:** `submission/FINAL_SUBMISSION.md` and `CONTRIBUTIONS.md` — final commit/tag, all D/AC/T/K evidence, setup commands, reviewer access and assistance declaration.

See [deliverable evidence requirements](project/DELIVERABLES.md).

## Recommended stack
Python, DuckDB, SQL, dbt Core optional, Git.

The core solution must be achievable without a required paid API, cloud subscription or production deployment. A local/free equivalent is acceptable. Timebox optional extensions; do not expand the scope.

## Start here
- [Business case study](project/BUSINESS_CONTEXT.md)
- [Project brief](project/PROJECT_BRIEF.md)
- [Required deliverables](project/DELIVERABLES.md)
- [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md)
- [Repository structure](project/REPOSITORY_STRUCTURE.md)
- [Data acquisition and source licence](data/README.md)
- [Solo contribution standard](CONTRIBUTIONS.md)
- [Submission guide](submission/SUBMISSION_GUIDE.md)
- [Final submission template](submission/FINAL_SUBMISSION.md)

- [Requirements and traceability](project/REQUIREMENTS_TRACEABILITY.md)
- [Success metrics](project/SUCCESS_METRICS.md)
- [Assessment rubric](project/ASSESSMENT_RUBRIC.md)
- [Local build guide](project/LOCAL_BUILD_GUIDE.md)
- [Data source register](data/SOURCE_REGISTER.md)

## Repository identity

Catalogue ID: `MTL-SOLO-DE-053`. Intended canonical repository name: `MTL-SOLO-DE-053-incremental-transaction-pipeline`. Until the GitHub repository is renamed, its current URL remains valid.

## Solo submission
This repository is the challenge specification. Create your own delivery repository named `MTL-SOLO-DE-053-<your-handle>` (or equivalent), invite your designated Mettelo reviewer, follow the repository structure, complete the final submission template, tag `v1.0-mettelo-submission`, and submit its URL. Work independently and declare external or AI-assisted contributions. Do not submit credentials or large raw files.

## Scope boundary
No enterprise cloud orchestration, CDC guarantees, streaming or full BI system. Batch replay is a simulation using dated sample orders.

---
**Mettelo — Built for What’s Next**
