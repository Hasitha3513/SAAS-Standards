# 34 Usage Metering Engine

භාවිතය මැනීම සහ අමතර ගාස්තු

[Index](00-Architecture-Index.md) · [Previous](33-Customer-Data-Lifecycle-Architecture.md) · [Next](35-DevOps-and-Scalability-Architecture.md)

**Revision 9 · Proposed design** · Owner — Metering lead · Related chapters — [18](18-Monthly-User-Billing-and-Addons.md), [19](19-GenxSolutions-Admin-Pricing-and-Offers.md), [23](23-Billing-Engine-Architecture.md), [38](38-Developer-Portal-and-Integrations-Architecture.md)

Define each meter by product, billable unit, source, aggregation method, included allowance, reset boundary, warning thresholds, price version and monetary cap. Specify whether storage is purchased in packs or measured consumption. Never bill both for the same entitlement.

## Intake and quota

Accept a trusted event containing source ID, event ID, tenant, product, meter, quantity, unit, occurred time and received time. Enforce uniqueness per source and tenant. Identical retries return the prior result. Conflicting payloads, implausible clock drift, unknown units and invalid scope go to review.

Reserve quota atomically before optional chargeable work. Commit on the defined outcome, such as delivered SMS, and release confirmed failures. An unknown outcome retains its reservation until reconciliation. Refuse additional paid usage beyond the authorized cap. Use one shared allowance counter for a company-wide entitlement.

## Monthly close

Assign service days using the contract timezone. Maintain live estimates separately from finalized totals. Notify once per threshold crossing and period. Reconcile source counts before finalization. Retry transient failures within policy and quarantine exhausted events. Link late corrections to the original period. Keep event IDs and allowance deductions on the invoice trace.

Example: 300 unique deliveries less 100 included leaves 200 at LKR 2, or LKR 400. A replay adds zero.

## Unresolved metering

SMS counts on confirmed delivery time in the agreement timezone. For a cross-period delivery, atomically release the original reservation and use the destination period allowance once. If the new cap cannot absorb it, suppress excess billing and flag provider cost. Reconcile unknown outcomes hourly in the pilot. After 24 hours the metering lead must resolve or explicitly defer to a review case. Never bill unknown activity. A deferral preserves the reservation until reconciliation and permits close with a recorded exception. Late confirmation for a closed delivery month creates one linked review. Escalate unresolved cases daily. No repeated usage fee.

Related implementation chapters — [23](23-Billing-Engine-Architecture.md), [42 · Billing Calculation and Payment States](42-Billing-Calculation-and-Payment-States.md), [43 · API Contracts and End-to-End Testing](43-API-Contracts-and-End-to-End-Testing.md)

## Revision 9 · Implementation rules

Bind reservations to meter version, unit, positive decimal quantity, scope, currency and source. Count the business occurrence time rather than callback arrival. Store source evidence for projections and late corrections.

[48 · Usage Metering Specification](48-Usage-Metering-Specification.md) · [52 · Financial Test Dataset](52-Financial-Test-Dataset.md)

## Acceptance checks

| ID | Exercise | Expected evidence |
|---|---|---|
| V34A | Two requests reserve the final allowed paid unit | Only one reservation succeeds and the cap holds |
| V34B | Replay 300 deliveries after close | No extra charge. A genuinely new late event follows adjustment review |

## Meter command selection

Dispatchable work uses ReserveQuota then SubmitUsage on success or ResolveUsage on confirmed failure or uncertainty. Daily storage and terminal observations use RecordSnapshot. Reject a second billing path for the same benefit. Follow chapter 48 for late evidence, zero readings and corrections.

## Trial meter settings

Bind each trial meter cap to an approved meter version and unit scale. Enforce the trial allowance without paid overage. Extension changes expiry only unless separately approved terms change the allowance. A delayed delivery retains the service-time policy and cannot be rebilled on conversion.
