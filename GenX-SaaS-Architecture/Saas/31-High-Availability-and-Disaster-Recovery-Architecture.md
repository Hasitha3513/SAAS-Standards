# 31 High Availability and Disaster Recovery

සේවා අඛණ්ඩතාව සහ ආපදා ප්‍රතිසාධනය

[Index](00-Architecture-Index.md) · [Previous](30-Tenant-Database-Management-Architecture.md) · [Next](32-Privileged-Access-Management-Architecture.md)

**Revision 9 · Proposed design** · Owner — Reliability lead · Related chapters — [15](15-Shared-Continuity-Architecture.md), [28](28-Central-Service-Failure-Management-Architecture.md), [29](29-Cloud-Infrastructure-Architecture.md), [30](30-Tenant-Database-Management-Architecture.md)

For each tier and dependency record availability objective, measurement window, exclusions, maximum restoration time (RTO), acceptable data loss interval (RPO), alert owner, exercise frequency and customer update cadence. Mark unapproved targets as pending. Do not publish them as commitments.

## Resilience design

Distribute redundant application instances across independent failure zones. Monitor replicas for lag. Automate failover only when the old writer is fenced, the target is healthy and loss stays within the approved bound. Otherwise escalate for incident-command review. Retain independently protected backups with tested keys. Replication alone cannot recover an earlier clean state.

## Shared recovery drill

1. Declare impact and start the recovery clock. Post a customer-safe update on an independently hosted status page. Freeze writes, automatic collection and outbound jobs.
2. Restore identity and directory state. Validate route generations, apply subsequent revocations and confirm the correct tenant before enabling any product.
3. Restore required company stores using chapter 15. Compare billing and usage checkpoints, provider settlements, deletion records and pending orders across recovery points.
4. Probe two companies and at least two products. Reopen in stages, reconcile backlogs and verify there is only one active writer.
5. Report actual recovery duration and data loss against the tier. Publish closure and assign corrective actions with retest dates.

## Pilot service objectives

Use the table below as engineering targets, subject to load tests and commercial approval. Measure monthly valid requests served successfully divided by eligible requests. Include timeouts and server errors. Exclude rejected invalid requests. Report empty windows as no data. Measure P95 across eligible requests at the edge. RTO runs from interruption to verified service. RPO measures the lost interval against confirmed data. Page the on-call owner immediately on isolation loss or missing recovery evidence. Escalate to incident command on missed acknowledgement.

| Pilot tier | Monthly availability | Edge P95 | RTO | RPO | Critical acknowledgement |
|---|---:|---:|---:|---:|---:|
| Standard | 99.9% | 500 ms | 4 hours | 1 hour | 2 hours |
| Enterprise | 99.95% | 300 ms | 1 hour | 15 minutes | 30 minutes |

Run a quarterly pilot restore and after material architecture changes. During an active major incident update the status page every 30 minutes under the pilot policy. Shared dependencies must meet the strictest affected tier. Never treat RPO as permission to write off an unreconciled receipt.

Related implementation chapters — [15](15-Shared-Continuity-Architecture.md), [28](28-Central-Service-Failure-Management-Architecture.md), [35](35-DevOps-and-Scalability-Architecture.md)

## Revision 9 · Implementation rules

Exercise failover during an in-flight automatic attempt. Fence old workers, preserve the unresolved dispatched exposure and compare external statements before allowing another debit. Publish observed recovery time, lost interval, error budget and reconciliation outcomes.

[51 · Infrastructure and Deployment](51-Infrastructure-and-Deployment.md) · [53 · Automated Testing and Release Pipeline](53-Automated-Testing-and-Release-Pipeline.md)

## Acceptance checks

| ID | Exercise | Expected evidence |
|---|---|---|
| V31A | Fail a primary with a lagging replica beyond approved loss | Unattended promotion stops and the incident owner is alerted |
| V31B | Restore the billing store from before a settled receipt | Provider reconciliation restores the receipt once before automatic collection resumes |

## Restore drill

Restore during a 10,000 unknown debit, a 3,000 protected dispute and a committed future order. Check exposure survives, available is zero and the old worker is fenced. Confirm one settlement and one scheduled outcome after replay. Record measured recovery time and loss against approved targets.

## Partial exposure failover

Interrupt the writer after a 3,000 timeout against a 10,000 invoice. On restore verify zero electronic availability, retained 3,000 exposure and no second dispatch. Check another invoice remains usable. Replay provider success twice and observe one allocation and 7,000 remaining.
