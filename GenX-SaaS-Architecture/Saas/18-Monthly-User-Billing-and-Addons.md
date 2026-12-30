# 18 GenxSolutions · Monthly subscriptions and paid add-ons

[Index](00-Architecture-Index.md) · [Previous](17-Enterprise-Standards.md) · [Tests](16-Shared-Acceptance-Architecture.md)

**Owner requirements** — GenxSolutions offers multiple products. Each product serves multiple customer companies. Each company pays monthly for its users, with additional charges shown separately.

**Proposed policy for approval** — Bill assigned human users per product, prorate by day and issue one itemized invoice per compatible company group and currency after month-end. Rates, timing, add-on choices and examples below are illustrative. Confirm them before publishing a price book.

## Configuration · [Admin pricing and offers](19-GenxSolutions-Admin-Pricing-and-Offers.md)

GenxSolutions configures prices, trials, discounts, bundles, annual options, add-ons and collection terms in the admin panel. Chapter 19 defines editable settings. Chapter 42 controls calculation order. This chapter illustrates monthly arrears with daily proration. Use the accepted version for each contract. Apply discounts before rounding. Skip trial and annual prepaid seat days at monthly close. A bundle keeps its product lines on the same compatible company invoice.

## How the subscriptions fit together

| Company | GenX Link | Product B (illustrative) | Billing |
|---|---|---|---|
| A | 10 users initially | 5 users | A receives both product sections |
| B | 4 users | No subscription | B receives only its own Link charges |

One tenant represents one customer company. Use one active subscription per tenant and product. A company may reuse its users across products. One person assigned to both products incurs two product charges. Multiple roles, branches, devices and logins within a product count once. Show this difference before assignment. A shared payer can receive separate company invoices without gaining tenant access.

## What counts as a paid user

- Count each distinct tenant member with an enabled paid product assignment, including an owner or administrator using the product. A billing-only contact has no product access and costs nothing. Exclude pending invitations, service identities, GenxSolutions staff and approved trials. Prevent interactive use of free service identities.
- Begin on acceptance or activation, whichever comes later. Stop on the effective removal date. No login is required. Signing out or locking a credential does not cancel a license. Show an explicit remove-license action. Disable access immediately on removal and retain billing history.
- Use the contract timezone, initially Asia/Colombo. Count the activation date. Removal normally ends billing at the start of the following local day. Count a same-day reactivation only once. A scheduled cancellation effective at the beginning of a day excludes that day. A full service suspension pauses new seat and recurring add-on accrual from the next day until authorized resumption. Preserve existing amounts due.
- Calculate distinct member-days per subscription from effective-dated assignment and eligibility history. Rate each day’s population using the effective tier schedule divided by calendar days in that month. Split at month and price boundaries. Apply each day once. Quantize only at the approved tax policy stage defined in chapter 42. Keep exact decimal inputs. No minimum or base fee is assumed.
- An approved agreement authorizes service during the current month. Close in arrears on the first day of the following month. Do not require a prepaid receipt for that month. Applied cash reduces the receivable by its allocated amount. Future access follows the agreement and overdue policy. Keep the original prepaid workflow only for a separately approved prepaid contract.

## Optional paid add-ons

| Add-on | Unit | Proposed billing rule |
|---|---|---|
| Advanced reports | Company per product per month | One flat fee, prorated by enabled days |
| Additional storage | 10 GB pack per month | Charge only approved packs above included storage. Review usage before reducing capacity |
| Extra branch or terminal | Unit per month | Show plan allowance and additional units separately |
| Premium support | Company per month | Charge once across products for a company-wide agreement |
| Advanced user module | Assigned user per month | Count distinct eligible module users who also have the base product |
| SMS or messaging | Delivered message | Deduplicate delivery IDs and deduct the included monthly allowance first |
| API overage | Additional requests | Show included volume and optional paid overage cap. Stop chargeable overage when cap is reached |
| Setup, training or migration | Approved order | Invoice once after acceptance, with a unique order reference |

Keep isolation, MFA, standard backups and essential audit controls in the base service. Start with a short catalogue. Introduce metered items only when customers can review usage and set a limit.

A company billing administrator must approve the product, scope, quantity, currency, price, renewal terms, spending cap and effective date. Record consent and a price snapshot. Default to off. Show current-month and full-month costs before confirmation. Prorate recurring items by eligible unit-days. End dependent items with the parent subscription. Keep a company-wide item only while its own agreement is active. Reconcile late usage through a linked adjustment.

## Worked invoice · Company A · April (30 days)

All amounts below are sample LKR before applicable taxes, with no discounts or prior balance. Two additional Link users join on 16 April.

