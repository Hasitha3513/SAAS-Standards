# 13 Shared Data Integration Architecture

GenxSolutions සහ SaaS අතර හුවමාරු වන දත්ත සහ ඒවායේ හිමිකාරිත්වය

[Index](00-Architecture-Index.md) · [Previous](12-GenX-Reporting-Settings-Architecture.md) · [Next](14-Shared-Frontend-Architecture.md)

## Proposed record map

| Store | Records | Relationship |
|---|---|---|
| GenxSolutions corporate | ProviderProfileVersion, Staff, Team, Grant, Approval | Staff receive dated grants and submit changes |
| GenxSolutions commercial | Account, Contact, Agreement, AgreementLine | Account has many agreements. A line references one product and target company |
| Master directory | Tenant, Route, ProvisioningAttempt | One active route generation per tenant |
| Service catalogue | Product, PlanVersion, Subscription, Coverage | A subscription binds one tenant to a product and plan version |
| Provider billing | Invoice, Receipt, Allocation | Allocations reconcile receipts with issued documents |
| Company database | Membership, CompanyRole, RecoveryAttempt | Local identifiers always interpreted with tenant ID |
| Operations | Case, AuditEvent, Delivery | Link through explicit references and correlation IDs |

These are logical ownership boundaries. They do not require a separate server for every row. Separate company databases remain a target requirement.

## Proposed commands

| Command | Input | Result or conflict |
|---|---|---|
| RegisterCompany | Request ID, approved line, profile, normalized code | Tenant ID and tracking ID or duplicate review |
| ChangeAccess | Tenant ID, explicit scope, product ID for PRODUCT only, hold ID, action, reason, approval ID and expected revision | Revised access or stale revision |
| CloseMonthlyPeriod | Tenant, agreement group, currency, local month | Server-calculated invoice, existing close or blocked reason |
| IssuePrepaidOrder | Accepted quote, term, order line and request ID | Approved amount or conflicting coverage |
| PrepareAdjustment | Line, source event, positive amount, currency, direction, reason and expected revision | Unapproved draft |
| ReviewAdjustment | Draft ID, expected revision, decision and reason | Bound approval ID or rejection |
| PostAdjustment | Approved draft ID, revision and approval ID | Worker job producing one linked document |
| ConfirmReceipt | Provider account, settlement reference, amount, currency, approval ID and optional invoice ID | Settlement record or reconciliation case |
| RequestRecovery | Qualified username and request ID | Neutral acknowledgement |
| PublishIssuerProfile | Draft ID, approved revision, effective date | New issuer version or stale approval |

Derive the actor from the signed-in session. Store a request ID with an input fingerprint and result. Reusing an ID with a different request is a conflict. For an identical retry return the saved outcome.

## Consistency across stores

When finance confirms a receipt, save both the settlement and a pending event together. The ledger publishes an allocation event when cash is applied. The subscription handler records the allocation ID and evaluates affected coverage once. If the company membership update fails, retain the confirmed receipt and its actual allocation status, then show Access update pending. Retry only that step. Compare provider coverage and effective access in a reconciliation report.

Event fields include event ID, schema version, aggregate ID and revision, occurred time, company reference, product and route generation for product work, correlation ID and the smallest useful payload. Reject mismatched company references. Route unknown versions to review. No consumer receives a direct database password.

## Enterprise requirements · API contracts

**Proposed GenxSolutions control E13** · API lead · [Reference register](17-Enterprise-Standards.md) · R12, R15, R16, R20

Publish versioned OpenAPI descriptions with authorization scopes, schemas, errors, pagination and deprecation rules. Authorize every object and field server-side. Bound payloads and rates. Scope retry keys by tenant, caller and operation. Authenticate webhooks and reject replay.

**Acceptance E13** — Replay an identical request, reuse its key with changed content and submit a disallowed field. Return the original result, a conflict and a denial respectively. Check compatibility against the last release.

