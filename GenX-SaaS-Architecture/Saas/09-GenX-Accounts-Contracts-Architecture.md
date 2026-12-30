# 09 GenxSolutions Accounts Contracts Architecture

Customer accounts, ගිවිසුම් සහ renewal follow-up ක්‍රියාවලිය

[Index](00-Architecture-Index.md) · [Previous](08-GenX-Staff-Approvals-Architecture.md) · [Next](10-GenX-Support-Recovery-Architecture.md)

## Proposed customer lifecycle

A lead captures the organization, contact, source, interested product, assignee and next action. After qualification, match the organization to an existing account or create one. Retain the lead reference to avoid duplicate registration.

| Stage | Required evidence | Next owner |
|---|---|---|
| Qualified | Confirmed contact and service need | Account manager |
| Quoted | Offer version, currency, price, validity, service period | Commercial reviewer |
| Accepted | Signed version and authorized customer contact | Operations |
| Provisioning | Reservation or existing tenant ID | Platform operator |
| Live | Ready service and acknowledged onboarding | Customer success |
| Renewal review | Current terms, usage summary and next decision | Account manager |
| Closed | End reason, unresolved balance and handover owner | Finance and operations |

## Account detail

Use one account header with registration reference, customer contacts, relationship owner and status. Tabs contain agreements, connected companies, subscriptions, invoice references, open cases and a dated activity timeline. Show only fields allowed to the staff role. Never place member passwords or database credentials on an account.

One commercial account may pay for several companies under an approved agreement. Map each contract line to one company and one product. Require explicit approval before linking another company to the same payer. Shared billing does not merge access.

## Renewal worklist

Configurable reminders may begin 30, 14 and 7 days before expiry. These are suggested defaults. Create a single task per subscription, expiry and milestone. Recalculate pending reminders when coverage changes. Flag suspended companies for review instead of auto-resuming.

## Exceptions

An unsigned quote creates no entitlement. If an agreement is amended after onboarding, create a new effective version. Retain old invoices and record the change reason. Close a lost opportunity with a reason. Closing an account does not delete records or settle outstanding fees.

## Enterprise requirements · Contract obligations

**Proposed GenxSolutions control E09** · Commercial lead · [Reference register](17-Enterprise-Standards.md) · R04, R06, R25, R26

Record approved service levels, measurement window, exclusions, support hours, privacy roles, transfer terms, incident notice obligations, export format and exit deadlines on each agreement version. Route exceptions to legal and operations review before activation.

**Acceptance E09** — Amend one customer’s terms. Confirm old evidence remains available and the new deadlines apply only to the correct agreement and effective date.

**Evidence to retain** — Versioned agreement and obligations register. Record the build, date, scope, reviewer and outcome. Redact sensitive values.

## Monthly subscriptions · [Monthly pricing and add-ons](18-Monthly-User-Billing-and-Addons.md)

Record billing contact, payer, currency, per-product rates, monthly close, add-on consent, payment authorization and cancellation dates. Give the customer a charge preview before agreement.

## Configurable offers · [Admin pricing and offers](19-GenxSolutions-Admin-Pricing-and-Offers.md)

Bind the accepted quote to the agreement with catalogue revision, product components, trial dates, annual commitment, price protection, coupon duration, renewal policy and cancellation terms. Keep acceptance of commercial terms separate from automatic collection consent.

## Revision 9 · Design decisions

Link each agreement line to service term, order authority, payer, exit terms and notice schedule. Check procurement headroom before expanding a commitment. An expired order requires review independently of existing paid access.

[20 Subscription Lifecycle](20-Subscription-Lifecycle-Architecture.md) · [33 Customer Data Lifecycle](33-Customer-Data-Lifecycle-Architecture.md) · [36 Enterprise Procurement](36-Enterprise-Procurement-Architecture.md)

## Change agreement

Record timezone, billing group, provider-approved currency, term anchor, proration mode and separately accepted renewal and payment mandates. A change becomes effective at a recorded boundary, with prior and replacement agreement IDs. Do not alter an already posted period.

Related implementation chapters — [20](20-Subscription-Lifecycle-Architecture.md), [36](36-Enterprise-Procurement-Architecture.md), [42 · Billing Calculation and Payment States](42-Billing-Calculation-and-Payment-States.md)

## Revision 9 · Implementation rules

Bind each purchase to one authorized group and currency. Support-only agreements require no subscription. Record acceptance for each service and keep consent for auto-collection independent. Release unused PO capacity when the corresponding order is cancelled.

[47 · Payment Concurrency and Reconciliation](47-Payment-Concurrency-and-Reconciliation.md) · [49 · Commercial Transaction Concurrency](49-Commercial-Transaction-Concurrency.md)

## Agreement setup

The account manager selects the pending tenant, payer, currency, calendar and terms. Create the group before the agreement. Attach the signed evidence, required products and versioned offers to its lines. A commercial reviewer verifies signer authority and releases one approved line ID per registration. Reuse the group only for compatible terms.

## First authorized payer

Before checkout validate the appointed payer against the signed billing group, contract currency and ceiling. An expired or revoked appointment cannot give new consent. Preserve issued terms and historical evidence during reassignment. Recheck authority for any queued financial action.
