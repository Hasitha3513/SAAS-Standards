# GenxSolutions · Multi-product SaaS and monthly billing

**Architecture reference · 2026-12-30 · Revision 9**

මෙම ලේඛනවල GenxSolutions සමාගම සේවා සැපයුම්කරු ලෙස කරන වැඩ සහ SaaS හරහා පාරිභෝගික සමාගම් කළමනාකරණය කරන ආකාරය වෙන් කර ඇත. පාරිභෝගික සමාගම්වල ERP වැඩ කටයුතු මෙයට ඇතුළත් නැහැ.

**Observed** means reviewed in the GenX Link frontend at revision `523e11d`. **Proposed** means a design for future implementation. Operational workflows and test scenarios are proposals unless explicitly marked observed. No backend work is included.

## Revision 9 · Final implementation baseline

මෙම ගොනුවෙන් GenxSolutions shared SaaS platform එක සහ අලුත් products සඳහා අවශ්‍ය ලේඛන 54ම විවෘත කරන්න පුළුවන්. අලුත් system එකක් පටන් ගන්න කලින් 40–53 බලන්න. 16 තුළ පරීක්ෂණ 161ක් තියෙනවා.

**Implementation baseline** — Use 40–43 for the shared schema, permissions, financial rules and OpenAPI v3. Chapters 44–53 specify integration, concurrency, rollout and verification. Use 43 for wire formats, 41 for authority, 42 for charge calculations and 47 for payment state. Stop for review if an implementation cannot satisfy all four. Chapters 01–39 supply domain workflows. Demo observations are historical. Preserve signed customer terms. If a contract cannot be represented by an approved policy, block the affected sale for review.

## Final decisions and delivery order

| Decision | Implement in | Verify in chapter 16 |
|---|---|---|
| Initial invitations without purchase, scoped payer appointment | 03, 40, 41, 43, 45 | R901–R902 |
| Invoice-level block during UNKNOWN | 24, 40, 42, 46, 47, 52 | R903 |
| Admin editor fields and market policy | 14, 19, 25, 43 | R904 |
| Posted line revisions and typed close results | 23, 40, 42, 43, 47 | R905–R906 |
| Contract checks before pilot migrations | 16, 46, 51, 53 | R907 |

මුලින්ම company registration සිට පළමු invoice එක ගෙවන තෙක් එක product එකකින් පරීක්ෂා කරන්න. ඊළඟ මාසයේ දෙවැනි product එක සහ තවත් company එකක් එක්කර පරීක්ෂා කරන්න. Production යන්න කලින් 53 හි සඳහන් සාක්ෂි අනුමත කරන්න.

Use API 3.1.0 under /v3 for the first build. Chapter 53 defines the release gates. This baseline settles the design decisions. Pilot values remain configurable and operational approval requires measured evidence.

## Design every product end to end

මේ files 54 shared platform එකේ නීති සහ සැලසුම විස්තර කරනවා. අලුත් system එකේ domain logic, දත්ත, පරිශීලකයන් සහ exceptions වෙනම නිර්වචනය කරන්න. පළමු feature එක හදන්න කලින් පහත පියවර භාවිත කරන්න.

1. [01 · Mind map and lifecycle](GenX-SaaS-Architecture/Saas/01-SaaS-System-Architecture.md) — identify the shared services and the new product’s responsibilities.
2. [44 · Worked product example](GenX-SaaS-Architecture/Saas/44-Standard-Product-Integration-Contract.md) — model use cases, activity, sequence, data flow, decisions and algorithms for each critical workflow.
3. [42 · Monthly calculation and payment sequence](GenX-SaaS-Architecture/Saas/42-Billing-Calculation-and-Payment-States.md) — connect eligible usage and seats to the shared invoice and collection rules.
4. [51 · Technology selection](GenX-SaaS-Architecture/Saas/51-Infrastructure-and-Deployment.md) — verify supported versions and record product-specific exceptions.
5. [16 · Product evidence](GenX-SaaS-Architecture/Saas/16-Shared-Acceptance-Architecture.md) and [53 · Verification](GenX-SaaS-Architecture/Saas/53-Automated-Testing-and-Release-Pipeline.md) — link each business rule to a test, owner and result. Repeat when the feature changes.

## Start a new product

1. Register its owner, product code, workload identity and lifecycle handlers. Reuse GenxSolutions billing and identity instead of copying those services.
2. Create the product schema behind the verified tenant route. Define its domain permissions, pricing, meters and retention policy.
3. Run the synthetic two-company pilot in chapter 43. Chapter 16 lists 154 inherited scenarios and seven final review checks. Results are pending. Before live collection record the actual gateway, approved market rules, service targets, retention and delegated approvers.

