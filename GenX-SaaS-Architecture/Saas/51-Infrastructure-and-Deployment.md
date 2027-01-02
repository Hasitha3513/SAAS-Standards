# 51 Infrastructure and Deployment

**GenxSolutions · Revision 9** · [Index](00-Architecture-Index.md) · [Previous](50-Production-Privacy-and-Compliance.md) · [Next](52-Financial-Test-Dataset.md)

යටිතල පහසුකම් සහ නිකුතු

**Owner** · Platform operations

## Reproducible reference deployment

Use a modular shared API, separate background workers and isolated product adapters. The pilot reference is Linux containers, PostgreSQL with a provider database and one database per customer, a transactional outbox backed by PostgreSQL workers, protected object storage and an OpenTelemetry collector. A cache is optional and never authoritative. These are engineering defaults, not a hosting purchase. No live region or vendor has been selected.

```mermaid
flowchart LR
  Browser --> Edge --> API
  API --> Directory[(Provider database)]
  Directory --> Worker
  Worker --> Adapter
  Adapter --> TenantDB[(Verified company database)]
  Worker --> Gateway[Simulated payment provider]
  Worker --> Store[Private object storage]
  API --> Monitor[Telemetry collector]
  Worker --> Monitor
```

| Environment | Initial placement | Isolation and promotion |
|---|---|---|
| Development | API, worker, Link and sample adapter, provider DB and two disposable tenant DBs | Synthetic seed only. Fake payments and delivery sinks |
| CI | Fresh database namespace per job | Deny live provider credentials. Destroy on completion |
| Staging | Two API replicas and two workers across failure domains, production-compatible schema | Identical build digest with distinct keys, endpoints and synthetic traffic |
| Production proposal | At least two failure zones, edge filtering, private DB endpoints, fenced primary and standby, independent backup vault | Approved market placement, capacity, recovery drill and release decision required |

## Deployment inputs and limits

Record image digest, schema range, migration checksum, environment, region manifest, domain, TLS reference, issuer and audience, database secret references, pool limit, queue leases, object store reference, collector endpoint and gateway mode. Fail startup on mixed environments or missing secrets. Never place private values in source or templates.

Pilot connection budget example per database host: 200 available, reserve 40 for recovery and 20 for migrations and monitoring. Limit combined live service pools to 140, initially 2 API replicas × 30 plus 2 workers × 20 plus 2 adapters × 20. These are host totals across companies. Use bounded shared pools with verified routing and idle eviction. Before scaling replicas, adjust per-instance limits to retain the reserve. Measure actual demand before procurement.

## Deployment procedure

1. Provision isolated networks, policy-approved storage, access identities and immutable backup targets through reviewed infrastructure definitions. Restrict management access. Confirm secret rotation and rollback references.
2. Apply chapter 46 migrations to a pilot group. Start the compatible API, then workers with delivery paused. Check liveness without dependencies and readiness with required dependencies, schema range and current writer generation.
3. Verify both products, one restricted tenant, billing previews and queue age. Enable synthetic delivery. Increase traffic only while chapter 31 targets and chapter 35 stop criteria hold.
4. On a breach pause expansion and affected dispatch, return to the last compatible build and reconcile pending work. Do not downgrade data blindly. Restore through the independent runbook in chapters 15 and 31.
5. Capture cost per environment from compute hours, database and storage usage, transfer, observability, messaging, recovery and gateway costs. Require an approved operating budget and alert owner before enabling real services.

## G3 · Production authorization

Use a production-compatible PostgreSQL staging cluster, provider simulator and two isolated synthetic product adapters. Verify both a clean installation through M08 and an upgrade through M07 to M08 under R812b. Test failover with Chapter 31 fencing, scoped permission denial, load and recovery against approved targets. Record measured latency, lost interval, recovery time, queue age, reconciliation delta, build and environment. Attach the chapter 50 market manifest. Release operator checks operations, finance and privacy sign-offs for the exact build. Begin with an approved cohort. Pause dispatch and isolate the affected scope on any duplicate effect, stale grant or unexplained financial difference. Resume only after reconciliation and reviewed recovery.

## First rollout sequence

Deploy the 3.1.0 clients and compatible M08 readers in staging. Prove enrollment and a first monthly invoice with one product, then add a second adapter and tenant for chapter 52. Verify payment recovery on separate sessions. Require R812b evidence before a paid cohort and R814 approval before production.

## Technology selection for each new product

Use supported stable releases at implementation time. The following reference choices were reviewed on 2027-01-02. They are candidates for a new TypeScript product. Existing products may retain a supported stack when it meets the same integration, recovery and isolation tests.

| Layer | Reference choice and source | Acceptance check |
|---|---|---|
| Web client | TypeScript, [React 19](https://react.dev/versions) and [Vite 8.4](https://vite.dev/releases) | Browser support, keyboard navigation, bundles, dependency compatibility and client contract tests |
| API and workers | [Node.js 26 LTS](https://nodejs.org/en/about/previous-releases) for a TypeScript service | Confirm supported runtime, driver compatibility, graceful worker drain and queue replay |
| Durable storage | [PostgreSQL 19](https://www.postgresql.org/support/versioning/) where supported by the selected host | Verify extensions, migrations through M08, competing transactions, backup and timed restore |
| Integration and operations | Chapter 43 OpenAPI document, Linux containers, transactional outbox and OpenTelemetry | Verify generated clients, isolation, telemetry redaction and release rollback |

At kickoff and before each upgrade, consult the official release pages again. Record the selected exact patch, source, support horizon, package lock, image digest, owner and fallback version in the product repository. Check provider and extension availability before adoption. Test migration and rollback in staging. Adopt a newer major only after compatibility and recovery checks pass. Keep technology versions independent of the shared API contract version.
