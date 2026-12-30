# GenxSolutions | Revision 9 final architecture review

**අවසන් තීරණය — Revision 9 එක development baseline එක ලෙස භාවිත කරන්න.** Files 54 අතර development ආරම්භ කිරීම නවත්වන මට්ටමේ conflict එකක් හමු වුණේ නැහැ. කලින් review එකේ conflicts 3 සහ gaps 4 සඳහා design එකේ පිළිතුරු තියෙනවා. පහත කරුණු හතර implementation tests වලට ඇතුළත් කරන්න. අලුත් architecture revision එකක් හෝ අමතර chapters අවශ්‍ය නැහැ.

**Production තීරණය** — සැබෑ ගෙවීම් ආරම්භ කිරීමට පෙර PostgreSQL concurrency, payment gateway සහ මාස දෙකක billing reconciliation පරීක්ෂා කළ යුතුයි. Production approval සඳහා recovery, load, tenant isolation සහ market-specific approvals පිළිබඳ සාක්ෂිත් අවශ්‍යයි.

## Review record

I checked all 54 numbered chapters against the final Revision 9 snapshot, reran the embedded chapter 53 script and added separate probes for partial payments, policy settings and payment job responses. The original architecture files are unchanged. References below identify source lines in this snapshot.

| Scope | Verified result |
|---|---|
| 00–53 | 54 matching files, 8,572 lines, all 791 local link occurrences resolved to files |
| 40–43 | 85 dictionary tables, API 3.1.0 under /v3, 48 operations and 59 component schemas |
| 16, 52, 53 | 161 unique scenario IDs, 21 financial examples, offline checks passed |
| Execution boundary | Documentation, JSON Schema and in-memory SQLite only. The seven final scenarios R901–R907 are still marked pending at [16 · L245](GenX-SaaS-Architecture/Saas/16-Shared-Acceptance-Architecture.md#L245)–251. |

The 791 links cover the numbered folder. The earlier count of 900 also included the two navigation files outside it. Scenario counts measure documented coverage. They do not certify a running service.

## Closure of the [Revision 8 review](GenxSolutions-Enterprise-Review-Rev8.md)

| Previous finding | Revision 9 outcome | Evidence |
|---|---|---|
| C1 · First invitations | Approved enrollment and a ready route authorize the initial roles before a purchase. The worker cannot supply another recipient. | [03 · L91](GenX-SaaS-Architecture/Saas/03-SaaS-Company-Onboarding-Architecture.md#L91), [41 · L83](GenX-SaaS-Architecture/Saas/41-Role-and-Permission-Matrix.md#L83), [45 · L50](GenX-SaaS-Architecture/Saas/45-Identity-and-Session-Architecture.md#L50) |
| C2 · First payer | Owner appointment is distinct from ordinary permission delegation. The payer must be a different verified person in the selected group. Owner rights alone cannot purchase. | [41 · L84](GenX-SaaS-Architecture/Saas/41-Role-and-Permission-Matrix.md#L84), [41 · L88](GenX-SaaS-Architecture/Saas/41-Role-and-Permission-Matrix.md#L88), [45 · L52](GenX-SaaS-Architecture/Saas/45-Identity-and-Session-Architecture.md#L52) |
| C3 · Partial timeout | An UNKNOWN attempt blocks electronic reservation and dispatch on that invoice. A separate invoice stays available. | [47 · L57](GenX-SaaS-Architecture/Saas/47-Payment-Concurrency-and-Reconciliation.md#L57)–60, [52 · L68](GenX-SaaS-Architecture/Saas/52-Financial-Test-Dataset.md#L68)–70 |
| Admin settings | Trial reminders, extensions, pricing timing and approved tax selection have explicit write and reload rules. Separate draft settings passed schema checks. Test persistence and publication in the actual admin panel. | [19 · L118](GenX-SaaS-Architecture/Saas/19-GenxSolutions-Admin-Pricing-and-Offers.md#L118)–134, [43 · L83](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L83) |
| Correction version | Posted invoice lines require balanceRevision in detail and list results. Preview lines can omit it. | [43 · L84](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L84), [43 · L4358](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L4358) |
| Close job type | A successful CloseMonthlyPeriod job requires resultKind and resourceId. Unrelated successes cannot carry the close type. | [43 · L85](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L85), [43 · L3022](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L3022) |
| Release stages | R812a belongs to contract freeze and R812b to the database upgrade gate. Both records are needed before a paid pilot. | [16 · L237](GenX-SaaS-Architecture/Saas/16-Shared-Acceptance-Architecture.md#L237), [53 · L315](GenX-SaaS-Architecture/Saas/53-Automated-Testing-and-Release-Pipeline.md#L315)–323 |

## Remaining findings and recommended interpretations

These are narrow implementation decisions. Record them in the relevant test or release checklist without reopening the entire architecture.

### 1. Separate refusal before acceptance from failure after queueing

**Priority — before generating the payment client.** [47 · L58](GenX-SaaS-Architecture/Saas/47-Payment-Concurrency-and-Reconciliation.md#L58) describes HTTP 409 at both the reservation and dispatch checks. [43 · L33](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L33), [43 · L509](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L509) and [43 · L1052](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md#L1052) allow StartPayment and AutoDebit to return HTTP 202 before a worker runs. A worker cannot change an HTTP response already delivered.

**Use this rule.** When already blocked at intake, return 409 UNKNOWN_ATTEMPT. If the block appears after 202, release the unsent reservation once, keep the job ID, mark that job FAILED with errorCode UNKNOWN_ATTEMPT and make no provider call for the queued request. Keep the original uncertain debit under reconciliation. The chapter 43 Job schema accepted this failure response for both operations in the review probe. Test both timing orders.

### 2. Clarify manual instructions while electronic payment is blocked

**Priority — before enabling payments.** [05 · L76](GenX-SaaS-Architecture/Saas/05-SaaS-Subscription-Billing-Architecture.md#L76) limits payment to current availability, [47 · L29](GenX-SaaS-Architecture/Saas/47-Payment-Concurrency-and-Reconciliation.md#L29) sets that value to zero, and [47 · L58](GenX-SaaS-Architecture/Saas/47-Payment-Concurrency-and-Reconciliation.md#L58) preserves manual instructions and incoming bank evidence. A portal using one amount check for every method could hide the bank reconciliation path.

**Use this rule.** Treat availableMinor as the electronic limit. Show the pending debit warning and avoid suggesting a second transfer. Keep bank instructions informational and independently accept verified deposits. Restrict conflicting funds until reconciliation. Exercise FX21 with both late bank and provider evidence at [52 · L70](GenX-SaaS-Architecture/Saas/52-Financial-Test-Dataset.md#L70).

### 3. Keep invitation acceptance distinct from seat activation

**Priority — onboarding test.** [03 · L72](GenX-SaaS-Architecture/Saas/03-SaaS-Company-Onboarding-Architecture.md#L72) mentions consuming the token and reservation together. The more specific timing at [04 · L69](GenX-SaaS-Architecture/Saas/04-SaaS-Subscription-Entitlements-Architecture.md#L69), [22 · L16](GenX-SaaS-Architecture/Saas/22-User-License-Management-Architecture.md#L16) and [45 · L25](GenX-SaaS-Architecture/Saas/45-Identity-and-Session-Architecture.md#L25) preserves capacity until activation.

**Use this rule.** Consume the invitation token on verified acceptance. Convert a valid seat reservation only at product activation, or reacquire capacity under lock when expired. Test a user who accepts today and activates next month. Setup alone must create zero paid days. An owner-only company also needs a second verified person to purchase under the current pilot rule. Confirm that limitation fits the intended first customers.

### 4. Make the final migration target explicit

**Priority — deployment checklist.** [51 · L49](GenX-SaaS-Architecture/Saas/51-Infrastructure-and-Deployment.md#L49) names M07 in its upgrade drill. [51 · L53](GenX-SaaS-Architecture/Saas/51-Infrastructure-and-Deployment.md#L53) and [46 · L70](GenX-SaaS-Architecture/Saas/46-Database-Migration-and-Integrity.md#L70)–72 require M08 for the final baseline. M07 is a prerequisite.

**Use this rule.** Accept R812b only when both a clean install and an upgrade through M07 to M08 pass. Check reconstructed attempt counts, blocked invoices, grant scopes, invitation uniqueness and typed close results after an interrupted migration. Retain the target migration checksum and before/after balances.

## Independent payment probe

The SQLite reference was initialized using the chapter 53 test block. I set invoice A/0 to 10,000 collectible with 3,000 exposure and one UNKNOWN attempt. A/1 had 2,000 collectible and no exposure. Values are integer minor units.

| Branch | Expected | Observed |
|---|---|---|
| UNKNOWN on A/0 | 0 available on A/0, 2,000 on A/1 | Matched |
| Attempt another 7,000 reservation on A/0 | Constraint rejects write | Rejected |
| Simulated verified failure | 10,000 available on A/0 | 10,000 |
| Separate simulated successful 3,000 allocation | 7,000 available on A/0 | 7,000 |

The probe tested the balance projection and constraint. It did not send a payment or prove exactly-once execution across live workers.

## What remains for enterprise delivery

| Stage | Required outcome | Accountable teams |
|---|---|---|
| Start development | Build the company setup, two invitations, payer appointment, approved price, paid seat, first invoice and payment using synthetic data. Generate v3 clients and test the four decisions above. | Platform, identity and product |
| Before paid pilot | Run separate PostgreSQL sessions, payment simulator failures and two months with two products and two tenants. Test group isolation, seat changes, trial conversion, private pricing, bundle, paid extra, zero month, credit and refund. Require zero unexplained differences per group and currency. | Engineering and finance, [35 · L44](GenX-SaaS-Architecture/Saas/35-DevOps-and-Scalability-Architecture.md#L44), [52 · L62](GenX-SaaS-Architecture/Saas/52-Financial-Test-Dataset.md#L62), [52 · L72](GenX-SaaS-Architecture/Saas/52-Financial-Test-Dataset.md#L72) |
| Before production | Approve real pricing, tax treatment, collection policies, provider, regions, retention, service targets and budget. Verify load, backup restoration, worker fencing, rollback and incident ownership on the intended build. | Operations, privacy and finance, [00 · L53](GenX-SaaS-Architecture/Saas/00-Architecture-Index.md#L53), [50 · L19](GenX-SaaS-Architecture/Saas/50-Production-Privacy-and-Compliance.md#L19)–23, [51 · L49](GenX-SaaS-Architecture/Saas/51-Infrastructure-and-Deployment.md#L49), [53 · L317](GenX-SaaS-Architecture/Saas/53-Automated-Testing-and-Release-Pipeline.md#L317) |

**Final recommendation.** Close the architecture review here. Keep Revision 9 as the shared GenxSolutions baseline. Use working software and measured pilot results to decide any subsequent changes. The first milestone is a reconciled monthly invoice for one real product using synthetic customer data.
