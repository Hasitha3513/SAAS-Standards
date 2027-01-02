# 01 SaaS System Architecture

SaaS සේවාව සහ GenxSolutions අභ්‍යන්තර පාලනය අතර සීමාව

[Index](00-Architecture-Index.md) · [Next](02-SaaS-Tenant-Directory-Architecture.md)

## Two responsibilities

**Observed** · GenX Link has a Companies view at `?portal=companies`. It manages registrations, plan information, access state, renewals and subscription invoices in the browser. A sample company manager acts as the operator. This is a prototype shortcut.

**Proposed** · GenxSolutions is the service provider. A customer company is a tenant. A GenxSolutions employee can manage a subscription without becoming a member of that company. The two workspaces may share a visual design and identifiers. Each has its own actions and authorization checks.

```mermaid
flowchart TD
  G[GenxSolutions staff] --> W[GenxSolutions company workspace]
  W --> C[Accounts and contracts]
  W --> P[Platform administration]
  C -->|Approved enrollment line| P
  P --> D[(Master directory)]
  P --> B[Subscription billing]
  U[Company member] --> L[Sign-in service]
  L -->|Resolve company| D
  L --> R[Verified tenant route]
  R --> A[(Company A database)]
  R --> H[(Company B database)]
```

## Ownership

| Decision | Authoritative owner | Other areas may |
|---|---|---|
| Who employs the operator | GenxSolutions staff directory | Read current grants |
| Which customer signed | GenxSolutions account and contract team | Reference signed agreement and approved line |
| Which company code routes where | Platform directory | Request a resolution |
| Which service and limits apply | Subscription service | Read effective entitlement version |
| Whether payment was confirmed | Provider billing | Consume a settlement event |
| Which member can enter | Company identity plus platform access gate | Request a scoped decision |

The route selects exactly one database per company session. Platform reports use provider records only. A support case references the company ID and a reported problem.

## Example handoff

Sales records a signed agreement for an illustrative company HMTP. Operations reserves HMTP and provisions its route. Its owner appoints a verified payer. After offer acceptance, activation and the first monthly close, finance issues the subscription invoice. The account manager can see the renewal date and the open support case. None of these actions grants the account manager a company session.

## Delivery boundary

These documents describe a frontend baseline and a future server design. No database, payment connector, live notification service or deployment is created by this package.

## Enterprise requirements · Governance

**Proposed GenxSolutions control E01** · Security lead · [Reference register](17-Enterprise-Standards.md) · R01, R07, R08, R09

Define the service boundary, assets, customer responsibilities and data flows. Record risks, treatment owners, residual risk approvals and expiry dates. Review after material changes and schedule recurring management reviews and independent checks.

**Acceptance E01** — Sample a production risk and an expired exception. Verify the control has evidence and the expired exception cannot authorize release.

**Evidence to retain** — Risk register, review minutes and exception history. Record the build, date, scope, reviewer and outcome. Redact sensitive values.

## Monthly subscriptions · [Monthly pricing and add-ons](18-Monthly-User-Billing-and-Addons.md)

GenxSolutions operates a shared product catalogue and billing service. GenX Link is one product. Each product serves many companies and each company may subscribe to several products. The product and tenant together define the subscription scope.

## Configurable offers · [Admin pricing and offers](19-GenxSolutions-Admin-Pricing-and-Offers.md)

One GenxSolutions catalogue serves every product. The quote service resolves versioned offers for a tenant. The portal, subscription service and monthly close share the same calculation. Each customer sees only permitted offers and its own amounts.

## Revision 9 · Design decisions

Separate GenxSolutions administration, customer self-service, shared services and product applications. Resolve identity once per request and grant each module only the records it owns. Keep provider reporting independent of customer business databases.

[21 Product Data Isolation](21-Product-Data-Isolation-Architecture.md) · [29 Cloud Infrastructure](29-Cloud-Infrastructure-Architecture.md) · [38 Developer Portal and Integrations](38-Developer-Portal-and-Integrations-Architecture.md)

## New product boundary

GenxSolutions owns authentication, subscriptions, entitlements, catalogue, metering and billing. A product owns its domain data, workload and action vocabulary. Register the product before deployment, prove isolation with two customers and expose only approved projections. Reuse shared contracts across every future application.

Related implementation chapters — [40 · Database ERD and Data Dictionary](40-Database-ERD-and-Data-Dictionary.md), [41 · Role and Permission Matrix](41-Role-and-Permission-Matrix.md), [43 · API Contracts and End-to-End Testing](43-API-Contracts-and-End-to-End-Testing.md)

## Revision 9 · Implementation rules

Every new product publishes one reviewed manifest and adapter. Shared services own prices, grants, collections and ledger. Product access requires the current platform decision and the product’s narrower domain grant.

[44 · Standard Product Integration Contract](44-Standard-Product-Integration-Contract.md) · [51 · Infrastructure and Deployment](51-Infrastructure-and-Deployment.md)

## Shared ownership at checkout

The directory owns the company reservation. Commerce owns quotes, consent references and scheduled orders. Finance alone owns settlement attribution and corrections. Product adapters consume grants and report usage. Carry tenant, product where applicable, billing group for money, and correlation ID across each handoff. Retry by the original business key after a crash.

## First working system

Implement the reusable directory, enrollment, identity and payer appointment before checkout. Prove one product from accepted terms to the first payment using the chapter 52 pilot. Add the second adapter without changing the directory or ledger. Keep initial invitations independent of commercial orders.

## From a SaaS idea to a running product

The shared platform answers who can use a product, when they can use it and what the company owes. Each product team defines what the user can accomplish inside the product. Use this mind map with the product owner. Mark every leaf as shared, product-owned or out of scope with a reason.

```mermaid
mindmap
  root((GenxSolutions SaaS))
    Customer outcomes
      Actors and goals
      Workflows and exceptions
      Reports and success measures
    Shared platform
      Company and verified route
      Identity and role appointment
      Catalogue and consent
      Seats and entitlements
      Monthly close and payment
    Product domain
      Business objects and states
      Decisions and algorithms
      Commands and data ownership
      External integrations
    Delivery
      Supported stack and migrations
      Tenant isolation and retention
      Tests and observability
      Recovery and rollback
```

### End-to-end lifecycle

```mermaid
flowchart TD
  A[Publish reviewed product and price] --> B[Approve enrollment and verify route]
  B --> C[Invite owner and admin]
  C --> D[Owner appoints verified payer]
  D --> E[Preview and accept terms]
  E --> F{Ready and required prepayment cleared?}
  F -->|No| H[Wait or cancel under chapter 42]
  F -->|Yes| G[Activate effective grant and eligible seats]
  G --> I[Execute authorized product use cases]
  I --> J[Close each group and currency]
  J --> K{Positive charge?}
  K -->|No| L[Issue zero statement]
  K -->|Yes| M[Issue invoice]
  M --> N{Collection outcome}
  N -->|Unknown| O[Block electronic debit and reconcile]
  O -->|Verified outcome| N
  N -->|Confirmed| P[Allocate matched funds]
  N -->|Failed| Q[Apply approved recovery rules]
  L --> R[Renew, change or exit]
  P --> R
  Q --> R
  R -->|Renew| G
  R -->|Change| E
  R -->|Exit| S[Revoke access, final close and retention review]
```

This is the monthly path. Prepaid orders use chapter 42. A successful product operation never proves a subscription payment. For a product-level walkthrough use [44 · Product design and integration](44-Standard-Product-Integration-Contract.md).
