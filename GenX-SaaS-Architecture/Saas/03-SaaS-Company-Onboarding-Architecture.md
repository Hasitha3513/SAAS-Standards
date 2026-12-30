# 03 SaaS Company Onboarding Architecture

පාරිභෝගික සමාගම ලියාපදිංචි කිරීම සහ සේවා සක්‍රිය කිරීම

[Index](00-Architecture-Index.md) · [Previous](02-SaaS-Tenant-Directory-Architecture.md) · [Next](04-SaaS-Subscription-Entitlements-Architecture.md)

## Observed registration form

| Section | Fields | Validation or behavior |
|---|---|---|
| Identity | Company name, registration reference, code | Trimmed names and references checked for duplicates without case sensitivity. Code begins with a letter and contains 2–15 letters or digits |
| Contact | Contact person, company profile, industry | Keep the contact distinct from login accounts |
| Business classification | Template, sector, enabled channels | Fourteen template choices including Custom Business. Validate the final selection against the sector |
| Subscription | Plan, expiry, licensed capacity | Expiry cannot precede today. Reserve space for two initial managers |
| Initial structure | Location names | Reject blank or duplicate names within a list |
| Managers | Owner and company administrator | Distinct usernames ignoring case and different temporary passwords |

## Observed channel eligibility

| Sector | Permitted choices |
|---|---|
| Individual | C2C, C2B |
| Government agency | G2C, G2B, B2G |
| Other supported business sectors | B2C, D2C, B2B Buy, B2B Sell, C2B, B2G |

Require at least one permitted channel. The platform stores approved capabilities only. Buying and selling permissions are independent.

## Proposed operator journey

1. Select the GenxSolutions customer account and approved contract line. Prefill verified contact and plan details.
2. Check for an existing company by registration reference and code. Route possible duplicates to review. A new subscription for an existing company reuses its tenant.
3. Select a template. Preview all changed channel grants when sector changes. Remove invalid selections before submission.
4. Verify capacity and distinct manager identities. Show a final review with company, plan, expiry, contact and invitation recipients.
5. Submit one registration request. Display its tracking ID and step status. Enable invitation delivery after the directory is ready.

## Exceptions and evidence

The review queue shows registration ID, account, reason, assignee, age and last action. A reviewer can return an incomplete request with a reason. A failed invitation retries delivery for the existing approved recipient. A second submit with the same request ID returns the prior result. Record who approved each exception and retain the final plan version.

## Enterprise requirements · Data lifecycle

**Proposed GenxSolutions control E03** · Privacy lead · [Reference register](17-Enterprise-Standards.md) · R03, R04, R25, R26

Before collecting data, document purpose, legal basis where required, roles, location, transfers, subprocessors, retention and rights handling. At exit verify the requester, export authorized records, revoke access and schedule deletion across replicas and backups. Record legal holds separately and reapply deletions after restore.

**Acceptance E03** — Offboard A with one held record. Verify the export excludes B, access ends, deletion jobs respect the hold and restored deleted data stays unavailable.

**Evidence to retain** — Data inventory, approved schedule, export manifest and deletion record. Record the build, date, scope, reviewer and outcome. Redact sensitive values.

## Monthly subscriptions · [Monthly pricing and add-ons](18-Monthly-User-Billing-and-Addons.md)

Show per-user rates, billable manager assignments, free billing contacts, included limits, opt-in extras and the first estimated bill. Capture the approved terms and activation timestamp. Never bill an unaccepted invitation.

## Configurable offers · [Admin pricing and offers](19-GenxSolutions-Admin-Pricing-and-Offers.md)

Offer eligible trials, monthly paid seats, optional annual commitments and bundles during onboarding. Show the trial end, included quantities, conversion terms and preview before acceptance. Provision all selected components once and preserve the original tenant on retry.

## Revision 9 · Design decisions

Match a verified company and person before reserving licenses. Record product order steps separately from company creation. A failed bundle must preserve existing services. Capture residency and exit terms before moving customer data.

