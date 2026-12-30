# 33 Customer Data Lifecycle

දත්ත රඳවා තබාගැනීම, අපනයනය සහ මකාදැමීම

[Index](00-Architecture-Index.md) · [Previous](32-Privileged-Access-Management-Architecture.md) · [Next](34-Usage-Metering-Engine-Architecture.md)

**Revision 9 · Proposed design** · Owner — Privacy lead · Related chapters — [03](03-SaaS-Company-Onboarding-Architecture.md), [09](09-GenX-Accounts-Contracts-Architecture.md), [15](15-Shared-Continuity-Architecture.md), [21](21-Product-Data-Isolation-Architecture.md), [30](30-Tenant-Database-Management-Architecture.md)

Maintain a schedule by market, data class, tenant, product, storage location, processing role and supplier. Record purpose, authority, retention trigger, duration, hold owner and disposal evidence. Approve regional placement before onboarding, backup replication or relocation.

## Exit workflow

| Stage | Required action |
|---|---|
| Verify | Confirm requester authority, company, affected products, agreement end and any legal holds |
| Export | Build a scoped machine-readable package with schema version, attachments, record counts and integrity manifest. Recheck identity at download and expire the link |
| Restrict | Revoke product sessions, integration grants, outstanding exports and scheduled processing at the agreed boundary |
| Dispose | Delete eligible primary records, files, search projections and caches. Track supplier confirmations and backup expiry |
| Confirm | Retain a minimal completion record showing exceptions, reviewer and next review date |

Leaving one product preserves the company identity needed by other subscriptions. Keep legally required billing evidence under a separately approved schedule. Isolate held records from routine use and review holds before disposal. For backups that cannot be edited safely, expire copies under policy and reapply the deletion register before any restored service opens.

## Privacy operations

Open a scoped case for access, correction, export or deletion. Validate authority through a verified contact and record deadline under the approved market schedule. Assign a privacy officer, log supplier requests and notify the applicant of completion or exception. Before restoring access replay corrections, revocations, holds and deletion markers in revision order. Escalate missing supplier confirmation and overdue cases to the privacy lead.

| Class | Synthetic pilot schedule | Production approval |
|---|---|---|
| Export packages | Expire download after 24 hours and purge temporary package | Privacy owner approves region and delivery window |
| Closed product data | Review at day 30 after exit. Purge eligible copies, record hold exceptions | Contract and approved market rule determine actual date |
| Logs and recovery copies | Diagnostics 14 days, isolated backups 35 days. Reapply deletion journal before reopening | Operations approves locality and retention per store |
| Invoice, evidence and legal records | Synthetic fixtures only. Preserve held records until authorized release | Finance and privacy approve jurisdiction-specific duration and authority |

Record controller role, primary, replica, backup and supplier regions in a market manifest. Refuse real-data onboarding without approved locations, retention periods and rights-request deadlines. Pilot triage within one working day. Escalate immediately when required evidence is missing.

Related implementation chapters — [10](10-GenX-Support-Recovery-Architecture.md), [31](31-High-Availability-and-Disaster-Recovery-Architecture.md), [40 · Database ERD and Data Dictionary](40-Database-ERD-and-Data-Dictionary.md)

## Revision 9 · Implementation rules

Scope every export job to its original principal. For an authorized successor, create a new reviewed request. Never transfer a private job on account ownership change. Recheck active legal holds before deleting a product environment.

[45 · Identity and Session Architecture](45-Identity-and-Session-Architecture.md) · [50 · Production Privacy and Compliance](50-Production-Privacy-and-Compliance.md)

## Acceptance checks

| ID | Exercise | Expected evidence |
|---|---|---|
| V33A | Offboard Link while Product B remains active | Export contains Link only and B retains its authorized users |
| V33B | Restore a backup containing previously deleted records and one held item | Deletion register reapplied, held item isolated and evidence recorded |

## Post-exit rights

Keep the minimal case and retention references needed for chapter 50 after membership ends. Verify the requester independently, record authorized scope and deliver through an expiring case channel. Reapply completed disposal instructions on restore before returning data to service.

## Enrollment record lifecycle

Keep verified recipient references, approval evidence and appointment history according to approved retention rules. Invalidate unused secrets on supersession. On deletion requests distinguish identity records from immutable payment evidence. Restore revocation markers before allowing retrieval.
