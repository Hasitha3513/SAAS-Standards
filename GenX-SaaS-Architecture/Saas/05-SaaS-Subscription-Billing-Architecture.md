# 05 SaaS Subscription Billing Architecture

GenxSolutions වෙතින් සමාගම්වලට නිකුත් කරන subscription invoices සහ ගෙවීම්

[Index](00-Architecture-Index.md) · [Previous](04-SaaS-Subscription-Entitlements-Architecture.md) · [Next](06-SaaS-Identity-RBAC-ABAC-Architecture.md)

## Observed in billing.js and billing.jsx

An operator selects the company, start, end, due date and fee. The issue date comes from the demo clock. The invoice captures company name, contact, registration reference and plan. The generated reference follows `SUB-<company code>-<unique id>`.

- Start and end are inclusive. Start must be on or before end. Due must be today or later.
- A positive finite fee is rounded to two decimals. A target validator should also reject a fee that rounds to zero.
- Reject a new interval when an existing non-void invoice starts on or before the new end and ends on or after the new start.
- Only Issued can become Paid or Void. Either action records a close date. Paid extends company expiry to the later of the current expiry and invoice end.

**Observed discrepancy** · Payment updates company expiry only. Manual renewal also updates the managers. A paid company may still have an expired manager. The browser action records a demo state and provides no bank confirmation.

## Worked example

An issued invoice covers 1–31 January 2027. An invoice starting 31 January conflicts. One starting 1 February does not. Voiding the first permits replacement. After payment, repeating the close action must leave the original close date and coverage intact.

## Proposed finance process

| Action | Responsible party | Evidence |
|---|---|---|
| Prepare | Billing officer | Contract line, currency, service dates, plan version and exact total |
| Issue | Authorized finance user | Unique number, frozen issuer and recipient details, delivery status |
| Reconcile | Reviewer | External receipt reference, payer, amount, currency, date |
| Confirm | Finance approver | Matched receipt and actor ID |
| Void before payment | Independent approver | Reason and link to replacement when applicable |

Use one coverage calculation for manual and paid renewals. Apply the manager rule in file 04 only when contracted coverage changes. Serialize conflicting invoice creation for the same subscription. Use a unique settlement reference to prevent duplicate extension. Apply verified short and excess payments under the approved allocation policy. Route unmatched or ambiguous receipts to review. A paid document receives a linked correction when required.

## Reports

Show issued balance by currency, overdue balance, receipts awaiting matching, void history and coverage discrepancies. Overdue means positive collectible balance after the due date, including partially paid lines and excluding protected disputed amounts. Group by currency before summing. Keep payment confirmation distinct from message delivery.

## Enterprise requirements · Settlement integrity

**Proposed GenxSolutions control E05** · Finance lead · [Reference register](17-Enterprise-Standards.md) · R09, R16, R24

Prefer hosted payment collection. Document the payment data flow and confirm PCI scope with the payment partner. Keep raw card details out of GenxSolutions logs and records. Authenticate callbacks, match currency and amount, and deduplicate settlement references across retries.

**Acceptance E05** — Submit an invalid callback, a currency mismatch and a repeated valid receipt. For a fully paid eligible prepaid order, extend only the purchased interval once. For monthly arrears allocate once with unchanged coverage dates. Route mismatches to review.

**Evidence to retain** — Redacted reconciliation, provider scope record and event IDs. Record the build, date, scope, reviewer and outcome. Redact sensitive values.

## Monthly subscriptions · [Monthly pricing and add-ons](18-Monthly-User-Billing-and-Addons.md)

For monthly arrears, replace manual fee entry with the chapter 18 calculation. Allow several product and add-on lines for the same dates. Enforce duplicate prevention per charge source and period. For arrears, a receipt settles allocated debt and triggers an access review. The earlier extension rules apply only to prepaid coverage.

## Configurable offers · [Admin pricing and offers](19-GenxSolutions-Admin-Pricing-and-Offers.md)

Use chapter 19 offers with chapter 42 calculation precedence and rounding. Retain a per-line breakdown of list amount, included quantities, annual basis, discounts, net, taxes and credits. Deduplicate annual orders and omit prepaid seats from monthly invoices. Consolidate compatible monthly product and usage lines per company and currency.

## Revision 9 · Design decisions

Separate invoice finalization, allocation and service access. An invoice can be partially settled, disputed or adjusted. Preserve the issued document. The demo's Issued, Paid and Void model describes only the baseline. For monthly arrears reconcile receipts to outstanding amounts without extending a prepaid period.

[23 Billing Engine](23-Billing-Engine-Architecture.md) · [24 Payment and Financial Ledger](24-Payment-and-Financial-Ledger-Architecture.md) · [25 Tax and Currency Management](25-Tax-and-Currency-Management-Architecture.md) · [26 Pricing Protection Rules](26-Pricing-Protection-Rules-Architecture.md)

## Settlement decision

Only an eligible prepaid interval extends service. Monthly confirmation records cash and changes the balance through allocations. The payment provider never directly changes membership dates. A partial receipt can leave a collectible overdue amount. Apply the approved tax version across preview and posting.

Related implementation chapters — [23](23-Billing-Engine-Architecture.md), [24](24-Payment-and-Financial-Ledger-Architecture.md), [42 · Billing Calculation and Payment States](42-Billing-Calculation-and-Payment-States.md)

## Revision 9 · Implementation rules

Expose applied, protected disputed and overdue amounts independently. Account credit belongs to the authorized billing group. Offer one-time checkout without a recurring mandate. Receipt confirmation never bypasses adjustment approval.

[47 · Payment Concurrency and Reconciliation](47-Payment-Concurrency-and-Reconciliation.md) · [52 · Financial Test Dataset](52-Financial-Test-Dataset.md)

## Monthly billing outcome

Show each group’s close as pending, positive invoice or zero statement. Reconcile posted gross, applied receipts, protected disputes, outstanding, cancellable holds and dispatched exposure separately. Limit electronic payment to availableMinor on the selected invoice. Manual instructions are informational and create no reservation. Recheck inside the collection lock.

## Presenting an uncertain debit

Display gross, outstanding, collectible and electronic availability per invoice. If collectionBlock is UNKNOWN_ATTEMPT, leave the debt unchanged and disable electronic checkout. Show the pending provider check and warn against sending another transfer. Keep bank instructions accessible without a payment prompt. Hold conflicting deposits for reconciliation under chapter 47. Keep verified bank evidence and other invoice balances independent.
