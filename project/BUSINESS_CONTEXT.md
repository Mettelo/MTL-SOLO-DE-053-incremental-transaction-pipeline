# Business Case Study — Incremental Transaction Processing Pipeline

## Simulated commission
Analytics engineer supporting a fictional café chain's reporting team.

Daily reporting repeatedly reloads all orders into analytical tables. The growing transaction history wastes processing time and reruns risk duplicates. A local proof of incremental behaviour is needed before rollout.

**Problem:** Build a tested incremental order-fact refresh that processes new dated batches safely and reconciles to a full-load reference.

**Sponsor decision:** Approve the local incremental proof only when complete accepted batches reconcile identically to the full rebuild; otherwise rework duplicate/watermark policy.

## How the finished work will be used
The sponsor needs evidence to decide, not a generic dashboard, model or prototype demonstration. The project must produce one orders fact, three chronological non-overlapping batches from the existing jaffle shop order data, one replay, one controlled duplicate/invalid fixture. no requirement for multi-table warehouse. The reviewer should be able to trace a reported figure or recommendation to an artefact and specific observed data. The case is fictional; the source data is separately identified as public or synthetic by its provider.

## Stakeholder needs and decision boundaries
| Stakeholder (simulated role) | Need | Evidence / guardrail |
|---|---|---|
| Primary user | Clear answer to commissioned problem | D3 outputs and K1–K4 with units, scope and denominators |
| Delivery practitioner (solo participant) | Manageable reproducible workflow | D1–D2 frozen inputs, model/data/code and documented choices |
| Operational sponsor | Actionable evidence and uncertainty | D5 recommendation, one next step and one condition preventing roll-out |
| Mettelo reviewer | Verify quality without relying on screenshots | D4 executed tests and D6 final-commit evidence index |

## Scenario / interpretation example
Batch A 100 records, B 40, C 30 (no rejects) => 170 facts; replay B => still 170. Full rebuild on identical slices => 170. Illustrative only.

Illustrative values are not findings and must not enter production data or final results. Use the existing source dataset for analysis; lightweight test fixtures are permitted only to test logic and must be labelled.

## Scope and limits
One orders fact, three chronological non-overlapping batches from the existing Jaffle Shop order data, one replay, one controlled duplicate/invalid fixture. No requirement for multi-table warehouse.

No enterprise cloud orchestration, CDC guarantees, streaming or full BI system. Batch replay is a simulation using dated sample orders.

No invented client value, financial benefits, deployed impact or business testimonials. State what remains unknown and what evidence would be needed next.