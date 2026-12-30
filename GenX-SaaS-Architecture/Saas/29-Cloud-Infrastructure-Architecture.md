# 29 Cloud Infrastructure

සේවා, දත්ත ගබඩා සහ ජාල සීමා

[Index](00-Architecture-Index.md) · [Previous](28-Central-Service-Failure-Management-Architecture.md) · [Next](30-Tenant-Database-Management-Architecture.md)

**Revision 9 · Proposed design** · Owner — Platform architect · Related chapters — [01](01-SaaS-System-Architecture.md), [21](21-Product-Data-Isolation-Architecture.md), [28](28-Central-Service-Failure-Management-Architecture.md), [30](30-Tenant-Database-Management-Architecture.md), [35](35-DevOps-and-Scalability-Architecture.md)

Separate the GenxSolutions admin workspace, customer portal, shared services and product applications. Start with independently permissioned modules and workers. Split deployments when release cadence, fault isolation or measured load warrants it.

## Request and event paths

```mermaid
flowchart TD
  A[Staff console] --> G[Protected edge and API gateway]
  B[Customer portal] --> G
  C[Product clients] --> G
  G --> I[Identity and scope checks]
  I --> M[Directory and catalogue]
  I --> P[Product modules]
  I --> F[Billing and payments]
  M --> D[(Provider storage)]
  F --> D
  P --> R[Verified route]
  R --> T[(Company database)]
  D --> W[Outbox worker]
  W --> Q[Durable queue]
  Q --> N[Delivery and reconciliation]
```

## Deployment boundaries

Expose only approved edge endpoints behind traffic filtering, rate limits and load balancing. Cache public static assets separately from private responses. Keep databases, queues, scoped object storage and cache private. Give workers separate identities and restrict outbound destinations. Isolate production credentials, keys and backups from development, testing and staging.

Platform operations owns network, secrets and recovery. Product teams own application releases and schema compatibility. Finance owns payment reconciliation. Each deployment declares its dependency health, version, rollback target and capacity limits.

Scale request workers on latency and saturation. Scale queued work on age and depth with per-company fairness. Reserve database capacity for recovery. Monitor request traces across modules without copying private payloads into diagnostics.

## Keys and credentials

Maintain an inventory of owner, workload, environment, vault reference, active version, expiry, rotation and recovery reviewer. Use separate references for databases, gateway credentials, webhook keys, TLS certificates and backup encryption. Alert at 30, 14 and 7 days before expiry in the pilot. Introduce the new version, verify on a pilot worker, drain old pools, revoke superseded credentials and verify denial. Keep required historical decryption capability under restricted recovery authority until protected copies expire. Test restore with a prior key version and record redacted evidence. If the primary identity service fails use independently controlled recovery identities under dual approval and short expiry. See [OWASP secrets lifecycle guidance](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html).

Related implementation chapters — [30](30-Tenant-Database-Management-Architecture.md), [32](32-Privileged-Access-Management-Architecture.md), [40 · Database ERD and Data Dictionary](40-Database-ERD-and-Data-Dictionary.md)

## Revision 9 · Implementation rules

Apply the reference topology with an explicit per-host connection budget and environment-specific workload identities. Route the product operations contract only through the private gateway. Keep public tenant API credentials separate.

[44 · Standard Product Integration Contract](44-Standard-Product-Integration-Contract.md) · [51 · Infrastructure and Deployment](51-Infrastructure-and-Deployment.md)

## Acceptance checks

| ID | Exercise | Expected evidence |
|---|---|---|
| V29A | Disable the admin catalogue editor | Existing authorized product work continues while unverifiable new quotes stop |
| V29B | Saturate one tenant's queue allocation | Another company meets the approved service objective and recovery capacity stays available |

## Worker separation

Give quote, payment, scheduled activation and meter workers independent queue limits. Export oldest pending age and blocked scope counts. Restrict catalogue cache entries to immutable versions. Prevent shared edge caching of quotes, statements and private case results.

## Operational signals

Monitor unresolved attempt age per provider, blocked invoice count, enrollment retries and incomplete close projections by environment. Alert the owning queue and track resolution time. Keep payer identities, invoice contents and invitation secrets outside metric labels.
