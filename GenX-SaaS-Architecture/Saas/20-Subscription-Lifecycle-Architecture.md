# 20 Subscription Lifecycle

සේවා තත්ත්වය, ගෙවීම් සහ ප්‍රවේශය

[Index](00-Architecture-Index.md) · [Previous](19-GenxSolutions-Admin-Pricing-and-Offers.md) · [Next](21-Product-Data-Isolation-Architecture.md)

**Revision 9 · Proposed design** · Owner — Product manager · Related chapters — [04](04-SaaS-Subscription-Entitlements-Architecture.md), [06](06-SaaS-Identity-RBAC-ABAC-Architecture.md), [18](18-Monthly-User-Billing-and-Addons.md), [22](22-User-License-Management-Architecture.md), [24](24-Payment-and-Financial-Ledger-Architecture.md)

Evaluate a subscription for one tenant and product at a specific time. Return access mode, reasons, accrual decision, next review time and decision revision. Preserve every blocking reason when one clears.

## Decision order

1. Verify route, identity and membership. Deny product access on mismatch, expired employment or an administrative hold. A tenant hold covers all its products. A product hold has narrower scope. A billing contact needs a separate valid portal grant.
2. Resolve effective term and assignment. Record trial, monthly or annual independently of collection. After a trial use the agreed expiry action. No accepted conversion means no paid assignment.
3. Apply the most restrictive remaining condition. A current paid product cannot override another authorization failure.

| Event | Access | Proposed charge policy |
|---|---|---|
| Invoice due or in grace | Normal under valid agreement | Monthly fees continue |
| Reviewed delinquency restriction | Billing portal only for affected scope | Stop new metered activity immediately and monthly accrual next local day |
| Approved pause or suspension | Deny affected product | Same cutoff. Preserve debt and annual commitment unless amended |
| Resume | Recheck every gate | Restart eligible days once, without backfilling paused days |
| Cancel | End now or at agreed boundary | Close residual usage. No automatic annual refund |
| Archive | Provider evidence only | Stop renewal and follow retention schedule |

## Scheduling

Save effective time, actor, reason, expected revision and approval for each change. Upgrade after quote acceptance. Recheck limits at downgrade execution. If usage exceeds limits keep the old grant pending review. On reactivation require current terms and prevent overlapping paid intervals. Invalidate cached grants on every transition.

## Hold resolution and calendar

Use TENANT or PRODUCT scope explicitly. Apply all open holds by intersection. Release only the named match using expected revision. A tenant hold blocks every product but separate permitted portal access remains. For expired trials default to portal-only or an expiring summary grant. Process scheduled changes at the chapter 42 local boundary and record the reason for a blocked transition.

Related implementation chapters — [24](24-Payment-and-Financial-Ledger-Architecture.md), [41 · Role and Permission Matrix](41-Role-and-Permission-Matrix.md), [42 · Billing Calculation and Payment States](42-Billing-Calculation-and-Payment-States.md)

## Revision 9 · Implementation rules

Publish product holds with explicit product and current generation. Derive the combined effect of tenant, product and administrative holds before RESUME. Retain the portal grant independently. Order-only customers never enter the product state machine.

[44 · Standard Product Integration Contract](44-Standard-Product-Integration-Contract.md) · [45 · Identity and Session Architecture](45-Identity-and-Session-Architecture.md)

## Acceptance checks

| ID | Exercise | Expected evidence |
|---|---|---|
| V20A | Clear a late invoice during an administrative hold | The receipt clears the balance and the hold still blocks access |
| V20B | Restrict on 10 April and resume on 15 April | Monthly accrual skips 11–14 April. Prior balance remains |

## Scheduled term switch

Expose SCHEDULED separately from READY and ACTIVE. At the chapter 42 boundary lock the subscription and order together. End the monthly interval exactly where annual coverage starts. Cancellation before the switch releases committed benefits once and routes settled prepayment for refund review. Never change prior posted days.

## Trial expiry and extensions

Freeze reminder offsets, extension count limit and expiry behavior on the trial claim. An approved extension increments the count and advances the expiry revision under lock. Reject attempts beyond the limit. Start paid conversion only according to accepted terms. Apply the configured portal or summary fallback if no conversion exists.
