# 24 Payment and Financial Ledger

ගෙවීම්, ආපසු ගෙවීම් සහ සැසඳීම

[Index](00-Architecture-Index.md) · [Previous](23-Billing-Engine-Architecture.md) · [Next](25-Tax-and-Currency-Management-Architecture.md)

**Revision 9 · Proposed design** · Owner — Finance lead · Related chapters — [05](05-SaaS-Subscription-Billing-Architecture.md), [10](10-GenX-Support-Recovery-Architecture.md), [20](20-Subscription-Lifecycle-Architecture.md), [23](23-Billing-Engine-Architecture.md), [25](25-Tax-and-Currency-Management-Architecture.md)

Maintain an append-only operational subledger per tenant and currency. Link payment intent, attempt, provider reference, receipt, invoice allocation, credit balance, refund, dispute, reversal, fee and payout. Store amounts in currency minor units. Corrections reference the preceding entry. Reconcile exports to the accounting system.

## Collection

Offer approved manual and automated methods. Validate billing authority, amount and available balance before dispatch. Only automated collection requires an active recurring mandate. One-time checkout requires single-use authorization. On timeout mark outcome unknown. Query the provider or reconcile its statement before initiating another debit. Deduplicate authenticated events by provider account and event ID and enforce one receipt per settlement reference even across different events. Route conflicting status updates to finance.

## Allocation and reversal

Apply explicit remittance instructions first. Otherwise allocate to oldest undisputed due line, breaking ties by invoice then line ID within the verified tenant, billing group and currency. Leave excess as unapplied credit until authorized allocation or refund. Never transfer it across companies automatically.

A 12,000 receipt against 10,000 due leaves 2,000 credit. A 300 processor fee means an expected 11,700 payout before other adjustments. The customer's receipt remains 12,000. Match statement gross less refunds, reversals and fees to net payout and flag discrepancies.

Freeze disputed amounts against repeat collection. Require independent approval for refunds and verify remaining refundable balance including pending returns. A confirmed chargeback reverses only affected allocations. Keep refund and dispute references together to avoid returning the same funds twice. Recompute access under chapter 20.

## Receipt decision table

Unattributed cash enters suspense. Only matched funds enter group unapplied credit. Auto-allocate short or excess receipts only under approved matching rules for an unambiguous payer, target and currency. Otherwise hold for independent review. Confirming a receipt alone never marks an invoice paid. Recalculate each affected line after allocation or reversal. Store evidence separately from customer balances.

Related implementation chapters — [37](37-Cost-and-Profit-Management-Architecture.md), [40 · Database ERD and Data Dictionary](40-Database-ERD-and-Data-Dictionary.md), [42 · Billing Calculation and Payment States](42-Billing-Calculation-and-Payment-States.md)

## Revision 9 · Implementation rules

Lock the collectible invoice balance across all payment intents, then track attempts within each intent. Mark ambiguous outcomes UNKNOWN. Bank reconciliation may recognize external receipts independently. Never use a second attempt as evidence that the first failed.

[47 · Payment Concurrency and Reconciliation](47-Payment-Concurrency-and-Reconciliation.md) · [52 · Financial Test Dataset](52-Financial-Test-Dataset.md)

## Acceptance checks

| ID | Exercise | Expected evidence |
|---|---|---|
| V24A | Receive late success twice after a timeout | One debit recognized, one receipt and no automatic second attempt |
| V24B | Reverse a Product B payment while Link remains settled | Only B enters review. Cash, credit and fee totals reconcile |

## Attribution control

Require verified tenant, group and currency before applying funds. Place unresolved cash in restricted suspense, excluded from every payer view. Apply chapter 47 for late settlements, competing receipts and approved reassignment. A confirmed bank credit does not prove the identity of a group.

## Partial timeout

An UNKNOWN attempt for even part of an invoice blocks every new electronic reservation and dispatch on that invoice. Cancel unsent competing holds. Continue processing verified bank evidence under chapter 47. A different invoice remains payable subject to its own grants and holds.
