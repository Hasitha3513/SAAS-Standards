# 25 Tax and Currency Management

බදු, මුදල් වර්ග සහ ගිණුම් කාලසීමා

[Index](00-Architecture-Index.md) · [Previous](24-Payment-and-Financial-Ledger-Architecture.md) · [Next](26-Pricing-Protection-Rules-Architecture.md)

**Revision 9 · Proposed design** · Owner — Finance controller · Related chapters — [07](07-GenX-Company-Management-Architecture.md), [09](09-GenX-Accounts-Contracts-Architecture.md), [23](23-Billing-Engine-Architecture.md), [24](24-Payment-and-Financial-Ledger-Architecture.md), [36](36-Enterprise-Procurement-Architecture.md)

Configure market-specific rules under Finance → Tax and currencies. Require qualified local review before activating a jurisdiction. No statutory rate, filing period or invoice format is assumed here.

## Configuration and calculation

| Versioned record | Fields to approve |
|---|---|
| Issuer profile | Legal entity, registrations, market, document series, required fields and correction rules |
| Tax rule | Customer location evidence, service category, effective dates, inclusive or exclusive treatment, discount basis, rates, rounding stage and exemption evidence expiry |
| Currency | Precision, rounding mode, settlement currency, reporting currency and approved FX source |
| Period | Local cutoff, authorized closer, close status, approved adjustments and export reference |

Reject ambiguous tax treatment or missing evidence. Use the required tax point and effective rule, then freeze the inputs. For a simple illustrative 10% exclusive rule, 1,000 net yields 1,100 gross. For an inclusive 1,100 total with that rule divide by 1.10 to recover 1,000. Store allocated rounding differences so lines reconcile to the document.

## Controls

Allocate unique numbers at posting within the approved issuer series. Record voids and prevent reuse. Keep original currency, FX pair, timestamp, rate, source and converted value. Reconcile FX differences separately. Lock closed periods. Use reviewed linked corrections and preserve original documents even if a customer later gains exemption.

## Calculation policy

Publish a single signed-off market policy including when rounding occurs. NET_FIRST and GROSS_FIRST are distinct reference methods. Require effective dates, tax point, currency precision, remainder rule and inclusive or exclusive treatment. Never silently fall back to a two-decimal assumption. Block quotes for unsupported markets and reproduce historical corrections under their original policy.

Related implementation chapters — [23](23-Billing-Engine-Architecture.md), [42 · Billing Calculation and Payment States](42-Billing-Calculation-and-Payment-States.md)

## Revision 9 · Implementation rules

Keep taxpayer, tax rule and FX snapshots on credits and debits. Freeze final paid terms on the original line. A reviewed correction must reference the approved direction, original currency, amount and revision. Market owners select actual rules before real-data rollout.

[47 · Payment Concurrency and Reconciliation](47-Payment-Concurrency-and-Reconciliation.md) · [52 · Financial Test Dataset](52-Financial-Test-Dataset.md)

## Acceptance checks

| ID | Exercise | Expected evidence |
|---|---|---|
| V25A | Change an effective rate after invoice issue | Historical rendering retains the original tax basis and total |
| V25B | Attempt a mixed-currency close without a conversion policy | Separate invoice groups remain intact and missing conversion is flagged |

## Currency and date validation

Bind the rate, currency scale, timezone and tax version to each accepted quote. Reject a malformed month or fractional minor amount before posting. Corrections retain original basis and currency. A zero statement preserves the calculation and tax evidence even when no receivable is created.

## Admin rounding selection

Resolve taxPolicyId to one approved, effective market and currency version. rounding selects NET_FIRST or GROSS_FIRST and must equal that version’s method. Keep precision, tie rule and tax point under the policy. Reject mismatches before simulation and again at publication. Store version and calculation evidence on accepted terms.
