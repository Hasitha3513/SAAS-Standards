# 23 Billing Engine

මාසික බිල්පත් සහ නිවැරදි කිරීම්

[Index](00-Architecture-Index.md) · [Previous](22-User-License-Management-Architecture.md) · [Next](24-Payment-and-Financial-Ledger-Architecture.md)

**Revision 9 · Proposed design** · Owner — Billing lead · Related chapters — [05](05-SaaS-Subscription-Billing-Architecture.md), [13](13-Shared-Data-Integration-Architecture.md), [18](18-Monthly-User-Billing-and-Addons.md), [24](24-Payment-and-Financial-Ledger-Architecture.md), [25](25-Tax-and-Currency-Management-Architecture.md), [26](26-Pricing-Protection-Rules-Architecture.md), [34](34-Usage-Metering-Engine-Architecture.md)

Create a regular close key from tenant, agreement group, currency and local calendar month. A retry reuses that key even if a new price was published. Use separate keys for prepaid order lines and corrections to posted documents.

## Close procedure

1. Preview continuously with the same calculator used for finalization. At local month end freeze the period as a half-open interval ending at the next month boundary. Record timezone, contract revisions, source checkpoints and input digest.
2. Gather eligible person-days, recurring extras, accepted services and deduplicated usage. Remove trial and annual prepaid base days. Stop on missing prices, incomplete sources or unresolved duplicate assignments.
3. Apply allowances and discounts, then run the versioned chapter 42 policy at its configured rounding stage. Verify that line totals and credits reconcile. Preserve full precision through intermediate calculations.
4. Lock the close key. Atomically save the frozen invoice, stable line IDs, source links and pending delivery event. A concurrent close returns the existing result. Resume failed delivery without rerunning calculation.
5. After posting, lock the period against ordinary edits. Record late events as linked debit or credit proposals with original service dates and independent review. Carry zero-charge statements separately from payable invoices.

## Operations

Show pending, blocked, finalized and delivery-failed runs by company. Compare current versus prior quantities and amounts before approval. Never infer a successful charge from a sent invoice. Payment state belongs to the ledger.

## Close integrity

A company-wide batch lists child runs. Lock each complete key independently. Do not include worker or calculation version in uniqueness. Treat an unresolved chargeable reservation as incomplete until resolved or explicitly deferred by chapter 34. Record a deferred item once and reconcile it after close.

Related implementation chapters — [25](25-Tax-and-Currency-Management-Architecture.md), [40 · Database ERD and Data Dictionary](40-Database-ERD-and-Data-Dictionary.md), [42 · Billing Calculation and Payment States](42-Billing-Calculation-and-Payment-States.md)

## Revision 9 · Implementation rules

Close eligible orders even where the group has no base subscriptions. Freeze the offer version and occurrence ID for each completed service. A late debit or credit starts as a separate unapproved adjustment. An invoice can never be edited via the support workflow.

[47 · Payment Concurrency and Reconciliation](47-Payment-Concurrency-and-Reconciliation.md) · [52 · Financial Test Dataset](52-Financial-Test-Dataset.md)

## Acceptance checks

| ID | Exercise | Expected evidence |
|---|---|---|
| V23A | Run two April closes for one group and currency while publishing a May rate | One April invoice at the accepted April rates |
| V23B | Receive late SMS usage after finalization | Original invoice stays frozen and a single linked adjustment is proposed |

## Idempotent close

Lock the run key, persist exactly one finalized result kind and resource reference in the posting transaction. For zero gross write the chapter 42 statement without invoice numbering, collection intent, receivable or coupon invoice use. Return that same result on every retry. Use the original service interval for later corrections.

## Close result contract

Write the finalized run, typed reference and notification in the posting transaction. The job projection copies the same kind and ID after commit. A replay reuses the run outcome. Require balanceRevision for each posted invoice line and omit mutable correction state from immutable statement history.
