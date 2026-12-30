# GenxSolutions | Revision 7 enterprise SaaS architecture review

**Decision** — Begin the shared platform and a synthetic pilot. Resolve F1–F3 before freezing billing and checkout contracts. Require the remaining applicable workflows and deployment evidence before taking real customer payments.

**සිංහල සාරාංශය** — ලේඛන 54ම පරීක්ෂා කළා. ප්‍රධාන අවදානම් තුනක් තියෙනවා. එකම සමාගමේ වැරදි billing group එකට ගෙවීමක් බැර වෙන්න පුළුවන්. Debit එකක ප්‍රතිඵලය තවම නොදන්නා විට dispute එකක් සටහන් කිරීම අවහිර වෙන්න පුළුවන්. එකම product එකේ වෙනස් seat ගණන් සඳහා පරණ quote එකක් නැවත පෙන්වන්නත් පුළුවන්. මේවා design එකෙන් පෙනෙන අවදානම්. සජීවී පාරිභෝගික ගනුදෙනු පිළිබඳ නිරීක්ෂණ මෙහි නැහැ.

## Review scope and prior findings

Reviewed the numbered Markdown set 00–53, covering 6,461 lines. The index includes all 53 other chapters. All 777 local link occurrences resolved to files. The chapter 53 script passed with 37 operations, 47 component schemas and 140 unique scenario identifiers. The identifier count measures register coverage only. No running application, production database, gateway or deployment was tested. References give chapter and source line in the reviewed snapshot.

| Chapters | Review focus | Result |
|---|---|---|
| 00–09 | Platform boundaries, tenant routing, lifecycle and entitlement rules | Quote scope needs revision in F3 |
| 10–18 | Support, integration, user interfaces, acceptance and service days | W1–W3 cover onboarding, configuration and access after departure |
| 19–29 | Pricing, provisioning, payments, failure handling and independent products | F1 and W4–W6 cover settlement, timing and close |
| 30–39 | Operations, continuity, assurance and release requirements | Convert the stated requirements into pilot evidence under G3 |
| 40–43 | Data dictionary, permissions, calculations and executable interface | F1–F4 and W1–W7 identify decisions that affect implementers |
| 44–53 | Product integration, identity, migration, reconciliation, metering, concurrency, privacy, deployment and verification | All ten requested chapters exist. Integration evidence remains a release requirement |

### Follow-up to the [Revision 6 review](GenxSolutions-Enterprise-Review-Rev6.md)

