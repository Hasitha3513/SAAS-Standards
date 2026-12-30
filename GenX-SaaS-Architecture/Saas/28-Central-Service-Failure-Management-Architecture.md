# 28 Central Service Failure Management

මධ්‍යම සේවාවක් බිඳවැටුණු විට ප්‍රවේශය

[Index](00-Architecture-Index.md) · [Previous](27-Product-Provisioning-Recovery-Architecture.md) · [Next](29-Cloud-Infrastructure-Architecture.md)

**Revision 9 · Proposed design** · Owner — Operations lead · Related chapters — [02](02-SaaS-Tenant-Directory-Architecture.md), [06](06-SaaS-Identity-RBAC-ABAC-Architecture.md), [15](15-Shared-Continuity-Architecture.md), [20](20-Subscription-Lifecycle-Architecture.md), [31](31-High-Availability-and-Disaster-Recovery-Architecture.md)

Use independent health checks for directory, identity, access policy, catalogue and billing. Configure a maximum authorization age for explicitly approved read-only operations. Default to no stale authorization until the service owner approves an exception. Never extend session expiry during an outage.

## Degraded behavior

| Failure | Allowed | Stop or defer |
|---|---|---|
| Directory or identity | Previously verified low-risk reads only within approved age and session validity | New logins, switching company, writes, export, grants and recovery |
| Access decision unavailable | Public status and approved bounded reads if scope remains verifiable | Any action requiring fresh permission |
| Catalogue editor down | Existing products with current verified grants | New sales if price validity cannot be confirmed |
| Payment gateway down | View posted invoices and existing valid service | Further debits with unknown outcome and automatic restriction based only on missing data |

An identity mismatch or known revocation always denies access. Offline displays may show a service status. Do not cache private datasets for offline edits under this policy.

## Reopening

Pause sensitive jobs. Verify directory and clock consistency, apply revocations and route changes first, discard obsolete grants and renew authentication where required. Replay queued requests with revision checks. Reconcile uncertain settlements before resuming collection. Publish affected scope and recovery timestamps.

## Outage authorities

For the pilot, allow no stale private reads by default. An explicitly approved exception permits only cached non-sensitive product summaries for up to 60 seconds or session expiry, whichever comes first. No exception for diagnostics, financial records or exports. A confirmed suspension overrides caches. Read revocation and deletion checkpoints before replay. A resume at revision 8 cannot override suspension at revision 9.

Related implementation chapters — [13](13-Shared-Data-Integration-Architecture.md), [31](31-High-Availability-and-Disaster-Recovery-Architecture.md), [40 · Database ERD and Data Dictionary](40-Database-ERD-and-Data-Dictionary.md)

## Revision 9 · Implementation rules

During an outage preserve unresolved dispatched exposure and pause new automatic debits in the affected scope. Cached summary exceptions never authorize job results, sensitive support explanations or payment actions. Apply revocations before accepting retry traffic.

[45 · Identity and Session Architecture](45-Identity-and-Session-Architecture.md) · [47 · Payment Concurrency and Reconciliation](47-Payment-Concurrency-and-Reconciliation.md)

## Acceptance checks

| ID | Exercise | Expected evidence |
|---|---|---|
| V28A | Request an export during an identity outage | Denied even with an otherwise current session |
| V28B | Restore after a role revocation and replay a queued write | Revocation applied first and stale write refused |

## Degraded processing

When policy or grant freshness cannot be verified, stop new previews and purchases. Keep scheduled commitments durable and evaluate missed boundaries under chapter 42 on recovery. Store provider callbacks in the verified inbox before acknowledging. Never infer payment failure from service downtime.

## Provider uncertainty

On timeout persist UNKNOWN, retain exposure and block electronic work on that invoice before releasing its lock. Preserve verified callbacks for reconciliation. If status reads fail, keep the block. Never use a cached positive available amount to authorize dispatch.