- [40 · Database ERD and Data Dictionary](GenX-SaaS-Architecture/Saas/40-Database-ERD-and-Data-Dictionary.md) — දත්ත ගබඩා සම්බන්ධතා සහ වගු විස්තර
- [41 · Role and Permission Matrix](GenX-SaaS-Architecture/Saas/41-Role-and-Permission-Matrix.md) — පරිශීලක භූමිකා සහ අවසර
- [42 · Billing Calculation and Payment States](GenX-SaaS-Architecture/Saas/42-Billing-Calculation-and-Payment-States.md) — ගාස්තු ගණනය සහ ගෙවීම් තත්ත්ව
- [43 · API Contracts and End-to-End Testing](GenX-SaaS-Architecture/Saas/43-API-Contracts-and-End-to-End-Testing.md) — API ගිවිසුම් සහ පද්ධති පරීක්ෂණ

## Revision 9 · Implementation sequence

- [44 · Standard Product Integration Contract](GenX-SaaS-Architecture/Saas/44-Standard-Product-Integration-Contract.md) — අලුත් product එකක් සම්බන්ධ කිරීම
- [45 · Identity and Session Architecture](GenX-SaaS-Architecture/Saas/45-Identity-and-Session-Architecture.md) — ගිණුම්, ආරාධනා සහ ප්‍රවේශය
- [46 · Database Migration and Integrity](GenX-SaaS-Architecture/Saas/46-Database-Migration-and-Integrity.md) — දත්ත ගබඩා මාරු කිරීම සහ අඛණ්ඩතාව
- [47 · Payment Concurrency and Reconciliation](GenX-SaaS-Architecture/Saas/47-Payment-Concurrency-and-Reconciliation.md) — එකවර ගෙවීම් හා මුදල් සැසඳීම
- [48 · Usage Metering Specification](GenX-SaaS-Architecture/Saas/48-Usage-Metering-Specification.md) — භාවිතය මැනීම සහ අය කිරීම
- [49 · Commercial Transaction Concurrency](GenX-SaaS-Architecture/Saas/49-Commercial-Transaction-Concurrency.md) — සමකාලීන වාණිජ ගනුදෙනු
- [50 · Production Privacy and Compliance](GenX-SaaS-Architecture/Saas/50-Production-Privacy-and-Compliance.md) — දත්ත ආරක්ෂණය සහ අනුකූලතාව
- [51 · Infrastructure and Deployment](GenX-SaaS-Architecture/Saas/51-Infrastructure-and-Deployment.md) — යටිතල පහසුකම් සහ නිකුතු
- [52 · Financial Test Dataset](GenX-SaaS-Architecture/Saas/52-Financial-Test-Dataset.md) — මූල්‍ය පරීක්ෂණ සඳහා ආදර්ශ දත්ත
- [53 · Automated Testing and Release Pipeline](GenX-SaaS-Architecture/Saas/53-Automated-Testing-and-Release-Pipeline.md) — ස්වයංක්‍රීය පරීක්ෂණ සහ නිකුතු ක්‍රියාවලිය

Start by reading the adapter contract and defining two synthetic products. Then implement the identity boundary and database invariants. Validate the three payment paths, independent order types and webhook envelopes. Run chapter 53 from the numbered chapter directory before starting service tests. Only the sandbox defaults are selected. Actual production providers, policy, infrastructure and prices remain approval items.

## Reading guide

For the platform operator, start with 01, then follow registration through access and billing in 02–06. For the GenxSolutions management team, start with 07 and continue through 12. For implementation planning, use 13–53.

## SaaS administration

- [01-SaaS-System-Architecture.md](GenX-SaaS-Architecture/Saas/01-SaaS-System-Architecture.md) — SaaS සේවාව සහ GenxSolutions අභ්‍යන්තර පාලනය අතර සීමාව
- [02-SaaS-Tenant-Directory-Architecture.md](GenX-SaaS-Architecture/Saas/02-SaaS-Tenant-Directory-Architecture.md) — එක් එක් සමාගම හඳුනාගැනීම සහ වෙන් වූ database එක තෝරාගැනීම
- [03-SaaS-Company-Onboarding-Architecture.md](GenX-SaaS-Architecture/Saas/03-SaaS-Company-Onboarding-Architecture.md) — පාරිභෝගික සමාගම ලියාපදිංචි කිරීම සහ සේවා සක්‍රිය කිරීම
- [04-SaaS-Subscription-Entitlements-Architecture.md](GenX-SaaS-Architecture/Saas/04-SaaS-Subscription-Entitlements-Architecture.md) — Plans, සීමා, අලුත් කිරීම් සහ access තීරණ
- [05-SaaS-Subscription-Billing-Architecture.md](GenX-SaaS-Architecture/Saas/05-SaaS-Subscription-Billing-Architecture.md) — GenxSolutions වෙතින් සමාගම්වලට නිකුත් කරන subscription invoices සහ ගෙවීම්
- [06-SaaS-Identity-RBAC-ABAC-Architecture.md](GenX-SaaS-Architecture/Saas/06-SaaS-Identity-RBAC-ABAC-Architecture.md) — Company code එකෙන් login කිරීම සහ අවසර පරීක්ෂා කිරීම

