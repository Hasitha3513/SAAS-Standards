# 06 SaaS Identity RBAC ABAC Architecture

Company code එකෙන් login කිරීම සහ අවසර පරීක්ෂා කිරීම

[Index](00-Architecture-Index.md) · [Previous](05-SaaS-Subscription-Billing-Architecture.md) · [Next](07-GenX-Company-Management-Architecture.md)

## Observed

The parser accepts `Username.CompanyCode` with exactly one separator. The username starts with a letter, uses letters, digits, underscores or hyphens and is 2–40 characters long. The company code is 2–15 alphanumeric characters beginning with a letter. Lookup ignores case.

The demo requires Active company and membership states with dates valid through today. Ordinary members also need an assigned location that still exists. Managed accounts must replace a temporary password before proceeding. The prototype recognizes managers of sample company LR as platform operators. Remove this shortcut before introducing live accounts.

## Proposed sign-in stages

1. Parse `Hasitha3513.HMTP` and normalize HMTP. Never ask the member to select a database.
2. Resolve the directory record and evaluate status, coverage and readiness. A pre-password greeting may show only a company-approved public display name. Otherwise use a neutral welcome. Do not reveal member existence.
3. Resolve the verified route internally. Authenticate against the selected company identity store.
4. For a temporary credential allow only replacement or sign-out. After replacement, invalidate the temporary credential.
5. Evaluate membership, permitted actions and attributes. Open only the authorized home screen. Keep GenxSolutions staff sign-in separate.

## Proposed authorization rules

RBAC grants actions to roles. ABAC constrains each action by attributes of the actor, resource and request. Require both checks. An explicit denial wins.

| Action | Role | Required attributes |
|---|---|---|
| tenant.register | GenxSolutions operations | Approved enrollment line, reserved tenant and permitted region |
| enrollment.invite | Provisioning worker | Approved initial role, verified ready generation and enrollment |
| billing.delegate | Verified tenant owner | Fixed payer role, different verified person and exact billing group |
| hold.change | GenxSolutions operations lead | Assigned scope, recorded reason, confirmed review |
| receipt.confirm | GenxSolutions finance approver | Matched receipt, different preparer, correct currency |
| recovery.review | Tenant administrator | Same tenant, ordinary member, verified case |
| admin.recover | Tenant owner | Same tenant, verified administrator request |
| audit.export | Auditor | Approved scope, expiring export grant |

Check every protected read, write and export. Derive tenant identity from the verified session. Deny when the route, session and target disagree. Re-evaluate on role change, suspension or expiry. Redact credentials and account recovery material from logs.

## Negative tests

Reject a second dot, a leading digit in the company code and an unknown route. Confirm that an expired employee remains blocked after company renewal. A company owner changing the browser URL must never acquire GenxSolutions operations privileges.

## Enterprise requirements · Enterprise sign-in

**Proposed GenxSolutions control E06** · Identity lead · [Reference register](17-Enterprise-Standards.md) · R10, R11, R12, R13, R15

Remove sample operator access. Require phishing-resistant MFA for privileged staff. Bind each tenant to approved identity providers. For OIDC use authorization code with PKCE, validate signature, issuer, audience, expiry and nonce. For SAML verify signed assertions, recipient, audience, time and replay. Limit API token scope and lifetime. Revoke sessions on privilege loss.

**Acceptance E06** — Try a valid assertion from another tenant, a replay and a revoked staff session. Deny each without issuing access. Confirm approved login succeeds.

**Evidence to retain** — Federation configuration review and redacted sign-in results. Record the build, date, scope, reviewer and outcome. Redact sensitive values.

## Monthly subscriptions · [Monthly pricing and add-ons](18-Monthly-User-Billing-and-Addons.md)

Require an enabled product assignment for interactive product access. A billing-only contact can review approved invoices without consuming a paid seat. Never infer a paid assignment from login activity.

## Configurable offers · [Admin pricing and offers](19-GenxSolutions-Admin-Pricing-and-Offers.md)

Authorize catalogue editing, approval, publication, quote acceptance and payment authorization separately. Derive buyer scope from the current company session. A customer may select published offers without changing their terms. Reject client-supplied rates or unauthorized customer overrides.

## Revision 9 · Design decisions

Bind human, support and integration sessions to distinct identities. Require fresh authorization for exports, recovery and privileged changes. Device or network restrictions may narrow grants. A service identity cannot sign in as a member.

[21 Product Data Isolation](21-Product-Data-Isolation-Architecture.md) · [28 Central Service Failure Management](28-Central-Service-Failure-Management-Architecture.md) · [32 Privileged Access Management](32-Privileged-Access-Management-Architecture.md) · [38 Developer Portal and Integrations](38-Developer-Portal-and-Integrations-Architecture.md)

## Separate login audiences

The qualified member flow applies to product entry. A payer instead signs in to the billing portal using verified identity plus an unexpired group grant. Check neither product coverage nor seat assignment for this portal route. Read-only trial summaries use a third, restricted grant. Reject product tokens at staff endpoints and vice versa.

Related implementation chapters — [20](20-Subscription-Lifecycle-Architecture.md), [41 · Role and Permission Matrix](41-Role-and-Permission-Matrix.md), [43 · API Contracts and End-to-End Testing](43-API-Contracts-and-End-to-End-Testing.md)

## Revision 9 · Implementation rules

Bind the authenticated subject to its realm, environment and current authorization epoch. Private job access requires the initiating principal plus current action permission. Sanitize group order status separately. Enforce the same policy on APIs and downloads.

[41](41-Role-and-Permission-Matrix.md) · [45 · Identity and Session Architecture](45-Identity-and-Session-Architecture.md)

## Scoped verification

Revoking a member increments the product grant revision and invalidates affected sessions before dispatching ENTITLE. A former member can complete the separate chapter 50 case verification without getting a login. Test that a case claim cannot call product, billing or invitation endpoints.

## Role appointment boundary

Treat billing.delegate as authority to appoint or revoke a fixed group role. Verify owner and payer as different people across linked audiences. Refuse arbitrary permissions, self-appointment, stale group revision or scope expansion. Ordinary delegation remains a subset of the caller’s rights.