| Prior issue | Revision 7 assessment |
|---|---|
| C1, C2 | Request identity now excludes the comparison fingerprint. Product events have explicit scope rules. See [49 · L11](GenX-SaaS-Architecture/Saas/49-Commercial-Transaction-Concurrency.md#L11), [43 · L33](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L33) and [43 · L73](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L73). |
| C3, C4 | Typed purchase items include standalone purchases. Private jobs are separated from group order status. See [43 · L83](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L83) and [45 · L36](GenX-SaaS-Architecture/Saas/45-Identity-and-Session-Architecture.md#L36). |
| C5, C6 | Pagination and forward-compatible response reading are aligned in the reviewed contracts. See [43 · L20](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L20), [43 · L43](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L43), [53 · L100](GenX-SaaS-Architecture/Saas/53-Automated-Testing-and-Release-Pipeline.md#L100). |
| H1–H4 | Payment initiation, balance views, case-specific support and independent adjustment approval now have named operations and authority at [43 · L13](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L13)–17. Remaining edge cases are F1, F2 and W7. |

## Four inconsistencies to resolve

F1 and F3 are differences in scope that allow incompatible implementations. F2 is a reproducible state constraint conflict. F4 concerns the vocabulary and error requirements of a single interface. Priority reflects potential impact on the shared platform.

### F1 · Critical · Payment ownership stops at different boundaries

**Evidence** — [24 · L17](GenX-SaaS-Architecture/Saas/24-Payment-and-Financial-Ledger-Architecture.md#L17) selects the oldest undisputed line within the authorized company and currency. [45 · L26](GenX-SaaS-Architecture/Saas/45-Identity-and-Session-Architecture.md#L26) and [47 · L29](GenX-SaaS-Architecture/Saas/47-Payment-Concurrency-and-Reconciliation.md#L29) assign grants and unapplied credit to a specific billing group. [40 · L97](GenX-SaaS-Architecture/Saas/40-Database-ERD-and-Data-Dictionary.md#L97)–98 has no explicit group on a receipt or an allocation. [43 · L2041](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L2041)–2072 accepts a receipt without an invoice or group.

**Failure case** — A has G1 and G2 in LKR. G1 has the older debt. A G2 payer sends 1,200 for a 1,000 balance without an invoice reference. A company-wide search could pay G1. Even if G2 gets the correct allocation, the remaining 200 needs an owner.

**Finance and ledger decision** — Resolve tenant, group and currency from trusted remittance, mandate or approved matching evidence. Hold ambiguous cash in reconciliation suspense, outside payer balances. Persist attribution and enforce matching scope on allocation and reversal. Apply oldest-first only inside that scope. Require a separately approved, audited transfer to change attribution.

**Pass condition** — Replay the same settlement twice. Before matching, neither group receives funds. After G2 attribution, G2 has 1,000 applied and 200 credit, G1 is unchanged and the cash ledger records 1,200 once. Extend [52 · L31](GenX-SaaS-Architecture/Saas/52-Financial-Test-Dataset.md#L31).

### F2 · Critical · An unresolved debit can block a valid dispute

**Evidence** — [47 · L23](GenX-SaaS-Architecture/Saas/47-Payment-Concurrency-and-Reconciliation.md#L23) retains the reservation for an UNKNOWN debit. [42 · L75](GenX-SaaS-Architecture/Saas/42-Billing-Calculation-and-Payment-States.md#L75) immediately excludes protected disputed amounts from collectible. [40 · L136](GenX-SaaS-Architecture/Saas/40-Database-ERD-and-Data-Dictionary.md#L136) and [46 · L42](GenX-SaaS-Architecture/Saas/46-Database-Migration-and-Integrity.md#L42) prohibit reservations above collectible. [52 · L32](GenX-SaaS-Architecture/Saas/52-Financial-Test-Dataset.md#L32)–33 test dispute and timeout separately.

**Reproduction** — After [53 · L144](GenX-SaaS-Architecture/Saas/53-Automated-Testing-and-Release-Pipeline.md#L144)–146 the fixture has collectible 10,000 and reserved 10,000. Protecting 3,000 requires collectible 7,000. The following update failed the SQLite check in the in-memory fixture.

```sql
UPDATE balance SET collectible=7000 WHERE tenant='A' AND invoice='0';
```

**Payments decision** — Separate cancellable reservations from dispatched exposure. Move a reservation to exposure exactly once on dispatch. Recalculate cancellable holds when collectible falls. Preserve the provider reference and unresolved exposure. Calculate available as max(0, collectible − cancellable holds − dispatched exposure). Record the dispute immediately. Reconcile a late success once and route any protected excess to finance review.

**Pass condition** — Available stays zero while 10,000 is unknown. A verified failure releases exposure and leaves 7,000 available. A late success records one receipt, preserves the dispute and opens a case for any amount that cannot be applied. Run both event orders on separate database connections.

### F3 · Critical · Quote cache keys omit inputs that change prices

**Evidence** — [02 · L60](GenX-SaaS-Architecture/Saas/02-SaaS-Tenant-Directory-Architecture.md#L60) names tenant, product, currency, effective time and catalogue revision. [40 · L79](GenX-SaaS-Architecture/Saas/40-Database-ERD-and-Data-Dictionary.md#L79) also binds a quote to group, inputs and policy. [43 · L83](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L83) allows several products, seat counts, terms and standalone charges. [49 · L25](GenX-SaaS-Architecture/Saas/49-Commercial-Transaction-Concurrency.md#L25) checks the fingerprint at acceptance.

**Failure case** — Two previews for 5 and 50 seats in the same second can share every listed cache field. A group with a private price could also share those fields with another group. A later acceptance check cannot undo an incorrect preview.

**Pricing decision** — Initially cache immutable catalogue data only. If caching complete quotes, include authorized group, agreement and policy versions plus a canonical digest of the complete pricing inputs, including discounts, all items, quantities and term. Recheck the grant on read. Expire on the earliest eligibility or price boundary and recalculate before acceptance.

**Pass condition** — Alternate 5 and 50 seats, G1 and G2, monthly and annual, coupon on and off. Each result must match an uncached calculation. Withdraw a grant and verify the old preview is inaccessible.

### F4 · High · Product adapter instructions and wire contract differ

**Evidence** — [43 · L25](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L25) asks for pause and revoke handlers and a redacted failure code. [43 · L2929](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L2929)–2940 and [44 · L31](GenX-SaaS-Architecture/Saas/44-Standard-Product-Integration-Contract.md#L31)–37 define SUSPEND and ENTITLE without PAUSE or REVOKE. [43 · L2999](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L2999)–3028 permits FAILED without failureCode. A product team following only the checklist could build incompatible handlers.

**Integration decision** — Use a single action table. Map temporary product suspension to SUSPEND. Specify member revocation through a revised grant and session invalidation under [45 · L32](GenX-SaaS-Architecture/Saas/45-Identity-and-Session-Architecture.md#L32), or define a separate scoped action if necessary. Require a safe failureCode on FAILED and define which errors can be retried.

**Pass condition** — Revoke one member while another remains active. Replay suspension, reject a stale resume, and reject a failed result without a code. Preserve sibling access and stored data.

## Seven incomplete implementation workflows

The following are missing decisions or handoffs in the reviewed contracts. They do not all require public API endpoints. A documented internal command or a controlled manual procedure can close a gap when it defines the authority, input, durable result, retry and audit evidence.

| ID and owner | Gap and evidence | Recommended change and acceptance test |
|---|---|---|
| W1 · Platform | [43 · L1803](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L1803)–1822 requires an approved line. [40 · L60](GenX-SaaS-Architecture/Saas/40-Database-ERD-and-Data-Dictionary.md#L60)–61 and [40 · L131](GenX-SaaS-Architecture/Saas/40-Database-ERD-and-Data-Dictionary.md#L131) tie it to a tenant and group. [45 · L23](GenX-SaaS-Architecture/Saas/45-Identity-and-Session-Architecture.md#L23) reuses a reserved ID. The producer of the prerequisite records is unclear. | Specify reserve → pending tenant → group → agreement and approved line → register → invite → verified delegation. Define the consent producer for [40 · L80](GenX-SaaS-Architecture/Saas/40-Database-ERD-and-Data-Dictionary.md#L80) and [43 · L1842](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L1842). Start with an empty customer database, interrupt each step and retry. Expect one tenant, one owner and no paid day before activation. |
| W2 · GenxSolutions admin | [19 · L17](GenX-SaaS-Architecture/Saas/19-GenxSolutions-Admin-Pricing-and-Offers.md#L17)–22 requires plan pricing, private rates, trials, bands, discounts and bundles. [43 · L47](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L47) delegates extra settings to policyRef. The Rule fields at [43 · L2198](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L2198) identify products without a direct plan selector. Catalogue creation and typed policy editing lack a complete interface. | Define versioned policy schemas, plan and agreement targeting, precedence, approval and publication operations. From the admin panel alone publish two plans for one product, a private rate, trial, discount, bundle and paid add-on. Verify preview, first bill, renewal and rollback without a database edit. |
| W3 · Privacy | [50 · L31](GenX-SaaS-Architecture/Saas/50-Production-Privacy-and-Compliance.md#L31) requires separately verified intake after product access ends. [41 · L35](GenX-SaaS-Architecture/Saas/41-Role-and-Permission-Matrix.md#L35) requires active membership for privacy.request. The officer at [41 · L27](GenX-SaaS-Architecture/Saas/41-Role-and-Permission-Matrix.md#L27) can review cases. The former member intake path remains unspecified. | Add an independently verified intake procedure with narrowly scoped case creation, identity evidence, deadline and secure retrieval. Test an expired member who can pursue their own case without regaining product access or viewing a different tenant. |
| W4 · Commerce | [42 · L40](GenX-SaaS-Architecture/Saas/42-Billing-Calculation-and-Payment-States.md#L40) defaults reservations to 24 hours. [42 · L81](GenX-SaaS-Architecture/Saas/42-Billing-Calculation-and-Payment-States.md#L81) permits annual conversion at a future midnight. [40 · L81](GenX-SaaS-Architecture/Saas/40-Database-ERD-and-Data-Dictionary.md#L81) stores both times. A longer offer deadline is possible, but its relation to future activation is undefined. | Separate acceptance expiry, readiness deadline and scheduled activation. Define how benefits stay committed after readiness. Test a paid conversion accepted ten days early, a late settlement and a cancellation before midnight. Require continuous coverage and no duplicate service day. |
| W5 · Metering | [48 · L16](GenX-SaaS-Architecture/Saas/48-Usage-Metering-Specification.md#L16)–26 includes daily snapshots, confirmed delivery and failure release. [43 · L1963](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L1963) always requires reservationId. The operation list lacks an explicit failed-work release or a complete snapshot-to-reservation flow. | Define reserve and finalize for dispatch, an idempotent release on verified failure, unknown-outcome reconciliation and atomic snapshot recording for measured use. Replay a failed SMS, a delivery across midnight and a corrected storage sample. Each should affect allowance and charges once. |
| W6 · Billing | [42 · L9](GenX-SaaS-Architecture/Saas/42-Billing-Calculation-and-Payment-States.md#L9) and [23 · L17](GenX-SaaS-Architecture/Saas/23-Billing-Engine-Architecture.md#L17) require a distinct zero statement. [40 · L92](GenX-SaaS-Architecture/Saas/40-Database-ERD-and-Data-Dictionary.md#L92)–94 defines a run and invoices. The durable statement result and portal retrieval contract are unclear. | Define a run-owned immutable statement or a typed run output with a stable reference. Expose it to the authorized group. Retry a fully discounted month and expect one statement, no receivable, no debit and no limited invoice use under [26 · L27](GenX-SaaS-Architecture/Saas/26-Pricing-Protection-Rules-Architecture.md#L27). |
| W7 · Finance | [47 · L33](GenX-SaaS-Architecture/Saas/47-Payment-Concurrency-and-Reconciliation.md#L33) expects a line revision. [40 · L40](GenX-SaaS-Architecture/Saas/40-Database-ERD-and-Data-Dictionary.md#L40) assigns revisions to mutable records. [40 · L94](GenX-SaaS-Architecture/Saas/40-Database-ERD-and-Data-Dictionary.md#L94) and [40 · L99](GenX-SaaS-Architecture/Saas/40-Database-ERD-and-Data-Dictionary.md#L99) do not identify the mutable balance version against which corrections compete. | Define a line balance revision independent of the issued snapshot. Recheck it and remaining reversible value under lock at posting. Race two separately approved 7,000 credits against 10,000. Only one may post before re-evaluation. |

## Verification and release sequence

### Additional checks performed during this review

The chapter 53 Python block was executed from the numbered directory. Additional checks used its expanded schemas and disposable SQLite database. All monetary test values below are minor units.

| Probe | Observed result | Interpretation |
|---|---|---|
| ConfirmReceiptInput with providerAccount, settlementRef, amountMinor 1200, currency LKR and approvalId only | Accepted | Structural validation cannot establish group ownership. See F1. |
| Change collectible after the full claim | Constraint rejected the update | F2 reproduces on the supplied fixture. |
| AdapterCommand with operationId, routeGeneration 1, expectedRevision 1 and correlationId | SUSPEND accepted. PAUSE and REVOKE rejected. | Align handler names and semantics under F4. |
| AdapterResult with operationId, revision 1, correlationId, FAILED and retryable false | Accepted without failureCode | Add the conditional requirement. |
| Insert period 2027-13-01 then a posted total of 1.5 against that run | Both accepted | [46 · L38](GenX-SaaS-Architecture/Saas/46-Database-Migration-and-Integrity.md#L38)–39 checks the day substring and positivity. Strengthen the fixture with date validation and integer type checks. This result applies only to the example SQLite schema. |

### Recommended delivery gates

1. **G1 · Before shared contract freeze** — Finance, platform and product owners approve F1–F4 and W7. Update the existing dictionary, permissions, OpenAPI, SQL and acceptance register together. Add the four reproductions to automated checks.
2. **G2 · Before a paid pilot** — Complete W1–W6 for enabled features. Run one company with two billing groups in LKR, a second tenant with overlapping local identifiers, two products, a free trial, seat changes, bundle, add-on, payment, dispute and refund. Reconcile each group's invoice, credit, payment, journal and portal independently. Run a second month to detect duplicate or missed renewals.
3. **G3 · Before production** — Execute the PostgreSQL migration and contention tests, gateway simulator, tenant isolation suite, load and recovery drills specified at [51 · L11](GenX-SaaS-Architecture/Saas/51-Infrastructure-and-Deployment.md#L11) and [53 · L13](GenX-SaaS-Architecture/Saas/53-Automated-Testing-and-Release-Pipeline.md#L13)–17. Attach build ID, environment, measured results, approver and outstanding exceptions. Record market-specific decisions at [50 · L19](GenX-SaaS-Architecture/Saas/50-Production-Privacy-and-Compliance.md#L19)–23. Block release on unexplained money differences, cross-scope access, duplicate effects or failed recovery targets.

**Recommendation** — Keep the 54 chapters as the baseline. Patch the referenced rules and tests in place in the next revision. The highest return now comes from proving one full billing cycle and its failure cases across two products.
