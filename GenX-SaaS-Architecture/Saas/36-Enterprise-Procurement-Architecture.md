# 36 Enterprise Procurement

ආයතනික මිලදී ගැනීම් සහ ගිවිසුම්

[Index](00-Architecture-Index.md) · [Previous](35-DevOps-and-Scalability-Architecture.md) · [Next](37-Cost-and-Profit-Management-Architecture.md)

**Revision 9 · Proposed design** · Owner — Commercial lead · Related chapters — [07](07-GenX-Company-Management-Architecture.md), [09](09-GenX-Accounts-Contracts-Architecture.md), [23](23-Billing-Engine-Architecture.md), [25](25-Tax-and-Currency-Management-Architecture.md)

Model a payer account, authorized signers, account manager, covered companies, agreement lines, purchase orders, invoice recipients, support obligations and escalation contacts. A payer relationship never confers membership in a customer product.

## Order and renewal

1. Capture customer-specific offer, signed version, product scope, billing currency, payment terms, purchase order number, validity, authorized amount and approval threshold.
2. Before provisioning or increasing a commitment verify authority, remaining purchase order balance and service dates. Reserve capacity against the order atomically. Show a revised quote when limits are exceeded.
3. Track reserved, invoiced, credited and remaining amounts separately. Reconcile invoice references against the order. Send authorized recipients only the company and products they cover.
4. Alert the buyer and account manager before exhaustion, renewal or expiry. Route exceptions to commercial review. Do not erase earned charges or automatically suspend a paid service because a replacement order is pending.

## Contract servicing

Record service objectives, response hours, severity routing, service credit procedure and escalation deadlines by agreement. A transfer of account ownership requires independent verification, new contact approval and removal of obsolete access. Preserve prior issuer and payer snapshots.

## Billing group checks

A signed agreement fixes payer, currency, service timezone, PO authority and group. If terms are incompatible assign a different group. A master payer receiving multiple invoices cannot use one company’s credit on another. Record each authorized settlement instruction and keep invoice recipients distinct from payment approvers.

Related implementation chapters — [09](09-GenX-Accounts-Contracts-Architecture.md), [24](24-Payment-and-Financial-Ledger-Architecture.md), [42 · Billing Calculation and Payment States](42-Billing-Calculation-and-Payment-States.md)

## Revision 9 · Implementation rules

Allow a standalone order against an approved company-level agreement line. Reserve the remaining PO amount before activation. Invoice recipients have no implied private job rights. Expose only approved group order status through order.read.

[47 · Payment Concurrency and Reconciliation](47-Payment-Concurrency-and-Reconciliation.md) · [49 · Commercial Transaction Concurrency](49-Commercial-Transaction-Concurrency.md)

## Acceptance checks

| ID | Exercise | Expected evidence |
|---|---|---|
| V36A | Submit two simultaneous upgrades against one remaining allowance | Only the approved amount is reserved and the excess request enters review |
| V36B | Replace the billing contact at renewal | Old contact loses access to future deliveries and historical invoices stay unchanged |

## Future purchase authority

Record signer, PO version, currency, authorized group and term boundary. Commit PO capacity with the scheduled order. Revalidate authority at activation, and release the commitment exactly once on cancellation. A changed agreement requires fresh acceptance before any replacement order.

## Appointment and procurement

Compare a payer’s spending ceiling with the remaining PO authorization in the same currency. Use the stricter limit. Record the checked revisions with consent and recheck both before commitment. An owner appointment never increases a purchase order limit.
