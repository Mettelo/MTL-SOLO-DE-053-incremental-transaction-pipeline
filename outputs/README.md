# Expected Outputs

- D1: `config/batch_manifest.csv`, `docs/01-discovery/requirements.md` — three half-open dated batches, grain and inputs.
- D2: `src/load.py`, `sql/staging.sql`, `sql/fct_orders.sql` (or dbt equivalent) — executable initial and incremental load, reject handling.
- D3: `outputs/batch_runs.csv`, `outputs/reconciliation.csv` — actual loads, replay and reference full rebuild.
- D4: `tests/` + `docs/03-validation/test_results.csv` — T1–T5 including independent SQL query results.
- D5: `docs/04-handover/runbook.md` + `recommendation.md` — next batch, replay, failed load, cost/performance trade-offs.
- D6: `submission/FINAL_SUBMISSION.md` and `CONTRIBUTIONS.md` — final commit/tag, all D/AC/T/K evidence, setup commands, reviewer access and assistance declaration.

Do not include bulk source data or personal information. Include only actual evidence with attribution and clear links. Report failures honestly.