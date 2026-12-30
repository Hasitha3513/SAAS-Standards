# 46 Database Migration and Integrity

**GenxSolutions · Revision 9** · [Index](00-Architecture-Index.md) · [Previous](45-Identity-and-Session-Architecture.md) · [Next](47-Payment-Concurrency-and-Reconciliation.md)

දත්ත ගබඩා මාරු කිරීම සහ අඛණ්ඩතාව

**Owner** · Database engineering

Chapter 40 defines logical tables and types. Apply migrations separately to shared stores and each tenant database. A remote identifier is verified by the owning service, never a cross-database foreign key. Keep customer domain tables out of the provider store.

## Ordered migration plan

| Order | Deliverable | Stop condition |
|---|---|---|
| M01 | Provider accounts, code history, tenants, routes, product registry, immutable policy and catalogue versions | Duplicate normalized codes or multiple active routes |
| M02 | Identity bindings, portal grants, invites, sessions, local person baseline and audit stream | Unresolved identity collision or route mismatch |
| M03 | Agreement lines, groups, currency, terms, seat days, order holds and signed consent | Conflicting base windows, currency or orphan references |
| M04 | Meter versions, reservations, usage, billing runs, invoice snapshots and immutable lines | Repeated source IDs with conflicting inputs |
| M05 | Mandates, intent balance holds, receipts, allocations, corrections, journals, payout mappings | Nonzero unexplained difference per currency |
| M06 | Outbox, inbox, replay keys, job visibility and read projections | Missing revision checkpoints or unscoped jobs |
| M07 | Settlement attribution, exposure, commitments, zero statements and line balances | Mixed ownership or unexplained differences |
| M08 | Initial invitations, payer authority, policy settings, UNKNOWN counts and typed jobs | Unverified role, missing evidence or inconsistent result |

Create the replay, audit and outbox structures before enabling writes in any earlier module. Each migration records store, tenant if local, version, checksum, reader and writer compatibility, start, last key, result and rollback owner. Add nullable columns, dual-write compatible versions, backfill bounded batches, compare old and new projections and only then enforce constraints. Keep prior columns until old readers and queued events have drained. Stop on checksum drift. Restore or repair irreversible changes according to chapter 30.

## Integrity rules

Use scoped keys including tenant, product and group where applicable. Create indexes for child references and common tenant-period queries. Enforce at most one active route, one active assignment per person/product/kind/time, and no overlapping base terms. In PostgreSQL use range exclusion or an equivalent serialized interval check. Hold the tenant migration lease separately from normal transactions. Lock financial balances in stable scope and row order. Never hold a database lock during provider calls.

## Executable constraint fixture

The following SQLite script is a disposable reference for a subset of invariants. It is intentionally isolated from the production migration chain. Chapter 53 executes it against an empty in-memory database. All amounts use integer minor units.

