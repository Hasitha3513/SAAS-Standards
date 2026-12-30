# 44 Standard Product Integration Contract

**GenxSolutions · Revision 9** · [Index](00-Architecture-Index.md) · [Previous](43-API-Contracts-and-End-to-End-Testing.md) · [Next](45-Identity-and-Session-Architecture.md)

අලුත් product එකක් සම්බන්ධ කිරීම

**Owner** · Platform engineering and each product lead

A product adapter is the boundary between GenxSolutions and a product such as Link. The platform owns users, paid assignments, rates, entitlements, holds, invoices and financial events. The product owns domain records, action permissions, migrations and its readiness probe. A second product must integrate through the same handlers without adding product-specific logic to the calculator.

## Registration manifest

RegisterProduct takes a previously reviewed manifestRef. Resolve it to a frozen version containing product code, team, on-call contact, environment, base endpoint reference, approved regions, identity audience, contract major, schema range, migration ID, action allowlist, supported meters, export format, retention policy and lifecycle handlers. Validate ownership and regional compatibility before activating a workload. Use different sandbox and production identities. Changing a referenced artifact invalidates its approval.

## Invocation

Chapter 43 defines ApplyProductOperation and ReadProductOperation. The platform provisioning worker calls the internal product gateway using its workload identity. The gateway validates audience, environment, tenant, product, operation and route generation before dispatch. The destination independently verifies its local tenant and fencing generation. Client software cannot select a database.

Example for POST /v3/internal/tenants/A/products/link/operations with Idempotency-Key op-42

```json
{"operationId":"op-42","action":"ENTITLE","routeGeneration":3,"expectedRevision":8,"grantRef":"approved-grant-9","correlationId":"order-21"}
```

```json
{"operationId":"op-42","state":"APPLIED","revision":9,"retryable":false,"correlationId":"order-21"}
```

| Action | Preconditions | Result and recovery |
|---|---|---|
| HEALTH / READY | Authorized probe, correct route | Return dependency or schema readiness, without customer data or revision advance |
| PROVISION | Reserved tenant and approved order | Create once, retain prior standalone service, keep new access dark |
| ACTIVATE / ENTITLE | Verified grantRef, approved revision and prepared environment | Stage or apply the matching effective grant. Central publish remains the access gate |
| SUSPEND | Affected scope and hold exist | Revoke product access and queued privileged work. Preserve data and other products |
| RESUME | Fresh central decision including all remaining holds | Re-enable only currently eligible actions. Reject stale commands |
| EXPORT | Approved case and scoped approvalId | Return an opaque, expiring artifactRef. Reauthorize download |
| ERASE | Verified disposal order, approvalId and hold review | Erase eligible records, retain minimal proof. Never delete a sibling product or shared identity |

Persist operationId uniquely per tenant and product. The transport request key must equal operationId. Save the request fingerprint and original result. A retry with different input conflicts. A PENDING response requires polling the same operation. Timeout is not failure evidence. Retry a retryable failure only after reconciling the operation state. Recheck current access before returning any saved artifact. New mutations require expectedRevision equal to the product’s last committed revision. Reject mismatches with 409. Use a fresh operation ID after a deliberate replan.

## Integration acceptance

Create A/Link and A/Product B plus B/Link. Deliver the same provision twice, expire a grant, then submit an old resume after route relocation. Verify a single environment per product, no stale write and unchanged sibling usage. Force one failed bundle component, confirm chapter 27 compensation, and exercise export and deletion with one held record. Record environment, build, revision and outcome before enabling live traffic.

## F4 · Revocation and errors

Use the action table above as the wire vocabulary. A temporary product pause is SUSPEND. For a single member, invalidate their grant and sessions centrally first. ENTITLE carries grantRef to the revised, scoped grant including its removed subject and effective revision. The adapter validates scope and revision, removes only that member’s rights and queued work, then acknowledges. Preserve all other principals. A stale RESUME cannot recreate a removed grant. Never use ERASE for access revocation.

On FAILED include failureCode, correlationId, current revision and retryable. Use STALE_REVISION or WRONG_SCOPE with retryable false, and DEPENDENCY_UNAVAILABLE with retryable true. Never expose exception details. Reconcile the saved operation before issuing a successor. An approved EXPORT returns artifactRef only after APPLIED. Test duplicate ENTITLE, stale generation and one member leaving a two-member product.

## Provisioning boundary

IssueEnrollmentInvite executes in the directory service before product activation and never reaches a product adapter. No synthetic order or additional adapter action is needed. Verify that initial role acceptance alone cannot cause PROVISION, ACTIVATE or ENTITLE.
