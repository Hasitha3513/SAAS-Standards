# 32 Privileged Access Management

තාවකාලික සහ හදිසි පරිපාලන ප්‍රවේශය

[Index](00-Architecture-Index.md) · [Previous](31-High-Availability-and-Disaster-Recovery-Architecture.md) · [Next](33-Customer-Data-Lifecycle-Architecture.md)

**Revision 9 · Proposed design** · Owner — Security lead · Related chapters — [06](06-SaaS-Identity-RBAC-ABAC-Architecture.md), [08](08-GenX-Staff-Approvals-Architecture.md), [10](10-GenX-Support-Recovery-Architecture.md), [11](11-GenX-Notifications-Audit-Architecture.md), [28](28-Central-Service-Failure-Management-Architecture.md)

Keep ordinary support on redacted provider records. An exceptional diagnostic session requires a case, verified requester, tenant and product scope, permitted actions, reason, expiry and independent approval. Obtain customer authorization for access to customer content under the agreed support policy.

## Session lifecycle

Require strong reauthentication. Issue a separate, visibly identified diagnostic session with read-only scope by default. Bind the grant to operator, approved device and applicable network policy. Do not share customer credentials. Check expiry and revocation before each protected operation. Sensitive changes require a separate approved action.

Expose active sessions, devices, IP allowlists, abnormal sign-in alerts, credential rotation dates and forced sign-out to authorized security staff. Log the real actor, case, resource class, duration and outcome. Revoke pending exports and active access on expiry or withdrawal.

## Emergency procedure

Limit emergency privileges to named responders under a documented incident policy. Record incident ID, minimal scope, expiry, alerts and retrospective review. Emergency maintenance cannot silently become customer impersonation. For sole-owner recovery verify authority against independent contract records and a previously verified contact. Separate requester, verifier and approver. Revoke superseded sessions and notify the owner.

## Emergency verification

Require a named case, two independent authorizers for recovery identities, a pilot maximum of 15 minutes and immediate alerts. Revoke at the earlier of expiry or incident closure. Test sign-out during an active diagnostic request and a denied attempt after expiry. Review every emergency use by the next working day.

Related implementation chapters — [08](08-GenX-Staff-Approvals-Architecture.md), [29](29-Cloud-Infrastructure-Architecture.md), [41 · Role and Permission Matrix](41-Role-and-Permission-Matrix.md)

## Revision 9 · Implementation rules

Case assignment does not grant a financial job result or diagnostic session. Reject a replay after the operator’s role changes. Require two distinct recovery authorizations bound to the same target revision, incident and expiry.

[45 · Identity and Session Architecture](45-Identity-and-Session-Architecture.md) · [50 · Production Privacy and Compliance](50-Production-Privacy-and-Compliance.md)

## Acceptance checks

| ID | Exercise | Expected evidence |
|---|---|---|
| V32A | Expire a grant during diagnostics | Next protected read and pending export are blocked |
| V32B | Attempt to approve one's own owner recovery | Approval is refused and the case remains open |

## Restricted operational access

Grant case-specific inspection of suspense or privacy evidence only for the approved interval. Require separate business approval for reassignment or export. Emergency access cannot act as reviewer or bypass the ledger. Revoke access on case closure and retest pending downloads.

## Payer appointment controls

Never grant billing.delegate through diagnostics or emergency technical access. Validate the acting owner’s current authority and independently verified payer identity. A support session cannot impersonate either party. Terminate queued actions after grant revocation and retain the denial record.
