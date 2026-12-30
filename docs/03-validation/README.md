# Validation and assurance

Run all tests in [acceptance criteria](../../project/ACCEPTANCE_CRITERIA.md), complete `test_results.csv` with actual results, and attach independently calculated evidence. Record evaluator, timestamp, environment, defects and retests. Do not convert NOT RUN to PASS without proof.

| Test ID | Procedure | Expected observable result |
|---|---|---|
| T1 Duplicate ID | Fixture same order ID repeated with identical contents. | One fact row; duplicate/replay recorded. |
| T2 Invalid record | Null ID or malformed timestamp fixture. | Quarantined with reason; valid batch records still traceable. |
| T3 Boundary | Orders at exact adjacent date boundary. | Each belongs to exactly one batch; half-open intervals recommended. |
| T4 Replay | Re-run second batch unchanged. | No increase in rows/sum. |
| T5 Full reconciliation | Build reference independently from frozen source batches. | Key set, counts and sum match, no floating tolerance for integer cents. |

Report K1–K4 per [success metrics](../../project/SUCCESS_METRICS.md).