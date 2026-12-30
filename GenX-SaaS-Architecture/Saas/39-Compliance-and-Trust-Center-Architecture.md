# 39 Compliance and Trust Center

අනුකූලතා සාක්ෂි සහ පාරිභෝගික විශ්වාස මධ්‍යස්ථානය

[Index](00-Architecture-Index.md) · [Previous](38-Developer-Portal-and-Integrations-Architecture.md) · [Verification register](16-Shared-Acceptance-Architecture.md)

**Revision 9 · Proposed design** · Owner — Assurance lead · Related chapters — [11](11-GenX-Notifications-Audit-Architecture.md), [16](16-Shared-Acceptance-Architecture.md), [17](17-Enterprise-Standards.md), [31](31-High-Availability-and-Disaster-Recovery-Architecture.md), [33](33-Customer-Data-Lifecycle-Architecture.md)

Map each applicable reference to its edition, requirement, product scope, control owner, reviewer, test ID, actual result, redacted evidence, review date and exception deadline. Record reasons for exclusions. A proposed control or pending scenario cannot substantiate a passed assessment.

## Publication levels

| Audience | Permitted material |
|---|---|
| Public | Approved security overview, privacy notice, supplier list, status history, incident summaries and service continuity overview |
| Verified customer | Applicable processing agreement, scoped questionnaire responses and approved assurance documents under access terms |
| Internal reviewers | Detailed findings, remediation, restricted audit material and exception decisions |

## Evidence workflow

Collect evidence from a named build or operating period. Remove personal identifiers, customer records, credentials and internal infrastructure details. Verify scope and expiry through an independent reviewer. Publish the approved revision only. Restrict downloads by customer and grant, log delivery and remove access on expiry. Retain superseded evidence internally under the approved schedule.

Assign questionnaire answers an owner, source, version and review date. Reopen them after material service or supplier changes. Display certification or attestation claims only with verified scope, issuer and validity. If evidence expires, withdraw the claim and notify its owner.

## Evidence register

For each product replace pilot placeholders with build, owner, independent reviewer, observed result, protected evidence reference and review date. Track an unresolved finding with severity, remediation owner and due date. Record an accepted exception separately with authority, compensating measure and expiry. Never mark the associated test passed by waiver alone.

| Control | Owner / reviewer | Scenario | Evidence expected | Status |
|---|---|---|---|---|
| Tenant and product isolation | Platform / security | SA05, V21A | Redacted decisions across two companies | Pending |
| Payment integrity | Finance / auditor | E05, R603 | Ledger and replay comparison | Pending |
| Privileged access | Security / auditor | V32A, R611 | Expiration and denial records | Pending |
| Deletion and restore | Privacy / operations | R617, V33B | Disposal replay and retention exceptions | Pending |
| Availability | Operations / reliability | R618 | Measured drill and incident timeline | Pending |
| Release assurance | Release manager / security | V35B, R620 | Build, mixed-version close and rollback result | Pending |

Review before each release and at least quarterly in the pilot. Require an expiry date and independent reviewer on each published item. Keep all unverified material internal.

Related implementation chapters — [16](16-Shared-Acceptance-Architecture.md), [17](17-Enterprise-Standards.md), [43 · API Contracts and End-to-End Testing](43-API-Contracts-and-End-to-End-Testing.md)

## Revision 9 · Implementation rules

Add R701–R720 to the release evidence register. Record the observed result against the specific environment and contract version. Grants for assurance summaries cannot retrieve another employee’s private export job. Keep draft evidence internal.

[50 · Production Privacy and Compliance](50-Production-Privacy-and-Compliance.md) · [53 · Automated Testing and Release Pipeline](53-Automated-Testing-and-Release-Pipeline.md)

## Acceptance checks

| ID | Exercise | Expected evidence |
|---|---|---|
| V39A | Trace an isolation statement to a test marked pending | Publication is blocked until reviewed results exist |
| V39B | Expire a customer's assurance document grant | Download fails and another customer's access remains unchanged |

[Next · Database ERD and data dictionary](40-Database-ERD-and-Data-Dictionary.md)

## Trust evidence

Publish only reviewed, redacted outcomes from chapter 53. Record market, service, build, scope, verification date and expiry. Remove stale claims after an adapter, processing location or settlement-control change until retested. Keep raw requester and financial evidence private.

## Evidence publication

Publish distinct evidence for offline validation, database upgrade and operational approval. Include version, scope, date and owner. Do not show a production readiness claim while any applicable gate lacks reviewed evidence.
