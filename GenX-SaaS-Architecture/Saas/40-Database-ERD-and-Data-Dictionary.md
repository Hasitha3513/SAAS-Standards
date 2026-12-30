# 40 Database ERD and Data Dictionary

**GenxSolutions · Revision 9** · [Index](00-Architecture-Index.md) · [Previous](39-Compliance-and-Trust-Center-Architecture.md) · [Next](41-Role-and-Permission-Matrix.md)

**Scope** — Logical relational schema for GenxSolutions shared services. Use this dictionary when creating migrations. Products own their domain records separately. PostgreSQL types below are a reference mapping. Equivalent storage must enforce the same uniqueness, scoping and concurrency behavior.

## Relationships

```mermaid
erDiagram
  account ||--o{ tenant : pays_for
  tenant ||--o{ route : versions
  tenant ||--o{ billing_group : groups
  billing_group ||--o{ agreement : governs
  tenant ||--o{ subscription : owns
  product ||--o{ subscription : provides
  product ||--o{ plan_version : defines
  plan_version ||--o{ subscription : prices
  subscription ||--o{ term : schedules
  subscription ||--o{ assignment : grants
  person ||--o{ assignment : receives
  tenant ||--o{ access_hold : restricts
  quote ||--o| service_order : accepted_as
  service_order ||--o{ order_step : prepares
  subscription |o--o{ addon : uses
  service_order ||--o{ service_item : fulfills
  billing_group ||--o{ mandate : authorizes
  invoice ||--o{ collection_intent : collects
  collection_intent ||--o{ payment_attempt : attempts
  billing_group ||--o{ billing_run : closes
  billing_run ||--o| invoice : posts
  invoice ||--|{ invoice_line : includes
  invoice_line ||--o{ allocation : clears
  settlement ||--o| receipt : matches
  billing_group ||--o{ receipt : owns
  billing_run ||--o| zero_statement : documents
  invoice_line ||--|| line_balance : tracks
  receipt ||--o{ allocation : funds
  journal ||--|{ entry : balances
```

## Dictionary conventions

Each table has immutable `id uuid PK`, `created_at timestamptz`. Mutable rows also have `revision bigint` starting at 1 and `updated_at timestamptz`. Bare fields are nonblank text unless typed. `?` means nullable. `ref(table)` is UUID, `ts` is timestamptz, `day` is date, `qty` is numeric(24,8), `minor` is bigint, `doc` is schema-validated JSON, `ccy` is uppercase char(3). Use exact rational intermediate proration and currency scale at posting. U means unique. All intervals use [start,end) and UTC instants with original IANA timezone retained. Convert inclusive coverage dates to the next local midnight.

**G** rows are provider-owned. **T** rows add tenant_id ref(tenant) and U(tenant_id,id). **P** adds product_id ref(product) to T and U(tenant_id,product_id,id). **L** lives only in the routed company DB with its verified tenant_id. Intra-tenant references use composite keys including tenant and product where applicable. Cross-store references are logical IDs verified by the receiving service. A customer request cannot set a provider scope. Avoid cross-store joins and cascading deletion of historical financial records.

## Directory, grants and service ownership

