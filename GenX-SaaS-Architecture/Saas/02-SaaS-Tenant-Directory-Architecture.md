# 02 SaaS Tenant Directory Architecture

එක් එක් සමාගම හඳුනාගැනීම සහ වෙන් වූ database එක තෝරාගැනීම

[Index](00-Architecture-Index.md) · [Previous](01-SaaS-System-Architecture.md) · [Next](03-SaaS-Company-Onboarding-Architecture.md)

## Observed

The browser holds a collection of companies. The platform list shows company name, code, plan, access and available session action. Sample companies can have demo shortcuts. Managed registrations use their own login. Suspension is separate from expiry. The current company cannot suspend itself through the demo control.

## Proposed master directory

| Record | Key | Fields and invariants |
|---|---|---|
| Company | tenant_id | Immutable ID, unique uppercase code, display name, registration reference, provider account ID |
| Database route | tenant_id and generation | Opaque connection reference, schema version, region, health, active flag |
| Access decision | tenant_id and product_id | Administrative status, entitlement revision, valid through, reason |
| Provisioning attempt | request_id | Tenant, step, last completed operation, failure category, retry count |

Keep connection details out of browser responses. A company code is a lookup value. It cannot authorize access. Renaming a company preserves tenant_id. Retire old codes instead of silently assigning them to another company.

## Provisioning sequence

1. Reserve a unique code and create a Pending record under one request ID.
2. Validate the approved enrollment line under RegisterCompany. Allocate the company database and apply the approved schema. Record progress after each step.
3. Verify the database tenant identity and generation. Mark the route Ready and the approved enrollment READY_FOR_INVITES.
4. Issue the owner and administrator invitations independently using enrollment.invite. Enable setup on verified acceptance. Enable product access only after checkout, activation and all product gates.
5. If a step fails, show Failed with a retry action. Reuse the reservation on retry. Keep incomplete routes unavailable.

## Product gate order

Initial setup uses the separate chapter 45 enrollment channel without product coverage. For product login resolve the normalized code, check administrative status, product coverage and route readiness. Resolve the database reference internally. Verify that its tenant identity matches the request. Authenticate the member and bind the session to tenant, user, product and route generation. Recheck the gate on protected operations.

| Condition | Operator action | Member result |
|---|---|---|
| Suspended with future expiry | Review reason and resume explicitly | Blocked |
| Active with past expiry | Confirm renewal | Blocked |
| Database unavailable | Open incident against route | Temporary failure |
| Route identity mismatch | Quarantine route and alert operations | Blocked with no fallback |
| Fresh route generation | Retire previous sessions | Sign in again |

A second company must remain available when only one company's route fails. A master-directory outage prevents new resolutions.

## Enterprise requirements · Tenant isolation

**Proposed GenxSolutions control E02** · Platform lead · [Reference register](17-Enterprise-Standards.md) · R02, R08, R16

Bind database, cache, object storage, queues, search and background jobs to the verified tenant. Encrypt traffic and stored data including backups. Restrict key access by workload and record rotation. Apply tenant quotas and reject stale route generations.

**Acceptance E02** — Run tenants A and B with identical local IDs. Change A’s route and saturate A’s quota. Old jobs fail closed and B retains only its own results within its agreed limits.

**Evidence to retain** — Redacted isolation results, key rotation log and load report. Record the build, date, scope, reviewer and outcome. Redact sensitive values.

## Monthly subscriptions · [Monthly pricing and add-ons](18-Monthly-User-Billing-and-Addons.md)

Reuse the company ID and verified company route for a second product. Check its product grant independently. A product-level billing hold must leave paid products available. A company-wide administrative suspension still overrides all grants.

## Configurable offers · [Admin pricing and offers](19-GenxSolutions-Admin-Pricing-and-Offers.md)

Resolve tenant, billing group and every applicable product before evaluating private prices or trial eligibility. Cache immutable catalogue versions only. Do not cache complete quotes in the pilot. Recheck the billing group and calculate each preview from the full input set in chapter 49. Reuse the verified company identity for claims across products.

## Revision 9 · Design decisions

Expand the directory with product permissions, migration checkpoint, schema compatibility, backup health and writer generation. A route chooses a company database. Every operation still requires a product grant. During loss of directory validation use the bounded outage policy.

[21 Product Data Isolation](21-Product-Data-Isolation-Architecture.md) · [28 Central Service Failure Management](28-Central-Service-Failure-Management-Architecture.md) · [30 Tenant Database Management](30-Tenant-Database-Management-Architecture.md)

## Directory decisions

Use a tenant-level revision for tenant holds and a product revision for each subscription. Evaluate both. Bind route generation separately. Never infer a tenant-wide operation from a missing product. Keep an independent provider-side billing grant lookup for portal users.

Related implementation chapters — [20](20-Subscription-Lifecycle-Architecture.md), [40 · Database ERD and Data Dictionary](40-Database-ERD-and-Data-Dictionary.md), [41 · Role and Permission Matrix](41-Role-and-Permission-Matrix.md)

## Revision 9 · Implementation rules

Reserve normalized codes in permanent history. Resolve retired codes to a controlled failure. Treat route generation, member epoch and product revision as independent values. A database move invalidates stale routed events.

[45 · Identity and Session Architecture](45-Identity-and-Session-Architecture.md) · [46 · Database Migration and Integrity](46-Database-Migration-and-Integrity.md)

## Pending directory record

Reserve the normalized code and permanent tenant ID in one transaction keyed by the verified registration reference. PENDING permits agreement preparation only. Link the approved agreement line to that same ID before registration. Concurrent requests return the original reservation or a conflict on differing ownership. Never route a pending tenant to a product database.

## Ready route prerequisite

Expose the approved enrollment ID, tenant ID, ready state and route generation to the enrollment worker. A generation mismatch requires a fresh directory read. Route readiness allows initial invitation delivery only. It does not authorize a product session.
