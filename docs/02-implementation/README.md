# Implementation and output contract

`src/load.py`, `sql/staging.sql`, `sql/fct_orders.sql` (or dbt equivalent) — executable initial and incremental load, reject handling.

`outputs/batch_runs.csv`: batch_id, boundary_start, boundary_end, raw_count, rejected_count, accepted_count, inserted_count, updated_count, final_count, total_amount, duration_seconds, status. `outputs/reconciliation.csv`: metric, incremental_value, full_value, difference, status.

Record exact runnable commands or report refresh instructions, tested versions, inputs, method, output lineage and any deviations. All paths refer to the participant's delivery repository.