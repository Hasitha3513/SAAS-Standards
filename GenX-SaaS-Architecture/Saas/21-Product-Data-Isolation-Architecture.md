# 21 Product Data Isolation

එකම සමාගමේ products අතර දත්ත වෙන් කිරීම

[Index](00-Architecture-Index.md) · [Previous](20-Subscription-Lifecycle-Architecture.md) · [Next](22-User-License-Management-Architecture.md)

**Revision 9 · Proposed design** · Owner — Platform lead · Related chapters — [02](02-SaaS-Tenant-Directory-Architecture.md), [06](06-SaaS-Identity-RBAC-ABAC-Architecture.md), [13](13-Shared-Data-Integration-Architecture.md), [30](30-Tenant-Database-Management-Architecture.md)

Retain a separate database per company. Within it keep a shared identity area plus product-owned schemas or equivalent permission boundaries. Only the identity service maintains membership. Each product receives an approved projection such as member ID and display name.

## Access contract

| Surface | Required decision |
|---|---|
| API and database | Resolve tenant from session, product from authorized route and permitted operation from current grants. Select the product workload identity |
| Background work | Carry tenant, product, route generation and operation ID. Recheck current grants and destination before applying delayed work |
| Files, exports and indexes | Namespace by tenant and product. Recheck recipient and scope at download |
| Cache and connection pools | Include scope and generation in keys. Reset connection state before reuse. Reject mismatched resources |

A shared invoice view reads only billing projections. It cannot open a product session. Cross-product sharing requires a recorded producer, consumer, field allowlist, purpose, expiry and revocation action. Revoke derived access and invalidate cached projections when withdrawn.

## Containment

Stop the affected job or route on a scope mismatch. Keep correlation metadata and alert operations without copying the foreign data into logs. Verify a second company and sibling product before reopening.

## Isolation contract

Require tenant and product on all product records, jobs and service actions. Company-level billing items use a distinct authorized scope. Resolve a paid group via a verified payer grant. Test with identical local IDs across two companies and across sibling products. Include exports, cache resets and queued operations in the denial tests.

Related implementation chapters — [28](28-Central-Service-Failure-Management-Architecture.md), [40 · Database ERD and Data Dictionary](40-Database-ERD-and-Data-Dictionary.md), [41 · Role and Permission Matrix](41-Role-and-Permission-Matrix.md)

## Revision 9 · Implementation rules

The transport validates a product hold envelope and its payload. The receiver additionally verifies route ownership, generation and revision before any mutation. Quarantine mismatches. Verify both product and tenant subjects on every private job result.

[43](43-API-Contracts-and-End-to-End-Testing.md) · [44 · Standard Product Integration Contract](44-Standard-Product-Integration-Contract.md)

## Acceptance checks

| ID | Exercise | Expected evidence |
|---|---|---|
| V21A | Run a Link-only worker against Product B with the same local record ID | No B data is returned or changed and the denial is logged |
| V21B | Revoke sharing after generating an export | Download is denied and unaffected product access continues |

## Isolation regression

Use two groups in A with identical currency and tenant B with colliding local IDs. Alternate previews, suspend one product and revoke one member. Assert no cross-group prices, cross-tenant results or sibling revocation. Include a queued operation with an obsolete route generation.

## Scope denial tests

Replay an invitation with another tenant’s enrollment ID. Try an appointment with another billing group and read an invoice after a grant is revoked. Reject all three without creating records or revealing foreign recipients. Keep the original product and other authorized groups available.