| Store and table | Additional fields | Constraints or lookup |
|---|---|---|
| G account | registration_ref, name, status | U(registration_ref) |
| G tenant | account_id ref(account), code, display_name, region, status | U(normalized code) including retired codes |
| G issuer_version | issuer_key, effective_at ts, profile doc, approval_id ref(approval) | U(issuer_key,effective_at) |
| G product | code, owner_team, api_version, status | U(code), active or retiring or retired |
| T route | generation bigint, connection_ref, schema_version, region, active boolean, health | U(tenant,generation), one active per tenant |
| L person | display_name, status, employment_end ts? | immutable local person ID |
| L identity_link | person_id ref(person), directory, external_id | U(directory,external_id) |
| L membership | person_id ref(person), product_id ref(product), follows_term boolean, valid_until ts?, status | U(person,product) |
| G staff | workforce_id, team, status, ends_at ts? | U(workforce_id) |
| G grant_record | subject_kind, subject_id uuid, role, tenant_id ref(tenant)?, product_id ref(product)?, starts_at ts, ends_at ts?, revoked_at ts?, scope doc | Validate realm and required scope per 41. Index subject and expiry |
| G approval | action, target_id uuid, target_revision bigint, requester uuid, reviewer uuid?, decision, expires_at ts, reason | approved requires distinct actors and valid target version |
| T access_hold | scope, product_id ref(product)?, kind, reason, opened_at ts, released_at ts?, approval_id ref(approval)? | scope PRODUCT iff product present. Independent holds coexist |
| T billing_group | account_id ref(account), currency ccy, timezone, invoice_terms doc | Contract must authorize payer |
| T agreement | approval_id ref(approval)?, state, group_id ref(billing_group), version int, starts_at ts, ends_at ts?, terms doc, accepted_by uuid | U(group,version), immutable accepted terms |
| T purchase_order | agreement_id ref(agreement), po_number, currency ccy, limit_amount minor, reserved minor, expires_at ts | U(tenant,agreement,po_number), no negative availability |
| P subscription | group_id ref(billing_group), agreement_id ref(agreement), plan_id ref(plan_version), state, ends_at ts? | One open per tenant and product, validate agreement group |
| P term | subscription_id ref(subscription), mode, starts_at ts, ends_at ts, committed int, price_snapshot doc | No overlapping effective base terms. mode TRIAL, MONTHLY or ANNUAL |
| P assignment | subscription_id ref(subscription), person_id ref(person), kind, starts_at ts, ends_at ts?, source_request uuid | No overlapping intervals per person and kind. Index subscription and time |
| P seat_day | person_id ref(person), service_day day, kind, basis doc | U(tenant,product,person,service_day,kind). Corrections by adjustment |
| P trial_claim | extension_count int, policy_id ref(offer_policy), starts_at ts, ends_at ts, read_until ts?, approval_id ref(approval)? | U(tenant,product) across aliases. Enforce read expiry |
| P change_request | subscription_id ref(subscription), effective_at ts, kind, expected_revision bigint, payload doc, state | Index state and effective_at. No two effective base changes at one instant |

## Commercial records

| Store and table | Additional fields | Constraints or lookup |
|---|---|---|
| G policy_version | kind, version int, definition doc, owner, approval_id ref(approval)? | U(kind,version), freeze approved definitions |
| G catalogue | version int, state, effective_at ts, approval_id ref(approval)?, policy doc | U(version), published rows immutable |
| G plan_version | product_id ref(product), catalogue_id ref(catalogue), code, limits doc, features doc | U(product,catalogue,code) |
| G offer | policy_id ref(offer_policy)?, plan_ids doc?, catalogue_id ref(catalogue), scope, kind, code, eligibility doc, calculation doc, validity doc | U(catalogue,kind,code). Kinds PRICE, TRIAL, DISCOUNT, BAND, BUNDLE, ADDON. Validate per 19 before publish |
| G tax_policy | market, version int, currency ccy, scale int, method, rules doc, approval_id ref(approval) | U(market,currency,version). Only approved policy IDs |
| T quote | catalogue_id ref(catalogue), group_id ref(billing_group), currency ccy, inputs doc, breakdown doc, policy_id ref(tax_policy), fingerprint, expires_at ts | Immutable. Index expiry |
| T consent | group_id ref(billing_group), evidence_ref, target_digest, actor_id uuid, purpose, target_id uuid, terms_version, accepted_at ts, withdrawn_at ts? | Separate offer, renewal and collection purposes |
| T service_order | quote_id ref(quote), consent_id ref(consent), state, activate_at ts?, ready_by ts, committed_at ts? | U(tenant,quote) |
| P order_step | order_id ref(service_order), operation_id uuid, step, state, checkpoint doc | U(tenant,order,product,step), U(operation_id) |
| T redemption | offer_id ref(offer), order_id ref(service_order), state, expires_at ts, uses int | U(tenant,offer,order). Serialize global cap on offer |
| T addon | group_id ref(billing_group), currency ccy, offer_id ref(offer), subscription_id ref(subscription)?, units qty, starts_at ts, ends_at ts?, consent_id ref(consent) | Null parent only for company scope. Exactly one group and currency own each item. No duplicate overlapping identical scope |
| P usage_event | source, event_key, meter, occurred_at ts, received_at ts, quantity qty, meter_id ref(meter_version), unit, state, reservation_id ref(reservation)? | U(tenant,source,event_key), positive quantity. Source includes product namespace |
| T reservation | request_key, source, event_key, scope_key, meter, meter_id ref(meter_version), unit, currency ccy, price_snapshot doc, period day, units qty, cost minor, state, review_at ts | U(tenant,source,event_key), index tenant,scope_key,meter,period and state. Lock shared quota before insert |

