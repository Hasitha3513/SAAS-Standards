# GenxSolutions | Revision 8 enterprise SaaS review

**Decision — Start development with synthetic data. Keep the shared contracts open until the three rule conflicts and the affected v3 fields are resolved. Hold real collections until the pilot reconciles.**

**සිංහල සාරාංශය** — මේ ලේඛන 54ම තියාගෙන implementation එක පටන් ගන්න පුළුවන්. මුලින්ම පළමු managers දෙදෙනාට invitation යවන අයිතිය, පළමු billing admin පත් කරන අයිතිය සහ තවම ප්‍රතිඵලය නොදන්නා debit එකක් ඇති විට ඉතිරි මුදල අය කරන නීතිය පැහැදිලි කරන්න. ඉන්පසු admin panel එකෙන් settings වෙනස් කරලා මාස දෙකක බිල්පත් සහ ගෙවීම් පරීක්ෂා කරන්න. අලුත් architecture chapters එකතු කිරීම අවශ්‍ය නැහැ.

## What was verified

The 54 numbered Markdown files, 00–53, match the Revision 8 snapshot. The review covered 7,520 lines, 791 local link occurrences with existing targets and 85 dictionary tables. The earlier count of 900 links includes the two navigation files outside this chapter set.

I ran the Python block in [53 · L25](GenX-SaaS-Architecture/Saas/53-Automated-Testing-and-Release-Pipeline.md#L25) against the current Markdown, including its SQLite fixture and expanded schema checks. It passed for 44 operations and 54 component schemas. The register contains 154 distinct scenario IDs and the financial dataset lists 18 FX cases. These counts do not represent executed service tests. All fourteen R8 integration and release rows remain pending at [16 · L226](GenX-SaaS-Architecture/Saas/16-Shared-Acceptance-Architecture.md#L226)–239. No live application, payment provider, PostgreSQL cluster or customer data was tested.

| Scope | Main review result |
|---|---|
| 00–09 · Product boundaries, company creation and identity | The first invitations and first payer grant are blocked by a literal reading of the permission matrix. |
| 10–18 · Staff operations, UI, acceptance and billing | The day-based seat rules align with chapters 22 and 42. Verify approvals and portal behavior through an actual client. |
| 19–29 · Offers, subscriptions, payments and infrastructure | Some required editor settings lack a defined write path. Clarify partial payment holds. |
| 30–39 · Operations, recovery, usage and assurance | Controls have named workflows. Run them against the selected environment before launch. |
| 40–43 · Data model, authorization, calculation and API | Two required response fields remain optional in their respective contexts. |
| 44–53 · Adapters, finance, deployment and tests | Offline regressions pass. Pilot, database concurrency and recovery evidence are outstanding. |

## Three rule conflicts

### C1 · High · First invitations require an order that comes later

**Evidence.** At [03 · L84](GenX-SaaS-Architecture/Saas/03-SaaS-Company-Onboarding-Architecture.md#L84) the provisioning worker uses order.prepare to invite the initial owner and administrator. At [03 · L85](GenX-SaaS-Architecture/Saas/03-SaaS-Company-Onboarding-Architecture.md#L85) the verified owner then designates a payer who can accept a quote. The worker boundary in [41 · L39](GenX-SaaS-Architecture/Saas/41-Role-and-Permission-Matrix.md#L39) requires a verified order. The service order itself requires a quote and consent at [40 · L85](GenX-SaaS-Architecture/Saas/40-Database-ERD-and-Data-Dictionary.md#L85). A signed agreement line authorizes registration, but no rule equates it with an accepted order.

**Impact.** A fresh company can reach a ready route and still have nobody authorized to complete checkout. Requiring an artificial purchase would invalidate the onboarding test.

**Decision for the identity team.** Authorize a narrow initial invitation operation based on an approved enrollment, matching tenant and ready route generation. Restrict recipients to the two approved roles. Keep product provisioning gated on a verified service order. Persist the enrollment, role and active invitation under one uniqueness rule.

**Acceptance.** Begin with zero orders. Issue both invitations, retry after a worker crash and verify exactly two active invitations. Attempt a third recipient and a foreign tenant. Both must fail. No paid days accrue.

### C2 · High · The owner cannot delegate the first payer permissions under the general rule

**Evidence.** [41 · L31](GenX-SaaS-Architecture/Saas/41-Role-and-Permission-Matrix.md#L31) gives a tenant owner billing.delegate. [41 · L33](GenX-SaaS-Architecture/Saas/41-Role-and-Permission-Matrix.md#L33) assigns payment, consent and quote rights to the billing administrator. [41 · L48](GenX-SaaS-Architecture/Saas/41-Role-and-Permission-Matrix.md#L48) limits delegated rights to a subset of the delegator’s own operations. [45 · L26](GenX-SaaS-Architecture/Saas/45-Identity-and-Session-Architecture.md#L26) requires owner delegation. The two role lists have zero operations in common. [41 · L43](GenX-SaaS-Architecture/Saas/41-Role-and-Permission-Matrix.md#L43) also requires the owner to obtain a billing grant to purchase.

**Impact.** A strict implementation can reject the first billing administrator. An overly broad exception could let the owner obtain direct payment rights.

**Decision for the access team.** Define billing.delegate as appointment to an approved payer role in one group. Keep ordinary delegation subject to the subset rule. Require verified payer identity, spending ceiling, expiry, revocation and audit. For self-appointment require an independent authorized reviewer or explicitly disallow it in the pilot. Do not grant purchasing rights to every owner.

**Acceptance.** An owner without payment.start appoints a verified G1 administrator. The payer can buy in G1 only. The owner remains unable to pay. Revoke the grant and reject queued payment starts and downloads. Include C1 and C2 in R805 before freezing permissions.

### C3 · High · A partial UNKNOWN debit has two possible collection limits

**Evidence.** [42 · L68](GenX-SaaS-Architecture/Saas/42-Billing-Calculation-and-Payment-States.md#L68) stops new debits during an unknown outcome. [47 · L21](GenX-SaaS-Architecture/Saas/47-Payment-Concurrency-and-Reconciliation.md#L21) and [47 · L29](GenX-SaaS-Architecture/Saas/47-Payment-Concurrency-and-Reconciliation.md#L29) compute availability by subtracting exposure. [40 · L100](GenX-SaaS-Architecture/Saas/40-Database-ERD-and-Data-Dictionary.md#L100) limits unresolved attempts per intent, while [46 · L42](GenX-SaaS-Architecture/Saas/46-Database-Migration-and-Integrity.md#L42) constrains amounts per invoice. The existing FX14 case at [52 · L54](GenX-SaaS-Architecture/Saas/52-Financial-Test-Dataset.md#L54) covers full exposure. For a partial timeout the formula can show money available while dispatch is prohibited.

**Reproduction.** After running the chapter 53 fixture, I represented an unresolved 3,000 debit on an invoice collectible for 10,000. The fixture returned 7,000 availability and accepted the second reservation below. The fixture models balances only. This does not demonstrate a live duplicate debit.

```sql
UPDATE balance SET collectible=10000, reserved=0, exposure=3000
WHERE tenant='A' AND invoice='0';
UPDATE balance SET reserved=7000
WHERE tenant='A' AND invoice='0' AND collectible-reserved-exposure>=7000;
```

**Decision for finance.** For the pilot, block new electronic reservations and dispatch on the affected invoice while any attempt is UNKNOWN. Keep accounting collectible and exposure visible. Report zero available for new debit and a reason code. Continue accepting trusted bank evidence. Check status again under the invoice lock. Other invoices remain independent unless separately held.

**Acceptance.** While unknown, a new attempt is denied. Confirmed failure restores 10,000. In a separate run confirmed success applies 3,000 and leaves 7,000. Replay the result and verify one receipt. Include both event orders with a manual receipt.

## Four remaining implementation gaps

| Priority and owner | Finding | Completion criterion |
|---|---|---|
| High · Admin panel | [19 · L18](GenX-SaaS-Architecture/Saas/19-GenxSolutions-Admin-Pricing-and-Offers.md#L18)–19, [19 · L47](GenX-SaaS-Architecture/Saas/19-GenxSolutions-Admin-Pricing-and-Offers.md#L47) and [19 · L95](GenX-SaaS-Architecture/Saas/19-GenxSolutions-Admin-Pricing-and-Offers.md#L95) require proration, trial reminders, extension limits and approved tax settings. The strict editor settings at [43 · L3311](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L3311)–3460 do not expose all of these choices. | Map every required control to its versioned field or named internal command. Reference the approved market policy in [25 · L28](GenX-SaaS-Architecture/Saas/25-Tax-and-Currency-Management-Architecture.md#L28). Save reminders at 3 and 1 days, an extension limit, next-cycle access and a tax policy. Reload, simulate first and renewal invoices, publish and roll back through the UI alone. |
| High · Finance API | [43 · L75](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L75) and [47 · L51](GenX-SaaS-Architecture/Saas/47-Payment-Concurrency-and-Reconciliation.md#L51) require the posted line balance revision for a correction. [43 · L1593](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L1593)–1637 and [43 · L1695](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L1695)–1707 allow an invoice line without it. | Require balanceRevision in the posted invoice context or provide a dedicated authorized balance read. Keep quote lines independent. Generate a client, read an invoice, prepare a credit and reject a stale second posting. |
| High · Close API | [42 · L121](GenX-SaaS-Architecture/Saas/42-Billing-Calculation-and-Payment-States.md#L121) and [43 · L77](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L77) require resultKind on a successful close. The generic Job schema at [43 · L2816](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L2816)–2892 permits success with only resourceId. | Identify the initiating operation in the result or expose a typed close result. Require INVOICE or ZERO_STATEMENT only for successful closes. Reject a missing type on those jobs and verify that other jobs remain compatible. |
| Medium · Release owner | R812 is labeled G1 in [16 · L237](GenX-SaaS-Architecture/Saas/16-Shared-Acceptance-Architecture.md#L237) and placed under G2 in [53 · L239](GenX-SaaS-Architecture/Saas/53-Automated-Testing-and-Release-Pipeline.md#L239). The row combines a contract test with an upgrade test. | Put invalid date, fractional amount and v3 checks at G1. Put PostgreSQL upgrade and reconciliation at G2. Record both evidence links in R812. Move the permission checks in R805 forward to G1. |

### Additional schema probes

Using the chapter 53 validator, a SUCCEEDED Job with jobId, revision, correlationId and resourceId passed without resultKind. A complete Invoice containing a line with id, sourceKey, netMinor, taxMinor, grossMinor, kind and label passed without balanceRevision. DraftPolicyInput rejected separate settings named reminderOffsets, extensionLimit, proration, rounding and taxPolicyId. These are example field names used to probe the closed settings object. The gap is the absence of a documented equivalent mapping for implementers. Service validation may enforce stronger behavior.

## Follow-up to the [Revision 7 findings](GenxSolutions-Enterprise-Review-Rev7.md)

| Prior item | Revision 8 result |
|---|---|
| F1, F3, F4 | Group attribution and suspense, fresh quote calculation and adapter failure handling are specified. Regression checks passed at fixture level. |
| F2 | Separating dispatched exposure resolves the original full-exposure dispute failure. C3 covers a separate partial-timeout case. |
| W1, W2 | Registration and publication sequences exist. Resolve C1, C2 and the missing editor mappings before relying on a clean-start pilot. |
| W3–W5 | Former-member intake, future activation and metering now have defined steps at [50 · L36](GenX-SaaS-Architecture/Saas/50-Production-Privacy-and-Compliance.md#L36), [42 · L115](GenX-SaaS-Architecture/Saas/42-Billing-Calculation-and-Payment-States.md#L115) and [48 · L38](GenX-SaaS-Architecture/Saas/48-Usage-Metering-Specification.md#L38). Verify through service tests. |
| W6, W7 | Zero statements and correction locking are defined. Tighten the response contracts above so client implementations can rely on them. |

## When to finish architecture work

1. **Before contract freeze** resolve C1–C3, map the editor controls, require both contextual response fields and align R812. Patch the existing chapters and run the generated clients against those cases. Keep the current 54-file structure.
2. **Before a paid pilot** execute [52 · L62](GenX-SaaS-Architecture/Saas/52-Financial-Test-Dataset.md#L62) from an empty directory with two companies and two products for two months. Use separate PostgreSQL sessions for debit and credit races. Reconcile every group, currency, invoice, statement, provider receipt and refund. Require zero unexplained variance and no unauthorized access.
3. **Before production** record approved market and retention decisions, actual provider, hosting region, operating budget, load measurements, restore results and rollback evidence under [50 · L19](GenX-SaaS-Architecture/Saas/50-Production-Privacy-and-Compliance.md#L19), [51 · L49](GenX-SaaS-Architecture/Saas/51-Infrastructure-and-Deployment.md#L49) and [53 · L240](GenX-SaaS-Architecture/Saas/53-Automated-Testing-and-Release-Pipeline.md#L240). Keep any unverified integration disabled.

**Final recommendation.** Start with one working sequence from company creation through the first monthly invoice and payment. Use a second product and the next month to prove reuse. Once the listed contract decisions are settled, use failing tests and measured pilot results to decide further architecture changes.
