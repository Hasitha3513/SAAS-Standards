# 19 GenxSolutions admin panel · Plans, offers and billing

[Index](00-Architecture-Index.md) · [Monthly calculation](18-Monthly-User-Billing-and-Addons.md) · [Acceptance tests](16-Shared-Acceptance-Architecture.md)

**Required design** — GenxSolutions staff configure prices, free trials, discounts, bundles and add-ons in one admin panel. No code change, deployment or direct database edit is needed to change a supported setting. Each customer company pays for its users by product each month unless it chooses an available alternative. The customer portal lets buyers select published offers within their own company.

**යෝජිත ක්‍රමය** — GenxSolutions admin කෙනෙක් offer එක සකස් කරලා sample invoice එක පරීක්ෂා කරනවා. අනුමැතියෙන් පසු නියමිත දිනයේ එය පළ වෙනවා. දැනට ඇති ගිවිසුම්වල මිල වෙනස් වන දිනය වෙනම පෙන්වනවා.

All amounts, percentages, trial lengths, thresholds and schedules below are editable examples for preview. No live prices or offers are authorized by this document.

## 1. Admin panel → Products & Billing

Select product or company-wide scope, currency, market and effective date. Each page shows draft, scheduled, live and retired versions. Allow create, duplicate, edit draft, preview, compare, submit, schedule, disable for new sales and view history. Use explicit on/off switches for optional offers.

| Page | Editable controls | Validation and preview |
|---|---|---|
| Products & plans | Product, plan, features, included limits, seat ceiling, eligible sectors, visibility | Show who can buy and the effect of a downgrade. Keep security controls included |
| Price books | Currency, per-user monthly price, monthly or annual availability, annual percentage or explicit annual price, date range, customer-specific rate, proration and rounding method | Require a price for each offered currency and term. Reject ambiguous rates, negative prices and overlapping versions for the same scope |
| Free trials | Enabled, products or bundle, duration in local days, eligibility, seat and usage caps, included features, reminder offsets, extension limit, expiry action | Require positive duration when enabled. Show exact expiration, access after expiry and estimated first paid bill |
| Discounts & coupons | Automatic or code, percent or fixed currency amount, start/end, eligible plans, products, lines and companies, first N invoices or ongoing, redemption limits, priority, combination rules | Reject rates outside 0–100%, wrong currency, missing limits for limited offers and incompatible combinations |
| Volume pricing | Thresholds, percentage per band, all-seat or graduated calculation, eligible product and plan | Require increasing positive thresholds within plan capacity. Display cost just below and at each threshold. Block total-price drops pending approved exception |
| Product bundles | Name, required products and plans, term, eligible customers, discount %, included add-ons and quantities, effective dates, exit rule | Require two or more distinct products with compatible currency and term. Prevent circular dependencies and overlapping benefits |
| Add-on catalogue | Product or company scope, eligible plans, billing unit, price, recurrence, pack size, allowance, minimum, maximum, usage meter, cap, dependencies and cancellation policy | Reject missing meter for usage charges, duplicate scope or unavailable dependencies. Show current and next-period cost |
| Billing & collection | Contract timezone, invoice grouping, due days, reminders, grace days, approved payment methods, retry schedule and limit, dispute handling, cancellation and credit options | Show the full payment timeline. Automatic collection requires a separate active payer authorization |
| Customer portal | Allowed self-service actions by plan and customer role, approval thresholds, notification recipients and spending limits | Preview as the selected company. Enforce permissions again when submitting |
| Revenue & forecasts | Date range, currency, product, plan, cohort, company, renewal assumptions and forecast horizon | Show actuals separately from projections. Drill down to authorized records |

A disabled feature prevents new enrollment. It does not erase a purchased benefit. No setting permits an administrator to switch off tenant isolation, MFA, standard backups or essential audit controls for a cheaper plan.

## 2. Example draft catalogue

| Offer | Editable example in LKR |
|---|---|
| Monthly seat prices | GenX Link 1,000, Product B 600, Product C 800 |
| Annual option | 12 months prepaid at 10% off the monthly equivalent |
| Trial | 14 days once per verified tenant and product, reminders 3 days and 1 day before expiry |
| Volume | Optional all-seat example for C06 with 5% off from 50, 10% from 100, 15% from 500 on plans supporting those counts |
| Bundle | Link + Product B at 8% off eligible seat lines |
| Monthly extras | Advanced reports 1,500 per product, storage 500 per 10 GB pack, branch 1,000, POS terminal 750, premium support 3,000 per company, advanced module 300 per assigned user |
| Usage | SMS 2 per delivered message after 100 included, API overage disabled until a price, unit and cap are approved |
| One-time services | Setup 5,000 per order, migration 10,000 per order, training 5,000 per session |

