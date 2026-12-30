# 08 GenxSolutions Staff Approvals Architecture

GenxSolutions සේවකයන්, දෙපාර්තමේන්තු සහ අනුමැතිය ලබාදීම

[Index](00-Architecture-Index.md) · [Previous](07-GenX-Company-Management-Architecture.md) · [Next](09-GenX-Accounts-Contracts-Architecture.md)

## Proposed people directory

Represent departments separately from roles. A staff record has staff ID, work email, display name, manager, team, employment state, start and end dates. A grant has a role, product scope, optional assigned accounts, valid period, sponsor and review date. A job title alone grants no access.

| Role | Daily work | Restricted boundary |
|---|---|---|
| Staff administrator | Profile drafts, invitations, team assignments | Cannot approve own elevated grant |
| Account manager | Assigned leads, contracts and renewals | Cannot confirm receipts |
| Platform operations | Approved registrations and route health | Cannot change agreed price |
| Finance officer | Issue invoices and match receipts | Cannot approve own adjustment |
| Finance approver | Review settlements and issuer details | Cannot revise evidence during approval |
| Support agent | Assigned cases and recovery coordination | Cannot view or set a customer password |
| Auditor | Read scoped evidence | Cannot alter original records |

## Join, transfer, leave

1. Invite an employee with a manager, team and proposed access expiry. Validate unique work identity.
2. The manager reviews duties. A separate reviewer approves elevated permissions. Activate only after acceptance.
3. A transfer ends obsolete grants and reassigns open cases before new scope becomes effective.
4. Departure closes sessions, stops scheduled exports and delegates open work. Preserve historical actions under the former staff ID.

## Approval inbox

Display request type, target, requester, changed fields, risk, age, assignee and deadline. The detail view includes current and proposed values. An approver can approve, reject with reason or return for changes.

Use Draft → Submitted → Approved → Applied. Rejection closes that revision. If the target version changes before application, mark the request stale and require another review. A delegate has an expiry and cannot approve their own request through delegation.

## Management reports

Show unassigned work, expiring grants, overdue approvals, access held by departed employees and unresolved conflicts of duty. Each total opens a filtered list with the evaluation date.

## Enterprise requirements · Identity lifecycle

**Proposed GenxSolutions control E08** · Staff administrator · [Reference register](17-Enterprise-Standards.md) · R01, R10, R14

Scope each SCIM connector to its directory and authorized groups. Prevent group mappings from granting platform administration without separate approval. Disable departed users, revoke sessions and tokens, transfer pending work and review privileged access on a defined schedule.

**Acceptance E08** — Repeat a deactivation while an export is pending. Verify download is denied, no duplicate work is created and another tenant remains unchanged.

**Evidence to retain** — Provisioning trace, revocation time and access review. Record the build, date, scope, reviewer and outcome. Redact sensitive values.

## Monthly subscriptions · [Monthly pricing and add-ons](18-Monthly-User-Billing-and-Addons.md)

Separate price preparation, publication, credit approval and payment reconciliation. Require tenant billing authority for paid extras. Log overrides with reason and expiry.

## Configurable offers · [Admin pricing and offers](19-GenxSolutions-Admin-Pricing-and-Offers.md)

Grant editors product-specific drafts, finance reviewers comparison and approval, and publishers scheduling rights. Prevent self-approval. Require a reason and expiry for special rates, trial extensions and discount exceptions. Revoke pending approvals when an editor changes the submitted terms.

## Revision 9 · Design decisions

Extend the approval inbox to refunds, price-floor exceptions and emergency diagnostics. Record approver, scope, reason, expiry and request version. Expired authority blocks execution even after approval.

[24 Payment and Financial Ledger](24-Payment-and-Financial-Ledger-Architecture.md) · [26 Pricing Protection Rules](26-Pricing-Protection-Rules-Architecture.md) · [32 Privileged Access Management](32-Privileged-Access-Management-Architecture.md)

## Delegation

Use realm-specific role IDs even where display names are similar. A staff administrator cannot recover a customer administrator. Delegation intersects scopes and expiry dates. Evaluate requester, delegated actor and actual reviewer to prevent self-approval through delegation.

Related implementation chapters — [32](32-Privileged-Access-Management-Architecture.md), [41 · Role and Permission Matrix](41-Role-and-Permission-Matrix.md)

## Revision 9 · Implementation rules

An adjustment preparer cannot review the same revision or post it. Only a scoped billing worker posts an independently approved revision. Support agents have a case-scoped explanation grant without general invoice access.

[41](41-Role-and-Permission-Matrix.md) · [47 · Payment Concurrency and Reconciliation](47-Payment-Concurrency-and-Reconciliation.md)

## Review separation

Display the preparer, current and proposed scope, evidence, amount, currency and target revision. Recheck distinct principal IDs on approval and execution. Changing the receipt group, policy content or correction target voids the prior approval. Log rejection and require a fresh reviewed draft.

## Exceptional authority

Staff approval of an enrollment confirms its two named roles and recipient references. A recipient change invalidates approval and unsent invitations. Support, emergency staff and the catalogue editor cannot bypass owner appointment. Log failed self-appointment without recording identity documents.
