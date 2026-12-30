# 07 GenxSolutions Company Management Architecture

GenxSolutions සමාගමේම profile, සේවා, කණ්ඩායම් සහ පාලන තිර

[Index](00-Architecture-Index.md) · [Previous](06-SaaS-Identity-RBAC-ABAC-Architecture.md) · [Next](08-GenX-Staff-Approvals-Architecture.md)

## Proposed provider workspace

GenxSolutions is the issuing and operating company. GenX Link is a service it offers. Customer companies appear in the Accounts directory. Editing a customer profile must leave GenxSolutions's own registration, logo and payment instructions unchanged. A complete internal company workspace was not verified in the demo.

| Screen | Main information | Actions and controls |
|---|---|---|
| Company home | Pending approvals, onboarding failures, renewals, outstanding invoices, urgent cases | Filter by service, team and period. Open the contributing records |
| GenxSolutions profile | Legal and display names, registration reference, address, public contacts, timezone, base currency | Save draft, compare versions, submit and publish |
| Branding | Logo, display name, sender identity, invoice footer, support contacts | Preview email and invoice separately, approve a revision |
| Products and services | Product code, owner team, availability, support policy, plan versions | Create draft, publish, retire from new sales |
| People | Departments, managers, staff assignments and active access | Invite, transfer, revoke, review |
| Accounts | Customer name, assigned manager, contract, company code and case status | Follow onboarding, open account timeline, schedule review |
| Finance | Subscription invoices, collections, reconciliation exceptions | Issue, review, confirm and export within grant |
| Governance | Approvals, policy history, audit records | Review changes and evidence |

## Provider profile changes

The company secretary or delegated administrator prepares a revision. Finance reviews changes to issuer or payment details. Require independent approval before publishing those fields. Store effective date, revision, approver and reason. Generate a new invoice from the effective issuer revision. Reopening an older invoice shows its original details.

## Product ownership

A service has a stable product ID and one accountable team. Each published plan references that product and its own version. Retiring an offer removes it from new quotes. Existing agreements keep the contracted terms until a recorded migration or renewal.

## Navigation and permissions

Open the current employee's authorized queue first. Show the active GenxSolutions staff identity and team in the header. A selected customer is a record under review. Opening that record must never switch the employee into the customer's identity. Keep unassigned actions unavailable at both screen and command level.

## Enterprise requirements · Supplier accountability

**Proposed GenxSolutions control E07** · GenxSolutions management · [Reference register](17-Enterprise-Standards.md) · R01, R02, R08, R09

Maintain a supplier register with data categories, regions, owner, subcontractors, incident contacts, exit arrangements and review dates. Define which controls GenxSolutions, the host and customers operate. Require approval before a supplier receives production data.

**Acceptance E07** — Trace one new supplier from assessment to authorization. Verify a pending supplier receives no live records.

**Evidence to retain** — Supplier review, responsibility matrix and approval. Record the build, date, scope, reviewer and outcome. Redact sensitive values.

## Monthly subscriptions · [Monthly pricing and add-ons](18-Monthly-User-Billing-and-Addons.md)

Maintain product-specific monthly rates, included capacity and optional add-on prices with effective dates, currencies and approval history. Show the provider as GenxSolutions. Confirm registered issuer details before issuing live invoices.

## Configurable offers · [Admin pricing and offers](19-GenxSolutions-Admin-Pricing-and-Offers.md)

Add Products & Billing to the GenxSolutions workspace. Give staff a live catalogue, draft editor, approval inbox, scheduled releases and invoice simulator. Use chapter 19 as the field list for every pricing page. Supported settings take effect through publication without a software release.

## Revision 9 · Design decisions

Add permission-scoped views for purchase orders, unit costs, incident status and approved assurance material. Separate internal cost data from customer quotes. Route price exceptions to finance and evidence publication to independent review.

[29 Cloud Infrastructure](29-Cloud-Infrastructure-Architecture.md) · [36 Enterprise Procurement](36-Enterprise-Procurement-Architecture.md) · [37 Cost and Profit Management](37-Cost-and-Profit-Management-Architecture.md) · [39 Compliance and Trust Center](39-Compliance-and-Trust-Center-Architecture.md)

## Catalogue publishing

A new product registration must declare owner, allowed regions, access actions, lifecycle handlers, event version, metering units and escalation contact. Refuse live publication without a validated price policy and a staged onboarding result. Use a separately versioned issuer record for each posted invoice.

Related implementation chapters — [40 · Database ERD and Data Dictionary](40-Database-ERD-and-Data-Dictionary.md), [41 · Role and Permission Matrix](41-Role-and-Permission-Matrix.md), [43 · API Contracts and End-to-End Testing](43-API-Contracts-and-End-to-End-Testing.md)

## Revision 9 · Implementation rules

Validate the product owner, supported regions, action list, handlers, API major and meter versions before publication. Simulate company-only offers independently of product seat pricing. Require an approved production manifest before live use.

[44 · Standard Product Integration Contract](44-Standard-Product-Integration-Contract.md) · [51 · Infrastructure and Deployment](51-Infrastructure-and-Deployment.md)

## Provider settlement settings

Store provider account ownership and settlement currency by issuer version. A shared bank account cannot identify a payer group. Preview the affected subscriptions before rotating a provider mapping. Preserve old mappings for late callbacks and require finance review for ambiguity.

## Company configuration boundary

Separate provider settlement accounts from tenant payer appointments. The company setup page may display enrollment readiness and masked contact status. A provider profile edit cannot appoint a payer, change a customer’s spending ceiling or authorize a debit.
