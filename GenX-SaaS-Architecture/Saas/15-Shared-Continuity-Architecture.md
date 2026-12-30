# 15 Shared Continuity Architecture

සේවා බිඳවැටීම්, backup සහ නැවත යථා තත්ත්වයට පත් කිරීම

[Index](00-Architecture-Index.md) · [Previous](14-Shared-Frontend-Architecture.md) · [Next](16-Shared-Acceptance-Architecture.md)

## Proposed operating procedures

| Incident | Contain | Verify before closure |
|---|---|---|
| Wrong tenant identity returned | Disable the route and stop related sessions | Verified tenant matches route and unrelated company remains accessible |
| One company database unavailable | Isolate affected route and notify owner | Readiness probe and member login succeed |
| Master directory unavailable | Pause new lookups and queue operator changes | Verify version consistency before reopening |
| Payment confirmed but access stale | Retain receipt and replay the pending access evaluation | One allocation effect and correct term for the billing mode |
| Delivery provider unavailable | Preserve undelivered events | Retry queue drains without duplicate business actions |
| Employee grant revoked during export | Stop pending delivery and invalidate link | Former employee cannot retrieve it |

## Single-company restore drill

1. Record incident, affected company, approved recovery point, operator and reviewer.
2. Disable the affected route. Preserve the current database for investigation.
3. Restore the chosen company backup into an isolated location. Check tenant identity, schema and record totals.
4. Compare restored membership with later suspensions, revocations and pending recovery requests. Keep revoked access blocked.
5. Reconcile current subscription and billing references from the provider records. Do not restore unrelated companies.
6. Switch the route generation after approval. Invalidate old sessions. Test affected and unaffected accounts independently.
7. Record elapsed recovery time, actual lost interval, exceptions and follow-up owner.

## Operating decisions still open

GenxSolutions must select recovery time and acceptable data loss by service tier, backup location, retention, on-call owner and exercise frequency. Capture these before committing service levels to customers. Browser data is unsuitable evidence of a completed server restore. The current package includes no running backup job.

## Enterprise requirements · Response and recovery

**Proposed GenxSolutions control E15** · Operations lead · [Reference register](17-Enterprise-Standards.md) · R05, R06, R07, R23

Approve recovery time and data loss targets by tier. Protect isolated backups and test decryption. Define incident severity, commander, escalation contacts, evidence preservation, notice decisions and post-incident review. Exercise directory failure and single-tenant restore. Reconcile revocations before reopening.

**Acceptance E15** — Time a restore of A while B stays online. Compare elapsed time and lost interval with approved targets. Escalate misses and verify corrective actions in a repeat drill.

**Evidence to retain** — Drill timestamps, incident log, notification decisions and retest. Record the build, date, scope, reviewer and outcome. Redact sensitive values.

## Monthly subscriptions · [Monthly pricing and add-ons](18-Monthly-User-Billing-and-Addons.md)

After a restore reconcile assignment history, usage event IDs, close keys and provider receipts before retrying a billing run. Replaying a completed close must not create another invoice or charge.

## Configurable offers · [Admin pricing and offers](19-GenxSolutions-Admin-Pricing-and-Offers.md)

Back up catalogue versions, acceptance history, scheduled releases, trial claims and redemption counters together with invoice references. On restore reconcile published revisions and consumed benefits before restarting jobs. Pause new sales if pricing is ambiguous. Preserve existing authorized service under its accepted terms.

## Revision 9 · Design decisions

Include shared directory outages, failed migration batches, lagging replicas and release rollback in drills. Restore revocations and deletion records before customer traffic. Verify a sibling product and another company before closure.

[28 Central Service Failure Management](28-Central-Service-Failure-Management-Architecture.md) · [30 Tenant Database Management](30-Tenant-Database-Management-Architecture.md) · [31 High Availability and Disaster Recovery](31-High-Availability-and-Disaster-Recovery-Architecture.md) · [35 DevOps and Scalability](35-DevOps-and-Scalability-Architecture.md)

## Restore order

Treat the fenced directory as writer authority, the security and disposal journals as the revocation and deletion authorities and the provider statement as independent payment evidence. Verify continuity of each journal before enabling access. If any required checkpoint is unavailable, keep that scope isolated and alert incident command.

Related implementation chapters — [28](28-Central-Service-Failure-Management-Architecture.md), [31](31-High-Availability-and-Disaster-Recovery-Architecture.md), [33](33-Customer-Data-Lifecycle-Architecture.md)

## Revision 9 · Implementation rules

During restore pause payment dispatch and reload intent reservations, mandate revocations and request records before reopening. Replay commercial holds before activating prepared orders. A saved job result is never proof of current authority.

[46 · Database Migration and Integrity](46-Database-Migration-and-Integrity.md) · [51 · Infrastructure and Deployment](51-Infrastructure-and-Deployment.md)

## Recovery ordering

Fence old workers before restoring. Restore revocations, unresolved exposures, scheduled commitments, posting keys and meter deduplication records before resuming queues. Reconcile provider evidence and missed local boundaries under lock. Keep affected money movement paused on unexplained differences.

## Resume after interrupted setup

Reconcile enrollment roles and consumed invitations before replaying queues. Restore revoked payer grants and unresolved attempt state before enabling portal writes. When provider evidence is missing, keep the invoice blocked and open a finance case. Never mint another payment key on restart.
