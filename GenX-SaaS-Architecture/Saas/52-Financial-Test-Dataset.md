# 52 Financial Test Dataset

**GenxSolutions · Revision 9** · [Index](00-Architecture-Index.md) · [Previous](51-Infrastructure-and-Deployment.md) · [Next](53-Automated-Testing-and-Release-Pipeline.md)

මූල්‍ය පරීක්ෂණ සඳහා ආදර්ශ දත්ත

**Owner** · Finance engineering and QA

## Golden monthly run

Use the chapter 43 clock and tenant aliases. All fixture amounts below are integer minor units with scale 2. Capture money as integers after policy rounding. Keep currencies separate. The rates are test inputs, never live price approvals.

```json
[
 {"tenant":"A","group":"G1","currency":"LKR","period":"2027-04-01","lines":[1000000,100000,300000,150000,40000,500000],"total":2090000},
 {"tenant":"A","group":"G2","currency":"LKR","period":"2027-04-01","lines":[100000],"total":100000},
 {"tenant":"A","group":"G3","currency":"USD","period":"2027-04-01","lines":[2000],"total":2000},
 {"tenant":"B","group":"G4","currency":"LKR","period":"2027-04-01","lines":[400000],"total":400000}
]
```

G1 lines represent 10 Link seats, two additional half-month seats, five Product B seats, reports, SMS and setup in chapter 18 order. G2 uses one standalone monthly support offer. G3 uses one completed USD training order. G4 uses four Link seats. Expect LKR 2,590,000 minor units and USD 2,000 minor units. No grouping across currencies. G1 next-month recurring amount is 1,650,000 minor units excluding G2. A has 1,750,000 LKR recurring minor units including G2 and no recurring USD amount.

## Independent financial cases

Reset balances between rows unless the row explicitly says otherwise. These examples use **major units** to match chapter 42. A positive debit adjustment increases receivables. Normal receipts reduce debt only through allocation.

| Case | Inputs | Expected records and result |
|---|---|---|
| FX01 | 10,000 gross, confirmed 6,000, overdue | Applied 6,000, outstanding and overdue 4,000 |
| FX02 | 10,000 gross, verified 12,000 | Applied 10,000, group credit 2,000, collectible zero |
| FX03 | 10,000 due, 3,000 under dispute, 2,000 reserved | Outstanding 10,000, collectible 7,000, available for additional reservation 5,000 |
| FX04 | One 10,000 intent times out, provider later repeats success | One 10,000 receipt and allocation, no second debit |
| FX05 | 10,000 fully paid, approved 2,000 service credit and refund | Net sale 8,000. Move 2,000 of allocations to unapplied funds before refund. Debt and residual credit zero. One cash return |
| FX06 | Confirmed chargeback of 3,000 against a paid 10,000 line | Reverse allocation 3,000 and record provider cash reversal. Debt 3,000, unaffected sibling unchanged |
| FX07 | Receipts 12,000 and 8,000 with fees 300 and 200 | Clearing 20,000, bank 19,500, fee expense 500. No cross-tenant details |
| FX08 | 108,000 annual prepayment for twelve equal periods | After three periods earned 27,000, deferred 81,000 and MRR 9,000 |
| FX09 | 13,000 eligible seats, 8% bundle, 10% coupon, 1,500 extra | Best-only 13,200, combined 12,264 |
| FX10 | Net 1.045 at illustrative 10% with two decimals | NET_FIRST 1.16, GROSS_FIRST 1.15. Exact original reversal |
| FX11 | 300 delivered, 100 included, 2 each, same events replayed | Usage 400 once. No second counter increment |
| FX12 | Functional reporting example USD 20 at recorded LKR 300 per USD | LKR 6,000 translated for the report only. Original invoice and cash remain USD |

## Reconciliation evidence

Persist run ID, scenario, approved policy and offer revisions, before and after balances, journal IDs, gross, fees, currency, transaction references, report totals, variance and reviewer. Require matching debit and credit within each currency and nonnegative customer balances. Isolate unexplained differences in a finance queue. Replay after restoring a prior checkpoint and compare the original records by business key. No duplicate journal, fee, receipt or service extension is acceptable.

## Revision 9 · Independent regression fixtures

Use separate runs for each branch. Amounts are minor units. Do not add these cases to the earlier April totals.

| Case | Stimulus | Expected result |
|---|---|---|
| FX13 | G1 has older debt. A settlement of 1,200 is unidentified then matched to G2 owing 1,000 | Suspense 1,200 then zero. Applied 1,000, G2 credit 200, G1 unchanged. Replay leaves one receipt |
| FX14 | Dispatch 10,000 then protect 3,000 and retry dispatch | Reserved 0, exposure 10,000, available 0. Failure restores 7,000. In a separate success run apply 7,000 and restrict 3,000 |
| FX15 | Two approved corrections of 7,000 each on one 10,000 sale at revision 1 | One posting, reversible 3,000, second stale. Original gross unchanged |
| FX16 | Eligible 5,000 with approved 100% saving and zero floor | One statement on repeat close, zero receivables, no limited use. Other group denied |
| FX17 | Ready and paid ten days before annual start | SCHEDULED after 24 hours. Switch once at local midnight. In cancellation run retain valid monthly service and one refund review |
| FX18 | Daily storage 2.5 corrected to 2.0 at 100 per unit with no allowance | Original 250, corrected 200, delta −50 once. After close require one reviewed credit |

## G2 · Two-month pilot

Start with no customer records. Enroll A with G1 and G2 in LKR and B with overlapping local IDs. Publish two products, two plans, private rate, trial, coupon, bundle and add-on using chapter 19. Run the trial through conversion with explicit consent. Record initial seat days, a transfer, extra and a metered delivery. Close each group twice. Pay partially, settle, dispute and process an independently approved correction and refund. Repeat next month after a plan change. Compare per-group service dates, invoice or statement count, net cash, journals, portal and applied discounts to independent expected calculations. Require no duplicate add-on, missing renewal, cross-group output or unexplained variance.

## Partial debit and release evidence

| Case | Independent input in minor units | Expected evidence |
|---|---|---|
| FX19 | 10,000 invoice, 3,000 UNKNOWN, attempt another 7,000, then verified failure | 10,000 collectible, 0 available while unknown, no second dispatch. Failure leaves 10,000 available |
| FX20 | Same timeout, provider confirms 3,000 twice. Another invoice has 2,000 available | Group availability 2,000 while blocked. One 3,000 allocation. Invoice available 7,000 and group available 9,000 after success |
| FX21 | On 10,000 collectible, two dispatched attempts of 2,000 and 1,000 become UNKNOWN. Bank deposit 10,000 arrives twice with one reference | Record one receipt. Hold while unresolved. If both fail apply 10,000 once. If 2,000 succeeds and 1,000 fails apply 8,000 bank funds and review 2,000 excess. Outstanding and exposure end at zero |

Repeat FX19 with a new 7,000 request after timeout and with a competing 7,000 reservation accepted before timeout. Expect HTTP 409 in the first branch and the original 202 job to end FAILED with UNKNOWN_ATTEMPT in the second. No competing provider call. Repeat FX21 with bank evidence arriving after provider resolution. Require identical final balances.

For integrated testing first follow a single product through approved enrollment, verified appointment, accepted monthly seats, close and confirmed payment. Add the second tenant and product before finishing the two-month pilot above. Retain draft and published policy versions, first and second monthly statements or invoices, gateway references and journal comparisons. Run failure branches in isolated copies.