## GenxSolutions company management

- [07-GenX-Company-Management-Architecture.md](GenX-SaaS-Architecture/Saas/07-GenX-Company-Management-Architecture.md) — GenxSolutions සමාගමේම profile, සේවා, කණ්ඩායම් සහ පාලන තිර
- [08-GenX-Staff-Approvals-Architecture.md](GenX-SaaS-Architecture/Saas/08-GenX-Staff-Approvals-Architecture.md) — GenxSolutions සේවකයන්, දෙපාර්තමේන්තු සහ අනුමැතිය ලබාදීම
- [09-GenX-Accounts-Contracts-Architecture.md](GenX-SaaS-Architecture/Saas/09-GenX-Accounts-Contracts-Architecture.md) — Customer accounts, ගිවිසුම් සහ renewal follow-up ක්‍රියාවලිය
- [10-GenX-Support-Recovery-Architecture.md](GenX-SaaS-Architecture/Saas/10-GenX-Support-Recovery-Architecture.md) — Support tickets සහ password reset ඉල්ලීම් හසුරුවන ආකාරය
- [11-GenX-Notifications-Audit-Architecture.md](GenX-SaaS-Architecture/Saas/11-GenX-Notifications-Audit-Architecture.md) — දැනුම්දීම්, audit history සහ වගකීම් සටහන්
- [12-GenX-Reporting-Settings-Architecture.md](GenX-SaaS-Architecture/Saas/12-GenX-Reporting-Settings-Architecture.md) — GenxSolutions dashboard දර්ශක, filters සහ වෙනස් කළ හැකි settings

## Shared architecture and verification

- [13-Shared-Data-Integration-Architecture.md](GenX-SaaS-Architecture/Saas/13-Shared-Data-Integration-Architecture.md) — GenxSolutions සහ SaaS අතර හුවමාරු වන දත්ත සහ ඒවායේ හිමිකාරිත්වය
- [14-Shared-Frontend-Architecture.md](GenX-SaaS-Architecture/Saas/14-Shared-Frontend-Architecture.md) — දැනට තිබෙන frontend එකේ files සහ ඉදිරියට වෙන් කළ යුතු screens
- [15-Shared-Continuity-Architecture.md](GenX-SaaS-Architecture/Saas/15-Shared-Continuity-Architecture.md) — සේවා බිඳවැටීම්, backup සහ නැවත යථා තත්ත්වයට පත් කිරීම
- [16-Shared-Acceptance-Architecture.md](GenX-SaaS-Architecture/Saas/16-Shared-Acceptance-Architecture.md) — අනාගත පරීක්ෂණ ලැයිස්තුව සහ තීරණය කළ යුතු කරුණු
- [17-Enterprise-Standards.md](GenX-SaaS-Architecture/Saas/17-Enterprise-Standards.md) — ජාත්‍යන්තර ප්‍රමිති, අදාළත්වය සහ නිල මූලාශ්‍ර 26ක්

- [Monthly pricing and add-ons](GenX-SaaS-Architecture/Saas/18-Monthly-User-Billing-and-Addons.md) — එක් සමාගමකට product අනුව මාසික user ගාස්තු, අමතර සේවා සහ උදාහරණ invoice එකක්

- [Admin pricing and offers](GenX-SaaS-Architecture/Saas/19-GenxSolutions-Admin-Pricing-and-Offers.md) — Admin panel එකෙන් මිල, trials, discounts, bundles සහ add-ons වෙනස් කිරීම

## Service and billing decisions before launch

