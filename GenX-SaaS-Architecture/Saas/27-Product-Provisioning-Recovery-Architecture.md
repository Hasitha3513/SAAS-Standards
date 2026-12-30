# 27 Product Provisioning Recovery

Product සක්‍රිය කිරීම අසාර්ථක වූ විට නැවත ක්‍රියාත්මක කිරීම

[Index](00-Architecture-Index.md) · [Previous](26-Pricing-Protection-Rules-Architecture.md) · [Next](28-Central-Service-Failure-Management-Architecture.md)

**Revision 9 · Proposed design** · Owner — Operations lead · Related chapters — [03](03-SaaS-Company-Onboarding-Architecture.md), [13](13-Shared-Data-Integration-Architecture.md), [19](19-GenxSolutions-Admin-Pricing-and-Offers.md), [23](23-Billing-Engine-Architecture.md)

Track an order and one durable step per product. Each step stores tenant, product, desired revision, prior state, retry count, external operation ID and completed checkpoint. Distinguish new resources from pre-existing subscriptions.

## Bundle workflow

1. Accept the verified quote once. Save consent and reserve capacity, benefits and coupon eligibility. Create pending grants and work items in the same local transaction.
2. Prepare each product without exposing newly provisioned access. Probe tenant identity and dependencies. If an external response is missing, query the original operation before retrying it.
3. Default to all components ready before activation. For prepaid orders also verify required settlement. Publish the common effective start and grants once. Monthly product availability starts on that date. Each assigned seat accrues only from its eligible paid start under chapters 18 and 42.
4. On a transient failure retry only incomplete steps with bounded delay. Escalate exhausted retries with the full order timeline. Preserve existing standalone service under its old terms.
5. On cancellation undo only newly created resources where safe. Release unused reservations, quarantine uncertain resources and request a reviewed refund for collected amounts. Do not remove an existing subscription.

Partial fulfillment requires a new itemized quote and explicit customer agreement. Recalculate lost discounts and disclose the first bill. Record which resources were reused and reconcile downstream actions by operation ID.

## Reservation deadline

Local acceptance creates pending work, not usable grants. Activation is a single provider-side publication of verified component readiness. Enforce the agreed deadline under the order revision. On timeout cancel unfinished work, release each unused reservation once and keep any uncertain payment in reconciliation. Require a new quote before restarting cancelled service.

Related implementation chapters — [13](13-Shared-Data-Integration-Architecture.md), [40 · Database ERD and Data Dictionary](40-Database-ERD-and-Data-Dictionary.md), [42 · Billing Calculation and Payment States](42-Billing-Calculation-and-Payment-States.md)

## Revision 9 · Implementation rules

Provision only product-bearing components. Standalone support uses the service fulfillment task and training records the accepted completion ID. These paths require no product handler or seat. Mixed orders wait for all required readiness decisions or a newly accepted split.

[44 · Standard Product Integration Contract](44-Standard-Product-Integration-Contract.md) · [49 · Commercial Transaction Concurrency](49-Commercial-Transaction-Concurrency.md)

## Acceptance checks

| ID | Exercise | Expected evidence |
|---|---|---|
| V27A | Prepare Link and fail Product B before bundle activation | Existing Link continues without duplicate charges. No incomplete bundle fee |
| V27B | Cancel a prepaid bundle after repeated failures | Unused reservations released and one refund review opened |

## Readiness versus scheduling

Apply the preparation timeout only to uncommitted work. For future changes atomically replace expiring holds with committed capacity when readiness and required settlement clear. Remove these commitments from the expiry sweep. Only activation or cancellation consumes or releases them under chapter 42.

## Initial setup retry

Keep route creation and enrollment invitation checkpoints separate from product order preparation. A failed notification retries the same invitation. A failed commercial order can release its own holds without deleting the verified owner or administrator.