## 3. Customer journey and subscription changes

**Trial** — Record one eligibility claim per verified tenant and product, including bundle components. An alias or re-registration cannot reset it. Start at activation. A 14-day trial starting 1 April covers 1–14 April in the agreement timezone. End at the start of 15 April. Exclude trial seats from paid usage, MRR and volume tiers. Limit trial usage to the included quota and disable paid overages. Log extensions with approver and revised expiry. After expiry default to portal-only or the separate short summary grant in chapter 41. Without accepted paid terms, create no paid subscription or charge. With acceptance, start paid service on the agreed date after trial or on an explicitly accepted early conversion. Never count the same day as both paid and free for the same assignment.

**Monthly** — Apply chapter 18 to paid member-days. Default to daily proration. An alternative next-cycle policy schedules the assignment and its access for the next period. Show the effective date before confirmation. Count a person once per product regardless of roles.

**Annual** — Offer annual prepayment only when enabled and selected. Freeze committed seats, term dates, effective rate and accepted discounts. Apply either an explicit annual rate or the annual discount on 12 monthly rates, never both. Added seats cost the accepted annual unit rate times remaining service days divided by actual term days. Re-evaluate committed volume at renewal. Reductions normally take effect at renewal. Record approved exceptions with a linked credit. Continue billing monthly extras and usage separately. Exclude prepaid seat days from the monthly close. Show renewal price, date and cancellation option before renewal. Require active consent for automatic renewal and collection.

**Bundles** — Reuse existing subscriptions. Check all product grants and agreement compatibility before reserving the bundle in one local transaction. Prepare external components separately, then publish grants together after fulfillment. Keep product-specific users, limits and invoice lines. Activate at a common effective boundary. If dates differ, schedule alignment with a quote. Only apply a bundle discount to eligible components. Count an included add-on allowance once and charge only the excess. If a component leaves, preview standalone prices or cancellation for the remaining products and obtain agreement before a paid change. Preserve prepaid benefits through the agreed term.

**Self-service** — A customer billing administrator can preview, accept, schedule or cancel eligible offers, authorize paid assignment changes and manage extras within approved limits, review usage, download invoices and manage payment consent. Show savings, dates, amount due now, next recurring amount, exclusions and any annual commitment. Route out-of-scope requests to an authorized approver. Removing a payment authorization stops automatic collection without deleting outstanding debt.

## 4. One calculation for previews and invoices

1. Resolve the accepted contract version, then an eligible approved company price, then the applicable published price book for a new quote. Require a unique match. Never substitute another tenant’s rate or silently treat a missing price as free.
2. Split monthly charges at eligibility, price, promotion and seat-count changes. Use distinct eligible people per local day and product for monthly tiers. All-seat pricing applies the highest qualifying band to all eligible seats. Graduated pricing applies each discount only to seats in that band. For annual orders use committed seats.
3. Remove included quantities and separate recurring, metered and one-time charges. Apply the selected annual basis first. Default to the largest saving among eligible volume, bundle and promotional discounts per eligible line. Resolve ties by configured priority then rule ID. Do not apply a second bundle to the same product. Customer-specific rates exclude additional offers unless explicitly allowed.
4. If stacking is explicitly enabled for compatible offers, apply percentages sequentially in configured order, then fixed discounts. Allocate an invoice-level fixed discount once across eligible net lines in proportion to their value. Assign rounding residuals deterministically by largest remainder then line ID. Never discount below zero. Exclude usage, setup and extras unless explicitly targeted. Limit redemptions atomically and reuse the original result on retry.
5. Keep exact decimals through proration and discounts. Apply the one approved chapter 42 tax and rounding policy, reconcile the invoice total and allocate account credits afterward. Save each rule ID, eligible quantity, calculation and excluded-offer reason. Revalidate an expired or changed quote before acceptance.

### Preview examples before tax

| Configuration | Expected result |
|---|---|
| Link 10 users and Product B 5, full month, 8% bundle plus reports 1,500 | (10,000 + 3,000) × 0.92 + 1,500 = LKR 13,460 |
| Same order with an eligible 10% seat coupon, stacking off | Coupon wins on both lines. Total LKR 13,200 |
| Same order with both discounts explicitly combinable | 13,000 × 0.92 × 0.90 + 1,500 = LKR 12,264 |
| 10 Link users, annual prepayment with 10% savings only | 10 × 1,000 × 12 × 0.90 = LKR 108,000 upfront. Monthly equivalent LKR 9,000 |
| 10 Link users convert on 15 April after trial | 10 × 1,000 × 16 / 30 = LKR 5,333.33 using two decimal places |

## 5. Publish safely