[22 User License Management](22-User-License-Management-Architecture.md) · [27 Product Provisioning Recovery](27-Product-Provisioning-Recovery-Architecture.md) · [33 Customer Data Lifecycle](33-Customer-Data-Lifecycle-Architecture.md)

## Idempotent registration

Reserve an immutable tenant ID and normalized code before RegisterCompany. Reuse that reservation on retry, link existing companies to new product orders and reuse independent verified identities. Registration prepares the ready enrollment. The invitation worker creates initial role invitations independently. Successful acceptance plus activation creates eligible seat days.

Related implementation chapters — [22](22-User-License-Management-Architecture.md), [27](27-Product-Provisioning-Recovery-Architecture.md), [43 · API Contracts and End-to-End Testing](43-API-Contracts-and-End-to-End-Testing.md)

## Revision 9 · Implementation rules

Issue time-limited invitations after identity verification. At verified acceptance consume the token once and preserve any unexpired seat hold. At product activation convert the hold once or reacquire capacity atomically if absent or expired. If capacity is unavailable, keep access and billing off. Use separate request keys for acceptance and activation, reusing each key only for retries of that step. Setup alone creates no paid day.

[45 · Identity and Session Architecture](45-Identity-and-Session-Architecture.md) · [49 · Commercial Transaction Concurrency](49-Commercial-Transaction-Concurrency.md)

## W1 · Registration from an empty customer directory

| Transition | Authority and durable input | Result and retry |
|---|---|---|
| Reserve | Account manager uses account.manage with verified registration reference, normalized code, region and client request key | Create account and PENDING tenant atomically. Return tenant ID. A conflicting code returns 409 without disclosing another account |
| Prepare | Account manager uses agreement.prepare for that tenant, verified payer, currency, timezone, signed terms, two manager contacts and approved catalogue selection | Create billing group, agreement draft and lines. Store contact references in restricted enrollment data. Return draft ID and revision |
| Approve | Separate commercial reviewer uses agreement.approve against draft revision and signer evidence | Freeze terms, link approval and release approvedLineId. Editing creates a new revision needing fresh approval |
| Register | Platform operator calls RegisterCompany with the same code, region and approvedLineId | Verify the path tenant ID against the reserved tenant through line, agreement and group. Reject mismatches or superseded approval. Save a provisioning job, no duplicate tenant |
| Invite | Provisioning worker calls IssueEnrollmentInvite using enrollment.invite after route readiness. No purchase required | Derive recipient from approved enrollment. Issue once per tenant, enrollment and initial role. Return the invitation ID only |
| Appoint and buy | Verified owner uses AppointPayer with billing.delegate for a different verified payer and one group. Authorized payer previews, calls CaptureConsent and accepts the quote | Record the grant, consent and order separately. Paid assignments require acceptance and effective service |

The first three steps are provider-console commands. Validate each actor under chapter 41 and persist the chapter 49 request key, target revision, result, audit and outbox together. On refusal close the pending enrollment and invalidate pending invitations. Keep its identity reserved for investigation. Retry a failed route step against the same tenant. Never create an active payer grant merely from signed contact data.

## Initial enrollment without a service order

After RegisterCompany commits the route checkpoint, move enrollment to READY_FOR_INVITES. Call IssueEnrollmentInvite once for OWNER and once for ADMIN using the same approved enrollment revision and route generation. The worker cannot choose contact details. Each call locks one role slot and leaves the shared approval revision unchanged. Claims are independent. Once both are accepted mark enrollment COMPLETE. Owner acceptance alone permits appointment if the company is ready. On retry return the existing invitation status. On superseded approval or generation refuse delivery until revalidated.

The named administrator can be appointed as a payer after independent portal verification. The owner cannot self-appoint in this pilot. If no different verified payer exists, keep checkout disabled until the owner selects one. No staff workaround or placeholder sale is allowed.
