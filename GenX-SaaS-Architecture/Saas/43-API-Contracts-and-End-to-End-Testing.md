# 43 API Contracts and End-to-End Testing

**GenxSolutions · Revision 9** · [Index](00-Architecture-Index.md) · [Previous](42-Billing-Calculation-and-Payment-States.md) · [Verification register](16-Shared-Acceptance-Architecture.md)

## Revision 9 · v3 interface guide

Use the OpenAPI document below for new implementations. Contract 3.1.0 is the pre-launch v3 baseline. Regenerate clients before use. Version 3 requires receipt scope, explicit exposure, plan targets and adapter error codes. Use separate client generation and contract tests during the v2 transition. Keep previously deployed major versions isolated during migration. Do not map an unrecognized charge to a seat or infer authorization from a legacy token.

| Need | Operation | Authority and behavior |
|---|---|---|
| Quote and accept | QuotePreview → AcceptQuote | Verified group grant, current quote fingerprint and consent |
| Observe work | ReadJobs / ReadOrderStatus | Private initiating actor and original permission / sanitized authorized group view |
| Billing portal | ReadBalance, ListInvoices, ReadInvoice | Evaluate active group grant on every read. Never duplicate group credit on each invoice |
| Customer payment | StartPayment | MANUAL or ONE_TIME. Never implies recurring consent |
| Scheduled debit | AutoDebit | Private worker and live mandate under chapter 47 |
| Support | ExplainLine | Assigned open case and exact linked line. No general invoice access |
| Correction | PrepareAdjustment → ReviewAdjustment → PostAdjustment | Independent approval and worker-only posting |
| Adapter | ApplyProductOperation / ReadProductOperation | Internal provisioning identity, verified route and product scope |

For every operation evaluate x-permission through chapter 41. Validate request fields before durable processing. Apply service-level invariants after structural validation, including endsAt strictly after effectiveAt, approved scope, parent dependencies, grant and revision freshness, currency precision, remaining balance and approved market. Unsupported fields in commands fail validation. Clients ignore unrecognized optional response fields. Producers still serialize only reviewed public fields and test for accidental private output.

## How a new product joins GenxSolutions

1. Register a provider product code, owner team, API major version, data schema, meter definitions, supported regions and product action allowlist. Register dev and production workloads separately. Never reuse an existing product code.
2. Implement HEALTH, READY, PROVISION, ACTIVATE, ENTITLE, SUSPEND, RESUME, EXPORT and ERASE exactly as defined in chapter 44. Each consumes an operation ID, tenant, product, route generation, expected revision and correlation ID. Return state, resulting revision, retryability and, on FAILED, a redacted failure code. Repeating the same operation must return the saved result. Product code cannot set shared prices, grant platform roles or confirm payments.
3. Implement product-owned storage migrations behind the verified route. Check tenant and product access on every request. Keep shared identity, catalogue, entitlement decisions, invoice creation and collections in shared services.
4. Publish a sandbox plan, assign synthetic users, run the scenarios below, test withdrawal, then complete the staged release in chapter 35. No unapproved product can receive production events.

## HTTP contract

