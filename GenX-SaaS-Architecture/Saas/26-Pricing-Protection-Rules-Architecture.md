# 26 Pricing Protection Rules

වට්ටම් සහ මිල සීමා

[Index](00-Architecture-Index.md) · [Previous](25-Tax-and-Currency-Management-Architecture.md) · [Next](27-Product-Provisioning-Recovery-Architecture.md)

**Revision 9 · Proposed design** · Owner — Commercial lead · Related chapters — [12](12-GenX-Reporting-Settings-Architecture.md), [19](19-GenxSolutions-Admin-Pricing-and-Offers.md), [23](23-Billing-Engine-Architecture.md), [37](37-Cost-and-Profit-Management-Architecture.md)

Use graduated volume pricing by default for new plans. Retain explicitly contracted all-seat pricing. Admins configure minimum net unit price, maximum cumulative discount, margin warning, eligible line types and exception expiry. A trial is a separate entitlement. Missing cost data shows margin unknown.

## Publication simulation

For every supported currency and term evaluate zero, one, each threshold minus one, the threshold, the next seat and the plan ceiling. Compare totals with existing contracts and sample combinations. Block an unintended drop or floor breach until finance approves a documented, scoped exception. Show affected customers, revenue change and rule version before publishing.

| Example at LKR 1,000 | All-seat before → after | Drop |
|---|---|---:|
| 49 → 50 | 49,000 → 47,500 | 1,500 |
| 99 → 100 | 94,050 → 90,000 | 4,050 |
| 499 → 500 | 449,100 → 425,000 | 24,100 |

## Offer resolution

Choose the contracted company rate or published base. Use a single annual basis. Protect a private rate from extra offers unless explicitly enabled. Apply chapter 19 eligibility and comparison before stacking. Evaluate invoice-level fixed coupons once across eligible residual lines. Allocate minor-unit remainders once. Cap savings at eligible value and enforce the final floor. A zero-value statement consumes no limited coupon invoice. Reserve eligibility at acceptance. Redeem only at successful activation and release unused reservations on failed fulfillment.

## Coupon counters

Reserve offer capacity once per accepted order under a locked cap. Mark the redemption active only after successful fulfillment. Increment the limited invoice counter only once per eligible positive posting. Keep zero statements outside that counter. Record the release of failed reservations separately from the reversal of an applied credit.

Related implementation chapters — [19](19-GenxSolutions-Admin-Pricing-and-Offers.md), [27](27-Product-Provisioning-Recovery-Architecture.md), [42 · Billing Calculation and Payment States](42-Billing-Calculation-and-Payment-States.md)

## Revision 9 · Implementation rules

Treat a standalone service as its own line. Exclude seat discounts unless the offer explicitly includes that item type. Enforce order-level and invoice-level coupon limits under their own keys. A failed reservation cannot create a coupon use.

[48 · Usage Metering Specification](48-Usage-Metering-Specification.md) · [49 · Commercial Transaction Concurrency](49-Commercial-Transaction-Concurrency.md)

## Acceptance checks

| ID | Exercise | Expected evidence |
|---|---|---|
| V26A | Quote 50 seats under the example graduated terms | 49,950 before taxes. All-seat alternative requires drop approval |
| V26B | Apply a fixed coupon to an already free invoice | No negative balance or consumed coupon invoice |

## Private price checks

Simulate two plans within the same product and two same-currency groups. Switch private eligibility and coupon independently. Compare the uncached server results before publication. Refuse ambiguous equal-priority rates and private stacking without explicit permission. Recheck on acceptance under chapter 49.

## Policy validation before publication

Validate all referenced trial and pricing settings together. Simulate DAILY and NEXT_CYCLE on identical assignments and compare the first service day and first charge. Reject conflicting rounding methods, invalid reminder offsets or an unauthorized tax policy before scheduling.
