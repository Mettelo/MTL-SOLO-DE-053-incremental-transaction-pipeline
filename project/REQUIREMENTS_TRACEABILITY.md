# Requirements traceability

| Requirement (MUST) | Deliverable | Acceptance gate | Domain test / evidence |
|---|---|---|---|
| R1 Declare order grain, currency units, source version and exact batch boundaries. | D1 | AC1 | T1 plus observed result |
| R2 Implement raw/staging/fact flow and load manifest with duplicate, null ID and timestamp handling. | D2 | AC2 | T2 plus observed result |
| R3 Load initial plus two additional batches, then rerun a prior batch; preserve older records. | D2 | AC2 | T3 plus observed result |
| R4 Compare full rebuild using identical accepted records with incremental result, key differences and totals. | D3 | AC3 | T4 plus observed result |
| R5 Capture actual duration and resource usage if feasible; explain watermark and limitations without suggesting change-data-capture. | D5 | AC5 | T5 plus observed result |

D4 must include all T1–T5 executed evidence, D6 indexes final commit and reviewer access. Add any approved deviation and affected metrics, artefacts and tests.