```sql
PRAGMA foreign_keys = ON;
CREATE TABLE tenant(id TEXT PRIMARY KEY NOT NULL);
CREATE TABLE route(tenant TEXT NOT NULL REFERENCES tenant(id), gen INTEGER NOT NULL CHECK(gen>0), active INTEGER NOT NULL CHECK(active IN (0,1)), PRIMARY KEY(tenant,gen));
CREATE UNIQUE INDEX route_live ON route(tenant) WHERE active=1;
CREATE TABLE billing_group(tenant TEXT NOT NULL REFERENCES tenant(id), id TEXT NOT NULL, ccy TEXT NOT NULL, PRIMARY KEY(tenant,id), UNIQUE(tenant,id,ccy));
CREATE TABLE run(tenant TEXT NOT NULL, grp TEXT NOT NULL, ccy TEXT NOT NULL, period TEXT NOT NULL CHECK(period GLOB '[0-9][0-9][0-9][0-9]-[0-9][0-9]-01' AND substr(period,6,2) BETWEEN '01' AND '12' AND length(period)=10), PRIMARY KEY(tenant,grp,ccy,period), FOREIGN KEY(tenant,grp,ccy) REFERENCES billing_group(tenant,id,ccy));
CREATE TABLE posted(tenant TEXT NOT NULL, id TEXT NOT NULL, grp TEXT NOT NULL, ccy TEXT NOT NULL, period TEXT NOT NULL, total INTEGER NOT NULL CHECK(typeof(total)='integer' AND total>0), PRIMARY KEY(tenant,id), UNIQUE(tenant,grp,ccy,period), FOREIGN KEY(tenant,grp,ccy,period) REFERENCES run(tenant,grp,ccy,period));
CREATE TRIGGER frozen_update BEFORE UPDATE ON posted BEGIN SELECT RAISE(ABORT,'posted'); END;
CREATE TRIGGER frozen_delete BEFORE DELETE ON posted BEGIN SELECT RAISE(ABORT,'posted'); END;
CREATE TABLE balance(tenant TEXT NOT NULL, invoice TEXT NOT NULL, collectible INTEGER NOT NULL CHECK(typeof(collectible)='integer' AND collectible>=0), reserved INTEGER NOT NULL DEFAULT 0 CHECK(typeof(reserved)='integer' AND reserved>=0 AND reserved<=max(0,collectible-exposure)), exposure INTEGER NOT NULL DEFAULT 0 CHECK(typeof(exposure)='integer' AND exposure>=0), unknown_count INTEGER NOT NULL DEFAULT 0 CHECK(typeof(unknown_count)='integer' AND unknown_count>=0 AND (unknown_count=0 OR (reserved=0 AND exposure>=unknown_count))), PRIMARY KEY(tenant,invoice), FOREIGN KEY(tenant,invoice) REFERENCES posted(tenant,id));
CREATE VIEW electronic AS
SELECT tenant, invoice,
       CASE WHEN unknown_count>0 THEN 0 ELSE max(0,collectible-reserved-exposure) END AS available,
       CASE WHEN unknown_count>0 THEN 'UNKNOWN_ATTEMPT' ELSE 'NONE' END AS block
FROM balance;
CREATE TABLE initial_slot(tenant TEXT NOT NULL REFERENCES tenant(id), enrollment TEXT NOT NULL, role TEXT NOT NULL CHECK(role IN ('OWNER','ADMIN')), PRIMARY KEY(tenant,enrollment,role));
CREATE TABLE appointment(tenant TEXT NOT NULL, grp TEXT NOT NULL, ccy TEXT NOT NULL, owner_person TEXT NOT NULL, payer_person TEXT NOT NULL CHECK(owner_person<>payer_person), PRIMARY KEY(tenant,grp,payer_person), FOREIGN KEY(tenant,grp,ccy) REFERENCES billing_group(tenant,id,ccy));
CREATE UNIQUE INDEX document_scope ON posted(tenant,id,grp,ccy);
CREATE TABLE matched(provider TEXT NOT NULL, settlement TEXT NOT NULL, tenant TEXT NOT NULL, grp TEXT NOT NULL, ccy TEXT NOT NULL, PRIMARY KEY(provider,settlement), UNIQUE(provider,settlement,tenant,grp,ccy), FOREIGN KEY(tenant,grp,ccy) REFERENCES billing_group(tenant,id,ccy));
CREATE TABLE applied(provider TEXT NOT NULL, settlement TEXT NOT NULL, tenant TEXT NOT NULL, grp TEXT NOT NULL, ccy TEXT NOT NULL, invoice TEXT NOT NULL, FOREIGN KEY(provider,settlement,tenant,grp,ccy) REFERENCES matched(provider,settlement,tenant,grp,ccy), FOREIGN KEY(tenant,invoice,grp,ccy) REFERENCES posted(tenant,id,grp,ccy));
CREATE TABLE correction_target(tenant TEXT NOT NULL, line TEXT NOT NULL, revision INTEGER NOT NULL CHECK(revision>=1), reversible INTEGER NOT NULL CHECK(typeof(reversible)='integer' AND reversible>=0), PRIMARY KEY(tenant,line));
CREATE TABLE request_log(realm TEXT NOT NULL,actor TEXT NOT NULL,scope TEXT NOT NULL,operation TEXT NOT NULL,request_key TEXT NOT NULL,fingerprint TEXT NOT NULL,PRIMARY KEY(realm,actor,scope,operation,request_key));
```

## Production release checks

Run a clean install and an upgrade from the prior supported version on the selected DB engine. Run competing writers on separate connections against the same key. Assert one winning reservation and no partial journal. Replay after an interrupted backfill. Compare per-tenant counts, currency totals, revocation epochs and consumed coupons. Validate restore against a previous key version. A passing fixture alone is insufficient for production approval.

## M07 · Intermediate migration before M08

1. Pause affected dispatch workers. Stage group projections, settlement uniqueness, zero results, line balances, offer policies, consent evidence and commitment states. Derive receipt ownership only from trusted matches. Quarantine mixed or unidentified legacy ownership for finance reconciliation. Do not silently change posted allocations.
2. Rebuild cancellable holds from unsent intents. Move dispatched and UNKNOWN amounts into exposure exactly once by attempt reference. Reconcile provider evidence before reopening dispatch. Seed line revisions from a locked snapshot of posted corrections and net allocations. Invalidate pending approvals lacking a verifiable target version.
3. Backfill zero statements only from finalized evidence. Verify one close result per run, one active meter observation per key and no expiring committed holds. Compare issuer cash including suspense and group totals per currency. Switch readers and writers together after independent review.
4. On failure fence incompatible writers, preserve evidence and roll back only to readers supporting the new semantics. Resume by migration checkpoint. Never convert unresolved exposure back into an available balance.

## M08 · Upgrade to the final baseline

Run after M07. Stop competing writers and save a per-store checkpoint. Add nullable enrollment references, role slots, appointment limits and verification, unknown counts and job result kinds. Reconstruct them from signed approvals, verified contacts, current attempts and finalized runs. Backfill policy references from accepted versions only. Quarantine unresolved roles, ambiguous identities or terms and missing line balances. Never infer paid authority. Reconcile exposure against the provider before unblocking a restored invoice.

Enforce unique active role slots, grant scope and close result checks after the comparison succeeds. Test interrupted backfill and rerun. Keep prior readers fenced if they ignore UNKNOWN state or require invented result types. R812a validates contract shapes, calendar periods and integer amounts before contract freeze. R812b requires two PostgreSQL runs on the same build. Install from empty through M08 and upgrade a supported earlier snapshot through M07 to M08. Interrupt and resume the upgrade. Compare each run against its expected fixture for active invitation slots, payer scope, blocked invoices, unknown counts, exposure, provider references, group totals and typed close results. Race separate sessions. Record source and target versions, target migration checksum, before and after balances by group and currency, replay counts and reviewer. Fail R812b if either run stops at M07, the checksum differs from the approved M08 migration or a variance remains unexplained.
