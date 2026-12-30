# 47 Payment Concurrency and Reconciliation

**GenxSolutions · Revision 9** · [Index](00-Architecture-Index.md) · [Previous](46-Database-Migration-and-Integrity.md) · [Next](48-Usage-Metering-Specification.md)

එකවර ගෙවීම් හා මුදල් සැසඳීම

**Owner** · Finance and payment engineering

## H1 · Method and authority

| Method | Caller and evidence | Effect |
|---|---|---|
| MANUAL | Buyer with payment.start obtains instructions. Finance independently matches bank evidence | No provider debit, mandate or payment success from the request itself |
| ONE_TIME | Buyer with payment.start supplies a single-use provider reference bound to payer, invoice, amount and currency | One authorized collection attempt. No future automatic authority |
| AUTOMATIC | Internal billing worker with payment.collect checks the active mandate and separate collection consent | A scheduled debit within the approved group, currency, limit and expiry |

RecordMandate ENABLE stores the provider reference and verified consent with an independent mandate ID. REVOKE increments its revision, stops dispatch and cancels queued attempts. Recheck at the final dispatch boundary. Reconcile already sent attempts on the affected invoice before any new debit there. Revocation leaves manual payment available. Never store raw card data in these records.

## Competing intents

1. Authenticate and claim the chapter 43 request key. Lock the invoice collection balance. Recompute collectible from posted lines, adjustments, protected disputes and net allocations. Check currency, payer scope and authority for every method. For electronic payment reject UNKNOWN at intake, then limit positive amounts to max(0, collectible − reserved − exposure). For MANUAL validate the positive reference amount against collectible and payer limits independently of electronic availability. Verified incoming bank evidence follows the settlement inbox even when no instructions were requested.
2. For one-time and automatic charges atomically reserve the amount, create an intent, scoped attempt key and pending dispatch. Manual instructions reserve no money and never initiate a transfer. During UNKNOWN show the pending provider warning without encouraging another payment. On a verified manual receipt first cancel unsent competing debits. If funds may already be in flight, hold the conflicting amount unapplied in reconciliation and pause new debits.
3. Immediately before dispatch, lock again, reject any UNKNOWN attempt on that invoice and validate the method-specific authorization, consent, holds and available funds excluding this intent’s own reservation. For an UNKNOWN block follow the post-acceptance rule below. Cancel other invalid unsent work. Otherwise move the amount atomically from reserved to exposure, persist the unique provider reference and commit before calling the provider. Timeout or crash leaves UNKNOWN exposure intact. Query by that same reference. Never send a fresh debit while its outcome is uncertain. Verified failure releases exposure once.
4. Authenticate callbacks and deduplicate provider account plus event ID. Persist the verified settlement and create at most one receipt after attribution. Lock the same balance when settling exposure or releasing unsent holds and allocating. Re-evaluate matching if the customer paid another way. Never allocate above the undisputed open balance. Leave overpayments as unapplied cash for approved resolution.
5. If a conflicting receipt arrives while a debit is already dispatched, two cash receipts may exist. Allocate only up to the open amount. Create a traceable credit or refund review for the excess. Reconcile provider statements, fees and payouts daily, including late success after cancellation.

## H2 · Portal projections

All values are minor units with currency and asOf. Invoice gross is immutable. Outstanding equals gross plus posted debits less credits and net allocations. Display applied and disputed amounts independently. Collectible excludes protected disputed amounts and cannot be negative. Overdue is collectible after local due day. For each invoice available = 0 if unknown_count > 0, otherwise max(0, collectible − reserved − exposure). Sum invoice availability for the group. Never offset an overexposed invoice against another invoice. Group balance aggregates compatible documents once and owns unapplied credit. Never repeat that credit on every invoice. Next recurring is a forecast excluding one-time fees, metered overage, tax and old debt. Restrict the view to the payer’s exact tenant and group.

## H4 · Financial corrections

PrepareAdjustment records a DRAFT, source event, reason, direction, line, positive magnitude, currency and expected line balance revision. Require a new target revision for any edit. ReviewAdjustment compares the frozen line, remaining reversible amount and preparer identity. A different finance approver either rejects or binds approvalId to the exact draft revision and expiry. Reject self-approval through delegated roles.

PostAdjustment is internal. Check the approved revision, target balance, authority and expiry again. In one owning transaction create a unique correction document, linked journal, audit and outbox. A retry returns the same posting. Never rewrite the original. Closed financial periods receive current-period entries referencing the original service dates. A credit is not a cash refund. If cash must be returned, use separate refund approval and reconcile the provider outcome.

Use chapter 52 cases for manual, simultaneous, partial, excess, disputed and reversed payments. For held cash or overdue UNKNOWN attempts, finance owns a case with amount, age, responsible party and escalation time.

