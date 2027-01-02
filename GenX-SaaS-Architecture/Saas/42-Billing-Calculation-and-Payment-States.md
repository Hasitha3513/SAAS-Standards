# 42 Billing Calculation and Payment States

**GenxSolutions · Revision 9** · [Index](00-Architecture-Index.md) · [Previous](41-Role-and-Permission-Matrix.md) · [Next](43-API-Contracts-and-End-to-End-Testing.md)

**Canonical billing rules** — The same versioned calculation is used by the admin simulator, tenant quote, close worker, correction and reconciliation. These rules resolve F1–F3 and D3–D5, D7. Record the accepted contract, calculation version, local calendar, input digest and tax policy on every document. A posted document is immutable.

## F1 · Close identity

The parent batch is optional. A close is exactly (tenant_id, billing_group_id, currency, period_start_local). A group fixes its timezone and authorized payer. An incompatible term or timezone needs a distinct group. Use the first calendar day of the local month. No rate version, worker ID or retry timestamp belongs in this key. Keep one finalized result per key, one invoice for a positive amount or one zero statement. Negative corrections are linked credit documents. Prepaid purchases use an order key and corrections use the original line plus adjustment ID.

## Calculation pipeline

1. Resolve the immutable agreement and catalogue snapshot. Verify billable dates, consent and provisioning. Split at local midnight, policy revisions and term boundaries. Intersect with the effective service window. Reject overlapping base terms.
2. **D5** Count concurrent active assignments for capacity. For monthly tiers count distinct eligible people per tenant, product and local day. Two different people sharing a seat sequentially count as two person-days. One person returning that day counts once. Show the transfer cost before confirmation. For 49 concurrent seats and 50 distinct people on a qualifying plan, tier 50 applies to the 50th person. Use stable activation time then person ID to order graduated units. Rate a monthly day as the full daily population’s monthly-equivalent price divided by days in that month. Sum exact fractions. An annual transfer within commitment is free.
3. Exclude free, prepaid and non-service days. Include eligible company add-ons even without product seats. Add approved recurring unit-days, distinct completed service orders and confirmed usage after shared allowances. Count a company-wide item once. Calculate annual additions using exact remaining local days divided by actual term days.
4. Select one applicable base rate. Apply one annual basis. Default to the best eligible nonstackable saving per line, then priority and rule ID. For compatible stacking use configured percentages in sequence followed by fixed discounts. Allocate fixed invoice savings once by eligible residual value. Use deterministic line-ID ties. Do not consume a limited invoice use on a zero-charge statement. Apply price-floor and approval checks.
5. **F2** Pass exact discounted amounts into the approved tax policy. It owns all quantization including residual units. Require market, currency precision, tax point, inclusion mode, base rule, rounding mode, rounding stage and allocation order. Block a missing or ambiguous rule. Apply existing account credit after invoice calculation as an allocation.
6. Freeze the result, assign the approved number, create the journal and outbox entries in the posting transaction. A retry reads the existing result. A late correction references the original line, quantities and policy. A full credit negates the original posted amounts without repricing.

### Rounding fixtures

Both examples are synthetic, two decimals, half-up, exclusive 10% on 1.045. NET_FIRST rounds net to 1.05 and tax to 0.11, yielding 1.16. GROSS_FIRST rounds 1.1495 to 1.15, assigns 0.10 tax from the exact tax and 1.05 residual net. For inclusive amounts derive exact net by dividing gross by one plus the applicable rate. For document rounding distribute residual minor units by descending fractional remainder then stable line ID. Require sum of lines to equal header totals. Finance selects the approved method for each market.

## D4 · Commercial order

```mermaid
stateDiagram-v2
  [*] --> Reserved
  Reserved --> Preparing
  Preparing --> Ready
  Preparing --> Review
  Review --> Preparing
  Ready --> Active: immediate and cleared
  Ready --> Scheduled: cleared for future boundary
  Scheduled --> Active: boundary verified
  Scheduled --> Cancelled: cancelled or gate failed
  Preparing --> Cancelled: readiness expired
  Review --> Cancelled
  Reserved --> Cancelled: expired
  Ready --> Cancelled: deadline missed
  Cancelled --> [*]
```

Reserve benefits locally at acceptance. Default readiness deadline is 24 hours after acceptance, configurable per offer. It applies only before readiness and payment gates have cleared. Scheduled orders use the committed hold rule below. Move stalled work to review before deadline. Serialize readiness timeout and commitment on the same order revision. A provider outcome still unknown at deadline freezes further debits and opens review. Cancel unfinished fulfillment, release unused reservations once and route a late settlement to refund review. Existing standalone service survives. Redeem once on common activation after all products are ready and any required prepayment is confirmed. Record coupon invoice uses independently on positive eligible postings. A changed partial order needs fresh acceptance.

## Revision 9 · Purchase kinds and collection

Rate PRODUCT_SEAT by the selected term. Require a valid product for PRODUCT_ADDON and USAGE_CHARGE. COMPANY_ADDON accrues under its own group agreement and ONE_TIME_SERVICE bills an accepted completion once. Neither requires a seat. Apply coupon and tax rules per eligible line, then reconcile the group. Never combine incompatible currencies. See chapter 52 for exact input totals.

