# Business Case Study — Incremental Transaction Processing Pipeline

## Setting
Analytics engineer supporting a fictional café chain's reporting team.

Daily reporting repeatedly reloads all orders into analytical tables. The growing transaction history wastes processing time and reruns risk duplicates. A local proof of incremental behaviour is needed before rollout.

The organisation and request are a realistic **fictional assignment**; do not represent it as a commissioned client engagement. The supplied dataset provenance is documented independently.

## Current challenge
Build a tested incremental order-fact refresh that processes new dated batches safely and reconciles to a full-load reference.

## Stakeholder request
Can a subsequent batch and repeat run update a reporting table without duplicating historical transactions or changing its totals?

## Evidence required
- Reproducible local pipeline and incremental SQL model.
- Evidence table of batch runs, idempotent rerun and full-load reconciliation.
- Short technical handover with commands, watermark policy and assumptions.

## Business value and constraints
The deliverable must make the stated decision or review possible using traceable evidence. Report measured outcomes of the prototype/analysis, not invented time savings, revenue, adoption or production impact. The stakeholder has asked for a small, single-person proof, not a transformation programme. No required paid tooling.

## Scope exclusions
No enterprise cloud orchestration, CDC guarantees, streaming or full BI system. Batch replay is a simulation using dated sample orders.
