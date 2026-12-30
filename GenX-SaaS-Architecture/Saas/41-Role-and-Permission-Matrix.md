# 41 Role and Permission Matrix

**GenxSolutions · Revision 9** · [Index](00-Architecture-Index.md) · [Previous](40-Database-ERD-and-Data-Dictionary.md) · [Next](42-Billing-Calculation-and-Payment-States.md)

**Decision contract** — Deny unless an unexpired grant below matches actor realm, operation, current scope, environment and resource. A role grants only the listed actions. Roles do not inherit across realms. A provider owner has no implicit access to customer content. Independent approval always requires another human even if one user holds multiple roles.

## Actor matrix

The middle column is the complete allowlist for each role family in the shared platform. Resource checks below are mandatory. Product teams supply a separate domain-action allowlist. Unknown actions fail closed.

| Realm and role | Permitted operations | Boundary |
|---|---|---|
| Provider owner | governance.read, portfolio.read, officer.nominate, policy.submit | Aggregates and provider records. No unrestricted override |
| Staff administrator | staff.invite, staff.disable, grant.request, profile.draft | Assigned teams. No self-elevation |
| Access reviewer | grant.approve, grant.revoke, emergency.review, hold.approve | Different requester and beneficiary. Record expiry |
| Catalogue editor | catalogue.create, policy.draft, product.draft, plan.draft, offer.draft, quote.simulate, publication.submit | Assigned products. Includes prices, discounts, trials, bundles and extras |
| Finance approver | publication.approve, tax.approve, issuer.approve, receipt.confirm, adjustment.approve, refund.approve, exception.approve, period.close, invoice.void | Verify evidence and separate preparer. No edits during approval |
| Publisher | publication.schedule, publication.retire, publication.rollback | Exact approved revision, approved scope and time only |
| Account manager | account.manage, agreement.prepare, po.record, quote.prepare, renewal.manage | Assigned portfolio, no payment confirmation |
| Commercial reviewer | agreement.approve, po.approve, account.transfer | Verified signers, purchase authority and distinct preparer |
| Platform operator | tenant.register, route.prepare, deployment.retry, hold.request, incident.open | Registration requires the approved enrollment line. Deployment retries require their approved scope. No customer session |
| Operations lead | hold.change, route.switch, incident.command, restore.approve | Reviewed reason, current revision and explicit tenant or product scope |
| Finance officer | invoice.read, close.request, receipt.match, adjustment.prepare, refund.request, payout.reconcile, journal.export, tax.prepare | Assigned entity, companies and currencies. No self-approval |
| Support agent | case.manage, case.billing.explain, recovery.route, diagnostic.request | Assigned cases, redacted identity. No direct product read or password setting |
| Diagnostic operator | diagnostic.read | Named case, current customer authorization where required, minimum records, time-limited grant |
| Security officer | session.revoke, integration.revoke, diagnostic.approve, security.review | Independent review and alerting. No content access by role |
| Privacy officer | privacy.intake, privacy.review, disposal.schedule, hold.legal, export.prepare | Verified rights request, scope and retention review |
| Auditor | audit.read, audit.export, evidence.review | Expiring export grant, authorized fields only |
| Assurance publisher | evidence.publish, evidence.withdraw | Current independently reviewed artifact only |
| Release operator | build.promote, build.rollback, migration.run, restore.run | Signed-off build, scoped workload, approved change |
| Tenant owner | admin.recover, admin.assign, billing.delegate, integration.approve, diagnostic.consent, exit.request | Own verified company, cannot restore own owner credentials |
| Tenant administrator | member.invite, member.disable, seat.assign, seat.remove, recovery.review, integration.request, recovery.request | Enabled product and authorized company. Paid increases need billing consent |
| Tenant billing administrator | consent.capture, invoice.read, balance.read, quote.preview, quote.accept, order.read, mandate.manage, payment.start, subscription.change, spend.limit, dispute.open | Assigned billing groups, spending ceiling and explicit terms |
| Tenant billing viewer | invoice.read, balance.read, order.read | Assigned company and groups only, no mandate or payment rights |
| Product member | product.open, profile.self, recovery.request, case.submit, privacy.request | Active assignment plus domain-specific grant |
| Trial reader | trial.summary.read | Own product summary only under the short grant below |
| Integration | usage.submit, webhook.manage, integration.read | Explicitly granted subset, company, product and environment bound |
| Billing worker | close.request, payment.collect, adjustment.post, journal.post, receipt.ingest, allocation.apply, delivery.enqueue | Scoped workload, approved deterministic rules. No manual exception approval |
| Provisioning worker | enrollment.invite, adapter.invoke, adapter.status, order.prepare, order.activate, route.probe | enrollment.invite needs approved enrollment and ready route generation. route.probe needs a registered route. Order work requires a verified order. No price edits |
| Initiating actor (derived) | job.read | Same principal, original action still allowed and matching realm, tenant, group and product scope. Never transferable |
| Delivery worker | delivery.send, webhook.deliver | Recheck destination, recipient, event ID and grant on every attempt |

The public recovery intake may only submit a rate-limited request and receive a neutral acknowledgement. The identity service creates the internal case after verification. Identity enrollment, scope verification and customer consent are distinct from administrator approval. An owner role alone cannot purchase. The pilot requires a different verified payer. Elevated unlisted actions require a reviewed policy change.

## Request evaluation order