## F1 · Settlement attribution

1. Verify origin, account, currency, amount and settlement reference. Persist one settlement under the global provider account and settlement reference. Identical callbacks return the prior result. A changed amount or owner on replay opens an investigation. If unresolved, credit a restricted suspense account once and withhold payer visibility. No customer allocation occurs.
2. Derive the group from a verified mandate, remittance or approved match. Require the same issuer, tenant, group and currency across evidence and any invoice. An officer prepares an ambiguous match with evidence and expected settlement revision. A distinct finance approver binds approval to scope, amount and revision. ConfirmReceipt consumes that approval. Trusted automatic matches use receipt.ingest. Move suspense to group unapplied cash without booking another cash receipt.
3. Lock matched receipt and target balances in stable order. Apply chapter 24 inside the group. Reversals retain the original scope. A group reassignment requires an unapplied receipt with no live allocation or pending refund, verified same tenant and currency, account.transfer and independent finance approval. Record both group entries, from and to, reason, operation ID and evidence in one transaction. Never reassign paid lines silently.

## F2 · Dispute during dispatch

Lock invoice, line balances and intents. Register the protected dispute immediately. Cancel whole unsent holds newest first with stable ID ties until reserved ≤ max(0, collectible − exposure). Preserve dispatched amounts even above collectible. On trusted failure reduce exposure once. On verified success reduce exposure and allocate up to the remaining undisputed eligible amount in one transaction. Restrict any excess from automatic reuse and open finance review. Never infer failure from expiry. For 10,000 dispatched and 3,000 protected, availability is zero. Failure restores 7,000. Success applies 7,000 and holds 3,000 for review.

## W7 · Correction compare and post

Initialize line_balance.reversible to posted gross and update for approved debit and credit corrections. Payment reduces outstanding, not the sale eligible for correction. Every allocation, reversal, dispute change or posting advances balanceRevision. PrepareAdjustment compares expectedRevision with that row and saves target_revision. Review and post compare expectedRevision with the adjustment revision and separately recheck the captured balance revision. Approval advances the draft and binds the resulting approved revision. The posting worker locks invoice then line balances in ID order, verifies approval, source uniqueness and remaining reversible amount, releases any surplus allocation into restricted group credit and posts all effects together. Advance revisions and recompute F2 holds. A stale target returns 409 and requires refreshed preparation and independent review. An identical posted replay returns its existing result before reapplying any delta.

A late charge against a zero statement uses an internal adjustment.prepare command with statement ID, original service dates, source event, policy proof and positive debit. Bind target_revision to the finalized run revision, lock that run and enforce unique source. Apply the same review and posting controls. Link the resulting debit to the statement without consuming its close slot. No credit against a zero base is permitted.

## Partial UNKNOWN outcome

1. Lock the invoice balance and affected attempts in chapter 49 order. On first transition into UNKNOWN keep exposure, increment unknown_count and cancel all remaining unsent electronic reservations on the invoice. Write a review case and outbox atomically. Repeated timeout for the same attempt changes nothing.
2. Check unknown_count and the underlying attempts at intake and again under the dispatch lock. For a new ONE_TIME or AUTOMATIC request blocked before acceptance, return 409 UNKNOWN_ATTEMPT with retryable false and create no job or reservation. For a competing unsent request already accepted with 202, release its hold once and persist FAILED with errorCode UNKNOWN_ATTEMPT on the original job. Apply this outcome even when the timeout handler already canceled the unsent reservation. Use the same job on replay. Never call the provider for the blocked request. Keep the original uncertain attempt and its exposure under reconciliation. Project collectionBlock UNKNOWN_ATTEMPT and availableMinor 0 only on that invoice. NONE clears this block alone. Manual instructions and trusted bank receipts remain independent.
3. Verify terminal evidence using the original provider reference. Reduce count and exposure once for that attempt. On success allocate eligible funds once and review excess. Failure has no cash allocation. Recompute invoice and group projections in the same transaction. If another UNKNOWN remains, stay blocked. A stale callback cannot reopen a settled attempt. Reconcile contradictory evidence independently.
4. If status and counters disagree, stop dispatch, open a reconciliation case and rebuild under lock. Return a temporary error instead of a positive availability projection. Do not automatically retry a canceled reservation after the block clears.
5. Deduplicate a bank deposit by provider account and settlement reference. Keep unidentified cash in suspense. Restrict matched funds that conflict with an unresolved debit as unapplied group cash. Once the final UNKNOWN resolves, lock the invoice and matched receipts, account for verified provider allocations first and apply held cash only to remaining eligible debt. Send excess to credit or refund review. Replay must never duplicate cash, allocation or service days.