The embedded [OpenAPI 3.1](https://spec.openapis.org/oas/v3.1.0.html) document covers the shared pilot operations. The sandbox URL is a placeholder. Path IDs are opaque identifiers. Resolve tenant context from verified grants and compare with the path. Registration uses a provider-reserved ID. API summaries identify chapter 41 permissions. Workload-only endpoints require authenticated workload identity. Portal authentication is independent of product sessions. Resolve all relationships on the server. Never accept caller-calculated invoice fees.

All POST operations require Idempotency-Key. Key uniqueness by realm, actor, scope, operation and request key only. Compare the fingerprint of path, query and body against the saved row as specified in chapter 49. On retry recheck authorization before returning the stored result. Same key with changed body returns 409. Keep a replay record for at least the documented retry horizon (pilot 30 days) and durable business IDs beyond that. 202 means pending, with Accepted.jobId as the stable job identifier. GET jobs/{jobId} returns state, revision and correlation ID. Terminal states SUCCEEDED, FAILED and CANCELLED end polling. After success return Job.resourceId separately and retain Job.jobId. Do not use a job receipt as evidence of payment.

| HTTP | Error.code and behavior |
|---|---|
| 400 / 422 | INVALID_REQUEST or POLICY_REJECTED. Correct inputs. Reject invalid calendar dates, ambiguous scopes, missing approvals and mismatched relationships |
| 401 / 403 | AUTH_REQUIRED or FORBIDDEN. No cached privileged fallback |
| 404 | NOT_FOUND for absent or foreign objects. No tenant details |
| 409 | REVISION_CONFLICT, KEY_REUSED, QUOTE_EXPIRED or UNKNOWN_ATTEMPT. Wait for provider reconciliation on UNKNOWN_ATTEMPT. Reload the resource or issue a fresh preview |
| 429 / 503 | THROTTLED or UNAVAILABLE. Observe Retry-After, retain the same key, retry with bounded jitter. Stop after five attempts and route to review |

Invoice list defaults to 25, maximum 100. Order by immutable issue time then ID. Bind opaque cursors to scope, filter and snapshot and reject mismatches. Amounts are positive or zero in minor units. A correction has a positive magnitude and explicit direction. Timestamps must include an offset and are normalized to UTC. No arbitrary user IDs may be supplied as approvers. Validate the referenced approval record.

## Admin workflow and product contract

Create the product and plan drafts against a new provider catalogue revision. IDs on the wire are opaque strings. The fixture aliases A, B, G1–G4 and link resolve to seeded UUIDs. Production encodes the actual UUIDs. DraftOffer updates one rule and returns the new revision. Express percentages in basis points, so 1,000 means 10%. The server validates chapter 19 parameters, same-draft policyRef during editing and approved immutable policyRef at sale, component compatibility, currencies, expiry, minimums and total discounts. Store extended coupon, eligibility, pack and cap settings as typed policy versions through the admin editor. An unknown reference or caller-supplied executable expression is invalid. Simulation reads a named synthetic fixture. Submit, approve as another actor, then schedule against the expected live revision. An approval result ID refers to the approval, not to the catalogue.

Example DraftOffer request for a 14-day Link trial, with summary-only access for three days after expiry

```json
{"catalogueId":"cat-6","expectedRevision":2,"rule":{"kind":"TRIAL","scope":"PRODUCT","code":"LINK-14","productIds":["link"],"effectiveAt":"2027-04-01T00:00:00+05:30","trialDays":14,"readDays":3,"enabled":true}}
```

A tenant order references only an approved quote. ReserveQuota returns a reservation ID. SubmitUsage must match its source, event key and units. Validate event time against the trusted source. RecordMandate stores approved limits, provider references and separate consent, never raw payment credentials. Private job reads require job.read under chapter 45. A separate order.read route exposes a limited commercial status to a permitted group reader.

## One monthly close

POST /v3/tenants/A/monthly-closes with Idempotency-Key close-A-G1-April and a synthetic billing workload credential.

```json
{"groupId":"G1","currency":"LKR","period":"2027-04-01"}
```

Accepted response, HTTP 202

```json
{"jobId":"job-1","state":"PENDING","revision":1,"correlationId":"corr-1"}
```

## Revision 9 · Command bindings

- CreateCatalogue, DraftPlan, DraftPolicy and DraftOffer return Result.id for the saved object and Result.revision for the updated draft. Validate all cross-field choices against chapter 19 at draft validation and publication. RollbackPublication returns the newly published catalogue ID and live revision.
- CaptureConsent returns the consent ID. Verify the evidence, target terms and current authorized payer. A quote consent targets its exact fingerprint. A pre-registration signer is verified through chapter 03. Consent for recurring debit is independent of acceptance.
- ConfirmReceipt requires groupId and approvalId. Unmatched bank events use the restricted settlement inbox in chapter 47. Reject any target outside the approved match. Invoice and Balance report reservedMinor for unsent holds, exposureMinor for dispatched attempts and availableMinor after applying the UNKNOWN block and both amounts. A posted invoice line exposes balanceRevision for corrections. PrepareAdjustment.expectedRevision targets the line balance. ReviewAdjustment and PostAdjustment compare draft revisions.
- ResolveUsage records UNKNOWN or confirmed FAILED against a reservation. SubmitUsage commits success. RecordSnapshot creates or supersedes a local daily observation under chapter 48. Each returns the affected ID, state and revision.
- ReadStatement returns the immutable zero result for one group and month. Close jobs in SUCCEEDED carry resultKind and resourceId. Clients must not infer document type from the ID. Former-member requests enter the separately verified officer procedure in chapter 50.

## Final v3 bindings

- IssueEnrollmentInvite is workload-only. Resolve role and enrollment against the tenant path and current generation. Return Result.id for the invitation. No recipient, product, order or token may be supplied. The command creates no seat.
- AppointPayer uses expectedRevision of the group from the owner’s verified group settings. RevokePayer uses the grant revision. Read both through the owner administration console under billing.delegate with tenant and group checks. Expose only group revision, currency, authorized grant IDs, masked payer, ceiling, expiry and revision. Recheck both revisions at submission.
- ReadDraftPolicy returns the immutable settings, policy ID and catalogue revision for reload. For editor defaults and effective policy validation follow chapter 19. Malformed settings return 422. Reject a changed draft under an old revision with 409.
- Invoice detail and list use PostedLine with balanceRevision. Preview and ZeroStatement continue to use Line. collectionBlock describes uncertainty on one invoice. Sum effective invoice availability for Balance. Reject a new ONE_TIME or AutoDebit request blocked before acceptance with HTTP 409 UNKNOWN_ATTEMPT and retryable false. After HTTP 202, report a later pre-dispatch block through ReadJobs using the original jobId, state FAILED and errorCode UNKNOWN_ATTEMPT without resourceId. Never change the original HTTP response or classify the earlier uncertain debit as failed. MANUAL instructions are informational and follow chapter 47.
- ReadJobs includes initiatingOperation on every response. Only successful CloseMonthlyPeriod returns resultKind, required alongside resourceId. Use the original authorized group and period for ReadStatement and check the returned ID. Other terminal successes still require resourceId. Return an error and open review on an inconsistent persisted result.

## Events and delivery

Every event has unique eventId, schemaVersion, aggregateId, aggregateRevision, tenantId, type, occurredAt, correlationId and payload. Product work also requires productId and routeGeneration. Version 1 topics invoice.posted and hold.changed use InvoicePosted and HoldChanged below. Product scope requires productId. Sensitive events are internal unless explicitly projected for an approved recipient. Payment webhooks enter a provider-specific adapter, verify origin and account, persist inbox and acknowledge after durable acceptance. Reconcile to a trusted receipt before applying chapter 42. Do not expose internal receipt confirmation to a browser.

```json
{"eventId":"e-1","schemaVersion":1,"aggregateId":"inv-1","aggregateRevision":1,"tenantId":"A","type":"invoice.posted","occurredAt":"2027-05-01T01:00:00Z","correlationId":"corr-1","payload":{"invoiceId":"inv-1","currency":"LKR","totalMinor":2090000}}
```

Sign outbound deliveries using managed keys. Verify endpoint ownership, allowlist destinations, restrict outbound traffic and recheck grants before each retry. Pilot retry delays are 1, 5, 30 and 120 minutes, then manual review. Replay preserves event ID. For a new major API or event version publish a migration guide, run parallel compatibility tests, warn owners 90 and 30 days ahead as pilot targets, then retire only after approved contract checks. Additive optional response fields must be tolerated. Reject unsupported request shapes and quarantine unknown schema versions.

## Standalone company purchases

Terms.items is a nonempty collection of typed entries. PRODUCT_SEAT alone carries plan, positive seat count and term. PRODUCT_ADDON requires a valid parent product. COMPANY_ADDON has no product or seat. USAGE_CHARGE enrolls an approved meter and cap, never a caller-entered bill. ONE_TIME_SERVICE has an optional product association. Reject duplicate base products and conflicting entries. Price and annual basis come from published rules. COMPANY offers omit productIds. A standalone training offer is an ADDON with term ONCE. Validate each item against the offer scope and term.

Example A/G2 with no seat

```json
{"groupId":"G2","currency":"LKR","effectiveAt":"2027-04-01T00:00:00+05:30","items":[{"kind":"COMPANY_ADDON","offerId":"support-1000","units":1}]}
```

Example A/G3 with no product subscription

```json
{"groupId":"G3","currency":"USD","effectiveAt":"2027-04-01T00:00:00+05:30","items":[{"kind":"ONE_TIME_SERVICE","offerId":"training-20","units":1}]}
```

Use the approved pilot price versions, register the customer’s verified consent, accept both quotes and persist the completed training occurrence before close. A product order uses the chapter 44 adapter. A standalone service uses a service fulfillment record. Only completion of the relevant service triggers a one-time charge.

## Repeatable end-to-end pilot

Use a controlled Asia/Colombo clock, April 2027, isolated databases, simulated gateway and synthetic recipients. Register A with Link and Product B, B with Link only. Create the agreed groups before preview. In A/G1 use the chapter 18 April example with no tax or discounts and two-decimal LKR. Use QuotePreview and AcceptQuote for A/G2 LKR with a separate company-wide support fee of LKR 1,000 and A/G3 USD with an accepted training order for USD 20, both untaxed synthetic fixtures. B/G4 has four full-month Link seats. Run a second time after restoring to the starting snapshot. Use a fresh environment for each independent test in chapter 16.

1. Register and replay both tenants. Verify distinct routes, add Link and B, deny A-to-B reads and term changes. Verify billing viewer cannot approve or write. Restrict A/Link while keeping A/Product B working.
2. Exercise trial expiry, conversion and rehire. Accept a bundle with B temporarily unavailable. Retry, cancel and confirm no duplicate activation or lost coupon. Restore the billing fixture before close.
3. Freeze April. Run two concurrent worker versions twice. Assert three A closes and one B close. A/G1 posts 2,090,000 minor units, A/G2 posts 100,000 LKR minor units, A/G3 posts 2,000 USD minor units and B/G4 posts 400,000 LKR minor units. Reconcile source rows and no cross-currency aggregation.
4. Simulate a payment timeout followed by duplicate success. Reconcile one receipt. Test partial payment, overpayment, refund, dispute and prepaid coverage independently. Confirm monthly service dates do not move. Reject changed input under a reused key.
5. Queue a stale resume, restore an older tenant copy, replay deletion records and verify no revoked grant returns. Send a webhook twice and compare business counts. Check month-end totals, journal balance, portal detail and report exports.
6. Collect fixture, deployment ID, timestamps, redacted input and output, expected and actual amounts, access decisions, reviewer and cleanup result. Destroy synthetic data after the evidence window. Block promotion on a foreign record, unauthorized grant, duplicate debit or unexplained variance.

## Embedded API definition

Copy the YAML block alone into an OpenAPI tool when implementing the service. Use the v3 sandbox server only as a placeholder. The release is API version 3 on OpenAPI 3.1. Events keep their own schemaVersion. For ListInvoices reject limits outside 1–100 with 422. Validate topic-specific Event variants before persistence as business events. Quarantine unsupported input separately. A read response may contain future optional fields. Keep the server serializer on a reviewed allowlist. Product-specific payloads and provider adapters require their own approved contracts.


[Continue to 44 · Standard product integration](44-Standard-Product-Integration-Contract.md)

```yaml
openapi: 3.1.0
info:
  title: GenxSolutions shared services
  version: 3.1.0
servers:
- url: https://sandbox.example.invalid/v3
security:
- session: []
paths:
  /tenants/{tenantId}/registrations:
    post:
      operationId: RegisterCompany
      summary: tenant.register
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '202':
          description: Accepted for processing
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Accepted'
        default:
          $ref: '#/components/responses/Problem'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RegisterCompanyInput'
      x-permission: tenant.register
  /tenants/{tenantId}/quotes:
    post:
      operationId: QuotePreview
      summary: quote.preview
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Preview'
        default:
          $ref: '#/components/responses/Problem'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Terms'
      x-permission: quote.preview
  /tenants/{tenantId}/orders:
    post:
      operationId: AcceptQuote
      summary: quote.accept
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '202':
          description: Accepted for processing
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Accepted'
        default:
          $ref: '#/components/responses/Problem'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/AcceptQuoteInput'
      x-permission: quote.accept
  /tenants/{tenantId}/access-changes:
    post:
      operationId: ChangeAccess
      summary: hold.change
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Result'
        default:
          $ref: '#/components/responses/Problem'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Hold'
      x-permission: hold.change
  /tenants/{tenantId}/assignments:
    post:
      operationId: AssignSeat
      summary: seat.assign
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Result'
        default:
          $ref: '#/components/responses/Problem'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/AssignSeatInput'
      x-permission: seat.assign
  /tenants/{tenantId}/removals:
    post:
      operationId: RemoveSeat
      summary: seat.remove
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Result'
        default:
          $ref: '#/components/responses/Problem'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RemoveSeatInput'
      x-permission: seat.remove
  /tenants/{tenantId}/changes:
    post:
      operationId: ChangeTerm
      summary: subscription.change
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '202':
          description: Accepted for processing
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Accepted'
        default:
          $ref: '#/components/responses/Problem'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ChangeTermInput'
      x-permission: subscription.change
  /tenants/{tenantId}/meter-events:
    post:
      operationId: SubmitUsage
      summary: usage.submit
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Result'
        default:
          $ref: '#/components/responses/Problem'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/SubmitUsageInput'
      security:
      - workload: []
      x-permission: usage.submit
  /tenants/{tenantId}/monthly-closes:
    post:
      operationId: CloseMonthlyPeriod
      summary: close.request
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '202':
          description: Accepted for processing
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Accepted'
        default:
          $ref: '#/components/responses/Problem'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CloseMonthlyPeriodInput'
      x-permission: close.request
      security:
      - session: []
      - workload: []
  /tenants/{tenantId}/prepaid-orders:
    post:
      operationId: IssuePrepaidOrder
      summary: close.request
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '202':
          description: Accepted for processing
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Accepted'
        default:
          $ref: '#/components/responses/Problem'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/IssuePrepaidOrderInput'
      x-permission: close.request
      security:
      - session: []
      - workload: []
  /tenants/{tenantId}/invoices:
    get:
      operationId: ListInvoices
      summary: invoice.read
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - name: cursor
        in: query
        required: false
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - name: limit
        in: query
        required: false
        schema:
          type: integer
          minimum: 1
          maximum: 100
          default: 25
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Page'
        default:
          $ref: '#/components/responses/Problem'
      x-permission: invoice.read
  /tenants/{tenantId}/invoices/{invoiceId}:
    get:
      operationId: ReadInvoice
      summary: invoice.read
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - name: invoiceId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Invoice'
        default:
          $ref: '#/components/responses/Problem'
      x-permission: invoice.read
  /tenants/{tenantId}/payments:
    post:
      operationId: StartPayment
      summary: payment.start
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '202':
          description: Accepted for processing
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Accepted'
        '409':
          description: Request conflict before acceptance. UNKNOWN_ATTEMPT blocks a new electronic debit. After acceptance inspect the job instead.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
              example:
                code: UNKNOWN_ATTEMPT
                message: Await reconciliation before making another electronic payment.
                correlationId: payment-check-1
                retryable: false
        default:
          $ref: '#/components/responses/Problem'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/StartPaymentInput'
      x-permission: payment.start
  /tenants/{tenantId}/receipts:
    post:
      operationId: ConfirmReceipt
      summary: receipt.confirm
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Result'
        default:
          $ref: '#/components/responses/Problem'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ConfirmReceiptInput'
      x-permission: receipt.confirm
  /tenants/{tenantId}/adjustments:
    post:
      operationId: PrepareAdjustment
      summary: adjustment.prepare
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - $ref: '#/components/parameters/RequestKey'
      responses:
        default:
          $ref: '#/components/responses/Problem'
        '200':
          description: Prepared only
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Result'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/PrepareAdjustmentInput'
      x-permission: adjustment.prepare
  /tenants/{tenantId}/refunds:
    post:
      operationId: RequestRefund
      summary: refund.request
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '202':
          description: Accepted for processing
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Accepted'
        default:
          $ref: '#/components/responses/Problem'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RequestRefundInput'
      x-permission: refund.request
  /tenants/{tenantId}/refund-approvals:
    post:
      operationId: ApproveRefund
      summary: refund.approve
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '202':
          description: Accepted for processing
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Accepted'
        default:
          $ref: '#/components/responses/Problem'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ApproveRefundInput'
      x-permission: refund.approve
  /tenants/{tenantId}/privacy-cases:
    post:
      operationId: RequestPrivacy
      summary: privacy.request
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '202':
          description: Accepted for processing
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Accepted'
        default:
          $ref: '#/components/responses/Problem'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RequestPrivacyInput'
      x-permission: privacy.request
  /admin/products:
    post:
      operationId: RegisterProduct
      summary: product.draft
      parameters:
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Result'
        default:
          $ref: '#/components/responses/Problem'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RegisterProductInput'
      x-permission: product.draft
  /admin/plans:
    post:
      operationId: DraftPlan
      summary: plan.draft
      parameters:
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Result'
        default:
          $ref: '#/components/responses/Problem'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/DraftPlanInput'
      x-permission: plan.draft
  /admin/offers:
    post:
      operationId: DraftOffer
      summary: offer.draft
      parameters:
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Result'
        default:
          $ref: '#/components/responses/Problem'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/DraftOfferInput'
      x-permission: offer.draft
  /admin/simulations:
    post:
      operationId: SimulateOffer
      summary: quote.simulate
      parameters:
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Preview'
        default:
          $ref: '#/components/responses/Problem'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/SimulateOfferInput'
      x-permission: quote.simulate
  /admin/submissions:
    post:
      operationId: SubmitPublication
      summary: publication.submit
      parameters:
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Result'
        default:
          $ref: '#/components/responses/Problem'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/SubmitPublicationInput'
      x-permission: publication.submit
  /admin/reviews:
    post:
      operationId: ApprovePublication
      summary: publication.approve
      parameters:
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Result'
        default:
          $ref: '#/components/responses/Problem'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ApprovePublicationInput'
      x-permission: publication.approve
  /admin/releases:
    post:
      operationId: SchedulePublication
      summary: publication.schedule
      parameters:
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Result'
        default:
          $ref: '#/components/responses/Problem'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/SchedulePublicationInput'
      x-permission: publication.schedule
  /tenants/{tenantId}/reservations:
    post:
      operationId: ReserveQuota
      summary: usage.submit
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Result'
        default:
          $ref: '#/components/responses/Problem'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ReserveQuotaInput'
      security:
      - workload: []
      x-permission: usage.submit
  /tenants/{tenantId}/mandates:
    post:
      operationId: RecordMandate
      summary: mandate.manage
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Result'
        default:
          $ref: '#/components/responses/Problem'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RecordMandateInput'
      x-permission: mandate.manage
  /tenants/{tenantId}/closures:
    post:
      operationId: CancelSubscription
      summary: subscription.change
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '202':
          description: Accepted for processing
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Accepted'
        default:
          $ref: '#/components/responses/Problem'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CancelSubscriptionInput'
      x-permission: subscription.change
  /tenants/{tenantId}/jobs/{jobId}:
    get:
      operationId: ReadJobs
      summary: job.read
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - name: jobId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Job'
        default:
          $ref: '#/components/responses/Problem'
      x-permission: job.read
      security:
      - session: []
      - workload: []
  /tenants/{tenantId}/orders/{orderId}/status:
    get:
      operationId: ReadOrderStatus
      summary: order.read
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - name: orderId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/OrderStatus'
        default:
          $ref: '#/components/responses/Problem'
      x-permission: order.read
  /tenants/{tenantId}/groups/{groupId}/balance:
    get:
      operationId: ReadBalance
      summary: balance.read
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - name: groupId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Balance'
        default:
          $ref: '#/components/responses/Problem'
      x-permission: balance.read
  /tenants/{tenantId}/cases/{caseId}/lines/{lineId}/explanation:
    get:
      operationId: ExplainLine
      summary: case.billing.explain
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - name: caseId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - name: lineId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Explanation'
        default:
          $ref: '#/components/responses/Problem'
      x-permission: case.billing.explain
  /internal/tenants/{tenantId}/auto-debits:
    post:
      operationId: AutoDebit
      summary: payment.collect
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '202':
          description: Accepted
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Accepted'
        '409':
          description: Request conflict before acceptance. UNKNOWN_ATTEMPT blocks a new electronic debit. After acceptance inspect the job instead.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
              example:
                code: UNKNOWN_ATTEMPT
                message: Await reconciliation before making another electronic payment.
                correlationId: payment-check-1
                retryable: false
        default:
          $ref: '#/components/responses/Problem'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/AutoDebit'
      security:
      - workload: []
      x-permission: payment.collect
  /tenants/{tenantId}/adjustments/{adjustmentId}/reviews:
    post:
      operationId: ReviewAdjustment
      summary: adjustment.approve
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - name: adjustmentId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Result'
        default:
          $ref: '#/components/responses/Problem'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ReviewAdjustmentInput'
      x-permission: adjustment.approve
  /internal/tenants/{tenantId}/adjustments/{adjustmentId}/post:
    post:
      operationId: PostAdjustment
      summary: adjustment.post
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - name: adjustmentId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '202':
          description: Accepted
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Accepted'
        default:
          $ref: '#/components/responses/Problem'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/PostAdjustmentInput'
      security:
      - workload: []
      x-permission: adjustment.post
  /internal/tenants/{tenantId}/products/{productId}/operations:
    post:
      operationId: ApplyProductOperation
      summary: adapter.invoke
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - name: productId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/AdapterResult'
        default:
          $ref: '#/components/responses/Problem'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/AdapterCommand'
      security:
      - workload: []
      x-permission: adapter.invoke
  /internal/tenants/{tenantId}/products/{productId}/operations/{operationId}:
    get:
      operationId: ReadProductOperation
      summary: adapter.status
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - name: productId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - name: operationId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/AdapterResult'
        default:
          $ref: '#/components/responses/Problem'
      security:
      - workload: []
      x-permission: adapter.status
  /admin/catalogues:
    post:
      operationId: CreateCatalogue
      summary: catalogue.create
      parameters:
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Result'
        default:
          $ref: '#/components/responses/Problem'
      x-permission: catalogue.create
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateCatalogueInput'
  /admin/policies:
    post:
      operationId: DraftPolicy
      summary: policy.draft
      parameters:
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Result'
        default:
          $ref: '#/components/responses/Problem'
      x-permission: policy.draft
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/DraftPolicyInput'
  /admin/publications/rollback:
    post:
      operationId: RollbackPublication
      summary: publication.rollback
      parameters:
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Result'
        default:
          $ref: '#/components/responses/Problem'
      x-permission: publication.rollback
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RollbackPublicationInput'
  /tenants/{tenantId}/consents:
    post:
      operationId: CaptureConsent
      summary: consent.capture
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Result'
        default:
          $ref: '#/components/responses/Problem'
      x-permission: consent.capture
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CaptureConsentInput'
  /tenants/{tenantId}/usage-resolutions:
    post:
      operationId: ResolveUsage
      summary: usage.submit
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Result'
        default:
          $ref: '#/components/responses/Problem'
      x-permission: usage.submit
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ResolveUsageInput'
      security:
      - workload: []
  /tenants/{tenantId}/meter-snapshots:
    post:
      operationId: RecordSnapshot
      summary: usage.submit
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Result'
        default:
          $ref: '#/components/responses/Problem'
      x-permission: usage.submit
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RecordSnapshotInput'
      security:
      - workload: []
  /tenants/{tenantId}/groups/{groupId}/statements/{period}:
    get:
      operationId: ReadStatement
      summary: invoice.read
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - name: groupId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - name: period
        in: path
        required: true
        schema:
          type: string
          pattern: ^[0-9]{4}-(0[1-9]|1[0-2])-01$
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ZeroStatement'
        default:
          $ref: '#/components/responses/Problem'
      x-permission: invoice.read
  /internal/tenants/{tenantId}/enrollments/{enrollmentId}/invitations:
    post:
      operationId: IssueEnrollmentInvite
      summary: enrollment.invite
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - name: enrollmentId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Result'
        default:
          $ref: '#/components/responses/Problem'
      x-permission: enrollment.invite
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/IssueEnrollmentInviteInput'
      security:
      - workload: []
  /tenants/{tenantId}/groups/{groupId}/payer-grants:
    post:
      operationId: AppointPayer
      summary: billing.delegate
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - name: groupId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Result'
        default:
          $ref: '#/components/responses/Problem'
      x-permission: billing.delegate
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/AppointPayerInput'
  /tenants/{tenantId}/groups/{groupId}/payer-grants/{grantId}/revocations:
    post:
      operationId: RevokePayer
      summary: billing.delegate
      parameters:
      - name: tenantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - name: groupId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - name: grantId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - $ref: '#/components/parameters/RequestKey'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Result'
        default:
          $ref: '#/components/responses/Problem'
      x-permission: billing.delegate
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RevokePayerInput'
  /admin/catalogues/{catalogueId}/policies/{policyId}:
    get:
      operationId: ReadDraftPolicy
      summary: policy.draft
      parameters:
      - name: catalogueId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      - name: policyId
        in: path
        required: true
        schema:
          type: string
          minLength: 1
          maxLength: 256
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PolicyView'
        default:
          $ref: '#/components/responses/Problem'
      x-permission: policy.draft
components:
  securitySchemes:
    session:
      type: http
      scheme: bearer
    workload:
      type: mutualTLS
  schemas:
    Error:
      type: object
      additionalProperties: true
      properties:
        code:
          type: string
          minLength: 1
          maxLength: 256
        message:
          type: string
          minLength: 1
          maxLength: 256
        correlationId:
          type: string
          minLength: 1
          maxLength: 256
        retryable:
          type: boolean
      required:
      - code
      - message
      - correlationId
      - retryable
    Result:
      type: object
      additionalProperties: true
      properties:
        id:
          type: string
          minLength: 1
          maxLength: 256
        state:
          type: string
          minLength: 1
          maxLength: 256
        revision:
          type: integer
          minimum: 0
        correlationId:
          type: string
          minLength: 1
          maxLength: 256
      required:
      - id
      - state
      - revision
      - correlationId
    Item:
      oneOf:
      - type: object
        additionalProperties: false
        required:
        - kind
        - productId
        - planId
        - seats
        - term
        properties:
          kind:
            type: string
            enum:
            - PRODUCT_SEAT
          productId:
            type: string
            minLength: 1
            maxLength: 256
          planId:
            type: string
            minLength: 1
            maxLength: 256
          seats:
            type: integer
            minimum: 1
          term:
            type: string
            enum:
            - MONTHLY
            - ANNUAL
            - TRIAL
      - type: object
        additionalProperties: false
        required:
        - kind
        - productId
        - offerId
        - units
        properties:
          kind:
            type: string
            enum:
            - PRODUCT_ADDON
          productId:
            type: string
            minLength: 1
            maxLength: 256
          offerId:
            type: string
            minLength: 1
            maxLength: 256
          units:
            type: integer
            minimum: 1
      - type: object
        additionalProperties: false
        required:
        - kind
        - offerId
        - units
        properties:
          kind:
            type: string
            enum:
            - COMPANY_ADDON
          offerId:
            type: string
            minLength: 1
            maxLength: 256
          units:
            type: integer
            minimum: 1
      - type: object
        additionalProperties: false
        required:
        - kind
        - productId
        - offerId
        - meter
        - capMinor
        properties:
          kind:
            type: string
            enum:
            - USAGE_CHARGE
          productId:
            type: string
            minLength: 1
            maxLength: 256
          offerId:
            type: string
            minLength: 1
            maxLength: 256
          meter:
            type: string
            minLength: 1
            maxLength: 256
          capMinor:
            type: integer
            minimum: 0
      - type: object
        additionalProperties: false
        required:
        - kind
        - offerId
        - units
        properties:
          kind:
            type: string
            enum:
            - ONE_TIME_SERVICE
          offerId:
            type: string
            minLength: 1
            maxLength: 256
          units:
            type: integer
            minimum: 1
          productId:
            type: string
            minLength: 1
            maxLength: 256
    Line:
      type: object
      additionalProperties: true
      properties:
        id:
          type: string
          minLength: 1
          maxLength: 256
        sourceKey:
          type: string
          minLength: 1
          maxLength: 256
        netMinor:
          type: integer
          minimum: 0
        taxMinor:
          type: integer
          minimum: 0
        grossMinor:
          type: integer
          minimum: 0
        kind:
          type: string
          minLength: 1
          maxLength: 256
        label:
          type: string
          minLength: 1
          maxLength: 256
        productId:
          type: string
          minLength: 1
          maxLength: 256
        balanceRevision:
          type: integer
          minimum: 1
      required:
      - id
      - sourceKey
      - netMinor
      - taxMinor
      - grossMinor
      - kind
      - label
    Preview:
      type: object
      additionalProperties: true
      properties:
        id:
          type: string
          minLength: 1
          maxLength: 256
        currency:
          type: string
          pattern: ^[A-Z]{3}$
        lines:
          type: array
          items:
            $ref: '#/components/schemas/Line'
        totalMinor:
          type: integer
          minimum: 0
        fingerprint:
          type: string
          minLength: 1
          maxLength: 256
        expiresAt:
          type: string
          format: date-time
        policyId:
          type: string
          minLength: 1
          maxLength: 256
        netMinor:
          type: integer
          minimum: 0
        taxMinor:
          type: integer
          minimum: 0
        nextRecurringMinor:
          type: integer
          minimum: 0
        asOf:
          type: string
          format: date-time
        groupId:
          type: string
          minLength: 1
          maxLength: 256
      required:
      - id
      - currency
      - lines
      - totalMinor
      - fingerprint
      - expiresAt
      - policyId
      - netMinor
      - taxMinor
      - nextRecurringMinor
      - asOf
      - groupId
    Invoice:
      type: object
      additionalProperties: true
      properties:
        id:
          type: string
          minLength: 1
          maxLength: 256
        currency:
          type: string
          pattern: ^[A-Z]{3}$
        lines:
          type: array
          items:
            $ref: '#/components/schemas/PostedLine'
          minItems: 1
        totalMinor:
          type: integer
          minimum: 0
        outstandingMinor:
          type: integer
          minimum: 0
        state:
          type: string
          minLength: 1
          maxLength: 256
        groupId:
          type: string
          minLength: 1
          maxLength: 256
        appliedMinor:
          type: integer
          minimum: 0
        disputedMinor:
          type: integer
          minimum: 0
        overdueMinor:
          type: integer
          minimum: 0
        collectibleMinor:
          type: integer
          minimum: 0
        asOf:
          type: string
          format: date-time
        dueDate:
          type: string
          format: date
        netMinor:
          type: integer
          minimum: 0
        taxMinor:
          type: integer
          minimum: 0
        creditMinor:
          type: integer
          minimum: 0
        debitMinor:
          type: integer
          minimum: 0
        reservedMinor:
          type: integer
          minimum: 0
        availableMinor:
          type: integer
          minimum: 0
        exposureMinor:
          type: integer
          minimum: 0
        collectionBlock:
          type: string
          enum:
          - NONE
          - UNKNOWN_ATTEMPT
      required:
      - id
      - currency
      - lines
      - totalMinor
      - outstandingMinor
      - state
      - groupId
      - appliedMinor
      - disputedMinor
      - overdueMinor
      - collectibleMinor
      - asOf
      - dueDate
      - netMinor
      - taxMinor
      - creditMinor
      - debitMinor
      - reservedMinor
      - availableMinor
      - exposureMinor
      - collectionBlock
      allOf:
      - if:
          properties:
            collectionBlock:
              const: UNKNOWN_ATTEMPT
        then:
          properties:
            availableMinor:
              const: 0
            reservedMinor:
              const: 0
            exposureMinor:
              minimum: 1
    Page:
      type: object
      additionalProperties: true
      properties:
        items:
          type: array
          items:
            $ref: '#/components/schemas/Invoice'
        nextCursor:
          type:
          - string
          - 'null'
      required:
      - items
      - nextCursor
    Terms:
      type: object
      additionalProperties: false
      properties:
        groupId:
          type: string
          minLength: 1
          maxLength: 256
        items:
          type: array
          items:
            $ref: '#/components/schemas/Item'
          minItems: 1
        currency:
          type: string
          pattern: ^[A-Z]{3}$
        effectiveAt:
          type: string
          format: date-time
        coupon:
          type: string
          minLength: 1
          maxLength: 256
        bundleId:
          type: string
          minLength: 1
          maxLength: 256
      required:
      - groupId
      - items
      - currency
      - effectiveAt
    Hold:
      type: object
      additionalProperties: false
      properties:
        scope:
          type: string
          enum:
          - TENANT
          - PRODUCT
        action:
          type: string
          enum:
          - SET
          - RELEASE
        holdId:
          type: string
          minLength: 1
          maxLength: 256
        expectedRevision:
          type: integer
          minimum: 0
        reason:
          type: string
          minLength: 1
          maxLength: 256
        approvalId:
          type: string
          minLength: 1
          maxLength: 256
        productId:
          type: string
          minLength: 1
          maxLength: 256
      required:
      - scope
      - action
      - holdId
      - expectedRevision
      - reason
      - approvalId
      if:
        properties:
          scope:
            const: PRODUCT
      then:
        required:
        - productId
      else:
        not:
          required:
          - productId
    Event:
      type: object
      additionalProperties: false
      properties:
        eventId:
          type: string
          minLength: 1
          maxLength: 256
        schemaVersion:
          const: 1
          type: integer
        aggregateId:
          type: string
          minLength: 1
          maxLength: 256
        aggregateRevision:
          type: integer
          minimum: 1
        tenantId:
          type: string
          minLength: 1
          maxLength: 256
        type:
          type: string
          minLength: 1
          maxLength: 256
        occurredAt:
          type: string
          format: date-time
        correlationId:
          type: string
          minLength: 1
          maxLength: 256
        payload:
          type: object
        productId:
          type: string
          minLength: 1
          maxLength: 256
        routeGeneration:
          type: integer
          minimum: 1
      required:
      - eventId
      - schemaVersion
      - aggregateId
      - aggregateRevision
      - tenantId
      - type
      - occurredAt
      - correlationId
      - payload
      oneOf:
      - properties:
          type:
            const: invoice.posted
          payload:
            $ref: '#/components/schemas/InvoicePosted'
        not:
          anyOf:
          - required:
            - productId
          - required:
            - routeGeneration
      - properties:
          type:
            const: hold.changed
          payload:
            $ref: '#/components/schemas/HoldChanged'
        if:
          properties:
            payload:
              properties:
                scope:
                  const: PRODUCT
              required:
              - scope
        then:
          required:
          - productId
          - routeGeneration
        else:
          not:
            anyOf:
            - required:
              - productId
            - required:
              - routeGeneration
    InvoicePosted:
      type: object
      additionalProperties: true
      properties:
        invoiceId:
          type: string
          minLength: 1
          maxLength: 256
        currency:
          type: string
          pattern: ^[A-Z]{3}$
        totalMinor:
          type: integer
          minimum: 0
      required:
      - invoiceId
      - currency
      - totalMinor
    HoldChanged:
      type: object
      additionalProperties: true
      properties:
        holdId:
          type: string
          minLength: 1
          maxLength: 256
        scope:
          type: string
          enum:
          - TENANT
          - PRODUCT
        action:
          type: string
          enum:
          - SET
          - RELEASE
      required:
      - holdId
      - scope
      - action
    RegisterCompanyInput:
      type: object
      additionalProperties: false
      properties:
        approvedLineId:
          type: string
          minLength: 1
          maxLength: 256
        companyCode:
          type: string
          minLength: 1
          maxLength: 256
        region:
          type: string
          minLength: 1
          maxLength: 256
      required:
      - approvedLineId
      - companyCode
      - region
    AcceptQuoteInput:
      type: object
      additionalProperties: false
      properties:
        quoteId:
          type: string
          minLength: 1
          maxLength: 256
        fingerprint:
          type: string
          minLength: 1
          maxLength: 256
        consentId:
          type: string
          minLength: 1
          maxLength: 256
      required:
      - quoteId
      - fingerprint
      - consentId
    AssignSeatInput:
      type: object
      additionalProperties: false
      properties:
        productId:
          type: string
          minLength: 1
          maxLength: 256
        personId:
          type: string
          minLength: 1
          maxLength: 256
        effectiveAt:
          type: string
          format: date-time
        expectedRevision:
          type: integer
          minimum: 0
        consentId:
          type: string
          minLength: 1
          maxLength: 256
      required:
      - productId
      - personId
      - effectiveAt
      - expectedRevision
      - consentId
    RemoveSeatInput:
      type: object
      additionalProperties: false
      properties:
        assignmentId:
          type: string
          minLength: 1
          maxLength: 256
        effectiveAt:
          type: string
          format: date-time
        expectedRevision:
          type: integer
          minimum: 0
      required:
      - assignmentId
      - effectiveAt
      - expectedRevision
    ChangeTermInput:
      type: object
      additionalProperties: false
      properties:
        subscriptionId:
          type: string
          minLength: 1
          maxLength: 256
        quoteId:
          type: string
          minLength: 1
          maxLength: 256
        consentId:
          type: string
          minLength: 1
          maxLength: 256
        effectiveAt:
          type: string
          format: date-time
        expectedRevision:
          type: integer
          minimum: 0
      required:
      - subscriptionId
      - quoteId
      - consentId
      - effectiveAt
      - expectedRevision
    SubmitUsageInput:
      type: object
      additionalProperties: false
      properties:
        productId:
          type: string
          minLength: 1
          maxLength: 256
        source:
          type: string
          minLength: 1
          maxLength: 256
        eventKey:
          type: string
          minLength: 1
          maxLength: 256
        meter:
          type: string
          minLength: 1
          maxLength: 256
        units:
          type: string
          pattern: ^(?:0|[1-9][0-9]{0,15})(?:\.[0-9]{1,8})?$
          not:
            pattern: ^0(?:\.0+)?$
        occurredAt:
          type: string
          format: date-time
        reservationId:
          type: string
          minLength: 1
          maxLength: 256
        unit:
          type: string
          minLength: 1
          maxLength: 256
        meterVersion:
          type: integer
          minimum: 1
      required:
      - productId
      - source
      - eventKey
      - meter
      - units
      - occurredAt
      - reservationId
      - unit
      - meterVersion
    CloseMonthlyPeriodInput:
      type: object
      additionalProperties: false
      properties:
        groupId:
          type: string
          minLength: 1
          maxLength: 256
        currency:
          type: string
          pattern: ^[A-Z]{3}$
        period:
          type: string
          pattern: ^[0-9]{4}-(0[1-9]|1[0-2])-01$
      required:
      - groupId
      - currency
      - period
    IssuePrepaidOrderInput:
      type: object
      additionalProperties: false
      properties:
        orderId:
          type: string
          minLength: 1
          maxLength: 256
        lineId:
          type: string
          minLength: 1
          maxLength: 256
      required:
      - orderId
      - lineId
    StartPaymentInput:
      type: object
      additionalProperties: false
      required:
      - method
      - invoiceId
      - amountMinor
      - currency
      properties:
        method:
          type: string
          enum:
          - MANUAL
          - ONE_TIME
        invoiceId:
          type: string
          minLength: 1
          maxLength: 256
        amountMinor:
          type: integer
          minimum: 1
        currency:
          type: string
          pattern: ^[A-Z]{3}$
        oneTimeRef:
          type: string
          minLength: 1
          maxLength: 256
      if:
        properties:
          method:
            const: ONE_TIME
        required:
        - method
      then:
        required:
        - oneTimeRef
      else:
        not:
          anyOf:
          - required:
            - oneTimeRef
    ConfirmReceiptInput:
      type: object
      additionalProperties: false
      properties:
        providerAccount:
          type: string
          minLength: 1
          maxLength: 256
        settlementRef:
          type: string
          minLength: 1
          maxLength: 256
        amountMinor:
          type: integer
          minimum: 1
        currency:
          type: string
          pattern: ^[A-Z]{3}$
        approvalId:
          type: string
          minLength: 1
          maxLength: 256
        invoiceId:
          type: string
          minLength: 1
          maxLength: 256
        groupId:
          type: string
          minLength: 1
          maxLength: 256
      required:
      - providerAccount
      - settlementRef
      - amountMinor
      - currency
      - approvalId
      - groupId
    RequestRefundInput:
      type: object
      additionalProperties: false
      properties:
        receiptId:
          type: string
          minLength: 1
          maxLength: 256
        reason:
          type: string
          minLength: 1
          maxLength: 256
        amountMinor:
          type: integer
          minimum: 1
      required:
      - receiptId
      - reason
      - amountMinor
    ApproveRefundInput:
      type: object
      additionalProperties: false
      properties:
        adjustmentId:
          type: string
          minLength: 1
          maxLength: 256
        expectedRevision:
          type: integer
          minimum: 0
        approvalId:
          type: string
          minLength: 1
          maxLength: 256
      required:
      - adjustmentId
      - expectedRevision
      - approvalId
    RequestPrivacyInput:
      type: object
      additionalProperties: false
      properties:
        kind:
          type: string
          enum:
          - ACCESS
          - CORRECT
          - DELETE
          - EXPORT
        evidenceRef:
          type: string
          minLength: 1
          maxLength: 256
      required:
      - kind
      - evidenceRef
    RegisterProductInput:
      type: object
      additionalProperties: false
      properties:
        code:
          type: string
          minLength: 1
          maxLength: 256
        ownerTeam:
          type: string
          minLength: 1
          maxLength: 256
        regions:
          type: array
          minItems: 1
          items:
            type: string
            minLength: 1
          uniqueItems: true
        apiVersion:
          type: string
          minLength: 1
          maxLength: 256
        manifestRef:
          type: string
          minLength: 1
          maxLength: 256
      required:
      - code
      - ownerTeam
      - regions
      - apiVersion
      - manifestRef
    DraftPlanInput:
      type: object
      additionalProperties: false
      properties:
        productId:
          type: string
          minLength: 1
          maxLength: 256
        catalogueId:
          type: string
          minLength: 1
          maxLength: 256
        code:
          type: string
          minLength: 1
          maxLength: 256
        seatLimit:
          type: integer
          minimum: 1
        features:
          type: array
          minItems: 1
          items:
            type: string
            minLength: 1
          uniqueItems: true
        expectedRevision:
          type: integer
          minimum: 0
        includedLimits:
          type: array
          minItems: 1
          uniqueItems: true
          items:
            type: object
            additionalProperties: false
            properties:
              unit:
                type: string
                minLength: 1
                maxLength: 256
              units:
                type: integer
                minimum: 0
            required:
            - unit
            - units
        sectors:
          type: array
          minItems: 1
          uniqueItems: true
          items:
            type: string
            minLength: 1
            maxLength: 256
        visibility:
          type: string
          enum:
          - PRIVATE
          - PUBLIC
          - UNLISTED
      required:
      - productId
      - catalogueId
      - code
      - seatLimit
      - features
      - expectedRevision
    Rule:
      type: object
      additionalProperties: false
      properties:
        kind:
          type: string
          enum:
          - PRICE
          - TRIAL
          - DISCOUNT
          - BAND
          - BUNDLE
          - ADDON
        code:
          type: string
          minLength: 1
          maxLength: 256
        productIds:
          type: array
          minItems: 1
          items:
            type: string
            minLength: 1
          uniqueItems: true
        effectiveAt:
          type: string
          format: date-time
        endsAt:
          type: string
          format: date-time
        currency:
          type: string
          pattern: ^[A-Z]{3}$
        priceMinor:
          type: integer
          minimum: 0
        term:
          type: string
          enum:
          - MONTHLY
          - ANNUAL
          - ONCE
          - METERED
        percentBps:
          type: integer
          minimum: 0
          maximum: 10000
        trialDays:
          type: integer
          minimum: 1
        readDays:
          type: integer
          minimum: 0
          maximum: 7
        fromSeat:
          type: integer
          minimum: 1
        mode:
          type: string
          enum:
          - GRADUATED
          - ALL_SEAT
        unit:
          type: string
          minLength: 1
          maxLength: 256
        policyRef:
          type: string
          minLength: 1
          maxLength: 256
        enabled:
          type: boolean
        scope:
          type: string
          enum:
          - PRODUCT
          - COMPANY
        planIds:
          type: array
          minItems: 1
          uniqueItems: true
          items:
            type: string
            minLength: 1
            maxLength: 256
      required:
      - kind
      - code
      - effectiveAt
      - enabled
      - scope
      allOf:
      - if:
          properties:
            kind:
              const: PRICE
            enabled:
              const: true
        then:
          required:
          - currency
          - priceMinor
          - term
          - planIds
      - if:
          properties:
            kind:
              const: TRIAL
            enabled:
              const: true
        then:
          required:
          - trialDays
          - readDays
      - if:
          properties:
            kind:
              const: BAND
            enabled:
              const: true
        then:
          required:
          - fromSeat
          - mode
          - percentBps
          - planIds
      - if:
          properties:
            kind:
              const: ADDON
            enabled:
              const: true
        then:
          required:
          - unit
          - currency
          - priceMinor
          - term
      - if:
          properties:
            kind:
              const: DISCOUNT
            enabled:
              const: true
        then:
          required:
          - policyRef
      - if:
          properties:
            kind:
              const: BUNDLE
            enabled:
              const: true
        then:
          required:
          - policyRef
      - if:
          properties:
            kind:
              const: BUNDLE
        then:
          properties:
            productIds:
              minItems: 2
      - if:
          properties:
            scope:
              const: COMPANY
          required:
          - scope
        then:
          properties:
            kind:
              type: string
              enum:
              - ADDON
              - DISCOUNT
          not:
            anyOf:
            - required:
              - productIds
            - required:
              - planIds
        else:
          required:
          - productIds
    DraftOfferInput:
      type: object
      additionalProperties: false
      properties:
        catalogueId:
          type: string
          minLength: 1
          maxLength: 256
        expectedRevision:
          type: integer
          minimum: 0
        rule:
          $ref: '#/components/schemas/Rule'
      required:
      - catalogueId
      - expectedRevision
      - rule
    SimulateOfferInput:
      type: object
      additionalProperties: false
      properties:
        catalogueId:
          type: string
          minLength: 1
          maxLength: 256
        fixtureId:
          type: string
          minLength: 1
          maxLength: 256
        expectedRevision:
          type: integer
          minimum: 0
      required:
      - catalogueId
      - fixtureId
      - expectedRevision
    SubmitPublicationInput:
      type: object
      additionalProperties: false
      properties:
        catalogueId:
          type: string
          minLength: 1
          maxLength: 256
        expectedRevision:
          type: integer
          minimum: 0
        reason:
          type: string
          minLength: 1
          maxLength: 256
      required:
      - catalogueId
      - expectedRevision
      - reason
    ApprovePublicationInput:
      type: object
      additionalProperties: false
      properties:
        catalogueId:
          type: string
          minLength: 1
          maxLength: 256
        expectedRevision:
          type: integer
          minimum: 0
        reason:
          type: string
          minLength: 1
          maxLength: 256
      required:
      - catalogueId
      - expectedRevision
      - reason
    SchedulePublicationInput:
      type: object
      additionalProperties: false
      properties:
        catalogueId:
          type: string
          minLength: 1
          maxLength: 256
        expectedRevision:
          type: integer
          minimum: 0
        approvalId:
          type: string
          minLength: 1
          maxLength: 256
        effectiveAt:
          type: string
          format: date-time
        expectedLiveRevision:
          type: integer
          minimum: 0
      required:
      - catalogueId
      - expectedRevision
      - approvalId
      - effectiveAt
      - expectedLiveRevision
    ReserveQuotaInput:
      type: object
      additionalProperties: false
      properties:
        productId:
          type: string
          minLength: 1
          maxLength: 256
        meter:
          type: string
          minLength: 1
          maxLength: 256
        units:
          type: string
          pattern: ^(?:0|[1-9][0-9]{0,15})(?:\.[0-9]{1,8})?$
          not:
            pattern: ^0(?:\.0+)?$
        source:
          type: string
          minLength: 1
          maxLength: 256
        eventKey:
          type: string
          minLength: 1
          maxLength: 256
        unit:
          type: string
          minLength: 1
          maxLength: 256
        meterVersion:
          type: integer
          minimum: 1
      required:
      - productId
      - meter
      - units
      - source
      - eventKey
      - unit
      - meterVersion
    RecordMandateInput:
      oneOf:
      - type: object
        additionalProperties: false
        required:
        - action
        - groupId
        - providerRef
        - consentId
        - currency
        - limitMinor
        - expiresAt
        properties:
          action:
            type: string
            enum:
            - ENABLE
          groupId:
            type: string
            minLength: 1
            maxLength: 256
          providerRef:
            type: string
            minLength: 1
            maxLength: 256
          consentId:
            type: string
            minLength: 1
            maxLength: 256
          currency:
            type: string
            pattern: ^[A-Z]{3}$
          limitMinor:
            type: integer
            minimum: 1
          expiresAt:
            type: string
            format: date-time
      - type: object
        additionalProperties: false
        required:
        - action
        - mandateId
        - expectedRevision
        properties:
          action:
            type: string
            enum:
            - REVOKE
          mandateId:
            type: string
            minLength: 1
            maxLength: 256
          expectedRevision:
            type: integer
            minimum: 0
    CancelSubscriptionInput:
      type: object
      additionalProperties: false
      properties:
        subscriptionId:
          type: string
          minLength: 1
          maxLength: 256
        effectiveAt:
          type: string
          format: date-time
        consentId:
          type: string
          minLength: 1
          maxLength: 256
        expectedRevision:
          type: integer
          minimum: 0
      required:
      - subscriptionId
      - effectiveAt
      - consentId
      - expectedRevision
    Job:
      type: object
      additionalProperties: true
      required:
      - jobId
      - state
      - revision
      - correlationId
      - initiatingOperation
      properties:
        jobId:
          type: string
          minLength: 1
          maxLength: 256
        state:
          type: string
          enum:
          - PENDING
          - RUNNING
          - SUCCEEDED
          - FAILED
          - CANCELLED
        revision:
          type: integer
          minimum: 0
        correlationId:
          type: string
          minLength: 1
          maxLength: 256
        resourceId:
          type: string
          minLength: 1
          maxLength: 256
        errorCode:
          type: string
          minLength: 1
          maxLength: 256
        resultKind:
          type: string
          enum:
          - INVOICE
          - ZERO_STATEMENT
        initiatingOperation:
          type: string
          enum:
          - RegisterCompany
          - AcceptQuote
          - ChangeTerm
          - CloseMonthlyPeriod
          - IssuePrepaidOrder
          - StartPayment
          - RequestRefund
          - ApproveRefund
          - RequestPrivacy
          - CancelSubscription
          - AutoDebit
          - PostAdjustment
      allOf:
      - if:
          properties:
            state:
              const: SUCCEEDED
          required:
          - state
        then:
          required:
          - resourceId
        else:
          not:
            anyOf:
            - required:
              - resourceId
      - if:
          properties:
            state:
              const: FAILED
          required:
          - state
        then:
          required:
          - errorCode
        else:
          not:
            anyOf:
            - required:
              - errorCode
      - if:
          properties:
            initiatingOperation:
              const: CloseMonthlyPeriod
            state:
              const: SUCCEEDED
        then:
          required:
          - resultKind
        else:
          not:
            required:
            - resultKind
    Accepted:
      type: object
      additionalProperties: true
      required:
      - jobId
      - state
      - revision
      - correlationId
      properties:
        jobId:
          type: string
          minLength: 1
          maxLength: 256
        state:
          type: string
          enum:
          - PENDING
        revision:
          type: integer
          minimum: 0
        correlationId:
          type: string
          minLength: 1
          maxLength: 256
    OrderStatus:
      type: object
      additionalProperties: true
      required:
      - orderId
      - state
      - asOf
      properties:
        orderId:
          type: string
          minLength: 1
          maxLength: 256
        state:
          type: string
          enum:
          - RESERVED
          - PREPARING
          - READY
          - ACTIVE
          - REVIEW
          - CANCELLED
          - SCHEDULED
        asOf:
          type: string
          format: date-time
        activateAt:
          type: string
          format: date-time
      allOf:
      - if:
          properties:
            state:
              const: SCHEDULED
          required:
          - state
        then:
          required:
          - activateAt
    Balance:
      type: object
      additionalProperties: true
      required:
      - groupId
      - currency
      - asOf
      - outstandingMinor
      - appliedMinor
      - disputedMinor
      - unappliedMinor
      - overdueMinor
      - collectibleMinor
      - nextRecurringMinor
      - reservedMinor
      - availableMinor
      - exposureMinor
      properties:
        groupId:
          type: string
          minLength: 1
          maxLength: 256
        currency:
          type: string
          pattern: ^[A-Z]{3}$
        asOf:
          type: string
          format: date-time
        outstandingMinor:
          type: integer
          minimum: 0
        appliedMinor:
          type: integer
          minimum: 0
        disputedMinor:
          type: integer
          minimum: 0
        unappliedMinor:
          type: integer
          minimum: 0
        overdueMinor:
          type: integer
          minimum: 0
        collectibleMinor:
          type: integer
          minimum: 0
        nextRecurringMinor:
          type: integer
          minimum: 0
        reservedMinor:
          type: integer
          minimum: 0
        availableMinor:
          type: integer
          minimum: 0
        exposureMinor:
          type: integer
          minimum: 0
    Explanation:
      type: object
      additionalProperties: true
      required:
      - caseId
      - lineId
      - quantity
      - rateLabel
      - period
      - ruleCodes
      - currency
      - netMinor
      - taxMinor
      - grossMinor
      - asOf
      properties:
        caseId:
          type: string
          minLength: 1
          maxLength: 256
        lineId:
          type: string
          minLength: 1
          maxLength: 256
        quantity:
          type: string
          minLength: 1
          maxLength: 256
        rateLabel:
          type: string
          minLength: 1
          maxLength: 256
        period:
          type: string
          minLength: 1
          maxLength: 256
        ruleCodes:
          type: array
          items:
            type: string
            minLength: 1
            maxLength: 256
        currency:
          type: string
          pattern: ^[A-Z]{3}$
        netMinor:
          type: integer
          minimum: 0
        taxMinor:
          type: integer
          minimum: 0
        grossMinor:
          type: integer
          minimum: 0
        asOf:
          type: string
          format: date-time
    AutoDebit:
      type: object
      additionalProperties: false
      required:
      - invoiceId
      - mandateId
      - amountMinor
      - currency
      - expectedRevision
      properties:
        invoiceId:
          type: string
          minLength: 1
          maxLength: 256
        mandateId:
          type: string
          minLength: 1
          maxLength: 256
        amountMinor:
          type: integer
          minimum: 1
        currency:
          type: string
          pattern: ^[A-Z]{3}$
        expectedRevision:
          type: integer
          minimum: 0
    PrepareAdjustmentInput:
      type: object
      additionalProperties: false
      required:
      - lineId
      - sourceEventId
      - amountMinor
      - currency
      - kind
      - reason
      - expectedRevision
      properties:
        lineId:
          type: string
          minLength: 1
          maxLength: 256
        sourceEventId:
          type: string
          minLength: 1
          maxLength: 256
        amountMinor:
          type: integer
          minimum: 1
        currency:
          type: string
          pattern: ^[A-Z]{3}$
        kind:
          type: string
          enum:
          - CREDIT
          - DEBIT
        reason:
          type: string
          minLength: 1
          maxLength: 256
        expectedRevision:
          type: integer
          minimum: 0
    ReviewAdjustmentInput:
      type: object
      additionalProperties: false
      required:
      - expectedRevision
      - decision
      - reason
      properties:
        expectedRevision:
          type: integer
          minimum: 0
        decision:
          type: string
          enum:
          - APPROVE
          - REJECT
        reason:
          type: string
          minLength: 1
          maxLength: 256
    PostAdjustmentInput:
      type: object
      additionalProperties: false
      required:
      - expectedRevision
      - approvalId
      properties:
        expectedRevision:
          type: integer
          minimum: 0
        approvalId:
          type: string
          minLength: 1
          maxLength: 256
    AdapterCommand:
      type: object
      additionalProperties: false
      required:
      - operationId
      - action
      - routeGeneration
      - expectedRevision
      - correlationId
      properties:
        operationId:
          type: string
          minLength: 1
          maxLength: 256
        action:
          type: string
          enum:
          - READY
          - PROVISION
          - ACTIVATE
          - SUSPEND
          - RESUME
          - ENTITLE
          - EXPORT
          - ERASE
          - HEALTH
        routeGeneration:
          type: integer
          minimum: 1
        expectedRevision:
          type: integer
          minimum: 0
        correlationId:
          type: string
          minLength: 1
          maxLength: 256
        grantRef:
          type: string
          minLength: 1
          maxLength: 256
        approvalId:
          type: string
          minLength: 1
          maxLength: 256
      allOf:
      - if:
          properties:
            action:
              const: ENTITLE
          required:
          - action
        then:
          required:
          - grantRef
      - if:
          properties:
            action:
              const: ACTIVATE
          required:
          - action
        then:
          required:
          - grantRef
      - if:
          properties:
            action:
              const: EXPORT
          required:
          - action
        then:
          required:
          - approvalId
      - if:
          properties:
            action:
              const: ERASE
          required:
          - action
        then:
          required:
          - approvalId
    AdapterResult:
      type: object
      additionalProperties: true
      required:
      - operationId
      - state
      - revision
      - retryable
      - correlationId
      properties:
        operationId:
          type: string
          minLength: 1
          maxLength: 256
        state:
          type: string
          enum:
          - PENDING
          - APPLIED
          - FAILED
        revision:
          type: integer
          minimum: 0
        retryable:
          type: boolean
        correlationId:
          type: string
          minLength: 1
          maxLength: 256
        failureCode:
          type: string
          minLength: 1
          maxLength: 256
        artifactRef:
          type: string
          minLength: 1
          maxLength: 256
      allOf:
      - if:
          properties:
            state:
              const: FAILED
          required:
          - state
        then:
          required:
          - failureCode
    CreateCatalogueInput:
      type: object
      additionalProperties: false
      properties:
        expectedLiveRevision:
          type: integer
          minimum: 0
        reason:
          type: string
          minLength: 1
          maxLength: 256
      required:
      - expectedLiveRevision
      - reason
    DraftPolicyInput:
      type: object
      additionalProperties: false
      properties:
        catalogueId:
          type: string
          minLength: 1
          maxLength: 256
        expectedRevision:
          type: integer
          minimum: 1
        code:
          type: string
          minLength: 1
          maxLength: 256
        settings:
          type: object
          additionalProperties: false
          properties:
            agreementId:
              type: string
              minLength: 1
              maxLength: 256
            groupId:
              type: string
              minLength: 1
              maxLength: 256
            eligiblePlanIds:
              type: array
              minItems: 1
              uniqueItems: true
              items:
                type: string
                minLength: 1
                maxLength: 256
            eligibleProductIds:
              type: array
              minItems: 1
              uniqueItems: true
              items:
                type: string
                minLength: 1
                maxLength: 256
            eligibleCompanyIds:
              type: array
              minItems: 1
              uniqueItems: true
              items:
                type: string
                minLength: 1
                maxLength: 256
            allowedKinds:
              type: array
              minItems: 1
              uniqueItems: true
              items:
                type: string
                enum:
                - PRODUCT_SEAT
                - PRODUCT_ADDON
                - COMPANY_ADDON
                - USAGE_CHARGE
                - ONE_TIME_SERVICE
            bundlePlanIds:
              type: array
              minItems: 1
              uniqueItems: true
              items:
                type: string
                minLength: 1
                maxLength: 256
            includedExtras:
              type: array
              minItems: 1
              uniqueItems: true
              items:
                type: object
                additionalProperties: false
                properties:
                  offerCode:
                    type: string
                    minLength: 1
                    maxLength: 256
                  units:
                    type: integer
                    minimum: 1
                required:
                - offerCode
                - units
            exitRule:
              type: string
              minLength: 1
              maxLength: 256
            couponCode:
              type: string
              minLength: 1
              maxLength: 256
            invoiceLimit:
              type: integer
              minimum: 1
            redemptionLimit:
              type: integer
              minimum: 1
            perCompanyLimit:
              type: integer
              minimum: 1
            priority:
              type: integer
              minimum: 0
            stackable:
              type: boolean
            allowPrivateStack:
              type: boolean
            fixedMinor:
              type: integer
              minimum: 1
            currency:
              type: string
              pattern: ^[A-Z]{3}$
            minimumMinor:
              type: integer
              minimum: 0
            floorMinor:
              type: integer
              minimum: 0
            packUnits:
              type: integer
              minimum: 1
            capMinor:
              type: integer
              minimum: 0
            meterVersion:
              type: integer
              minimum: 1
            trialConversion:
              type: string
              enum:
              - EXPLICIT
              - PREAUTHORIZED
            annualBps:
              type: integer
              minimum: 0
              maximum: 10000
            readinessHours:
              type: integer
              minimum: 1
            renewal:
              type: string
              enum:
              - NEW_ONLY
              - NEXT_RENEWAL
              - ACCEPTED_MIGRATION
            proration:
              type: string
              enum:
              - DAILY
              - NEXT_CYCLE
            rounding:
              type: string
              enum:
              - NET_FIRST
              - GROSS_FIRST
            taxPolicyId:
              type: string
              minLength: 1
              maxLength: 256
            reminderOffsets:
              type: array
              minItems: 0
              uniqueItems: true
              items:
                type: integer
                minimum: 1
            extensionLimit:
              type: integer
              minimum: 0
            expiryAction:
              type: string
              enum:
              - PORTAL_ONLY
              - SUMMARY
            trialSeatCap:
              type: integer
              minimum: 1
            trialMeterCaps:
              type: array
              minItems: 1
              uniqueItems: true
              items:
                type: object
                additionalProperties: false
                properties:
                  productId:
                    type: string
                    minLength: 1
                    maxLength: 256
                  meter:
                    type: string
                    minLength: 1
                    maxLength: 256
                  meterVersion:
                    type: integer
                    minimum: 1
                  units:
                    type: string
                    pattern: ^(0|[1-9][0-9]{0,15})(\.[0-9]{1,8})?$
                required:
                - productId
                - meter
                - meterVersion
                - units
            trialFeatures:
              type: array
              minItems: 1
              uniqueItems: true
              items:
                type: string
                minLength: 1
                maxLength: 256
            includedUnits:
              type: integer
              minimum: 0
            minUnits:
              type: integer
              minimum: 0
            maxUnits:
              type: integer
              minimum: 1
            dependencyCodes:
              type: array
              minItems: 1
              uniqueItems: true
              items:
                type: string
                minLength: 1
                maxLength: 256
            cancellationPolicy:
              type: string
              enum:
              - PERIOD_END
              - IMMEDIATE
            collectionPolicyId:
              type: string
              minLength: 1
              maxLength: 256
            portalPolicyId:
              type: string
              minLength: 1
              maxLength: 256
          required: []
          minProperties: 1
          dependentRequired:
            agreementId:
            - groupId
            groupId:
            - agreementId
            fixedMinor:
            - currency
            bundlePlanIds:
            - exitRule
            rounding:
            - taxPolicyId
            taxPolicyId:
            - rounding
      required:
      - catalogueId
      - expectedRevision
      - code
      - settings
    RollbackPublicationInput:
      type: object
      additionalProperties: false
      properties:
        targetCatalogueId:
          type: string
          minLength: 1
          maxLength: 256
        approvalId:
          type: string
          minLength: 1
          maxLength: 256
        expectedLiveRevision:
          type: integer
          minimum: 1
        reason:
          type: string
          minLength: 1
          maxLength: 256
      required:
      - targetCatalogueId
      - approvalId
      - expectedLiveRevision
      - reason
    CaptureConsentInput:
      type: object
      additionalProperties: false
      properties:
        groupId:
          type: string
          minLength: 1
          maxLength: 256
        purpose:
          type: string
          enum:
          - OFFER
          - RENEWAL
          - COLLECTION
          - ASSIGNMENT
          - CANCELLATION
        targetId:
          type: string
          minLength: 1
          maxLength: 256
        termsVersion:
          type: string
          minLength: 1
          maxLength: 256
        evidenceRef:
          type: string
          minLength: 1
          maxLength: 256
      required:
      - groupId
      - purpose
      - targetId
      - termsVersion
      - evidenceRef
    ResolveUsageInput:
      type: object
      additionalProperties: false
      properties:
        productId:
          type: string
          minLength: 1
          maxLength: 256
        reservationId:
          type: string
          minLength: 1
          maxLength: 256
        outcome:
          type: string
          enum:
          - FAILED
          - UNKNOWN
        evidenceRef:
          type: string
          minLength: 1
          maxLength: 256
        expectedRevision:
          type: integer
          minimum: 1
      required:
      - productId
      - reservationId
      - outcome
      - evidenceRef
      - expectedRevision
    RecordSnapshotInput:
      type: object
      additionalProperties: false
      properties:
        productId:
          type: string
          minLength: 1
          maxLength: 256
        scopeId:
          type: string
          minLength: 1
          maxLength: 256
        source:
          type: string
          minLength: 1
          maxLength: 256
        eventKey:
          type: string
          minLength: 1
          maxLength: 256
        localDay:
          type: string
          format: date
        meterVersion:
          type: integer
          minimum: 1
        unit:
          type: string
          enum:
          - GB_DAY
          - terminal_day
        units:
          type: string
          pattern: ^(?:0|[1-9][0-9]{0,15})(?:\.[0-9]{1,6})?$
        evidenceRef:
          type: string
          minLength: 1
          maxLength: 256
        priorId:
          type: string
          minLength: 1
          maxLength: 256
      required:
      - productId
      - scopeId
      - source
      - eventKey
      - localDay
      - meterVersion
      - unit
      - units
      - evidenceRef
      allOf:
      - if:
          properties:
            unit:
              const: terminal_day
        then:
          properties:
            units:
              type: string
              enum:
              - '0'
              - '1'
    ZeroStatement:
      type: object
      additionalProperties: true
      properties:
        id:
          type: string
          minLength: 1
          maxLength: 256
        groupId:
          type: string
          minLength: 1
          maxLength: 256
        period:
          type: string
          pattern: ^[0-9]{4}-(0[1-9]|1[0-2])-01$
        currency:
          type: string
          pattern: ^[A-Z]{3}$
        totalMinor:
          type: integer
          const: 0
        issuedAt:
          type: string
          format: date-time
        lines:
          type: array
          items:
            $ref: '#/components/schemas/Line'
        policyIds:
          type: array
          minItems: 1
          uniqueItems: true
          items:
            type: string
            minLength: 1
            maxLength: 256
      required:
      - id
      - groupId
      - period
      - currency
      - totalMinor
      - issuedAt
      - lines
      - policyIds
    IssueEnrollmentInviteInput:
      type: object
      additionalProperties: false
      properties:
        initialRole:
          type: string
          enum:
          - OWNER
          - ADMIN
        routeGeneration:
          type: integer
          minimum: 1
        expectedRevision:
          type: integer
          minimum: 1
      required:
      - initialRole
      - routeGeneration
      - expectedRevision
    AppointPayerInput:
      type: object
      additionalProperties: false
      properties:
        principalId:
          type: string
          minLength: 1
          maxLength: 256
        verificationRef:
          type: string
          minLength: 1
          maxLength: 256
        role:
          type: string
          enum:
          - BILLING_ADMIN
          - BILLING_VIEWER
        ceilingMinor:
          type: integer
          minimum: 0
        currency:
          type: string
          pattern: ^[A-Z]{3}$
        expiresAt:
          type: string
          format: date-time
        expectedRevision:
          type: integer
          minimum: 1
      required:
      - principalId
      - verificationRef
      - role
      - ceilingMinor
      - currency
      - expiresAt
      - expectedRevision
      allOf:
      - if:
          properties:
            role:
              const: BILLING_VIEWER
        then:
          properties:
            ceilingMinor:
              const: 0
    RevokePayerInput:
      type: object
      additionalProperties: false
      properties:
        reason:
          type: string
          minLength: 1
          maxLength: 256
        expectedRevision:
          type: integer
          minimum: 1
      required:
      - reason
      - expectedRevision
    PolicyView:
      type: object
      additionalProperties: true
      properties:
        id:
          type: string
          minLength: 1
          maxLength: 256
        catalogueId:
          type: string
          minLength: 1
          maxLength: 256
        code:
          type: string
          minLength: 1
          maxLength: 256
        revision:
          type: integer
          minimum: 1
        settings:
          type: object
          additionalProperties: false
          properties:
            agreementId:
              type: string
              minLength: 1
              maxLength: 256
            groupId:
              type: string
              minLength: 1
              maxLength: 256
            eligiblePlanIds:
              type: array
              minItems: 1
              uniqueItems: true
              items:
                type: string
                minLength: 1
                maxLength: 256
            eligibleProductIds:
              type: array
              minItems: 1
              uniqueItems: true
              items:
                type: string
                minLength: 1
                maxLength: 256
            eligibleCompanyIds:
              type: array
              minItems: 1
              uniqueItems: true
              items:
                type: string
                minLength: 1
                maxLength: 256
            allowedKinds:
              type: array
              minItems: 1
              uniqueItems: true
              items:
                type: string
                enum:
                - PRODUCT_SEAT
                - PRODUCT_ADDON
                - COMPANY_ADDON
                - USAGE_CHARGE
                - ONE_TIME_SERVICE
            bundlePlanIds:
              type: array
              minItems: 1
              uniqueItems: true
              items:
                type: string
                minLength: 1
                maxLength: 256
            includedExtras:
              type: array
              minItems: 1
              uniqueItems: true
              items:
                type: object
                additionalProperties: false
                properties:
                  offerCode:
                    type: string
                    minLength: 1
                    maxLength: 256
                  units:
                    type: integer
                    minimum: 1
                required:
                - offerCode
                - units
            exitRule:
              type: string
              minLength: 1
              maxLength: 256
            couponCode:
              type: string
              minLength: 1
              maxLength: 256
            invoiceLimit:
              type: integer
              minimum: 1
            redemptionLimit:
              type: integer
              minimum: 1
            perCompanyLimit:
              type: integer
              minimum: 1
            priority:
              type: integer
              minimum: 0
            stackable:
              type: boolean
            allowPrivateStack:
              type: boolean
            fixedMinor:
              type: integer
              minimum: 1
            currency:
              type: string
              pattern: ^[A-Z]{3}$
            minimumMinor:
              type: integer
              minimum: 0
            floorMinor:
              type: integer
              minimum: 0
            packUnits:
              type: integer
              minimum: 1
            capMinor:
              type: integer
              minimum: 0
            meterVersion:
              type: integer
              minimum: 1
            trialConversion:
              type: string
              enum:
              - EXPLICIT
              - PREAUTHORIZED
            annualBps:
              type: integer
              minimum: 0
              maximum: 10000
            readinessHours:
              type: integer
              minimum: 1
            renewal:
              type: string
              enum:
              - NEW_ONLY
              - NEXT_RENEWAL
              - ACCEPTED_MIGRATION
            proration:
              type: string
              enum:
              - DAILY
              - NEXT_CYCLE
            rounding:
              type: string
              enum:
              - NET_FIRST
              - GROSS_FIRST
            taxPolicyId:
              type: string
              minLength: 1
              maxLength: 256
            reminderOffsets:
              type: array
              minItems: 0
              uniqueItems: true
              items:
                type: integer
                minimum: 1
            extensionLimit:
              type: integer
              minimum: 0
            expiryAction:
              type: string
              enum:
              - PORTAL_ONLY
              - SUMMARY
            trialSeatCap:
              type: integer
              minimum: 1
            trialMeterCaps:
              type: array
              minItems: 1
              uniqueItems: true
              items:
                type: object
                additionalProperties: false
                properties:
                  productId:
                    type: string
                    minLength: 1
                    maxLength: 256
                  meter:
                    type: string
                    minLength: 1
                    maxLength: 256
                  meterVersion:
                    type: integer
                    minimum: 1
                  units:
                    type: string
                    pattern: ^(0|[1-9][0-9]{0,15})(\.[0-9]{1,8})?$
                required:
                - productId
                - meter
                - meterVersion
                - units
            trialFeatures:
              type: array
              minItems: 1
              uniqueItems: true
              items:
                type: string
                minLength: 1
                maxLength: 256
            includedUnits:
              type: integer
              minimum: 0
            minUnits:
              type: integer
              minimum: 0
            maxUnits:
              type: integer
              minimum: 1
            dependencyCodes:
              type: array
              minItems: 1
              uniqueItems: true
              items:
                type: string
                minLength: 1
                maxLength: 256
            cancellationPolicy:
              type: string
              enum:
              - PERIOD_END
              - IMMEDIATE
            collectionPolicyId:
              type: string
              minLength: 1
              maxLength: 256
            portalPolicyId:
              type: string
              minLength: 1
              maxLength: 256
          required: []
          minProperties: 1
          dependentRequired:
            agreementId:
            - groupId
            groupId:
            - agreementId
            fixedMinor:
            - currency
            bundlePlanIds:
            - exitRule
            rounding:
            - taxPolicyId
            taxPolicyId:
            - rounding
      required:
      - id
      - catalogueId
      - code
      - revision
      - settings
    PostedLine:
      allOf:
      - $ref: '#/components/schemas/Line'
      - type: object
        required:
        - balanceRevision
  parameters:
    RequestKey:
      name: Idempotency-Key
      in: header
      required: true
      schema:
        type: string
        minLength: 1
        maxLength: 256
  responses:
    Problem:
      description: Request rejected. See error mapping.
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
```