1. Authenticate the correct realm. Staff, provider workloads, tenant users, portal buyers and diagnostics have distinct audiences. Select tenant and product from verified grants. Check route generation and environment before querying product data.
2. Require matching action and target scope. Verify membership, end date, revocation, hold and freshness. Explicit denial wins. Ordinary delegation can only narrow operations, scope and expiry. billing.delegate is a constrained role appointment under the rule below. Never derive the appointee’s permissions from the owner’s personal payment rights. Cache decisions by actor, realm, tenant, product, group, operation and revision.
3. For protected changes compare expected revision, approval target, approver identity, amount, currency and effective window. Staff cannot act as customer signers. Repeat checks for direct URLs, imports, job retries, pre-signed downloads and long-running exports.
4. Log decision ID, policy revision, actor, operation, grant, masked target, outcome and reason. A rejected request must not reveal foreign records. Cancel sensitive work immediately on revocation.

## Exceptions that are separate grants

- **D1** Hold changes require scope TENANT with no product or PRODUCT with exactly one product. SET creates a named hold. RELEASE targets that hold alone. Reject an absent scope, target mismatch or stale revision. A billing restriction cannot release a legal or administrative block. Legal retention holds are separate from access holds.
- **D2** Authenticate at the billing portal against the verified payer relationship independently of product login. Check active billing grant, group membership and identity status. Product debt and product suspension do not block paying an existing invoice. An explicit portal block or revoked identity does. Billing identities carry no paid seats and cannot enter product routes.
- **D6** Default expired trials to portal-only for authorized buyers. If configured, mint a separate nonbillable summary grant for up to seven local days, bounded by membership and cancellation. Revoke on conversion. No product session, writes, metering, API, export, module, background job or license assignment. Re-evaluate every read.
- **Emergency** Use chapter 32. No bypass of identity, customer scope or evidence checks. Sole-owner recovery needs a verified case, independent verifier and approver. An ordinary tenant admin cannot approve it.

## Revision 9 · Private work and financial permissions

- job.read is a conditional derived right. The original permission alone or a matching user ID alone is insufficient. Recheck rights at every poll and on reading resourceId. Only order.read exposes sanitized same-group order status. No raw job cancel or retry permission is implied.
- case.billing.explain permits only the active assigned case and verified line. Return period, approved rate label, quantity, currency, redacted rule codes and line amounts. Never expose invoice listings, the private job, payment references or another account. Audit denials and close access immediately when ownership changes.
- balance.read is limited to the authorized group and currency. payment.start initiates MANUAL or ONE_TIME only. payment.collect belongs solely to the billing worker with current consent and mandate. No buyer or support agent can call it.
- adjustment.prepare creates an unapproved revision. adjustment.approve requires a different actor and the exact frozen target revision. adjustment.post requires a billing workload with a live approval. Recheck after any actor departure or input change.
- adapter.invoke and adapter.status are workload-only. usage.submit requires the registered workload identity with a scoped integration grant. Bind each command to its environment and product. Chapter 45 covers recovery and revocation.

## Verification

Generate one allow case per operation with a valid fixture, plus denial cases for an unrelated role, another company, wrong product or group, expired grant, stale revision and unapproved delegation as applicable. Require a direct API test in addition to UI checks. Confirm a support agent cannot set a password and an invoice recipient cannot grant new portal access.

## Revision 9 · Authority checks

Provider console reservation and signed terms use account.manage, agreement.prepare and agreement.approve in sequence. Only tenant.register consumes an approved line. The verified owner appoints a different verified payer under the group rule below. CaptureConsent requires consent.capture plus current authority for the target action and purpose. Recording consent cannot expand the actor’s grant.

Finance officer prepares matches with receipt.match. Finance approver uses receipt.confirm for a distinct reviewed match. An account transfer also requires account.transfer review. Workload receipt.ingest can record suspense or deterministically match trusted provider evidence. It cannot approve an exception.

Use invoice.read for ReadStatement with an exact group check. usage.submit requires the registered product source for reserve, completion, failure and snapshots. A privacy officer uses privacy.intake only after separate verification per chapter 50. A former member never receives privacy.request from that process. Test denied paths for each command and recheck delegated rights on retries.

## Initial authority and role appointment

| Operation | Allow only when | Failure |
|---|---|---|
| IssueEnrollmentInvite · enrollment.invite | Provisioning workload, approved enrollment for tenant, matching current ready route generation and named initial role | Deny an arbitrary contact or role. Return conflict for stale enrollment or generation. No commercial order check |
| AppointPayer · billing.delegate | Current verified owner, distinct verified payer for the same tenant and group, approved role, unexpired evidence, nonnegative ceiling and future expiry | Reject self even with a different login. Deny wildcard, unrelated group or recipient. Never copy owner permissions |
| RevokePayer · billing.delegate | Current verified owner and matching tenant, group, grant and revision | Invalidate future use, queued work and cached rights. Preserve settlement history |
| ReadDraftPolicy · policy.draft | Catalogue editor has every referenced product and agreement scope within the selected catalogue | Reject unauthorized reads, including stale links |

The first invitation uses a dedicated permission within the provisioning worker role. No service order is required for that permission. Product order preparation still requires an actual order. billing.delegate grants appointment authority only. It authorizes the two named role templates even when the owner has none of their payment rights. Ownership does not imply portal access. No appointment may include billing.delegate. A viewer has zero spending authority. Verify all financial operations again at dispatch.
