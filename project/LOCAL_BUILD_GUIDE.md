# Local build and reproducibility guide

## Recommended workflow
Read official Jaffle Shop README raw_orders schema and seed or generator instructions. Freeze file or generator seed/version; store three source slices locally. Python/DuckDB SQL or dbt Core; record installed versions. Document how to initialise, process manifest batches, replay and rebuild. Use one command per operation; no cloud.

## A practical two-week schedule
Day 1–2: verify source terms, record source freeze, profile and approve fixed scope. Day 3–5: implement R2–R3 and verify core artefact. Day 6–8: evaluate/validate T1–T5, reconcile K1–K4; remaining days: fix critical defects, clean rerun and complete sponsor recommendation. No new infrastructure requirements.

## Participant run contract
Record OS, local hardware where relevant, Python/runtime and exact dependency versions after testing (do not fabricate version pins). In your delivery README document exact commands or GUI steps for source acquire/restore, setup, transform/train/load, produce outputs, test/reconcile and reproduce/refresh. If script-based, include a command that runs the core task from the approved input/config and a separate evaluation/check command. Free equivalents allowed if all evidence reproduced.

## Output contract
`outputs/batch_runs.csv`: batch_id, boundary_start, boundary_end, raw_count, rejected_count, accepted_count, inserted_count, updated_count, final_count, total_amount, duration_seconds, status. `outputs/reconciliation.csv`: metric, incremental_value, full_value, difference, status.

## Recovery
Missing input or incompatible schema: fail visibly, record error, recheck source and approved fallback. Do not overwrite raw files. Fix calculation/validation defects and rerun affected output. For model projects do not tune on held-out results; if changes follow review, declare post-test revision and new evaluation as appropriate. Record runtime actually observed, not promised service levels.