## Finance and operations

| Store and table | Additional fields | Constraints or lookup |
|---|---|---|
| T billing_run | group_id ref(billing_group), currency ccy, period day, cutoff ts, checkpoints doc, result_kind?, result_id uuid?, state | U(tenant,group,currency,period), period is first local day of month |
| T invoice | group_id ref(billing_group), run_id ref(billing_run)?, order_id ref(service_order)?, original_id ref(invoice)?, original_statement_id ref(zero_statement)?, source_key, issuer_id ref(issuer_version), issuer_key, series, number, currency ccy, due day, total minor, snapshot doc | U(tenant,source_key), U(run) when present, U(issuer_key,series,number). Exactly one origin per document |
| T invoice_line | group_id ref(billing_group), currency ccy, invoice_id ref(invoice), product_id ref(product)?, source_key, quantity qty, net minor, tax minor, gross minor, basis doc | U(tenant,source_key), net + tax = gross. Basis includes service interval and policy IDs |
| T coupon_use | redemption_id ref(redemption), invoice_id ref(invoice), discount minor | U(tenant,redemption,invoice), positive eligible invoice only |
| T payment_attempt | provider_account?, dispatch_ref?, invoice_id ref(invoice), mandate_id ref(mandate)?, intent_id ref(collection_intent), attempt_key, amount minor, currency ccy, state | U(tenant,attempt_key), one unresolved debit per collection intent |
| T receipt | group_id ref(billing_group), settlement_id ref(settlement), provider_account, settlement_ref, amount minor, currency ccy, confirmed_at ts, state | U(provider_account,settlement_ref), amount positive |
| T allocation | group_id ref(billing_group), currency ccy, receipt_id ref(receipt), line_id ref(invoice_line), amount minor, reversal_of ref(allocation)?, operation_id uuid | U(operation_id), same currency, lock receipt and lines. Reversals reference original |
| T adjustment | statement_id ref(zero_statement)?, receipt_id ref(receipt)?, line_id ref(invoice_line)?, kind, external_ref, preparer uuid, reason, target_revision bigint, amount minor, currency ccy, state, approval_id ref(approval)? | U(tenant,kind,external_ref), refunds, disputes and corrections |
| G payout | provider_account, reference, currency ccy, net minor, received_at ts | U(provider_account,reference) |
| T payout_item | payout_id ref(payout), receipt_id ref(receipt), fee minor, signed_net minor, source_key | U(payout,source_key). Provider reconciliation only |
| T journal | source_key, currency ccy, period day, posted_at ts, reversal_of ref(journal)? | U(tenant,source_key), immutable after balancing |
| T entry | journal_id ref(journal), account_code, debit minor, credit minor, line_no int | U(journal,line_no), exactly one positive side |
| T earning | line_id ref(invoice_line), service_month day, amount minor, policy, journal_id ref(journal)? | U(line,service_month,policy) with versioned corrections |
| T cost_item | product_id ref(product)?, statement, source_line, category, amount minor, currency ccy, allocation_key, driver doc | U(tenant,statement,source_line,category,allocation_key) |
| T delivery | event_id uuid, recipient_ref, channel, state, attempts int, retry_at ts? | U(tenant,event_id,recipient_ref,channel) |
| T recovery_attempt | case_id ref(case_record), person_id ref(person), expires_at ts, consumed_at ts?, invitation_ref | U(invitation_ref), atomic consume |
| T integration | product_id ref(product), owner_id uuid, environment, scopes doc, secret_ref, expires_at ts, destination_ref? | Index expiry and owner. Store opaque references only |
| T case_record | linked_line_id ref(invoice_line)?, kind, product_id ref(product)?, owner_id uuid, status, deadline ts, evidence_ref?, hold boolean | Index status,deadline. Includes privacy and recovery cases |
| T disposal | resource_ref, policy, due_at ts, hold_ref?, outcome, proof_ref? | U(tenant,resource_ref,policy), replay before restore opens |
| G job | tenant_id ref(tenant)?, actor_id uuid, realm, scope_key, original_permission, operation, result_kind?, order_id ref(service_order)?, state, correlation_id uuid, result_ref?, error_code?, retry_at ts? | Index status by tenant, state and retry time. Scope result reads to initiating principal |
| G event_outbox | tenant_id ref(tenant)?, aggregate_id uuid, aggregate_revision bigint, schema_version int, topic, payload doc, published_at ts? | U(aggregate_id,aggregate_revision,topic), index unpublished rows |
| G inbox | consumer, source, event_key, fingerprint, state, result_ref? | U(consumer,source,event_key). Provider account is part of source |
| G request_log | realm, scope_key, actor_id uuid, operation, request_key, fingerprint, result_ref?, state | U(realm,actor_id,scope_key,operation,request_key) |
| G audit_event | actor_id uuid, tenant_id ref(tenant)?, action, target_id uuid, outcome, correlation_id uuid, reason, evidence_ref? | Append only. Index tenant,time and correlation |
| G secret_inventory | workload, environment, owner, vault_ref, active_version, expires_at ts, reviewer, rotated_at ts? | U(environment,vault_ref), no secret bytes |
| G evidence | requirement, scope_key, owner, reviewer, build, status, proof_ref?, expires_at ts?, exception_ref? | U(requirement,build,scope_key). No public claim without current proof |