| Item | Calculation | LKR |
|---|---|---:|
| GenX Link users | 10 × 1,000 for the full month | 10,000 |
| Link additions | 2 × 1,000 × 15 / 30 | 1,000 |
| Product B users | 5 × 600 | 3,000 |
| Link advanced reports | 1 × 1,500 | 1,500 |
| Link SMS | (300 delivered − 100 included) × 2 | 400 |
| Link setup | One accepted order | 5,000 |
| **April invoice subtotal** | **14,000 users + 1,500 recurring extras + 400 usage + 5,000 setup** | **20,900** |

May’s projected recurring amount is **LKR 16,500** if assignments remain unchanged (12 × 1,000 + 5 × 600 + 1,500). Show usage, setup, taxes and prior debt separately. Company B with four full-month Link users at the same rate owes LKR 4,000 on its own invoice.

## Monthly close and collection

1. Preview charges throughout the month. At close freeze the company, billing period, timezone, eligible days, included quantities, prices and approval references. Reconcile totals to the assignment ledger. Flag missing rates and incomplete usage streams for review.
2. Finalize one close per tenant, billing agreement group, currency and calendar month. Issue one invoice for a positive run or a zero statement for a zero run. Group compatible agreements for the company by default. Use a unique close key and stable line IDs. Do not duplicate a company-wide add-on across products. Freeze issuer, recipient, service dates, quantities, discounts, taxes, credits, amount due and payment instructions.
3. Offer invoice payment or opt-in automatic collection through an approved provider using a payment reference. Require documented authorization before automatic collection. Reconcile confirmed receipts once. Allocate by invoice line and preserve partial balances. A failed charge leaves the invoice open. Retry only under approved terms and notify the payer.
4. Example terms for review — payment within seven days of issue, reminder before due date, then seven days of grace. Restrict only unpaid product scopes after review. Keep the billing portal available. Hold disputed lines for resolution. Never suspend unrelated paid products or override a separate administrative suspension.
5. At cancellation stop renewal and issue any remaining charges at close. Preserve posted invoices. Correct errors with linked credits or debits. Reopen access only after checking the agreement, member status and outstanding restrictions.

## Before launch

GenxSolutions must approve price versions, included units, currencies, billing timezone, tax treatment, rounding, payment methods, credit exposure, grace rules, discounts, refunds and cancellation terms. Trial the calculation in preview mode with two companies and compare it to a manually checked invoice before enabling collection.

## Revision 9 · Design decisions

Count unique person-days under the effective service decision. Stop monthly accrual after the local restriction day. Retain annual commitments unless amended. Freeze source checkpoints for each close. Reconcile delayed metering through linked adjustments. Verify uncertain payments before retrying.

[20 Subscription Lifecycle](20-Subscription-Lifecycle-Architecture.md) · [22 User License Management](22-User-License-Management-Architecture.md) · [23 Billing Engine](23-Billing-Engine-Architecture.md) · [24 Payment and Financial Ledger](24-Payment-and-Financial-Ledger-Architecture.md) · [34 Usage Metering Engine](34-Usage-Metering-Engine-Architecture.md)

## Monthly bill boundaries

Apply the exact close key from chapter 42 independently for each compatible group. Rate daily distinct people rather than maximum concurrent licenses. Use delivered time for messaging and approved effective intervals for recurring units. Preserve the local timezone on every input snapshot.

Related implementation chapters — [22](22-User-License-Management-Architecture.md), [34](34-Usage-Metering-Engine-Architecture.md), [42 · Billing Calculation and Payment States](42-Billing-Calculation-and-Payment-States.md)

## Revision 9 · Implementation rules

Allow a company add-on or training order in a group with no product. Use approved offer, units and currency. Bill recurring support once per eligible period and fulfilled training once per accepted service order. Never create a placeholder seat.

[47 · Payment Concurrency and Reconciliation](47-Payment-Concurrency-and-Reconciliation.md) · [52 · Financial Test Dataset](52-Financial-Test-Dataset.md)

## User and add-on example

For a full synthetic month, 5 distinct eligible users at 1,000 each and one company extra at 200 yield 5,200 minor units before tax. A second product cannot duplicate that extra. A fully eligible 100% saving with approved floor zero produces one zero statement and consumes no limited invoice use. Trial days remain excluded.

## Proration selection

DAILY starts access and person-day billing together on eligible activation. NEXT_CYCLE reserves future capacity and starts both on the next agreed local period boundary. A pending invite, payer appointment or unactivated seat contributes zero days. Respect the original policy version on renewals unless a change was accepted.