A catalogue editor prepares a draft. The preview shows the old and proposed totals, affected customer counts, renewal dates, annual obligations and projected MRR change. Finance reviews the exact version independently. A publisher schedules the approved version. A changed draft requires fresh approval. Publish all dependent rules atomically at the effective time. Keep the previous live version if validation fails.

New quotes see the new offer from its effective date. Existing contracts retain their accepted terms until an agreed change or renewal. Allow staff to select new sales only, next eligible renewal or explicitly accepted migration. Send required notices and retain acceptance. Roll back by publishing a new version. Preserve issued invoices, consumed coupons and trial claims. Record actor, reason, effective date, before/after values and affected scope for every change.

## 6. Owner dashboard

Display product count, distinct customer companies, distinct people and paid product seats separately. Show recurring revenue by product and company, add-on revenue by type, overdue balances, failed payments, upcoming renewals, expiring trials, trial conversion, discounts granted, bundle adoption and cancellations. A company leaving one product is product churn. Count company churn only after the final paid product ends.

Normalize annual recurring net charges over 12 months for MRR. Include monthly recurring extras once. ARR equals 12 × MRR. Keep usage, setup, tax, credits and cash collections separate. Forecast from committed renewals, scheduled changes and explicit assumptions for churn and trial conversion. Show currency and as-of date. A forecast is never an invoice.

## Revision 9 · Design decisions

Add net-price floors, discount ceilings, margin warnings, exception expiry and the annual commitment preview. New plans default to graduated volume pricing. Existing all-seat contracts retain their rules. Reserve benefits during checkout and activate new bundle grants only after fulfillment.

[20 Subscription Lifecycle](20-Subscription-Lifecycle-Architecture.md) · [23 Billing Engine](23-Billing-Engine-Architecture.md) · [26 Pricing Protection Rules](26-Pricing-Protection-Rules-Architecture.md) · [27 Product Provisioning Recovery](27-Product-Provisioning-Recovery-Architecture.md) · [37 Cost and Profit Management](37-Cost-and-Profit-Management-Architecture.md)

[Next · Subscription lifecycle](20-Subscription-Lifecycle-Architecture.md)

## Publication checks

Admin fields include trial read window from zero to seven days, coupon reservation deadline, positive-invoice limit, tier basis display, terms calendar, group currency and approved tax policy ID. Preview net, tax, gross, collection balance and next full period. Test each threshold and a zero invoice. Do not change an accepted price or consume a limited coupon merely by previewing it.

Related implementation chapters — [26](26-Pricing-Protection-Rules-Architecture.md), [41 · Role and Permission Matrix](41-Role-and-Permission-Matrix.md), [42 · Billing Calculation and Payment States](42-Billing-Calculation-and-Payment-States.md)

## Revision 9 · Implementation rules

Use scope COMPANY for standalone ADDON and eligible DISCOUNT offers, without productIds. PRODUCT offers require productIds. Validate start strictly before end, policy revision, approved units, term compatibility and market before publication. Reject a changed draft after approval. Simulate both a seatless order and a full product bundle.

[43](43-API-Contracts-and-End-to-End-Testing.md) · [49 · Commercial Transaction Concurrency](49-Commercial-Transaction-Concurrency.md)

## W2 · GenxSolutions admin panel publication

1. **Catalogue editor** opens CreateCatalogue with the expected live revision, using zero for an empty installation. Copy current terms to a new draft and return its ID and revision. RegisterProduct supplies the stable product. DraftPlan returns a plan version ID and updated draft revision. Use a separate plan per commercial edition. Seat-count bands share the same plan. New catalogue versions remap copied plan references before editing.
2. **Policy editor** calls DraftPolicy with the current draft revision and typed settings. Result.id is policyRef and Result.revision is the advanced catalogue revision. Policy records are immutable. Replacing one requires relinking the affected rules. Save only authorized product and agreement targets. Anonymous or cross-company private targets are forbidden.
3. **Offer editor** uses DraftOffer for PRICE, TRIAL, BAND, DISCOUNT, BUNDLE and ADDON. An enabled PRICE or BAND requires planIds. Match each plan to its product and draft. A bundle policy requires exactly one selected plan per required product and defines included extra codes and quantities. A private price matches only its agreement and group. A company-wide extra omits products and plans. Rule code identifies the rule within its kind and draft. Disable explicitly to withdraw a draft rule.
4. **Validation** resolves exact agreement price before public plan price for the same term, currency and instant. Refuse overlapping base prices at the same specificity. Validate trial eligibility and conversion, coupon limits, band order, minimum price, stacking, pack sizes, meter cap and product dependencies before simulation. Discount and bundle policies require exactly one positive saving basis, percentage or fixed amount with currency. Reject conflicting settings and inactive or external policy references. Use chapter 42 for arithmetic.
5. **Review** runs SimulateOffer for both billing groups, eligible and excluded customers, first and renewal months, threshold changes and exit. Persist input fixture, before and after totals and draft digest. SubmitPublication freezes that revision. A different finance approver uses ApprovePublication. Publisher uses SchedulePublication with approval, expected live revision and effective instant. A stale edit returns 409 and requires reload. Revoke approval after any change.
6. **Rollback** uses RollbackPublication with independently approved target, expected live revision and reason. Publish the prior content as a new version under lock, audit the change, invalidate derived public price data and require a new preview for changed open offers. Preserve accepted subscriptions and issued documents. All six steps run through staff controls without direct database writes.

