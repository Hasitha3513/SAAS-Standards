# 30 Tenant Database Management

සමාගම් දත්ත ගබඩා නඩත්තුව

[Index](00-Architecture-Index.md) · [Previous](29-Cloud-Infrastructure-Architecture.md) · [Next](31-High-Availability-and-Disaster-Recovery-Architecture.md)

**Revision 9 · Proposed design** · Owner — Database operations · Related chapters — [02](02-SaaS-Tenant-Directory-Architecture.md), [21](21-Product-Data-Isolation-Architecture.md), [29](29-Cloud-Infrastructure-Architecture.md), [31](31-High-Availability-and-Disaster-Recovery-Architecture.md), [35](35-DevOps-and-Scalability-Architecture.md)

Maintain one inventory entry per tenant database with opaque route reference, region, active generation, schema and product revisions, minimum compatible application version, capacity, connection budget, storage trend, last verified restore and migration checkpoint.

## Fleet operations

- Create from an approved baseline. Verify the internal tenant ID, apply required migrations, configure backups and run product probes before publishing a route.
- Use capped connection pools, idle expiry and fair per-company limits. Reserve capacity for maintenance and failover. Alert on queue wait, storage headroom and backup age.
- Introduce compatible schema additions first. Roll out to a pilot group, backfill in restartable batches, compare counts and switch readers. Remove legacy fields only after all dependent applications have moved and the rollback window closes.
- Serialize migration, restore and relocation per tenant. Retain checksums and progress for each step. Stop expansion on failure. Roll back compatible application code or apply a reviewed forward repair when data changes are irreversible.

## Relocation

Confirm permitted region and destination capacity. Copy into an isolated target, synchronize changes, fence old writers and verify identity, row totals and permissions. Switch route generation once, invalidate old sessions and test both affected and unrelated tenants. Do not return to the old database after new writes without reconciliation.

## Schema rollout gate

Use the dictionary in chapter 40 for shared records. Require a migration manifest with minimum reader and writer versions, forward repair, current checkpoint and validation queries. Pilot one database, compare tenant identity, foreign references and financial totals, then widen the batch. Fence stale credentials and generations during relocation.

Related implementation chapters — [29](29-Cloud-Infrastructure-Architecture.md), [35](35-DevOps-and-Scalability-Architecture.md), [40 · Database ERD and Data Dictionary](40-Database-ERD-and-Data-Dictionary.md)

## Revision 9 · Implementation rules

Run additive migrations under one tenant maintenance lease. Check compatibility across both deploy cohorts and validate scoped relationships before flipping route generation. Rehearse one interrupted batch and forward repair on staging.

[46 · Database Migration and Integrity](46-Database-Migration-and-Integrity.md) · [51 · Infrastructure and Deployment](51-Infrastructure-and-Deployment.md)

## Acceptance checks

| ID | Exercise | Expected evidence |
|---|---|---|
| V30A | Fail one migration during a batch | Failed tenant remains isolated and retry resumes at the recorded checkpoint |
| V30B | Run an old queued write after relocation | Old generation is refused and no second writer is active |

## Upgrade checkpoint

Use chapter 46 to backfill receipt scope, exposure, zero results and line balance versions. Compare totals by tenant, group and currency before moving traffic. Leave ambiguous cash in suspense. Preserve the prior route generation fence and stop the migration on an unresolved ownership mismatch.

## Migration acceptance

Apply M08 in chapter 46 after M07. Reconcile status counts by invoice, active invitations by enrollment role, approved payer scopes and successful close result types. Stop changes to the affected tenant if any mapping is missing. Retain the writer fence during recovery.
