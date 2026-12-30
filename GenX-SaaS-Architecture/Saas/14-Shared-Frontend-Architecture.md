# 14 Shared Frontend Architecture

දැනට තිබෙන frontend එකේ files සහ ඉදිරියට වෙන් කළ යුතු screens

[Index](00-Architecture-Index.md) · [Previous](13-Shared-Data-Integration-Architecture.md) · [Next](15-Shared-Continuity-Architecture.md)

## Observed source map at 523e11d

| File | Reference responsibility |
|---|---|
| `app.jsx` | Companies page, operator navigation, metrics and access controls |
| `src/platform/Registration.tsx` | Company registration interface |
| `src/ecosystem/model.ts` | Templates, classification, channel validation and capacity defaults |
| `src/identity/login.ts` and `src/identity/Access.tsx` | Qualified username, eligibility and account access |
| `billing.js` and `billing.jsx` | Subscription document rules and operator interface |
| `store.js` | Browser state and revision checks |
| `src/experience/Controls.tsx` | User experience settings |
| `tests/bill.cjs` and `tests/foundation.test.ts` | Existing test references for further review |

React and Vite combine TypeScript and JSX. Registration uses form validation. The demo stores the company collection, current selection, user and revision in browser storage under `genex.commerce.v2`. Local preferences use a separate company-scoped store. Revision checks help detect stale browser edits. These mechanisms do not implement separate company databases.

## Proposed frontend structure

| Area | Screens | Data dependency |
|---|---|---|
| GenxSolutions company | Home, profile, staff, approvals, catalogue | Provider identity and scoped grants |
| Accounts | Leads, account detail, agreements, renewal tasks | Assigned portfolio |
| SaaS administration | Directory, registration, provisioning, access, plans | Master directory view |
| Provider billing | Invoice list, issue form, receipt review, exceptions | Billing projection |
| Support and audit | Cases, notifications, evidence, reports | Authorized event summaries |

Separate screens from domain rules and persistence adapters. Use one interface for browser fixtures and a future server implementation. Keep the existing prototype usable while backend development is on hold.

## Screen behavior

Preserve filters and page number on return from detail. Use a stable ID in navigation and check permissions again on direct entry. Render loading, empty, forbidden, stale and failed states distinctly. Prevent repeated submits while an action is pending. For a conflict, reload the current version and show the changed fields before resubmission.

Scope cached results by staff identity, scope, product and selected company. Clear sensitive state on sign-out or scope change. Keyboard users must be able to review confirmation dialogs and return to the triggering control. Provide tabular equivalents for charts.

## Enterprise requirements · Release quality

**Proposed GenxSolutions control E14** · Engineering lead · [Reference register](17-Enterprise-Standards.md) · R15, R17, R18, R19, R22

Target WCAG 2.2 AA for full user journeys. Include keyboard, focus, zoom, contrast, form errors and accessible authentication. Review threats and code changes, scan dependencies and secrets, generate an SPDX component inventory and verify build provenance before deployment. Keep credentials out of persistent browser storage.

**Acceptance E14** — Complete sign-in and billing with keyboard and screen reader. Test a build with mismatched provenance and confirm deployment stops. Track issues through retest.

**Evidence to retain** — Accessibility review, build digest, inventory and scan decisions. Record the build, date, scope, reviewer and outcome. Redact sensitive values.

## Monthly subscriptions · [Monthly pricing and add-ons](18-Monthly-User-Billing-and-Addons.md)

Provide a customer billing page with product tabs, paid user list, projected invoice, consent history, add-on quantities, spending limits and invoice downloads. Show this month’s change and next full month’s cost before confirmation. GenxSolutions finance gets a separate reconciliation view.

## Configurable offers · [Admin pricing and offers](19-GenxSolutions-Admin-Pricing-and-Offers.md)

Build separate staff catalogue and customer checkout routes. Provide keyboard-accessible tier and bundle editors, inline conflicts, old/new invoice comparisons, approval history and effective-date scheduling. A stale quote returns the revised total for explicit confirmation. Changing a price in the browser cannot alter a server quote.

## Revision 9 · Design decisions

Provide customer views for order balances, consent, license history and authorized assurance downloads. Separate diagnostic and developer sessions. In the price editor show both sides of every threshold, policy warnings and the approving reviewer before publication.

[26 Pricing Protection Rules](26-Pricing-Protection-Rules-Architecture.md) · [32 Privileged Access Management](32-Privileged-Access-Management-Architecture.md) · [36 Enterprise Procurement](36-Enterprise-Procurement-Architecture.md) · [38 Developer Portal and Integrations](38-Developer-Portal-and-Integrations-Architecture.md) · [39 Compliance and Trust Center](39-Compliance-and-Trust-Center-Architecture.md)

## UI contract

Show separate customer portal and product navigation. A hold dialog requires an explicit target and lists surviving restrictions. Display monthly user-day cost beside the concurrent seat limit. Payment screens show cash received, applied, disputed, unapplied and overdue separately. For a 409 reload the changed terms and ask for renewed acceptance. Retain the original request key only for an identical retry.

Related implementation chapters — [41 · Role and Permission Matrix](41-Role-and-Permission-Matrix.md), [42 · Billing Calculation and Payment States](42-Billing-Calculation-and-Payment-States.md), [43 · API Contracts and End-to-End Testing](43-API-Contracts-and-End-to-End-Testing.md)

## Revision 9 · Implementation rules

Select a purchase kind before displaying product or seat inputs. For standalone extras hide both. Display payment method, consent scope, credit, overdue and next recurring amount. Poll an immutable jobId. Fetch the final resource via resourceId after a second authorization check. Use the distinct buyer order status for delegated readers.

[43](43-API-Contracts-and-End-to-End-Testing.md) · [47 · Payment Concurrency and Reconciliation](47-Payment-Concurrency-and-Reconciliation.md)

## Portal and editor behavior

Use chapter 19 for the admin editor. Invalidate the displayed preview on every item, quantity, group, term or coupon edit. Discard late responses from older requests. Show scheduled local start, readiness deadline and cancellation outcome separately. List zero statements by group and period with no pay button. Display effective availability after checking UNKNOWN, holds and exposure.

## Required client states

Present owner and administrator invite progress before any purchase. Offer a group-specific payer appointment with verified identity, role, ceiling and expiry. Disable self-selection. Render UNKNOWN_ATTEMPT on the affected invoice only. Disable electronic payment and warn against a second transfer. Keep bank details informational. Handle an immediate 409 and a later FAILED job with the same errorCode by refreshing the invoice without resubmitting. Continue polling an accepted job under its original job ID until terminal. Use resultKind to navigate to the invoice or zero statement. On stale correction refresh the line and require a fresh review.
