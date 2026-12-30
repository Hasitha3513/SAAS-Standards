# 12 GenxSolutions Reporting Settings Architecture

GenxSolutions dashboard දර්ශක, filters සහ වෙනස් කළ හැකි settings

[Index](00-Architecture-Index.md) · [Previous](11-GenX-Notifications-Audit-Architecture.md) · [Next](13-Shared-Data-Integration-Architecture.md)

## Observed dashboard definitions

| Tile | Demo calculation | Interpretation |
|---|---|---|
| Companies | Count of company records | Includes suspended companies |
| Active | Active status and expiry on or after today | A member may still be ineligible |
| Renewal window | Expiry from today through day 30 inclusive | Can include suspended companies |
| Members | Count of stored membership rows | Includes inactive users |

Do not sum the Active and Renewal figures. A company can be in both. Example with three companies, one active expiring today, one suspended expiring tomorrow and one active already expired, yields three total, one active and two due for renewal.

## Proposed reports

| View | Display | Drill-down |
|---|---|---|
| Service portfolio | Stacked company counts by plan and state | Code, expiry, status reason, owner |
| Renewal calendar | Weekly expiry buckets | Agreement, contact, next action |
| Collections | Outstanding billed value by currency and overdue band | Invoice, due date, receipt status |
| Support workload | Open case age by team and impact | Assignee, deadline and escalation |
| Access reviews | Expiring role grants and open reviews | Sponsor, scope and approval |
| Provisioning | Success and failure counts by step | Request ID, retry and incident |

Use a common as-of date, product, plan, account owner, sector and company filters where applicable. Label whether a chart counts companies or subscriptions. A company with two services appears once in a distinct-company metric. Keep the filter and timezone on exports. Reconcile each chart to its detail rows.

## Settings ownership

| Area | Editor | Effective behavior |
|---|---|---|
| Company identity and branding | GenxSolutions administrator | Published revision affects future documents |
| Plan limits and pricing | Product manager with finance review | Immutable published versions |
| Registration templates and approved channels | Operations lead | Preview affected grants before applying |
| Reminders and service targets | Customer success lead | Rebuild pending tasks with deduplication |
| Staff grants and export policies | Access administrator with reviewer | Re-evaluate existing sessions |

Every setting needs a type, allowed range or choices, current value, scope, approver and effective date. Show a preview before saving. A rollback publishes a new revision with the previous value. Organization-specific preferences cannot expand a platform permission.

## Enterprise requirements · Service reporting

**Proposed GenxSolutions control E12** · Service owner · [Reference register](17-Enterprise-Standards.md) · R06, R21, R22

Define each service level indicator with numerator, denominator, exclusions, window and owner. Set internal objectives separately from contractual promises. Report availability, tail latency, failed provisioning and settlement delay. Restrict diagnostics and avoid personal data in metric labels.

**Acceptance E12** — Replay 100 eligible requests with two failures. Show 98% success across dashboard and export. Show no data for zero requests. Verify keyboard access to the detail table.

**Evidence to retain** — Metric definitions, accessible report and alert test. Record the build, date, scope, reviewer and outcome. Redact sensitive values.

## Monthly subscriptions · [Monthly pricing and add-ons](18-Monthly-User-Billing-and-Addons.md)

Show assigned users by product and distinct people separately. Use monthly recurring net charges plus annual net commitments divided by 12 and monthly recurring extras once. Assigned seat utilization is independent. Exclude usage, setup, tax and unpaid prior balances. Report billed totals, collections, overdue amounts and cancellations separately by currency.

## Configurable offers · [Admin pricing and offers](19-GenxSolutions-Admin-Pricing-and-Offers.md)

Use chapter 19 for owner metrics, including annual normalization, churn and revenue forecasts. Compare list and net revenue, promotion use and add-on revenue by currency. Drill down from each total. Version dashboard defaults independently from contractual prices.

## Revision 9 · Design decisions

Add margin exceptions, unallocated cost, usage backlog, blocked billing runs and disputed balances to authorized views. Keep invoice totals, earned revenue, MRR and cash separate. Reconcile company-level extras only once when grouping by product.

[23 Billing Engine](23-Billing-Engine-Architecture.md) · [26 Pricing Protection Rules](26-Pricing-Protection-Rules-Architecture.md) · [34 Usage Metering Engine](34-Usage-Metering-Engine-Architecture.md) · [37 Cost and Profit Management](37-Cost-and-Profit-Management-Architecture.md)

## Contracted revenue and utilization

Count a prepaid annual commitment at net recurring value divided by twelve until an accepted amendment. Display active assignments divided by purchased capacity separately. For zero capacity display unavailable. A reduction from ten to eight assigned annual seats leaves 9,000 MRR on a 108,000 commitment. Utilization falls to 80%.

Related implementation chapters — [37](37-Cost-and-Profit-Management-Architecture.md), [42 · Billing Calculation and Payment States](42-Billing-Calculation-and-Payment-States.md)

## Revision 9 · Implementation rules

Display invoice and group balances as of the stated time. Never multiply group credits by invoice count. Separate the recurring forecast from balances, bank receipts and earned amounts. Show independent currency subtotals and historical FX basis.

[47 · Payment Concurrency and Reconciliation](47-Payment-Concurrency-and-Reconciliation.md) · [52 · Financial Test Dataset](52-Financial-Test-Dataset.md)

## Reconciliation dashboard

Group by issuer, tenant, group, currency and as-of time. Show unassigned suspense separately to finance. Track oldest unknown exposure, expired readiness, failed meter finalizations and pending corrections with owner and next review time. Exclude suspense and zero statements from collected revenue.

## Collection projections

Aggregate availableMinor by summing each invoice after its own block. Show unresolved attempt count and age independently from overdue balances. Filter by group and currency. Keep operational held amounts out of cash receipts and explain differences between collectible and available.