**Evidence to retain** — Contract diff, negative test results and retry trace. Record the build, date, scope, reviewer and outcome. Redact sensitive values.

## Monthly subscriptions · [Monthly pricing and add-ons](18-Monthly-User-Billing-and-Addons.md)

Store PriceVersion, SeatAssignment, AddOnOrder, UsageEvent, BillingRun, InvoiceLine, CreditNote and PaymentAllocation. Scope every record to tenant and applicable product. Deduplicate source events, enforce non-overlapping assignment intervals and atomically store the close key, invoice and pending delivery event. For monthly close accept a period and agreement group instead of a caller-supplied fee.

## Configurable offers · [Admin pricing and offers](19-GenxSolutions-Admin-Pricing-and-Offers.md)

Keep provider-owned CatalogueVersion, PriceBook, TrialPolicy, DiscountRule, VolumeBand, BundleComponent and AddOnDefinition separate from tenant-owned TrialClaim, Quote, SubscriptionItem, Redemption and Consent. QuotePreview returns an expiry, version IDs and line breakdown. AcceptQuote verifies actor, tenant, expiry and fingerprint, then records consent, benefit reservations and pending grants atomically with a retry key. SchedulePublication requires an approved revision and expected live version. Invalidate affected caches through a durable publication event.

## Revision 9 · Design decisions

Separate local acceptance from downstream fulfillment. Use durable events and per-consumer replay protection. A confirmed receipt records cash once. Only an applied allocation changes the receivable. Unmatched cash remains in issuer suspense until attributed. Only a qualifying prepaid order may extend coverage. A completed invoice cannot be replaced by a second close.

[21 Product Data Isolation](21-Product-Data-Isolation-Architecture.md) · [23 Billing Engine](23-Billing-Engine-Architecture.md) · [24 Payment and Financial Ledger](24-Payment-and-Financial-Ledger-Architecture.md) · [27 Product Provisioning Recovery](27-Product-Provisioning-Recovery-Architecture.md) · [34 Usage Metering Engine](34-Usage-Metering-Engine-Architecture.md) · [38 Developer Portal and Integrations](38-Developer-Portal-and-Integrations-Architecture.md)

## Ordering and replay

Treat schemaVersion as payload compatibility, aggregateRevision as business order and routeGeneration as destination freshness. Persist inbox uniqueness before applying changes. For each ordered aggregate stream ignore older revisions, acknowledge identical duplicates and quarantine same-revision conflicts. On a gap pause mutation and obtain an authorized current snapshot. Projection consumers with filtered streams use an explicit checkpoint instead of assuming consecutive delivery. Reject a stale route even when event order is correct.

Related implementation chapters — [40 · Database ERD and Data Dictionary](40-Database-ERD-and-Data-Dictionary.md), [41 · Role and Permission Matrix](41-Role-and-Permission-Matrix.md), [43 · API Contracts and End-to-End Testing](43-API-Contracts-and-End-to-End-Testing.md)

## Revision 9 · Implementation rules

Use the unique request tuple in chapter 49. Compare the fingerprint after lookup. Admin calls use a provider scope. Distinguish initiating job owner and original permission from the separate order status projection. Operation and audit IDs must survive contract version upgrades.

[43](43-API-Contracts-and-End-to-End-Testing.md) · [49 · Commercial Transaction Concurrency](49-Commercial-Transaction-Concurrency.md)

## Integration invariants

Reject an allocation unless its matched receipt and invoice resolve to the same tenant, group and currency. Persist a unique settlement reference per provider account. Link every financial correction to its source and mutable line balance revision. Retry by durable business ID across inbox replay and outbox recovery.

## Wire projections

Serialize balanceRevision from the mutable line balance on every posted invoice read, including list pages. Emit initiatingOperation from the durable job record and resultKind only on successful monthly close. Reject incomplete projections before delivery and alert the owning service.