For the R806 simulation use monthly plan prices 1,000 and 1,500 minor units, a private first-plan rate of 900 without stacking, five paid seats and a 200 company add-on. Expect 5,200, 7,700 and 4,700 before tax. Also exercise a 14-day trial and FX09. Sample rates are test values only.

## Staff editor bindings for the first implementation

All writes require a scoped staff session and expected revision. Save policy settings via DraftPolicy, then link Result.id as Rule.policyRef using DraftOffer. ReadDraftPolicy returns the saved settings to a scoped catalogue editor. Read again before submitting. Reject unknown fields and any reference outside the selected catalogue. Reuse policy versions only within their authorized scope.

| Editor section | Stored command and fields | Server validation |
|---|---|---|
| Plan | DraftPlan code, features, seatLimit, includedLimits, sectors, visibility | Each included limit identifies one unit. Check product scope and reviewer visibility |
| Monthly price | PRICE planIds, priceMinor, term and currency. Settings proration, rounding and taxPolicyId | Require DAILY or NEXT_CYCLE before publishing a monthly price. Resolve market and currency per chapter 25. No caller-defined tax calculations |
| Trial | TRIAL trialDays, readDays and settings reminderOffsets, extensionLimit, expiryAction, trialSeatCap, trialMeterCaps, trialFeatures, trialConversion | Offsets are unique local days before end, positive and below trialDays. Empty means no reminders. extensionLimit counts approved extensions, zero disables. Require PORTAL_ONLY with zero readDays or SUMMARY with 1–7. Trial caps may only narrow the approved plan |
| Discount, band and bundle | Rule percentBps or settings fixedMinor, couponCode, invoiceLimit, redemptionLimit, priority, stackable, bundlePlanIds, includedExtras, exitRule. BAND uses fromSeat and mode | Enforce scope, currency, compatible dates, thresholds, exclusive savings basis and plan eligibility |
| Extra | ADDON unit, term and priceMinor. Settings packUnits, includedUnits, minUnits, maxUnits, meterVersion, capMinor, dependencyCodes and cancellationPolicy | Validate min ≤ max, dependency graph and positive pack. Require approved meter version for usage |
| Billing, collection and portal | Settings collectionPolicyId and portalPolicyId reference reviewed policy_version records | Apply the version from the accepted agreement. Do not allow portal settings to grant actions outside chapter 41 |
| Forecast | Staff report query through portfolio.read with scope, date range, currency, product, plan, cohort, company and horizon | Read only. Separate earned, billed and forecast values |

Require a linked approved policy at sale for each trial and monthly price. Draft fields may remain incomplete until validation. At publication validate the required pricing or trial fields above, including a zero extension limit or empty reminders when disabled. Use the selected plan limits where trial caps are omitted. Missing trial meter allowances mean zero units.

The staff console uses provider-owner policy.submit to create a policy_version draft with kind, expected version, effective window and typed definition. COLLECTION contains timezone, group compatibility, integer due and grace days, reminder offsets, method list, ordered retry intervals and limit, dispute, credit and cancellation options. PORTAL contains plan and role IDs, allowed actions, approval thresholds, recipient roles and spending ceilings in group currency. Validate known enums, nonnegative limits, timezone, distinct reminders and retry count. A different finance approver uses publication.approve against that immutable definition. A publisher uses publication.schedule for the approved version. Audit every transition with chapter 49 replay keys. Reject unapproved references. Bind group terms through agreement.prepare and agreement.approve before sale.

**R904 example.** Set a 14-day trial, reminderOffsets [3, 1], extensionLimit 1, trialSeatCap 5, expiryAction SUMMARY and readDays 3. On its linked monthly price select NEXT_CYCLE, NET_FIRST and an approved NET_FIRST taxPolicyId. For an April 1 trial the end is April 15 and reminders fall on April 12 and 14. A paid NEXT_CYCLE assignment accepted April 15 begins May 1. DAILY at the same eligible instant starts April 15. Preview both. Reject GROSS_FIRST against that policy. A trial extension needs an account manager’s renewal.manage request specifying the new expiry and reason, then an independent exception.approve decision. Serialize on claim revision. Record prior and new expiry, actor, counter and approval. Never silently extend into a paid interval.
