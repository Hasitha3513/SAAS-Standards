# 49 Commercial Transaction Concurrency

**GenxSolutions · Revision 9** · [Index](00-Architecture-Index.md) · [Previous](48-Usage-Metering-Specification.md) · [Next](50-Production-Privacy-and-Compliance.md)

සමකාලීන වාණිජ ගනුදෙනු

**Owner** · Commercial platform lead

## C1 · Request identity

Use one unique tuple (realm, actor ID, scope key, operation ID, Idempotency-Key). Scope includes environment and tenant, or an explicit provider namespace for admin actions. The stored fingerprint is a comparison value outside the unique key. Compute it over the method, resolved path including target IDs, normalized semantic query parameters and validated body. Normalize object keys and timestamps deterministically, preserve array order and distinguish absent fields from null. Exclude secrets and transport metadata from logs.

1. Reauthorize against the current target before reading any replay result. Reject unscoped keys and malformed input.
2. Insert the unique request record inside the owning transaction. A competing insert waits for the winning transaction. If it rolls back, the waiting caller can claim the key.
3. Compare the existing fingerprint. A mismatch returns 409 KEY_REUSED and creates no new effect. A match returns the same job or completed result. Never repeat external calls from a request handler.
4. Save the domain change, stable result reference and pending event with the request. Keep the replay row for the pilot 30-day horizon and preserve permanent domain uniqueness beyond expiry. A failed transport retry does not grant permission for a new charge.

## Concurrency decisions

| Collision | Owner and serialization point | Expected outcome |
|---|---|---|
| Last coupon across companies | Catalogue service locks the global offer cap before tenant reservations | One reservation. Retain the losing order as unconfirmed |
| Final seat | Subscription service locks the product capacity record | One activation. Return a capacity conflict to the loser |
| Last purchase-order allowance | Commercial service locks remaining authorized PO balance | Reject any excess before provisioning |
| Reprice during checkout | Compare quote fingerprint, expiry and effective version at acceptance | Require new acceptance on changed terms. Preserve an already accepted order |
| Cancel while provisioning | Compare order revision under the same activation lock | Exactly one of activation or cancellation wins. A late settlement enters refund review |
| Manual payment versus automatic dispatch | Ledger owns the invoice collection balance | Stop unsent work or reconcile in-flight funds per chapter 47 |

Within one database take locks in the same order: global offer, tenant, agreement group, PO, subscription, order, settlement, receipt, invoice, line balances and intents sorted within class by immutable ID. Skip unused classes. If the target set changes, restart from a fresh snapshot. No network call while holding a lock. Across owners use durable reservations with expiry, signed-off amounts and explicit compensation. Never imply cross-store atomicity.

## Work recovery

Record owner, version, previous state, requested quantity, deadline and compensation ID. For aborted bundles release unused PO, seat and coupon reservations exactly once in reverse acquisition order. Preserve prior service. Dispatched exposure with an uncertain outcome follows chapter 47 and cannot expire solely because a checkout deadline passed. Reconcile expired holds, pending messages and consumer checkpoints on restart. Test races using two independent transactions and a barrier before commit.

## F3 · Quote identity

The pilot always calculates a fresh preview and sends Cache-Control private, no-store. Cache only immutable catalogue versions. Persist the immutable quote for acceptance and authorized replay. The chapter 43 request key still protects repeat requests. An identical replay returns the same scoped result only while authorized. An expired quote cannot be accepted.

Build the server fingerprint from tenant, payer group, agreement and version, currency, effective instant and timezone, catalogue and tax versions, eligibility revision, private targets, complete typed items including plan, product, term, quantities, seats, meters and add-ons, bundle, coupon, discount decisions, rounding, totals and expiry. Use deterministic serialization and preserve semantic order. Resolve grants again and recompute the same inputs under acceptance locks using the original expiry. Reject changed inputs with 409 and require a fresh preview and consent. Cap expiry at the earliest price, eligibility or permission boundary.

If shared quote caching is proposed later, require the full fingerprint input scope, independent read authorization, expiry invalidation and R803 parity evidence before enabling it. Never share a price merely by product and currency.

## Serialization points

Lock enrollment and initial role before issuing or rotating an invitation. Lock group and current appointment revision for payer changes. For electronic collection lock the invoice balance before inspecting attempts, reserving or dispatching. Re-evaluate the UNKNOWN block inside that transaction even on a retry with a new request key.
