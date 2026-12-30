# 38 Developer Portal and Integrations

පාරිභෝගික API සහ ඒකාබද්ධ සේවා

[Index](00-Architecture-Index.md) · [Previous](37-Cost-and-Profit-Management-Architecture.md) · [Next](39-Compliance-and-Trust-Center-Architecture.md)

**Revision 9 · Proposed design** · Owner — API owner · Related chapters — [06](06-SaaS-Identity-RBAC-ABAC-Architecture.md), [13](13-Shared-Data-Integration-Architecture.md), [21](21-Product-Data-Isolation-Architecture.md), [34](34-Usage-Metering-Engine-Architecture.md)

A tenant administrator requests registration and the authorized tenant owner independently approves an integration owner, environment, product, allowed operations, expiry, webhook destinations and quota. Publish versioned API contracts, sample requests with fictional data, error responses, retry guidance and deprecation dates. Separate sandbox data, credentials, events and billing from production.

## Access management

Issue a scoped service identity for machine operations. Require explicit approval before expanding scopes. Display secret values only during secure issuance and retain restricted verification material. Show key identifier, last use, expiry and owner. Rotate with a bounded overlap, confirm the replacement and revoke the old credential. Recheck product grants, rate limits and object ownership per request.

## Event delivery

Verify destination control and restrict delivery to approved endpoints. Subscribe by event type and product. Minimize payloads. Sign deliveries, include timestamp and stable event ID, and document duplicate handling. Retry transient failures with bounded backoff. Move exhausted deliveries to a review queue. Manual replay preserves the business event ID and revalidates the recipient.

Show redacted response status, next retry, usage, quota and affected versions. Notify integration owners of retirement dates and provide a migration test before disabling a version. A delivery retry must never repeat the underlying business action.

## Compatibility and retirement

Register sandbox and production consumers separately. Publish the replacement schema and allow side-by-side consumption before cutover. Dry-run subscription, consent and historical ID mappings. Freeze conflicting changes, reconcile counts, switch generation and monitor lag. Stop migration if access or totals differ. Revert compatible readers while preserving newer event data. Retire old writes only after customer notice, contract review and queue drain.

Related implementation chapters — [21](21-Product-Data-Isolation-Architecture.md), [41 · Role and Permission Matrix](41-Role-and-Permission-Matrix.md), [43 · API Contracts and End-to-End Testing](43-API-Contracts-and-End-to-End-Testing.md)

## Revision 9 · Implementation rules

Generate new clients for the v3 contract. Keep v1 and v2 consumers separate during migration. Reject unknown input properties and validate the event topic before consuming. Ignore optional response fields that the client does not understand. Give production integrations only the workload operations in their grant.

[43](43-API-Contracts-and-End-to-End-Testing.md) · [44 · Standard Product Integration Contract](44-Standard-Product-Integration-Contract.md)

## Acceptance checks

| ID | Exercise | Expected evidence |
|---|---|---|
| V38A | Rotate a production key and present the revoked one | Old key fails, new one retains only approved product scope |
| V38B | Replay a webhook after the customer removes the destination | No delivery to the retired destination or second business effect |

## Client migration

Pin each generated client to one API major. For older integrations resolve group and policy targets from verified evidence or refuse the write. Keep the original business identity across versions. Test FAILED results, future order status, statement retrieval and unknown exposure before cutover.

## Generated client contract

Pin the first client build to 3.1.0 under /v3. Test nested invoice lines, typed monthly close jobs, group appointments and UNKNOWN_ATTEMPT. Regenerate after schema changes. Never invent a missing revision or infer a document type from its identifier.
