# MTL-IND-DE-003 — Incremental Transaction Processing Pipeline

**Mettelo Individual Project** | Data Engineering / Analytics Engineering | Intermediate | 7–10 days | 1 participant

## Challenge
Daily reporting repeatedly reloads all orders into analytical tables. The growing transaction history wastes processing time and reruns risk duplicates. A local proof of incremental behaviour is needed before rollout.

Build a tested incremental order-fact refresh that processes new dated batches safely and reconciles to a full-load reference.

## Business decision
Can a subsequent batch and repeat run update a reporting table without duplicating historical transactions or changing its totals?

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

## Core deliverables
- Reproducible local pipeline and incremental SQL model.
- Evidence table of batch runs, idempotent rerun and full-load reconciliation.
- Short technical handover with commands, watermark policy and assumptions.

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
- [Individual contribution standard](CONTRIBUTIONS.md)
- [Submission guide](submission/SUBMISSION_GUIDE.md)
- [Final submission template](submission/FINAL_SUBMISSION.md)

## Individual submission
This repository is the challenge specification. Create your own delivery repository named `MTL-IND-DE-003-<your-handle>` (or equivalent), invite your designated Mettelo reviewer, follow the repository structure, complete the final submission template, tag `v1.0-mettelo-submission`, and submit its URL. Work independently and declare external or AI-assisted contributions. Do not submit credentials or large raw files.

## Scope boundary
No enterprise cloud orchestration, CDC guarantees, streaming or full BI system. Batch replay is a simulation using dated sample orders.

---
**Mettelo — Built for What’s Next**