Collectible is the accounting balance available before reservations. Electronic availability is zero while any attempt on that invoice is UNKNOWN. Otherwise use max(0, collectible − reserved − exposure). Follow chapter 47 for mandatory reservation, manual remittance, independent adjustment approval and group projections. When correcting a fully paid invoice, move any resulting surplus to unapplied funds in the posting transaction. Reconcile a cash refund independently.

## D3 and F3 · Payment and debt

```mermaid
stateDiagram-v2
  [*] --> Initiated
  Initiated --> Unknown: timeout
  Initiated --> Failed
  Initiated --> Confirmed
  Unknown --> Confirmed: verified receipt
  Unknown --> Failed: verified failure
  Confirmed --> Review: unmatched or ambiguous
  Confirmed --> Allocated: approved match
  Review --> Allocated: approved resolution
  Allocated --> Reversed: linked reversal
```

Track payment attempts separately from receipt evidence, allocation, invoice debt and service status. A late verified success conflicting with definitive failure enters review. Block new electronic reservations and dispatch for the invoice while any attempt is UNKNOWN. Other invoices remain independent. Retry automated collection only with a valid mandate and after checking all earlier attempts. A new one-time charge requires fresh single-use authorization. Store one settlement per provider account and settlement reference. Create its receipt only after group attribution.

| Event | Ledger and invoice | Entitlement |
|---|---|---|
| Invalid callback or unmatched amount/currency | Reject untrusted callback. Keep trusted but unidentified cash in issuer suspense until matched | No grant |
| Verified short or excess receipt | Under an approved matching policy allocate up to the open balance. If identity, currency, authorization or targeting is ambiguous require independent review first | Evaluate only settled scopes |
| Monthly arrears settled | Reduce outstanding balance once | Re-evaluate delinquency, never add service days |
| Prepaid order fully settled | Link receipt once to accepted order | Activate only its purchased interval once when ready |
| Dispute or chargeback | Freeze disputed collection. Reverse affected allocations only on confirmed reversal | Recheck affected product only. Preserve administrative holds |
| Refund | Require remaining refundable balance and approval. Issue linked correction as applicable | Follow the approved contract change separately |

Outstanding equals posted gross plus posted debits less posted credits and net allocations. Collectible equals max(0, outstanding less protected disputed amount). Overdue is positive collectible after local due day, including partial balances. Track dispute separately. A 6,000 receipt against 10,000 leaves 4,000. A 12,000 receipt against 10,000 leaves 2,000 unapplied. No automatic cross-company allocation. A disputed or ambiguous balance alone cannot trigger restriction.

## Change calendar and D7

| Change | Effective boundary |
|---|---|
| Monthly to annual | Start at an accepted future local midnight after required settlement. End monthly charges at that boundary. If settlement is late, retain original valid terms and requote the new boundary |
| Annual to monthly or annual seat reduction | Next anniversary by default. No duplicate base charge. After 29 February, use the last day of February in non-leap years and restore the original anchor in leap years |
| Mid-term annual addition | Charge the prorated accepted annual rate for remaining service days. Recalculate committed volume at renewal |
| Monthly upgrade or downgrade | Apply on approved local boundary after capacity check. Block an over-limit downgrade pending remediation |
| Early cancellation or bundle exit | Stop future access as agreed. Use chapter 18 for partial-day treatment. Requote remaining products before changing their price. No automatic prepaid refund |
| Add-on or plan retirement | Preserve paid windows and separately agreed extras. Notify and require accepted replacement before migration |

Contracted MRR is annual recurring net commitment divided by 12 plus monthly recurring net charges at period end. Exclude prepaid seats from monthly charges. Keep recurring extras once, exclude setup, arrears, tax and metered usage. Preserve annual commitment until an approved monetary amendment. Example: 108,000 annual net, 10 committed seats, 8 assigned gives 9,000 MRR and 80% utilization. Adding 1,500 recurring reports gives 10,500 MRR and 126,000 ARR. This metric does not replace earned revenue.

## Accounting interface

Export balanced entries per company and currency under the approved chart. Example postings exclude tax unless specified. Finance approves the recognition schedule for each service obligation before production.

| Business event | Debit | Credit |
|---|---|---|
| Invoice | Accounts receivable gross | Earned or deferred revenue net plus applicable tax payable |
| Verified cash with direct group match | Gateway clearing | Group unapplied customer funds |
| Unidentified verified cash | Gateway clearing | Restricted issuer suspense |
| Subsequent attribution | Restricted issuer suspense | Matched group unapplied funds |
| Allocation | Unapplied customer funds | Accounts receivable |
| Payout | Bank net and processing fee expense | Gateway clearing gross |
| Earned prepaid period | Deferred revenue | Service revenue |
| Credit or reversal | Reverse original credited accounts proportionately | Reverse original debits or establish refund payable per approved correction |

