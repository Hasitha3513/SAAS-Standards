# GenxSolutions · Revision 6 enterprise implementation review

[Architecture index](00-Architecture-Index.md) · [Acceptance register](GenX-SaaS-Architecture/Saas/16-Shared-Acceptance-Architecture.md)

**නිගමනය** — අලුත් product එකක development සහ synthetic pilot එක පටන් ගන්න පුළුවන්. සියලුම products සඳහා shared API එක ස්ථිර කරන්න කලින් පහත C1–C6 සහ H1–H4 විසඳන්න. විශේෂයෙන්ම company-wide add-on එකක් පමණක් මිලදී ගැනීම, payment එකක් නැවත submit කිරීම සහ job result එක බලන්න අවසර තියෙන්නේ කාටද යන කරුණු පරීක්ෂා කරන්න.

**Decision for engineering** — Start a controlled two-company implementation. Keep the shared contracts changeable until the inconsistencies below have acceptance tests. Live collection and real customer data need implementation evidence and owner approvals. This report proposes changes only.

## 1. What was checked

The review covered all 44 chapters, 00–43, comprising 2,911 lines. Chapter and line links refer to this revision. Per [00 · L13](GenX-SaaS-Architecture/Saas/00-Architecture-Index.md#L13), the four implementation contracts govern the pilot. A difference from an explicitly historical demo is not a conflict.

| Check | Observed result |
|---|---|
| Navigation | All 43 other chapters appear in the index. All 640 relative link occurrences **within the 44 chapters** resolve locally |
| Scenarios | 120 unique IDs. The 40 V-series exercises and expected outcomes in chapter 16 match chapters 20–39. No system execution results supplied |
| Data | 60 dictionary rows defining tables. Logical design only. No migrations or database were run |
| API | Parsed the embedded YAML, resolved internal references and checked 38 JSON Schema definitions. All four supplied JSON examples validated against their named schemas |
| Authorization mapping | 28 of 29 operation summaries match an action string in chapter 41. ReadJobs uses prose. This check does not prove enforcement |
| Additional checks | Ten synthetic schema probes below. No external requests to a deployed API, penetration testing, accounting audit or certification review |

**Revision 5 follow-up** — The previous invoice grouping, rounding and prepaid-versus-arrears conflicts have explicit decisions in [42 · L9](GenX-SaaS-Architecture/Saas/42-Billing-Calculation-and-Payment-States.md#L9), [42 · L17–22](GenX-SaaS-Architecture/Saas/42-Billing-Calculation-and-Payment-States.md#L17) and [42 · L62–69](GenX-SaaS-Architecture/Saas/42-Billing-Calculation-and-Payment-States.md#L62), with regression cases [16 · L173–175](GenX-SaaS-Architecture/Saas/16-Shared-Acceptance-Architecture.md#L173). The seven prior business decisions also have scenarios at [16 · L176–182](GenX-SaaS-Architecture/Saas/16-Shared-Acceptance-Architecture.md#L176). The findings below concern how those decisions translate into database, API and permission contracts.

## 2. Six contract inconsistencies

C1–C4 affect core integration. C5–C6 should be corrected before generating public clients. The findings concern the written contracts. Runtime behavior is unknown.

### C1 · A retry key has two possible identities

**Evidence** — [43 · L16](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L16) includes the body fingerprint in the stated key scope yet requires 409 for the same key with a different body. [40 · L110](GenX-SaaS-Architecture/Saas/40-Database-ERD-and-Data-Dictionary.md#L110) lists the fingerprint separately from the unique key. [13 · L34](GenX-SaaS-Architecture/Saas/13-Shared-Data-Integration-Architecture.md#L34) also requires a conflict.

**Impact** — Including the fingerprint in the lookup can turn a changed request into a second order or debit. Omitting the target resource can instead replay a result for the wrong resource.

**Decision** — Platform should key by verified realm, actor, scope, operation and request key. Compare a stored fingerprint covering canonical path parameters, relevant query and body after lookup. Use a provider scope for admin calls. Persist the original outcome and protect the business ID beyond the retry window.

**Proof** — Submit an identical request concurrently, then change its amount using the same key. Require one durable effect, a replay of the original result and a 409 for the changed input.

### C2 · Product events can omit their product

**Evidence** — [21 · L16](GenX-SaaS-Architecture/Saas/21-Product-Data-Isolation-Architecture.md#L16) and [43 · L56](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L56) require product scope and route generation for product work. The Event and HoldChanged definitions at [43 · L299–301](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L299) permit a PRODUCT hold without either. Event.payload is an unconstrained object. The direct hold command at [43 · L298](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L298) correctly rejects missing product scope.

**Impact** — A generated consumer cannot determine the intended product or reject obsolete routing from the generic schema alone.

**Decision** — API owner should bind topic and schema version to the payload using explicit variants. Require productId for PRODUCT, forbid it on TENANT holds, and require routeGeneration for routed work. Quarantine invalid envelopes before the business handler. Preserve [13 · L68](GenX-SaaS-Architecture/Saas/13-Shared-Data-Integration-Architecture.md#L68) ordering and replay checks.

**Proof** — Reject a PRODUCT hold lacking its product, an empty invoice.posted payload and a stale routed event. Allow a valid tenant-level hold without inventing a product ID.

### C3 · The pilot includes purchases the quote API cannot express

**Evidence** — [18 · L37–41](GenX-SaaS-Architecture/Saas/18-Monthly-User-Billing-and-Addons.md#L37) allows company-wide support and one-time training. [40 · L80](GenX-SaaS-Architecture/Saas/40-Database-ERD-and-Data-Dictionary.md#L80) permits an add-on without a subscription. The pilot explicitly seeds separate groups for those two items at [43 · L66](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L66). Yet Terms requires at least one Item, every Item needs productId, planId and one or more seats, and extras are nested under that item at [43 · L291–297](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L291). Rule also requires productIds at [43 · L318](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L318).

**Impact** — Implementers can seed the fixture directly but cannot quote either purchase independently through the declared checkout route. A dummy seat could introduce an unwanted subscription charge.

**Decision** — Commercial and API owners should introduce discriminated lines for product seats, company add-ons, metered items and one-time services. Each line carries its actual scope, approved offer and unit count. Apply the monthly, annual or trial term only where relevant. Require one or more valid lines, including an add-on-only order.

**Proof** — Create A/G2 and A/G3 through checkout without seats. Assert 100,000 LKR minor units and 2,000 USD minor units respectively, no new seat assignment, and no duplicate company fee. Retain A/G1 and B/G4 controls from [43 · L70](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L70).

### C4 · Job-result access has inconsistent authorization rules

**Evidence** — [40 · L107](GenX-SaaS-Architecture/Saas/40-Database-ERD-and-Data-Dictionary.md#L107) scopes results to the initiating principal. [43 · L38](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L38) also allows an authorized order reader for commercial jobs. [43 · L282](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L282) can be read as allowing any one of role, ownership or order read. [41 · L33–34](GenX-SaaS-Architecture/Saas/41-Role-and-Permission-Matrix.md#L33) grants order.read to billing users while [41 · L47–49](GenX-SaaS-Architecture/Saas/41-Role-and-Permission-Matrix.md#L47) requires live scope and revocation checks.

**Impact** — Two legitimate implementations can disagree about whether another billing viewer may read the result or whether a former requester retains access after a grant expires.

**Decision** — Identity owner should define job.read and separate sanitized order status from private job results. For private results require the original actor AND current action permission AND matching scope. Permit delegated commercial status only for named order types and the same tenant and group. Keep jobId stable. Return resourceId separately after success instead of changing Result.id meaning as in [43 · L16](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L16).

**Proof** — Test owner before and after revocation, same-role colleague, same-group billing viewer, another group and another company. Only the authorized viewer sees the limited order projection. No support, privacy or refund job is exposed through order.read.

### C5 · Pagination limits differ between prose and schema

[43 · L26](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L26) defines default 25 and maximum 100. [43 · L159](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L159) specifies only minimum 1. The schema accepted 101. Set default 25 and maximum 100 in the parameter and document the error for invalid limits. Test omitted, 0, 1, 100 and 101, as well as a cursor reused after a group grant changes.

### C6 · Response compatibility conflicts with strict response schemas

[43 · L62](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L62) asks clients to tolerate additive optional response properties. Result, Line, Preview, Invoice and Page at [43 · L290–296](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L290) close their property sets. A Result with one extra optional field failed strict validation. Choose a documented compatibility contract. Prefer strict command inputs, clients tolerant of unknown response fields and a separate producer check for unapproved output. Test an older client reading an extended response and a server rejecting an unknown command field.

## 3. Four incomplete handoffs

These are missing decisions or representations, not proof that the intended rules contradict each other.

| ID | Evidence and business impact | Recommended owner, change and test |
|---|---|---|
| H1 · Payment authorization | [16 · L114](GenX-SaaS-Architecture/Saas/16-Shared-Acceptance-Architecture.md#L114) leaves manual payment available after mandate revocation. [40 · L92](GenX-SaaS-Architecture/Saas/40-Database-ERD-and-Data-Dictionary.md#L92) makes mandate optional but [43 · L310](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L310) requires it. [43 · L325](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L325) records providerRef and consentId while [40 · L76](GenX-SaaS-Architecture/Saas/40-Database-ERD-and-Data-Dictionary.md#L76) and [40 · L92](GenX-SaaS-Architecture/Saas/40-Database-ERD-and-Data-Dictionary.md#L92) do not define a separate mandate mapping. An external manual route may be intended. | Finance and API owner — separate manual transfer, buyer-initiated one-time payment and automatic debit. Define the mandate record, expiry, revocation, provider binding and group. Revoke auto-pay, confirm no retry, then settle manually without re-enabling it. |
| H2 · Billing portal data | [14 · L66](GenX-SaaS-Architecture/Saas/14-Shared-Frontend-Architecture.md#L66) requires applied, disputed, unapplied and overdue values. [19 · L95](GenX-SaaS-Architecture/Saas/19-GenxSolutions-Admin-Pricing-and-Offers.md#L95) requires net, tax, gross and next recurring amount. [43 · L293–295](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L293) exposes only part of that view. Account credit is not always attributable to one invoice. | Portal owner — define separate group balance, quote and invoice projections with currency, as-of time, due date, allocations, disputed amount and next charges. Compare a 6,000 partial payment and a 12,000 excess receipt on separate 10,000 invoices. Reconcile to [42 · L69](GenX-SaaS-Architecture/Saas/42-Billing-Calculation-and-Payment-States.md#L69). |
| H3 · Support authority | [10 · L58](GenX-SaaS-Architecture/Saas/10-GenX-Support-Recovery-Architecture.md#L58) asks support to inspect scoped invoice calculations. [41 · L9](GenX-SaaS-Architecture/Saas/41-Role-and-Permission-Matrix.md#L9) and [41 · L24](GenX-SaaS-Architecture/Saas/41-Role-and-Permission-Matrix.md#L24) grant no explicit billing explanation action to support. An embedded redacted case view could meet the intent. | Support owner — add a narrowly scoped case billing explanation or route it to finance. Do not grant general invoice access. Verify that case closure removes access and another account’s lines never appear. |
| H4 · Adjustment approval | [13 · L29](GenX-SaaS-Architecture/Saas/13-Shared-Data-Integration-Architecture.md#L29) describes a proposal. [43 · L183](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L183) and [43 · L312](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L312) combine adjustment.prepare with an existing approvalId. [41 · L17–23](GenX-SaaS-Architecture/Saas/41-Role-and-Permission-Matrix.md#L17) does not specify the ordinary adjustment approval action. Requiring approval before a proposal exists leaves the integration unclear. | Finance — define prepare, independently approve and post, linked to the same immutable amount, line, currency and revision. If approval is external, name the authority and validation contract. Test self-approval, changed amount, expiry and duplicate posting. |

## 4. Reproducible schema checks

Validated local synthetic objects with a Draft 2020-12 JSON Schema validator and format checking, after resolving local references in chapter 43. These are schema-level checks, not endpoint responses or a full OpenAPI conformance audit.

| Input variation | Actual schema result | Interpretation |
|---|---|---|
| PRODUCT hold event without product or generation | Accepted | C2 |
| invoice.posted event with empty payload | Accepted | C2 |
| StartPayment without mandateId | Rejected | H1 needs a distinct manual path or explicit boundary |
| Terms with zero product items and only company extras | Rejected | C3 |
| Result with a new optional response property | Rejected | C6 |
| Trial offer ending before its start | Accepted | Require service-side chronological validation |
| Enabled discount with a policy reference and 1,000 basis points | Accepted | Structural control. Approval and conflict checks remain server responsibilities |
| Caller-supplied fee in a monthly close | Rejected | Correct protection |
| PRODUCT hold command without productId | Rejected | Correct direct-command behavior |
| ListInvoices limit 101 | Accepted | C5 |

## 5. Ten enterprise deliverables still needed

The existing chapters already describe the goals. Each row names the next concrete artifact or proof. Priority reflects implementation dependencies for this product family.

| When and owner | Existing design | What to deliver and how to verify it |
|---|---|---|
| Before shared SDK · API lead | [01 · L75](GenX-SaaS-Architecture/Saas/01-SaaS-System-Architecture.md#L75) [07 · L60](GenX-SaaS-Architecture/Saas/07-GenX-Company-Management-Architecture.md#L60) [43 · L7–10](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L7) | **Product adapter contract.** Publish typed readiness, provisioning, pause, resume, export and erase requests, status responses, retry semantics and compatibility fixtures. Integrate a second dummy product without changing central billing code. |
| Before onboarding · Identity | [02 · L20](GenX-SaaS-Architecture/Saas/02-SaaS-Tenant-Directory-Architecture.md#L20) [03 · L66](GenX-SaaS-Architecture/Saas/03-SaaS-Company-Onboarding-Architecture.md#L66) [06 · L66](GenX-SaaS-Architecture/Saas/06-SaaS-Identity-RBAC-ABAC-Architecture.md#L66) [40 · L45–53](GenX-SaaS-Architecture/Saas/40-Database-ERD-and-Data-Dictionary.md#L45) | **Identity and reservation model.** Persist retired company codes, invite expiry, payer identities, verified sign-in bindings and session revocation versions. Demonstrate first registration, rename, repeat invite and billing access with all products restricted. |
| Before billing · Database lead | [09 · L55](GenX-SaaS-Architecture/Saas/09-GenX-Accounts-Contracts-Architecture.md#L55) [36 · L24](GenX-SaaS-Architecture/Saas/36-Enterprise-Procurement-Architecture.md#L24) [40 · L56–64](GenX-SaaS-Architecture/Saas/40-Database-ERD-and-Data-Dictionary.md#L56) [40 · L117–120](GenX-SaaS-Architecture/Saas/40-Database-ERD-and-Data-Dictionary.md#L117) | **Executable migrations.** Persist or explicitly derive agreement lines, group currency and period ownership. Enforce scoped foreign keys, one active route, non-overlapping assignments and immutable posted records. Race real transactions against a disposable database. |
| Before payments · Finance lead | [05 · L64](GenX-SaaS-Architecture/Saas/05-SaaS-Subscription-Billing-Architecture.md#L64) [24 · L13](GenX-SaaS-Architecture/Saas/24-Payment-and-Financial-Ledger-Architecture.md#L13) [40 · L92–97](GenX-SaaS-Architecture/Saas/40-Database-ERD-and-Data-Dictionary.md#L92) [42 · L58](GenX-SaaS-Architecture/Saas/42-Billing-Calculation-and-Payment-States.md#L58) | **Collection intent ownership.** One unresolved attempt per intent does not prevent two intents competing for the same invoice. Define an atomic collectible-balance reservation encompassing automated retries and user actions. Reconcile late success and conflicting provider references without a second allocation. |
| Before paid add-ons · Metering | [22 · L26](GenX-SaaS-Architecture/Saas/22-User-License-Management-Architecture.md#L26) [34 · L13–25](GenX-SaaS-Architecture/Saas/34-Usage-Metering-Engine-Architecture.md#L13) [40 · L81–82](GenX-SaaS-Architecture/Saas/40-Database-ERD-and-Data-Dictionary.md#L81) [43 · L307](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L307) | **Meter definition and evidence.** Bind unit, precision, source, reservation currency, price version and time to the approved meter. Define integer units or explicit fractions per meter. Exercise SMS delivered in May, reported in June after April reservation, plus a failed delivery and a cap crossing. |
| Before catalogue launch · Commercial | [04 · L69](GenX-SaaS-Architecture/Saas/04-SaaS-Subscription-Entitlements-Architecture.md#L69) [19 · L75](GenX-SaaS-Architecture/Saas/19-GenxSolutions-Admin-Pricing-and-Offers.md#L75) [26 · L27](GenX-SaaS-Architecture/Saas/26-Pricing-Protection-Rules-Architecture.md#L27) [27 · L23](GenX-SaaS-Architecture/Saas/27-Product-Provisioning-Recovery-Architecture.md#L23) [40 · L71–79](GenX-SaaS-Architecture/Saas/40-Database-ERD-and-Data-Dictionary.md#L71) | **Concurrency and policy fixtures.** Specify who owns seat, coupon and purchase-order reservations and expiry. Preserve the exact approved draft and customer consent through activation. Race cancellation, coupon expiry and late payment. Require one terminal outcome and no stranded reservation. |
| Before real customer data · Privacy and security | [08 · L64](GenX-SaaS-Architecture/Saas/08-GenX-Staff-Approvals-Architecture.md#L64) [17 · L71](GenX-SaaS-Architecture/Saas/17-Enterprise-Standards.md#L71) [32 · L23](GenX-SaaS-Architecture/Saas/32-Privileged-Access-Management-Architecture.md#L23) [33 · L34](GenX-SaaS-Architecture/Saas/33-Customer-Data-Lifecycle-Architecture.md#L34) [39 · L38](GenX-SaaS-Architecture/Saas/39-Compliance-and-Trust-Center-Architecture.md#L38) | **Approved market and evidence pack.** Populate actual regions, supplier commitments, retention, deadlines, multiple emergency approvals and expiry. Test a departed operator, a privacy hold, a restored deletion and an expired assurance claim. Keep the trial values separate from customer commitments. |
| Before production · Reliability | [15 · L58](GenX-SaaS-Architecture/Saas/15-Shared-Continuity-Architecture.md#L58) [28 · L28](GenX-SaaS-Architecture/Saas/28-Central-Service-Failure-Management-Architecture.md#L28) [29 · L41](GenX-SaaS-Architecture/Saas/29-Cloud-Infrastructure-Architecture.md#L41) [30 · L24](GenX-SaaS-Architecture/Saas/30-Tenant-Database-Management-Architecture.md#L24) [31 · L25–32](GenX-SaaS-Architecture/Saas/31-High-Availability-and-Disaster-Recovery-Architecture.md#L25) [35 · L25](GenX-SaaS-Architecture/Saas/35-DevOps-and-Scalability-Architecture.md#L25) | **Deployable environment and measured recovery.** Specify actual hosting topology, infrastructure definitions, capacity and connection budgets, alert destinations, failover authority and cost. Run the 100-company pilot and loss of the shared directory during close. Capture measured latency, data loss and duplicate count. |
| Before reporting · Finance and analytics | [12 · L69](GenX-SaaS-Architecture/Saas/12-GenX-Reporting-Settings-Architecture.md#L69) [18 · L83](GenX-SaaS-Architecture/Saas/18-Monthly-User-Billing-and-Addons.md#L83) [25 · L28](GenX-SaaS-Architecture/Saas/25-Tax-and-Currency-Management-Architecture.md#L28) [37 · L32](GenX-SaaS-Architecture/Saas/37-Cost-and-Profit-Management-Architecture.md#L32) [42 · L82–99](GenX-SaaS-Architecture/Saas/42-Billing-Calculation-and-Payment-States.md#L82) | **Golden ledger and report dataset.** Include credits, mixed currencies, refunds, scheduled revenue, annual transfers and provider fees. Reconcile each currency independently. Distinguish active seats, contracted MRR, collectible balance, recognized revenue and cash. |
| Before general release · QA | [11 · L61](GenX-SaaS-Architecture/Saas/11-GenX-Notifications-Audit-Architecture.md#L61) [16 · L169](GenX-SaaS-Architecture/Saas/16-Shared-Acceptance-Architecture.md#L169) [20 · L32](GenX-SaaS-Architecture/Saas/20-Subscription-Lifecycle-Architecture.md#L32) [23 · L25](GenX-SaaS-Architecture/Saas/23-Billing-Engine-Architecture.md#L25) [38 · L23](GenX-SaaS-Architecture/Saas/38-Developer-Portal-and-Integrations-Architecture.md#L23) [43 · L66–73](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L66) | **Automated evidence pipeline.** Turn critical scenarios into runnable integration tests. Generate permission tests, validate event variants and run old/new workers together against the same fixture. Retain build, configuration, results, exception owner and expiry. Verify compatibility after rollback. |

## 6. Suggested implementation sequence

1. **Agree shared interfaces.** Resolve C1–C6 and H1–H4 with one named owner each. Add the ten probes to contract CI. Correct the original chapter and its matching test together.
2. **Prove one complete purchase.** Start from empty pilot stores. Create a customer, a Link seat, a company-wide support purchase and a separate USD service order through documented calls. Record any prerequisite that still requires direct database seeding.
3. **Prove isolation and recovery.** Keep one product usable while its sibling is restricted. Revoke the operator during an asynchronous job. Repeat the close and provider callbacks before and after restore. Match the four expected fixture totals without duplicate charges.
4. **Record the release decision.** Require no unexplained variance, no duplicate debit, no unauthorized result or cross-company data and a measured restore within approved targets. Owners must separately approve commercial, privacy and operational settings.

The source architecture remains Revision 6. The recommendations and additional probes have not been added to its 120 scenarios.
