# 10 GenxSolutions Support Recovery Architecture

Support tickets සහ password reset ඉල්ලීම් හසුරුවන ආකාරය

[Index](00-Architecture-Index.md) · [Previous](09-GenX-Accounts-Contracts-Architecture.md) · [Next](11-GenX-Notifications-Audit-Architecture.md)

## Scope

**Observed** · Managed users have a temporary-password replacement flow and company-level account management. **Proposed** · A central GenxSolutions case inbox, notifications and verified handoff provide the following end-to-end workflow.

## Case record

Record case ID, tenant ID, product, issue type, impact, requester reference, assigned team, status, due time and related event IDs. Separate customer-visible comments from internal notes. The agent sees only the minimum identity information required for routing.

```mermaid
sequenceDiagram
  participant U as Member
  participant G as GenxSolutions support
  participant A as Company approver
  participant I as Company identity service
  U->>G: Submit recovery request
  G-->>U: Return neutral acknowledgement
  G->>A: Route verified case reference
  A->>I: Approve scoped recovery
  I-->>U: Deliver single-use recovery invitation
  U->>I: Set a new password
  I-->>G: Report completion without credentials
```

## Decision rules

- Forgot password accepts a company-qualified username. Return the same public acknowledgement for recognized and unknown entries.
- Route a valid request to the GenxSolutions notification inbox and the authorized company settings queue. Consolidate repeat requests while a case is open.
- The company administrator reviews ordinary members. The owner reviews administrators. A locked-out sole owner requires a separate verified ownership escalation with independent review.
- Prefer a short-lived single-use invitation. If retaining the prototype temporary password, permit only mandatory replacement until the user chooses a new password.
- Revoke superseded recovery attempts and earlier sessions. A successful reset never lifts suspension or extends membership.

## Case handling

Use Open → Assigned → Waiting for verification → Approved → Resolved → Closed. Rejected and expired attempts keep a reason. The assigned team owns the next action. Escalate overdue cases using the contracted support policy. Report first response time, unresolved age, reopens and expired requests. Avoid credentials in case notes, exports and notifications.

## Enterprise requirements · Account recovery

**Proposed GenxSolutions control E10** · Support lead · [Reference register](17-Enterprise-Standards.md) · R10, R15, R23

Use neutral acknowledgements, request limits and short-lived single-use recovery links bound to tenant and member. Require independent verification for privileged recovery. Revoke prior sessions after reset and notify the verified contact. Escalate suspected takeover to incident response.

**Acceptance E10** — Try expired, reused and wrong-tenant links. Reject all three. Confirm a successful reset revokes the old session without exposing secrets.

**Evidence to retain** — Case timeline, verification decision and redacted session audit. Record the build, date, scope, reviewer and outcome. Redact sensitive values.

## Monthly subscriptions · [Monthly pricing and add-ons](18-Monthly-User-Billing-and-Addons.md)

Allow disputes against an invoice line. Trace to the assignment days or usage receipt without exposing other tenants. Hold disputed collection separately and issue a linked adjustment after review.

## Configurable offers · [Admin pricing and offers](19-GenxSolutions-Admin-Pricing-and-Offers.md)

Show support only the authorized case-line explanation for the assigned open case. Route missing discounts, duplicate add-ons and trial exceptions to review. Apply approved corrections through linked adjustments. Never edit an issued invoice in place.

## Revision 9 · Design decisions

Distinguish recovery, incident and charge dispute queues. Link each to the affected tenant and product. A case assignment alone grants no diagnostic session. Preserve case ownership while the independent reviewer decides.

[24 Payment and Financial Ledger](24-Payment-and-Financial-Ledger-Architecture.md) · [31 High Availability and Disaster Recovery](31-High-Availability-and-Disaster-Recovery-Architecture.md) · [32 Privileged Access Management](32-Privileged-Access-Management-Architecture.md)

## Separate case authority

Use distinct privacy, identity, billing and diagnostic case types. A routing decision cannot itself unlock a user, release a hold or issue a credit. Provide a named appeal owner and timestamp when an action is denied.

Related implementation chapters — [32](32-Privileged-Access-Management-Architecture.md), [33](33-Customer-Data-Lifecycle-Architecture.md), [41 · Role and Permission Matrix](41-Role-and-Permission-Matrix.md)

## Revision 9 · Implementation rules

An assigned support agent may request case.billing.explain for one verified related line. Return only period, quantity, approved rate label, redacted rule codes and net, tax and gross in the line currency. Exclude payment instruments, private terms, other groups, journal and diagnostic data. Record access. Deny after reassignment, closure or grant expiry. Route corrections to finance.

[41](41-Role-and-Permission-Matrix.md) · [47 · Payment Concurrency and Reconciliation](47-Payment-Concurrency-and-Reconciliation.md)

## Support routing

For unmatched cash open a finance investigation with the redacted settlement reference. Never reveal another group’s balance. Route a former member to the chapter 50 intake without reinstatement. Only disclose a linked line explanation after case assignment and authorization are checked again.

## Support handling for a timeout

Search by authorized case and invoice reference. Show the masked attempt status and finance review owner. Direct a payer to await reconciliation. Support cannot release exposure, initiate another debit or disclose a sibling group’s invoice.