## Revision 9 · Additional storage contracts

These tables extend the dictionary using the same conventions. Treat relationship identifiers crossing stores as verified logical references. Create a separate provider namespace for administrative jobs. Never treat a missing tenant ID as a wildcard.

| Store and table | Additional fields | Constraints or lookup |
|---|---|---|
| G code_history | normalized_code, tenant_id ref(tenant), retired_at ts? | U(normalized_code) permanently, one active code per tenant |
| G principal | realm, environment, issuer, subject, epoch bigint, status | U(realm,environment,issuer,subject). Do not auto-link by email |
| T identity_binding | principal_id ref(principal), person_id ref(person)?, binding_kind, ends_at ts? | U(tenant,principal,binding_kind), local person for member only |
| T portal_grant | principal_id ref(principal), group_id ref(billing_group), role, granted_by uuid, verification_ref, ceiling minor, revoked_at ts?, expires_at ts | U(tenant,group,principal,role) for active rows. Nonnegative ceiling in group currency |
| T invitation | enrollment_id ref(enrollment)?, initial_role?, generation bigint?, binding_kind, product_id ref(product)?, group_id ref(billing_group)?, recipient_ref, token_ref, expires_at ts, consumed_at ts?, state | U(token_ref), consume atomically, enforce appropriate target |
| G session_record | principal_id ref(principal), tenant_id ref(tenant)?, scope doc, device_ref, epoch bigint, issued_at ts, idle_end ts, absolute_end ts, revoked_at ts? | Index principal and expiry. Scope contains grant revision, audience and generation |
| T agreement_line | agreement_id ref(agreement), product_id ref(product)?, offer_id ref(offer), currency ccy, terms doc | U(tenant,agreement,id). Validate group currency |
| T commercial_hold | kind, resource_key, owner_key, units qty, deadline ts?, committed_at ts?, state, compensation_id uuid? | U(tenant,owner_key,kind,resource_key), U(compensation_id) when present. Lock global coupon separately |
| G meter_version | product_id ref(product), code, version int, unit, scale int, rules doc, effective_at ts | U(product,code,version), scale from 0 to 8 |
| T mandate | group_id ref(billing_group), consent_id ref(consent), provider_ref, currency ccy, limit_amount minor, expires_at ts, revoked_at ts? | U(tenant,consent), restrict to group and authorized provider |
| T collection_intent | invoice_id ref(invoice), method, amount minor, currency ccy, reserved minor, exposure minor, state, operation_key, review_at ts? | U(tenant,operation_key). Amount positive, reserved and exposure nonnegative with sum ≤ amount |
| T collection_balance | invoice_id ref(invoice), collectible minor, reserved minor, exposure minor, unknown_count int, as_of ts | U(tenant,invoice), lock across intents. All amounts nonnegative. Reserved ≤ max(0, collectible − exposure). Exposure survives a dispute. unknown_count ≥ 0 and positive count forces reserved = 0 |
| T service_item | order_id ref(service_order), group_id ref(billing_group), kind, product_id ref(product)?, offer_id ref(offer), units qty, completed_at ts?, occurrence_key | U(tenant,occurrence_key), no product on COMPANY_ADDON |
| P adapter_operation | operation_key, generation bigint, expected_revision bigint, fingerprint, result doc, state | U(tenant,product,operation_key) |
| G product_manifest | product_id ref(product), environment, version int, contract_major int, endpoint_ref, definition doc, approval_id ref(approval)? | U(product,environment,version). Freeze approved handler and meter definitions |
| G market_manifest | environment, market, product_id ref(product), data_class, version int, policy doc, approval_id ref(approval)?, status | U(environment,market,product,data_class,version). Production requires approved version |

