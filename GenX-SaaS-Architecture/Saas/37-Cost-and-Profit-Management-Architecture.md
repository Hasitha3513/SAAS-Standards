# 37 Cost and Profit Management

සමාගම සහ product අනුව පිරිවැය සහ ලාභය

[Index](00-Architecture-Index.md) · [Previous](36-Enterprise-Procurement-Architecture.md) · [Next](38-Developer-Portal-and-Integrations-Architecture.md)

**Revision 9 · Proposed design** · Owner — Finance and operations · Related chapters — [12](12-GenX-Reporting-Settings-Architecture.md), [19](19-GenxSolutions-Admin-Pricing-and-Offers.md), [26](26-Pricing-Protection-Rules-Architecture.md), [34](34-Usage-Metering-Engine-Architecture.md)

Track tenant, product, currency, period, source statement, cost category, allocation method and evidence quality. Separate observed costs from estimates. Show recurring revenue, invoiced sales, earned revenue and cash received independently. Use finance-approved earned revenue for period profitability.

## Allocation

Attribute direct database, compute, messaging, gateway and support costs to the responsible company and product. Allocate shared costs using recorded consumption or a documented driver. Avoid adding the same cost twice. Keep unknown costs in an unallocated bucket. Reconcile allocated plus unallocated amounts to source statements.

| Monthly example in LKR | Amount |
|---|---:|
| Earned subscription and add-on revenue | 120,000 |
| Cloud excluding databases | 15,000 |
| Database | 8,000 |
| Messaging and gateway fees | 7,000 |
| Allocated support | 10,000 |
| Contribution after listed costs | 80,000 |

Contribution margin here is 66.67%. Label the included costs. Report gross margin separately using approved cost-of-service categories. Show no ratio for zero revenue. Keep tax and currency conversions identifiable.

## Management view

Compare product and company contribution, infrastructure cost per paid seat, discount impact and low-margin alerts. Compute acquisition cost per new paying company from matching cohort spend. Estimate lifetime value from cohort contribution and retention with a disclosed horizon. Mark insufficient history instead of extrapolating indefinitely.

## Reconciled reporting

Join costs to approved earning entries by service period and currency. Show unallocated costs and FX differences separately. The authorized provider reconciliation view bridges multi-company payouts without disclosing sibling items. A report cannot substitute cash receipts, upfront invoice totals or contracted MRR for earned amounts.

Related implementation chapters — [12](12-GenX-Reporting-Settings-Architecture.md), [24](24-Payment-and-Financial-Ledger-Architecture.md), [42 · Billing Calculation and Payment States](42-Billing-Calculation-and-Payment-States.md)

## Revision 9 · Implementation rules

Retain a mapping from each attributed settlement item to its group and tenant. For company-only costs retain a null product until an approved allocation. Reconcile net payout, outstanding, unapplied amounts and earned revenue before publishing margins.

[47 · Payment Concurrency and Reconciliation](47-Payment-Concurrency-and-Reconciliation.md) · [52 · Financial Test Dataset](52-Financial-Test-Dataset.md)

## Acceptance checks

| ID | Exercise | Expected evidence |
|---|---|---|
| V37A | Allocate a shared invoice with one unknown cost | Allocated plus unallocated equals the source total |
| V37B | Compare two equally priced customers with different usage | Higher direct cost lowers contribution without changing the contracted invoice |

## Cost reconciliation

Keep failed messages, provider-funded over-cap deliveries and gateway fees as separate costs. Suspense is unassigned cash and zero statements create no revenue. Reconcile recognized earnings, corrections and cost by service period without counting dispatched exposure as cash.

## Unsettled cash reporting

A blocked invoice retains its receivable. Exclude reserved and dispatched amounts from cash until settlement evidence arrives. Reconcile a late success using the original reference and keep any excess in reviewed group credit. Never duplicate gateway costs on callback replay.
