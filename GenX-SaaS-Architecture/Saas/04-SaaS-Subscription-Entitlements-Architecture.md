# 04 SaaS Subscription Entitlements Architecture

Plans, සීමා, අලුත් කිරීම් සහ access තීරණ

[Index](00-Architecture-Index.md) · [Previous](03-SaaS-Company-Onboarding-Architecture.md) · [Next](05-SaaS-Subscription-Billing-Architecture.md)

## Observed plan defaults

| Plan | Branches | Licensed terminals | Seats |
|---|---:|---:|---:|
| Starter | 2 | 3 | 10 |
| Growth | 10 | 25 | 100 |
| Enterprise | 100 | 500 | 5000 |

Source defaults are in `src/ecosystem/model.ts`. These values describe the demo. No commercial prices are inferred.

The Companies screen supports Renew through. A date on or after today updates company expiry and both initial manager membership dates. Renewal does not clear suspension. The invoice settlement path has different behavior, documented in file 05.

## Proposed subscription contract

Each subscription carries a tenant, product, immutable plan version, coverage start, inclusive end, renewal owner and change history. Keep service state, payment state and member validity separate. Use the agreed service timezone to determine the calendar day. Asia/Colombo is the suggested starting value for Sri Lankan accounts.

| Transition | Guard | Effect |
|---|---|---|
| Activate | Ready route and approved current coverage | Publish effective grant version |
| Upgrade | Approved change and effective date reached | Increase capacity and record prior version |
| Downgrade | Usage fits every proposed limit | Schedule new version without deleting existing users |
| Suspend | Authorized operator and reason | Stop access and revoke sessions |
| Renew | Valid coverage decision | Extend eligible period while preserving suspensions |
| Resume | Authorized clearance | Re-evaluate all remaining gates |
| End | Contract end reached | Deny new use and queue review |

## Rules for dates and capacity

Calculate a continuous coverage interval containing today. A payment for a future period separated by a gap cannot unlock the missing days. Never shorten paid coverage through a routine renewal. Apply corrections through a reviewed change.

A manager whose validity explicitly follows the subscription inherits the renewed date. An independent employment end date remains binding. Check seat allocation atomically. If two invitations compete for the final seat, accept one and show the limit to the other.

## Operator controls

Show current usage versus limit, scheduled change, next expiry, subscription owner and blocking reasons. Preview who will lose access before a downgrade. Report expired companies, upcoming renewals, suspended accounts and blocked plan changes separately.

## Enterprise requirements · Entitlement consistency

**Proposed GenxSolutions control E04** · Subscription owner · [Reference register](17-Enterprise-Standards.md) · R06, R09, R15

Use one server calculation for manual and paid renewals. Preserve independent end dates and suspension. Invalidate cached grants when coverage changes. Enforce capacity in the same transaction as seat reservation.

**Acceptance E04** — Compare both renewal paths for identical fixtures. Only linked managers extend. Race two requests for the last seat and confirm one succeeds.

**Evidence to retain** — Coverage decisions, grant revisions and concurrency results. Record the build, date, scope, reviewer and outcome. Redact sensitive values.

## Monthly subscriptions · [Monthly pricing and add-ons](18-Monthly-User-Billing-and-Addons.md)

Keep seat limits separate from billable user counts. Use effective-dated paid assignments per product. A second role does not add a charge. For monthly arrears, approved terms authorize current service. Do not extend coverage by a month for each receipt. Apply the prepaid renewal rules only to prepaid subscriptions.

## Configurable offers · [Admin pricing and offers](19-GenxSolutions-Admin-Pricing-and-Offers.md)

Track Trial, Paid monthly, Paid annual, Grace, Restricted and Ended separately from administrative suspension. Recheck product coverage on each transition. Apply included bundle grants once. Remove expired trial grants without cancelling unrelated products. A payment cannot override suspension.

## Revision 9 · Design decisions

Use independent term, collection, suspension and membership decisions. Apply limits at execution time. The effective employee end remains binding after a renewal. Apply graduated bands by default on new plans and retain the contracted pricing mode on existing ones.

[20 Subscription Lifecycle](20-Subscription-Lifecycle-Architecture.md) · [22 User License Management](22-User-License-Management-Architecture.md) · [26 Pricing Protection Rules](26-Pricing-Protection-Rules-Architecture.md)

## Term and capacity

Use local dates for displayed inclusive coverage, stored as start inclusive through next local midnight exclusive. Pending invitations may reserve capacity with an expiry but are never paid assignments. Revalidate and convert the reservation atomically at activation. Annual commitments use purchased units regardless of assigned headcount.

Related implementation chapters — [20](20-Subscription-Lifecycle-Architecture.md), [22](22-User-License-Management-Architecture.md), [42 · Billing Calculation and Payment States](42-Billing-Calculation-and-Payment-States.md)

## Revision 9 · Implementation rules

Reserve a seat under the capacity lock. Convert at activation or release on expiry. A standalone service order uses a billing group without creating a product assignment, trial claim or implicit license.

[48 · Usage Metering Specification](48-Usage-Metering-Specification.md) · [49 · Commercial Transaction Concurrency](49-Commercial-Transaction-Concurrency.md)

## Future entitlements

A SCHEDULED annual order grants no early annual days. Keep the monthly grant until the committed local boundary. Read the effective grant and all holds at request time. A failed conversion leaves only otherwise valid prior coverage. Propagate a member removal as ENTITLE under chapter 44.

## Access before purchase

An accepted initial owner or administrator can complete permitted setup while no order exists. Check a separate effective entitlement and assignment before opening a product. Never turn portal access into a paid license on login.