- [20 · Subscription Lifecycle](GenX-SaaS-Architecture/Saas/20-Subscription-Lifecycle-Architecture.md) — සේවා තත්ත්වය, ගෙවීම් සහ ප්‍රවේශය
- [21 · Product Data Isolation](GenX-SaaS-Architecture/Saas/21-Product-Data-Isolation-Architecture.md) — එකම සමාගමේ products අතර දත්ත වෙන් කිරීම
- [22 · User License Management](GenX-SaaS-Architecture/Saas/22-User-License-Management-Architecture.md) — පරිශීලක බලපත්‍ර ඉතිහාසය
- [23 · Billing Engine](GenX-SaaS-Architecture/Saas/23-Billing-Engine-Architecture.md) — මාසික බිල්පත් සහ නිවැරදි කිරීම්
- [24 · Payment and Financial Ledger](GenX-SaaS-Architecture/Saas/24-Payment-and-Financial-Ledger-Architecture.md) — ගෙවීම්, ආපසු ගෙවීම් සහ සැසඳීම
- [25 · Tax and Currency Management](GenX-SaaS-Architecture/Saas/25-Tax-and-Currency-Management-Architecture.md) — බදු, මුදල් වර්ග සහ ගිණුම් කාලසීමා
- [26 · Pricing Protection Rules](GenX-SaaS-Architecture/Saas/26-Pricing-Protection-Rules-Architecture.md) — වට්ටම් සහ මිල සීමා
- [27 · Product Provisioning Recovery](GenX-SaaS-Architecture/Saas/27-Product-Provisioning-Recovery-Architecture.md) — Product සක්‍රිය කිරීම අසාර්ථක වූ විට නැවත ක්‍රියාත්මක කිරීම
- [28 · Central Service Failure Management](GenX-SaaS-Architecture/Saas/28-Central-Service-Failure-Management-Architecture.md) — මධ්‍යම සේවාවක් බිඳවැටුණු විට ප්‍රවේශය
- [29 · Cloud Infrastructure](GenX-SaaS-Architecture/Saas/29-Cloud-Infrastructure-Architecture.md) — සේවා, දත්ත ගබඩා සහ ජාල සීමා

## Operations and growth

- [30 · Tenant Database Management](GenX-SaaS-Architecture/Saas/30-Tenant-Database-Management-Architecture.md) — සමාගම් දත්ත ගබඩා නඩත්තුව
- [31 · High Availability and Disaster Recovery](GenX-SaaS-Architecture/Saas/31-High-Availability-and-Disaster-Recovery-Architecture.md) — සේවා අඛණ්ඩතාව සහ ආපදා ප්‍රතිසාධනය
- [32 · Privileged Access Management](GenX-SaaS-Architecture/Saas/32-Privileged-Access-Management-Architecture.md) — තාවකාලික සහ හදිසි පරිපාලන ප්‍රවේශය
- [33 · Customer Data Lifecycle](GenX-SaaS-Architecture/Saas/33-Customer-Data-Lifecycle-Architecture.md) — දත්ත රඳවා තබාගැනීම, අපනයනය සහ මකාදැමීම
- [34 · Usage Metering Engine](GenX-SaaS-Architecture/Saas/34-Usage-Metering-Engine-Architecture.md) — භාවිතය මැනීම සහ අමතර ගාස්තු
- [35 · DevOps and Scalability](GenX-SaaS-Architecture/Saas/35-DevOps-and-Scalability-Architecture.md) — මෘදුකාංග නිකුතු සහ ධාරිතා පරීක්ෂණ

## Enterprise customers and assurance

- [36 · Enterprise Procurement](GenX-SaaS-Architecture/Saas/36-Enterprise-Procurement-Architecture.md) — ආයතනික මිලදී ගැනීම් සහ ගිවිසුම්
- [37 · Cost and Profit Management](GenX-SaaS-Architecture/Saas/37-Cost-and-Profit-Management-Architecture.md) — සමාගම සහ product අනුව පිරිවැය සහ ලාභය
- [38 · Developer Portal and Integrations](GenX-SaaS-Architecture/Saas/38-Developer-Portal-and-Integrations-Architecture.md) — පාරිභෝගික API සහ ඒකාබද්ධ සේවා
- [39 · Compliance and Trust Center](GenX-SaaS-Architecture/Saas/39-Compliance-and-Trust-Center-Architecture.md) — අනුකූලතා සාක්ෂි සහ පාරිභෝගික විශ්වාස මධ්‍යස්ථානය

## Important baseline differences

The demo holds company records in the browser. The proposed master directory and separate company databases are future work. The demo uses a sample manager for platform access. GenxSolutions staff identity separation is proposed. Manual and paid renewals currently handle manager dates differently. See files 04 and 05.

Keep all files in the same folder so relative links continue to work. Source paths in file 14 refer to the reviewed application and are not bundled here.

## Earlier review coverage

| Review | Implementation chapters | Verification in 16 |
|---|---|---|
| F1–F4 · Receipt scope, dispatched exposure, uncached quotes, adapter actions | 02, 24, 40–44, 46–49 | R801–R804 |
| W1–W3 · Registration, commercial editor, post-exit privacy | 03, 19, 41, 43, 45, 50 | R805–R807 |
| W4–W7 · Scheduled terms, metering, zero statements, line corrections | 20, 23, 34, 40, 42–43, 47–49 | R808–R811 |
| G1–G3 · Contract approval, two-month pilot and production evidence | 46, 51–53 | R812–R814 |

Use the v3 interface for new builds. The F and W identifiers here refer to the Revision 7 review only. Existing numbered scenarios retain their original meanings. Execute the chapter 53 checks before generating clients. A live rollout requires separate recorded evidence.
