# 17 Enterprise SaaS standards and applicability

[Index](00-Architecture-Index.md) · [Previous](16-Shared-Acceptance-Architecture.md) · [Next](18-Monthly-User-Billing-and-Addons.md) · Revision 9

මෙහි අරමුණ GenxSolutions සඳහා සුදුසු ජාත්‍යන්තර ප්‍රමිති, තාක්ෂණික ක්‍රම සහ නීතිමය අවශ්‍යතා හඳුනා ගැනීමයි. එක් එක් පේළියේ අවසාන තීරුවෙන් අදාළ සැලසුම සහ පරීක්ෂණය බලන්න. මෙය සහතිකයක් හෝ audit ප්‍රතිඵලයක් නොවේ.

The 26 references below guide the proposed GenxSolutions design. The chapter links map topics, without claiming full clause coverage. The owners, controls and acceptance checks are GenxSolutions proposals. No certification, attestation, legal conclusion or test result is implied.

## How to decide scope

1. Start with risk management, isolation, authentication, recovery, accessible workflows and secure delivery. Select technical protocols based on the actual integration. Review every supported identity and payment path.
2. Before onboarding, record the customer countries, data subjects, data types, processing roles, suppliers, hosting locations and contractual promises. Have qualified reviewers assess local, sector and transfer obligations. Reassess when these change.
3. For Sri Lanka review the original Act together with the [2025 amendment](https://dpa.gov.lk/acts/22-2025_E_251104_201549%20%281%29.pdf) and applicable commencement notices. For EU scope document the Article 3 assessment. Determine PCI DSS scope from the actual card flow. Hosted payment integration alone cannot settle that decision.
4. If a customer requires assurance, define the service boundary, period, auditor and evidence. Separate ISO management system certification from SOC 2 reporting. For SOC 2 agree the applicable trust services categories with the auditor. For ISO/IEC 27001 maintain a risk treatment plan and Statement of Applicability.
5. For each reference record the adopted edition, relevant clauses, applicability rationale, owner, implementation, test ID, evidence location, review date and open gaps. Recheck editions and amendments before an audit. Restrict evidence access and apply the approved retention schedule.

## Governance, cloud, privacy and assurance

| ID | Official reference | GenxSolutions use | Chapters |
|---|---|---|---|
| R01 | [ISO/IEC 27001:2022](https://www.iso.org/standard/27001) | Security governance and risk treatment | [01](01-SaaS-System-Architecture.md), [07](07-GenX-Company-Management-Architecture.md), [08](08-GenX-Staff-Approvals-Architecture.md), [11](11-GenX-Notifications-Audit-Architecture.md), [16](16-Shared-Acceptance-Architecture.md) |
| R02 | [ISO/IEC 27017:2026](https://www.iso.org/standard/27017) | Cloud responsibilities | [02](02-SaaS-Tenant-Directory-Architecture.md), [07](07-GenX-Company-Management-Architecture.md) |
| R03 | [ISO/IEC 27018:2025](https://www.iso.org/standard/27018) | Public cloud personal data processing where GenxSolutions acts as processor | [03](03-SaaS-Company-Onboarding-Architecture.md) |
| R04 | [ISO/IEC 27701:2025](https://www.iso.org/standard/27701) | Privacy management | [03](03-SaaS-Company-Onboarding-Architecture.md), [09](09-GenX-Accounts-Contracts-Architecture.md) |
| R05 | [ISO 22301:2019](https://www.iso.org/standard/22301) | Business continuity | [15](15-Shared-Continuity-Architecture.md) |
| R06 | [ISO/IEC 20000-1:2018](https://www.iso.org/standard/70636.html) | Service management | [04](04-SaaS-Subscription-Entitlements-Architecture.md), [09](09-GenX-Accounts-Contracts-Architecture.md), [12](12-GenX-Reporting-Settings-Architecture.md), [15](15-Shared-Continuity-Architecture.md) |
| R07 | [NIST CSF 2.0](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) | Cybersecurity risk outcomes | [01](01-SaaS-System-Architecture.md), [15](15-Shared-Continuity-Architecture.md) |
| R08 | [CSA Cloud Controls Matrix](https://cloudsecurityalliance.org/research/cloud-controls-matrix) | Cloud control and supplier assessment | [01](01-SaaS-System-Architecture.md), [02](02-SaaS-Tenant-Directory-Architecture.md), [07](07-GenX-Company-Management-Architecture.md) |
| R09 | [AICPA Trust Services Criteria for SOC 2](https://www.aicpa-cima.com/resources/download/2017-trust-services-criteria-with-revised-points-of-focus-2022) | Evidence for a scoped independent examination if requested | [01](01-SaaS-System-Architecture.md), [04](04-SaaS-Subscription-Entitlements-Architecture.md), [05](05-SaaS-Subscription-Billing-Architecture.md), [07](07-GenX-Company-Management-Architecture.md), [11](11-GenX-Notifications-Audit-Architecture.md), [16](16-Shared-Acceptance-Architecture.md) |

## Identity and integration

| ID | Official reference | GenxSolutions use | Chapters |
|---|---|---|---|
| R10 | [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html) | Authentication and authenticator lifecycle | [06](06-SaaS-Identity-RBAC-ABAC-Architecture.md), [08](08-GenX-Staff-Approvals-Architecture.md), [10](10-GenX-Support-Recovery-Architecture.md) |
| R11 | [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0-final.html) | Federated login | [06](06-SaaS-Identity-RBAC-ABAC-Architecture.md) |
| R12 | [OAuth 2.0 Security BCP · RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html) | Delegated API access | [06](06-SaaS-Identity-RBAC-ABAC-Architecture.md), [13](13-Shared-Data-Integration-Architecture.md) |
| R13 | [SAML 2.0](https://docs.oasis-open.org/security/saml/Post2.0/sstc-saml-tech-overview-2.0.html) | Customer identity federation when required | [06](06-SaaS-Identity-RBAC-ABAC-Architecture.md) |
| R14 | [SCIM 2.0 · RFC 7644](https://www.rfc-editor.org/info/rfc7644/) | Customer directory provisioning when enabled | [08](08-GenX-Staff-Approvals-Architecture.md) |

## Software, operations and accessibility

| ID | Official reference | GenxSolutions use | Chapters |
|---|---|---|---|
| R15 | [OWASP ASVS 5.0](https://asvs.owasp.org/) | Application verification requirements | [04](04-SaaS-Subscription-Entitlements-Architecture.md), [06](06-SaaS-Identity-RBAC-ABAC-Architecture.md), [10](10-GenX-Support-Recovery-Architecture.md), [13](13-Shared-Data-Integration-Architecture.md), [14](14-Shared-Frontend-Architecture.md), [16](16-Shared-Acceptance-Architecture.md) |
| R16 | [OWASP API Security Top 10 (2023)](https://api-security.owasp.org/editions/2023/en/0x11-t10/) | API risk review | [02](02-SaaS-Tenant-Directory-Architecture.md), [05](05-SaaS-Subscription-Billing-Architecture.md), [13](13-Shared-Data-Integration-Architecture.md) |
| R17 | [NIST SSDF 1.1](https://csrc.nist.gov/pubs/sp/800/218/final) | Secure development practices | [14](14-Shared-Frontend-Architecture.md), [16](16-Shared-Acceptance-Architecture.md) |
| R18 | [SLSA](https://slsa.dev/spec/v1.0/levels) | Build provenance | [14](14-Shared-Frontend-Architecture.md) |
| R19 | [SPDX](https://spdx.dev/unraveling-the-world-of-software-bill-of-materials-a-brief-guide/) | Software bill of materials | [14](14-Shared-Frontend-Architecture.md) |
| R20 | [OpenAPI](https://spec.openapis.org/oas/) | HTTP service contracts | [13](13-Shared-Data-Integration-Architecture.md) |
| R21 | [OpenTelemetry](https://opentelemetry.io/docs/specs/status/) | Operational telemetry | [11](11-GenX-Notifications-Audit-Architecture.md), [12](12-GenX-Reporting-Settings-Architecture.md) |
| R22 | [WCAG 2.2](https://www.w3.org/TR/WCAG22/) | Web accessibility, proposed GenxSolutions target AA | [12](12-GenX-Reporting-Settings-Architecture.md), [14](14-Shared-Frontend-Architecture.md) |
| R23 | [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) | Incident response | [10](10-GenX-Support-Recovery-Architecture.md), [11](11-GenX-Notifications-Audit-Architecture.md), [15](15-Shared-Continuity-Architecture.md) |

## Payment and legal scope

| ID | Official reference | GenxSolutions use | Chapters |
|---|---|---|---|
| R24 | [PCI DSS](https://www.pcisecuritystandards.org/standards/pci-dss/) | Assess card payment scope and service partners | [05](05-SaaS-Subscription-Billing-Architecture.md) |
| R25 | [Sri Lanka PDPA](https://dpa.gov.lk/acts/Data%20Protection%20Act%20SL%20-%20English%20%282%29.pdf) | Check applicable provisions, amendments and commencement notices | [03](03-SaaS-Company-Onboarding-Architecture.md), [09](09-GenX-Accounts-Contracts-Architecture.md) |
| R26 | [EU GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/) | Assess territorial and processing scope including Article 3 | [03](03-SaaS-Company-Onboarding-Architecture.md), [09](09-GenX-Accounts-Contracts-Architecture.md) |

## Revision 9 · Design decisions

Extend the applicability register with product isolation, market-specific invoice review, privileged sessions, deletion drills and deployment evidence. For each applicable reference record the approved scope and test result before making a customer-facing claim.

[21 Product Data Isolation](21-Product-Data-Isolation-Architecture.md) · [25 Tax and Currency Management](25-Tax-and-Currency-Management-Architecture.md) · [32 Privileged Access Management](32-Privileged-Access-Management-Architecture.md) · [33 Customer Data Lifecycle](33-Customer-Data-Lifecycle-Architecture.md) · [35 DevOps and Scalability](35-DevOps-and-Scalability-Architecture.md) · [39 Compliance and Trust Center](39-Compliance-and-Trust-Center-Architecture.md)

## Traceable review

Reference IDs remain stable across products. Each product records applicable edition, approval scope, control implementation, scenario, build, reviewer and expiry. Missing proof remains Pending. Do not convert a published design or a passing document check into a customer assurance claim.

Related implementation chapters — [35](35-DevOps-and-Scalability-Architecture.md), [39](39-Compliance-and-Trust-Center-Architecture.md), [43 · API Contracts and End-to-End Testing](43-API-Contracts-and-End-to-End-Testing.md)

## Revision 9 · Implementation rules

Associate applicable references with the market manifest, build digest, scenario result and approval expiry. Require owner review of supplier scope, actual production topology and processing locations. Synthetic results cannot substantiate live claims.

[50 · Production Privacy and Compliance](50-Production-Privacy-and-Compliance.md) · [53 · Automated Testing and Release Pipeline](53-Automated-Testing-and-Release-Pipeline.md)

## Evidence for shared controls

For each release map R801–R814 to the accountable owner, applicable product, build, environment and reviewed evidence. Mark exclusions with scope, reason and expiry. An offline fixture result cannot establish operating effectiveness or certification.

## Contract evidence

Bind the baseline to API 3.1.0, migration M08 and the scenario register. Treat R812a and R812b as separate evidence items under one scenario. Require test run ID, scope, owner, expected result, actual result and review date at the corresponding release stage.
