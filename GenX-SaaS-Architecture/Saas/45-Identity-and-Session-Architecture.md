# 45 Identity and Session Architecture

**GenxSolutions · Revision 9** · [Index](00-Architecture-Index.md) · [Previous](44-Standard-Product-Integration-Contract.md) · [Next](46-Database-Migration-and-Integrity.md)

ගිණුම්, ආරාධනා සහ ප්‍රවේශය

**Owner** · Identity and access team

## Identity boundaries

A provider staff principal, tenant person, portal payer, integration and workload use distinct audiences. An individual may have multiple explicitly linked identities. No implicit role transfer is allowed. Store immutable issuer and subject pairs. A verified email is contact information and never an automatic merge key.

| Identity | Source and scope | Revocation trigger |
|---|---|---|
| Staff | Workforce issuer plus provider grants | Departure, reassignment, role expiry |
| Member | Tenant directory and local person mapping | Removal, employment end, applicable hold |
| Payer | Provider-side payer identity plus tenant and billing group grant | Contact reassignment, explicit portal block or revoked identity |
| Trial reader | Temporary summary-only grant | Earliest of expiry, cancellation or conversion |
| Integration / worker | Registered workload and environment | Credential revocation, retirement or scope change |

## Enrollment transaction

1. Claim a normalized code under a unique reservation. RegisterCompany reuses the reserved ID and checks the approved line. Retire the previous code permanently on rename. Never bind old codes to another company.
2. Create a scoped invitation, intended role, delivery reference, expiry and optional capacity reservation. Keep the redemption secret outside logs. Pilot expiry is 48 hours. Reissue invalidates the old invitation. An invitation does not create a paid day.
3. Verify the external identity, tenant and recipient. Serialize acceptance against expiry and cancellation, link the correct person and preserve any reserved capacity for one conversion at product activation. Conflicting mappings enter review. A rehire gets a fresh grant. Existing accepted membership takes precedence over duplicate invitations.
4. For billing access, require an authorized owner appointment and a verified portal identity. Limit each grant to a single tenant and billing group. Permit multiple explicit grants. Replacing a payer retires the old grant and pending downloads without changing issued invoice snapshots.

## Session contract

Record session ID, principal, realm, audience, environment, tenant, product or group when applicable, device reference, issue time, idle and absolute expiry, principal authorization epoch, scope revision and route generation. Pilot maximums are 30 minutes idle and 8 hours absolute. Privileged diagnostics and emergency sessions end within 15 minutes or at the case deadline, whichever comes first. Reauthentication is required for protected operations and cannot extend a revoked grant.

Refresh only with the same verified audience and a current grant. Rotate refresh credentials and invalidate the previous credential. Increment the principal epoch on identity revocation or verified credential compromise. Increment only the affected scope revision on a product or group change. Check the current epoch, grant, membership, hold and route before protected work. Discard caches, terminate pending exports and publish revocations through the outbox. Never restore a session from an older backup without revalidation.

## C4 · Asynchronous visibility

job.read is a derived permission of the original actor with the still-current initiating permission, same realm, environment and resource scope. It is not a transferable grant. Keep jobId immutable. Only SUCCEEDED has resourceId. Reading the resource requires a fresh decision. Never return a credential or private download location as resourceId. A billing viewer uses order.read for a sanitized same-group order status, never a colleague’s raw job. No private job status, cancel or retry is delegated through billing. A retry uses the original action with chapter 43 replay rules.

## Exit checks

Verify code retirement, invite acceptance races, repeated deactivation, two concurrent product sessions, transfer between companies, forced logout during export, and a delegated payer with every product restricted. Retain the reasons and timestamps of denials without copying customer content.

## W1 · Delegation and consent evidence

Bind initial invitations to the approved enrollment, normalized recipient and intended role. The first owner proves control through the independent verified contact and consumes the token once. Activate a billing appointment only after the named payer proves control. Persist appointment, verification event and group together. Reissuing an invitation invalidates every earlier redemption secret for that role.

CaptureConsent binds actor, tenant, group, purpose, target ID, current terms version, server-derived digest, verification evidence and time. For a quote compare its fingerprint. For renewal or cancellation require subscription.change. For collection require mandate.manage. For paid assignments require billing authority under quote.accept and a separate seat.assign decision for the assigning administrator. Reject expired, mismatched or reused evidence for another purpose. Deduplicate identical evidence and return the original consent ID. Withdrawal blocks future use and unsent debits. Retain evidence of previously authorized effects.

## Invitation and appointment lifecycle

IssueEnrollmentInvite reads the two contact references from the approved enrollment. Refuse a role outside OWNER or ADMIN. Save invitation and outbox together. A delivery retry uses the same token reference. A verified reissue rotates the unused token under a role lock and retires its predecessor. An already accepted role never receives another initial token. Do not convert an initial setup role into a paid assignment.

AppointPayer verifies the owner’s active session and the payer’s independently proven portal identity. Use the canonical human reference across linked identities. Fail closed if separation cannot be verified. Lock the group, compare expectedRevision with its current revision, check role, ceiling, currency and expiry, then save the grant, increment group revision and write audit plus outbox. Return grant ID and grant revision. On duplicate active role with different terms reject and require an explicit replacement. RevokePayer compares grant revision, marks it revoked, increments group revision and retires affected sessions and queued work. Recheck payer authority on every payment. Preserve legally recorded settlement and consent history. For automatic charges revalidate the live mandate and consent, including any dependence on a retired payer.
