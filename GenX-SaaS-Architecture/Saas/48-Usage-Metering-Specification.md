# 48 Usage Metering Specification

**GenxSolutions · Revision 9** · [Index](00-Architecture-Index.md) · [Previous](47-Payment-Concurrency-and-Reconciliation.md) · [Next](49-Commercial-Transaction-Concurrency.md)

භාවිතය මැනීම සහ අය කිරීම

**Owner** · Usage and billing engineering

## Versioned meter registry

| Meter | Authoritative source | Unit and permitted precision | Accrual |
|---|---|---|---|
| SMS | Verified delivery outcome | delivered_message, whole | Once at actual deliveredAt |
| Email | Confirmed billable delivery | delivered_email, whole | Exclude retries, suppressed and failed attempts |
| API | Gateway completion record | request, whole | One eligible logical request, exclude rejected calls |
| Storage | Product storage snapshots | GB_DAY, up to 6 decimals | Local daily closing bytes divided by 1,000,000,000 |
| Processing | Completed operation record | compute_second, up to 3 decimals | Completed approved work only |
| Terminal | License ledger | terminal_day, whole | Distinct enabled terminal and local day |

Enable only approved meters. The registry binds meter version to product, source namespace, effective interval, unit, decimal scale, aggregation, currency, price, allowance, reset timezone, cap and reporting delay. Terminal days and fixed packs already billed as recurring add-ons are excluded from metered charges. Never mix purchased capacity and observed usage for the same benefit.

## Protocol

ReserveQuota and SubmitUsage use positive canonical decimal strings with up to eight fractional places. Reject negative values, zero, exponent notation, excess precision and unsupported versions. The service checks the specific registry scale. Integer meters accept integer strings only. Bind reservation to tenant, product, source, eventKey, unit, meterVersion and exact quantity. Server chooses rate, currency and scope. Keep occurredAt and immutable receivedAt separately. A changed replay creates a review case.

For delivered messaging reserve against the predicted period before dispatch. Commit only on trusted success. Confirmed failure releases once. At period crossover lock both counters in chronological order. Release the earlier reservation and consume the delivery period allowance once. Use the approved price effective at actual delivery. Never silently exceed consent. Defer ambiguous version changes for review. Over-cap work already delivered becomes provider cost. New optional work is refused at cap.

## Reconciliation example

Reserve on 30 April, deliver on 1 May and receive evidence on 2 June. Consume May allowance, never April or June. If May is posted, create one May-linked adjustment proposal. Record an approved deferral while the outcome is unknown. One hundred included plus 200 paid deliveries at LKR 2 gives LKR 400. Replaying June evidence changes no counter.

Reconcile source totals, rejected events, committed quantities, active reservations, free allowances, invoice basis and corrections by company, product, meter and period. Follow the hourly investigation and 24-hour escalation in chapter 34. A manual override needs independent review and an append-only reason.

## W5 · Outcome and observation protocols

| Input | Atomic decision | Replay or recovery |
|---|---|---|
| ReserveQuota | Lock allowance and spending cap. Save RESERVED with source key, quantity and review time before dispatch | Same input returns the original ID |
| ResolveUsage UNKNOWN | Verify source and evidence. Retain quota and set next review time | Query the authoritative source. Escalate to the meter owner at the configured reporting deadline. Never release on timeout alone |
| ResolveUsage FAILED | From RESERVED or UNKNOWN verify final failure and release once | Same failure returns RELEASED. Conflicting success opens review |
| SubmitUsage | From RESERVED or UNKNOWN commit delivery once under original identity and actual period | Identical replay returns COMMITTED. Contradictory terminal evidence is quarantined |
| RecordSnapshot | For approved storage or terminal sources verify local day, evidence, version and scale. Lock day and period counters. Insert observation and apply allowance and charge together without a dispatch reservation | Repeated source event returns its ID. A different value needs a new event and priorId matching the current record |

For daily storage convert closing bytes to GB_DAY at registry precision. For terminal_day use one scoped terminal and value 0 or 1. A missing observation is unknown. A verified zero closes the day. Use the enrolled source and scopeId to resolve the authorized group and product. A correction supersedes the previous observation, recomputes the period with the original policy and applies only the difference. After close, preserve the original posting and propose one reviewed linked adjustment per correction event. Enforce consent and caps before charging. Retain over-cap cost separately.

## Trial and conversion evidence

Resolve trialMeterCaps by product, meter code and version at service time. Verify capacity before dispatch and refuse paid overage in a trial. Deduplicate late confirmation against the original event after conversion. Test that an extension does not reset usage.