## Integrity details

- For corrections to posted invoice lines, adjustment.line_id identifies the original line. Link the resulting document through a unique source key derived from adjustment ID. Verify target revision, amount, direction and actor against approval. A replacement draft invalidates earlier approval.
- Commercial holds reference invitation or order through owner_key. Keep authoritative capacity and consumed quantities under lock. A confirmed external receipt never disappears on expiry.
- A job stores stable job ID and initiating permission. For a sanitized order status read derive group through order → quote → billing group. Private job visibility never follows account transfers.
- Preserve receipt evidence and source event uniqueness across service restarts. An event_outbox ID supplies eventId. Published v1 topics are the two variants in chapter 43. Other internal notifications require separately registered schemas.

## Migration and transaction checks

1. Create provider namespace, directory, commercial versions and identity references, then billing, ledgers and replay tables. Build tenant baseline in isolation. Backfill stable person IDs in bounded batches and quarantine unresolved mappings.
2. Use a unique conditional index for open subscriptions and active routes, interval exclusion or locked validation for ranges and a composite index for every scoped FK. Reject missing tenant context at data access. Reconcile any duplicate historical key before enforcing constraints.
3. Serialize writers in tenant, group, subscription, line ID order. Insert request record, aggregate change, audit and outbox in one owning-store transaction. Deliver across stores asynchronously. Never hold a DB lock across a gateway request. Use unique business keys even after request logs expire.
4. On a fresh schema run the chapter 43 fixture. Verify scope mismatches fail, foreign-key and uniqueness checks survive racing inserts, and a second import leaves balances unchanged. Apply the chapter 30 pilot and rollback sequence before fleet expansion.

## Revision 9 · Additional records and relationships

