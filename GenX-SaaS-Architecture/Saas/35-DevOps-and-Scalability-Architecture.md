# 35 DevOps and Scalability

මෘදුකාංග නිකුතු සහ ධාරිතා පරීක්ෂණ

[Index](00-Architecture-Index.md) · [Previous](34-Usage-Metering-Engine-Architecture.md) · [Next](36-Enterprise-Procurement-Architecture.md)

**Revision 9 · Proposed design** · Owner — Release manager · Related chapters — [14](14-Shared-Frontend-Architecture.md), [16](16-Shared-Acceptance-Architecture.md), [29](29-Cloud-Infrastructure-Architecture.md), [30](30-Tenant-Database-Management-Architecture.md), [31](31-High-Availability-and-Disaster-Recovery-Architecture.md)

Keep development, automated test, staging and production isolated. Promote the same verified build through environments using separate configuration and credentials. Provision infrastructure from versioned definitions and compare deployed resources with the approved state.

## Delivery pipeline

1. Review code, dependencies, secrets, access changes and migration compatibility. Generate the component inventory and build evidence in chapter 14.
2. Run contract, accessibility, tenant isolation, billing replay and restore checks with synthetic companies. Exercise mixed application versions against the expanded schema.
3. Define a release cohort, observation window, baseline, error and latency limits, queue age limit, rollback owner and feature flag expiry. Start with a small approved cohort.
4. Compare the pilot with unaffected traffic. Stop immediately on isolation failure, duplicate settlement or verification failure. Pause on a breached performance limit. Disable the affected flag or return to the last compatible build.
5. Expand by cohort after review. Retire obsolete flags and defer destructive migrations until rollback no longer needs the prior schema.

## Capacity plan

Record expected tenants, concurrency, requests per second, database pool limits and month-end volume. Test steady load, spikes, one large tenant, sustained usage and recovery after saturation. Measure tail latency, error rate, queue delay and cost per workload. Approve scaling bounds and spare capacity before launch.

## Release policy

Pilot workload target is 100 synthetic companies, 1,000 concurrent sessions and 200 requests per second for 30 minutes followed by a five-minute double-rate spike and overlapping monthly closes. Compare observed P95 with chapter 31. Page operations and stop expansion on five consecutive minutes above target, queue age over 120 seconds or database pool saturation above 85%. Any unauthorized disclosure or duplicate payment stops immediately. Freeze ordinary releases when the monthly error budget is spent. Resume after remediation, repeat evidence and reliability review. These targets are test inputs, not measured results.

Related implementation chapters — [31](31-High-Availability-and-Disaster-Recovery-Architecture.md), [40 · Database ERD and Data Dictionary](40-Database-ERD-and-Data-Dictionary.md), [43 · API Contracts and End-to-End Testing](43-API-Contracts-and-End-to-End-Testing.md)

## Revision 9 · Implementation rules

Require schema compatibility, invalid-event rejection, optional response field tolerance and the two-company fixture before promotion. Exercise the database race suite on the selected database engine. Offline examples alone cannot authorize production.

[46 · Database Migration and Integrity](46-Database-Migration-and-Integrity.md) · [53 · Automated Testing and Release Pipeline](53-Automated-Testing-and-Release-Pipeline.md)

## Acceptance checks

| ID | Exercise | Expected evidence |
|---|---|---|
| V35A | Pilot causes a latency breach for one product | Expansion stops and rollback is verified against the unaffected group |
| V35B | Replay month-end traffic during an application upgrade | Old and new workers produce exactly one close per tenant, billing group, currency and local month |

## Promotion gate

Regenerate v3 clients, compare the previous contract and run chapter 53 on every change. Require independent PostgreSQL sessions for competing payments and credits. Replay through a worker restart. Halt promotion on duplicate side effects, stale authority or unreconciled group balances.

## Promotion sequence

Run R812a with the contract suite before generating the release candidate. Run R812b against clean and upgraded production-compatible databases before the paid pilot. Retain both results with the build digest. A green fixture run cannot substitute for an upgrade trace.
