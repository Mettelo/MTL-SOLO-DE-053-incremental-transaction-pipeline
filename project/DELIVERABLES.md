# Required Deliverables — D1–D6

## Mandatory data readiness gate (part of acquisition/discovery deliverable)

Before analysis, include the actual file name(s), source URL/edition, access date, byte size/hash, field mapping, five-row/cell inspection and scope/filter counts in `data/metadata/SOURCE_MANIFEST.md`. Demonstrate the approved source was opened and the required fields exist. Follow [download and access guide](../data/DOWNLOAD_GUIDE.md). If blocked, log the URL, problem and attempted equivalent route and obtain reviewer approval before using a different dataset. No screenshot-only deliverable or fabricated result.


Every output must have an executable or editable artefact where relevant, evidence of the result, date and status. Equivalent formats/paths are accepted only with an explicit mapping in the final evidence index. This is a solo assignment; do not add enterprise or team-sized requirements. No completed values in this master are claimed.

| ID | Required output and minimum contents | Requirement / gate |
|---|---|---|
| D1 | `config/batch_manifest.csv`, `docs/01-discovery/requirements.md` — three half-open dated batches, grain and inputs. | R1, AC1 |
| D2 | `src/load.py`, `sql/staging.sql`, `sql/fct_orders.sql` (or dbt equivalent) — executable initial and incremental load, reject handling. | R2–R3, AC2 |
| D3 | `outputs/batch_runs.csv`, `outputs/reconciliation.csv` — actual loads, replay and reference full rebuild. | R3–R4, AC3 |
| D4 | `tests/` + `docs/03-validation/test_results.csv` — T1–T5 including independent SQL query results. | R4, AC4 |
| D5 | `docs/04-handover/runbook.md` + `recommendation.md` — next batch, replay, failed load, cost/performance trade-offs. | R5, AC5 |
| D6 | `submission/FINAL_SUBMISSION.md` and `CONTRIBUTIONS.md` — final commit/tag, all D/AC/T/K evidence, setup commands, reviewer access and assistance declaration. | AC6 |

## D1 — Discovery and source freeze
Before implementing, record the problem, R1–R5, decision, exact source/file/version, licence/credit, rights exceptions, scope, grain, data types, missing/suppressed rules, original SHA-256 and count/period, selected fields and predeclared metric or evaluation rules. Provide a source manifest and explain deviations. Do not use undocumented alternative data.

## D2 — Core implementation
`src/load.py`, `sql/staging.sql`, `sql/fct_orders.sql` (or dbt equivalent) — executable initial and incremental load, reject handling.

`outputs/batch_runs.csv`: batch_id, boundary_start, boundary_end, raw_count, rejected_count, accepted_count, inserted_count, updated_count, final_count, total_amount, duration_seconds, status. `outputs/reconciliation.csv`: metric, incremental_value, full_value, difference, status.

Document actual commands, exact dependency versions, configuration and critical implementation decisions. Keep raw data unchanged. The deliverable must work on normal local equipment and not require paid infrastructure. Include open/refresh instructions for reports.

## D3 — Measurable outputs
`outputs/batch_runs.csv`, `outputs/reconciliation.csv` — actual loads, replay and reference full rebuild.

| Metric | Formula / interpretation | Success target or reporting obligation |
|---|---|---|
| K1 — Key discrepancy | Symmetric difference of incrementally loaded and full-build accepted order IDs. | 0. |
| K2 — Monetary discrepancy | Incremental minus full sum of order_total in source currency units; use exact decimal/integer arithmetic. | 0 in source units. |
| K3 — Replay effect | Difference in fact count and sum before/after reprocessing same batch. | 0 records and 0 source units; no uncontrolled duplication. |
| K4 — Batch ledger balance | Raw = accepted + rejected/excluded for each batch; define duplicates explicitly. | All three batches + replay reconcile; record actual duration, no speed target. |

Every reported metric must include observed result, unit, scope, denominator where applicable, source/implementation evidence and target status. A screenshot without data lineage and a file with no observed output are insufficient.

## D4 — Validation
Execute T1–T5 in [acceptance criteria](ACCEPTANCE_CRITERIA.md). Use `docs/03-validation/test_results.csv`; fill actual observations, evidence path, status, defect and retest. Include the independent reconciliation specified by the project. Illustrative fixture: Batch A 100 records, B 40, C 30 (no rejects) => 170 facts; replay B => still 170. Full rebuild on identical slices => 170. Illustrative only.

## D5 — Sponsor handover
Provide a one-page recommendation (approximately 300–500 words) and runbook: 3 concrete findings with numbers/denominators or verified outputs, decision (Approve the local incremental proof only when complete accepted batches reconcile identically to the full rebuild; otherwise rework duplicate/watermark policy.), at least 2 next steps, at least 1 risk/unknown preventing a stronger claim, and actual target achievement/miss. If a target fails, recommend rework or retaining the existing process. Optional 3–5 minute walkthrough; not a prerequisite.

## D6 — Submission
Complete the final template with Git commit/tag, exact artefact paths, evidence for each D/AC/T/K identifier, cost, actual contribution and any external/AI assistance. Mettelo reviewer access required. No forced perfection or invented results.