| Store and table | Additional fields | Constraints or lookup |
|---|---|---|
| T enrollment | ready_generation bigint?, registration_key, contacts doc, approval_id ref(approval)?, line_id ref(agreement_line)?, state | U(tenant,registration_key), one active initial enrollment per tenant |
| G offer_policy | catalogue_id ref(catalogue), code, version int, settings doc | U(catalogue,code,version). Validate DraftPolicyInput settings, immutable |
| G suspense_entry | settlement_id ref(settlement), movement, currency ccy, amount minor, debit_account, credit_account, evidence_ref | U(settlement,movement), immutable issuer journal for initial suspense and release. Positive amounts and distinct accounts |
| G settlement | provider_account, settlement_ref, currency ccy, amount minor, evidence_ref, state, tenant_id ref(tenant)?, group_id uuid? | U(provider_account,settlement_ref). Both targets null in suspense. Match both together before creating a tenant receipt |
| T attribution | receipt_id ref(receipt), from_group uuid?, to_group ref(billing_group), approval_id ref(approval)?, evidence_ref, operation_id uuid | U(operation_id). Append on match or reviewed reassignment. Same tenant and currency throughout |
| T line_balance | line_id ref(invoice_line), reversible minor, allocated minor, protected minor, state | U(tenant,line), mutable revision starts at 1. Nonnegative amounts. Lock after invoice |
| T zero_statement | run_id ref(billing_run), snapshot doc, issued_at ts, total minor | U(tenant,run), total = 0, immutable. Authorize through the run group |
| P meter_snapshot | meter_id ref(meter_version), scope_key, local_day day, source, event_key, quantity qty, evidence_ref, prior_id ref(meter_snapshot)?, received_at ts | U(tenant,product,source,event_key). Quantity ≥ 0. One current revision per scope, meter family and local day |
| T rights_claim | case_id ref(case_record), subject_ref, verification_ref, scope doc, expires_at ts, consumed_at ts?, state | U(tenant,verification_ref). Single-purpose intake and expiring retrieval records, no member grant |

Use a partial unique index for live initial invitations on tenant, enrollment and initial_role. COMMITTED holds require committed_at and no expiry deadline. Usage reservations retain resolution evidence and outcome revision. Enforce U(provider_account,dispatch_ref) for dispatched attempts.

A finalized billing_run stores result_kind and result_id. Verify the exclusive invoice or statement child at transaction commit. A posted correction of a zero result references the original statement through adjustment.statement_id, uses a unique adjustment source and creates a separate debit if positive. Never replace the finalized child. Invoice group is derived from its origin and stored as a checked projection on invoice and line. Enforce composite scope keys on receipt, allocation and line including currency. A settlement may create only one receipt. Keep issuer suspense outside tenant journals. Link the release and group receipt through the same settlement ID and balanced clearing entries. Block allocation before both records reconcile. Restrict changes to receipt attribution to the audited transaction in 47.

## M08 storage rules

- Enrollment carries approval, initial role contacts and ready generation. Use invitation.initial_role only for OWNER and ADMIN. Preserve the consumed role slot even if a new transport key arrives. A replacement of an unused invitation closes its predecessor in the same transaction. Recheck revoked approval before accepting a token.
- portal_grant.granted_by identifies the verified owner. Check distinct people using identity bindings. Track group revision on appointment and revocation. Grant roles BILLING_ADMIN and BILLING_VIEWER map to the corresponding tenant roles in 41. Grant ceiling is the maximum per authorized transaction and cannot override cumulative group, order or mandate limits.
- trial_claim stores extension_count int default 0, policy_id ref(offer_policy), current expiry and approval history via audit. Plan limits store includedLimits, sectors and visibility. offer_policy.settings stores the exact DraftPolicyInput.settings. Pin the approved tax_policy and collection and portal versions to the accepted snapshot.
- collection_balance.unknown_count equals the count of unresolved UNKNOWN attempts under the invoice lock. Keep amount exposure until terminal verification. Index payment_attempt by tenant, invoice and state. Rebuild the aggregate before resuming a failed writer.
- Project invoice lines from invoice_line joined to line_balance by tenant and line in the same read snapshot. Missing balance is an integrity error. Never default to revision 1 on read. Derive initiatingOperation from job.operation. Require result_kind only for successful CloseMonthlyPeriod and check it against billing_run.result_kind and result_id.