For equal monthly delivery of 108,000 over 12 periods, release 9,000 in each approved period. Allocate a rounding remainder in the final period. Never use MRR as a posting source. Keep FX gains and losses separate from sale revenue. Link approved refunds to a credit, return unused unapplied funds or clear a refund payable against bank. Never refund the same amount twice.

Match provider batches in a restricted staging area. For gross receipts A=12,000 and B=8,000 with fees 300 and 200, match bank net 19,500. Post scoped items of 11,700 and 7,800. Expose no sibling details. Require debit equals credit per journal, settlement gross equals allocations plus unapplied net of reversals, and batch difference zero or an independently reviewed exception. Lock closed periods and use linked current-period corrections. Accounting policy remains subject to local approval. See [IFRS 15 overview where applicable](https://www.ifrs.org/issued-standards/list-of-standards/ifrs-15-revenue-from-contracts-with-customers/).

## W4 · Effective time and readiness

Quote acceptance must occur strictly before expiresAt. For a future switch freeze the agreed billing timezone, selected local midnight and UTC instant. Readiness cutoff is the earlier of the configured readiness deadline and activation instant for a future order. Require verified preparation, authority and any required settlement strictly before that cutoff. Lock the order and convert expiring holds to COMMITTED. Save SCHEDULED, activate_at and the immutable term version. Do not redeem benefits yet. A stale timeout task must skip this state.

At the effective instant compare the order revision and recheck route, holds, consent, PO and settlement. Under the same lock either activate once, redeem and switch half-open intervals, or cancel, release once and open refund review for money received. Before the boundary, cancellation can win that lock. After a worker outage, reconstruct authority at the boundary and current eligibility before resuming. If evidence is insufficient, withhold the new grant, preserve valid prior terms and route cancellation and any billing difference to review. No retroactive charge for unavailable service. Late settlement after cancellation requires a fresh quote.

## W6 · Nonpayable close

For a zero result store statement ID, group, local period, currency, policy versions, eligible lines, discounts, tax, zero total and issue time. Commit the immutable statement, finalized run, audit and notification once. The close job returns the statement ID as resourceId and ZERO_STATEMENT as resultKind, or the invoice ID and INVOICE for a positive close. ReadStatement resolves group and first local day. The portal labels zero results as statements. Never emit invoice.posted for them. For a late positive charge on a zero result finance approves a linked debit against the immutable statement as specified in 47.

## Close and debit invariants

Classify a successful CloseMonthlyPeriod job as INVOICE or ZERO_STATEMENT using the committed run. Other jobs carry no resultKind. Require the mutable balance revision on every posted line. An UNKNOWN attempt changes payment availability independently of collectible, tax and service dates. Apply the invoice lock and recovery order in chapter 47.

## Monthly close algorithm and payment sequence

The input is a frozen snapshot of one group and local month. Monetary results are in the group currency. Treat calendar dates and quantities as exact values until the approved rounding step.

```text
close(key):
    authorize close and lock or resume the unique run for key
    if finalized: return saved kind and document ID
    freeze the cutoff, effective terms, eligibility and policy versions
    for each product and local day in the period:
        people = distinct eligible monthly assignees after trial and prepaid exclusions
        add exact monthly tier total for people divided by days in the month
    add eligible recurring extras, unique completions and confirmed meter charges
    apply eligible bundle and discount rules, then approved tax and rounding
    if total > 0: post invoice and applicable financial entries
    if total == 0: persist zero statement with no receivable
    if total < 0: stop ordinary close and route to linked correction review
    commit final result, posting effects, audit and outbox together
    return saved kind and document ID
```

Example in minor units for a 30-day month with no tax or discounts. Two people at 3,000 each for 30 days and another for 15 days produce 75 person-days. A company add-on costs 600 once. The result is 75 × 3,000 / 30 + 600 = 8,100. A repeated event for the same person on the same day changes nothing. The trial-only case without extras produces a zero statement.

```mermaid
sequenceDiagram
  participant W as Close worker
  participant B as Billing service
  participant D as Ledger
  actor P as Authorized payer
  participant G as Provider
  W->>B: CloseMonthlyPeriod with scoped key
  B-->>W: 202 and job ID
  B->>D: Lock run and post or read saved result
  W->>B: ReadJobs
  B-->>W: Successful kind and resource ID
  alt Zero statement
    P->>B: ReadStatement for group and month
    B-->>P: Statement with no payment
  else Invoice
    P->>B: ReadInvoice and StartPayment ONE_TIME
    alt Blocked at intake
      B-->>P: 409 UNKNOWN_ATTEMPT
    else Accepted
      B-->>P: 202 and payment job ID
      B->>D: Recheck authority and invoice under lock
      alt Another attempt became unknown
        B->>D: Release unsent hold and fail queued job
      else Cleared
        B->>D: Commit exposure and provider reference
        B->>G: Dispatch once
        alt Outcome uncertain
          B->>D: Block this invoice and preserve exposure
          B->>G: Reconcile original reference
        else Verified settlement
          B->>D: Match receipt and allocate once
        end
      end
    end
  end
```

Follow chapter 47 for verified failure, partial settlement, disputes, manual deposits and late reconciliation. A job receipt alone never settles an invoice.
