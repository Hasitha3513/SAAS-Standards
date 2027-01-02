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

## Product design checklist for every new system

අලුත් product එකේ පළමු business workflow එක තෝරන්න. කවුද ඉල්ලන්නේ, කුමන දත්ත වෙනස් වෙනවාද, එකම ඉල්ලීම දෙවරක් ආවොත් මොකද වෙන්නේ සහ සාර්ථක බව පරීක්ෂා කරන්නේ කොහොමද කියලා මුලින් ලියන්න. පහත booking උදාහරණයේ නීති ඔබේ product එකේ නීතිවලට මාරු කරන්න.

Before implementing a module, keep these artifacts in its product repository. Use one stable use-case ID from requirement to acceptance evidence. Update diagrams and tests in the same change as the behavior. Mark a view inapplicable only with the reason and reviewer. The following views use Mermaid flowcharts for use cases, activities and data flows.

| Artifact | Record for each product | Review question |
|---|---|---|
| Mind map | Outcomes, actors, modules, dependencies, excluded scope and success measure | What is shared and what belongs to this team? |
| Use case | ID, actor, trigger, permission, assumptions, normal path, alternatives, failure, postcondition | Can a reviewer tell exactly who may do what? |
| Activity | Decisions, conditions, parallel steps, timeout, compensation and terminal states | Does every branch finish or have a retry limit? |
| Sequence | Caller, receiver, operation, trust check, transaction, async message, response and failure | What happens if a reply is lost after commit? |
| Data flow | External entities, processes, stores, named payloads, tenant boundaries, retention and deletion | Can any customer data cross an unauthorized boundary? |
| Logic | Inputs, units, validation, decision table, pseudocode, concurrency rule, cost and examples | Can two implementations produce the same result? |
| Delivery | Product API, tables, indexes, migrations, stack decision, telemetry, owner and tests | Can the team deploy, measure and recover the feature? |

### Worked example · A tenant booking a resource

A scheduling product lets a coordinator reserve a meeting room. The product owns reservations. The shared platform checks entitlement and bills eligible staff seats. A booking has no additional charge in this example. Success means one confirmed reservation and zero overlapping active bookings for the same room. The example endpoints belong to the product API and do not extend the shared chapter 43 contract.

#### Use-case diagram and register

```mermaid
flowchart LR
  C[Coordinator]
  A[Tenant administrator]
  subgraph Product[Scheduling product]
    U1([BK01 Reserve room])
    U2([BK02 Cancel booking])
    U3([BK03 View availability])
    U4([BK04 Manage rooms])
  end
  C --> U1
  C --> U2
  C --> U3
  A --> U4
  U1 --> P[Shared access decision]
  U2 --> P
  U3 --> P
  U4 --> P
```

| ID | Required product grant and trigger | Success | Alternative or failure |
|---|---|---|---|
| BK01 | booking.create, submit room and interval | Confirm exactly once and return booking ID | Stale access denied, invalid interval rejected or overlap conflict |
| BK02 | booking.cancel, cancel own future booking with expected revision | Mark canceled, release interval and notify once | Wrong owner denied, stale revision conflicts, same retry returns saved result |
| BK03 | room.read, search a local date | Return free intervals within the room calendar | Missing timezone rejected. Availability can change before BK01 |
| BK04 | room.manage, edit availability | Store new calendar revision | Reject a change stranding confirmed bookings until resolved |

All four require a current tenant, route, product assignment, entitlement and explicit domain grant. A role label in the diagram is insufficient. For BK01 the room must belong to the selected tenant and be active. The coordinator sends an idempotency key, room ID, start and end with offsets and the calendar timezone. The server derives the actor and tenant from verified context. Store UTC instants and the original timezone. Reject invalid or ambiguous local times without a valid offset.

#### BK01 activity diagram

```mermaid
flowchart TD
  A([Submit booking]) --> B{Authorized for this room?}
  B -->|No| X([Deny without foreign details])
  B -->|Yes| C{Valid request shape?}
  C -->|No| Y([422 invalid input])
  C -->|Yes| D{Scoped request key}
  D -->|Same input| E([Replay authorized result])
  D -->|Changed input| F([409 key reused])
  D -->|New| G[Lock room and recheck permission and calendar]
  G --> H{Decision}
  H -->|Denied| X
  H -->|Outside schedule| Y
  H -->|Overlap| I([409 room busy])
  H -->|Free| J[Commit booking, result and notification event]
  J --> K([201 confirmed])
```

#### BK01 sequence diagram

```mermaid
sequenceDiagram
  actor C as Coordinator
  participant API as Booking API
  participant P as Shared access service
  participant DB as Routed tenant database
  participant W as Notification worker
  C->>API: POST /bookings with request key
  API->>P: Verify identity, entitlement and route
  P-->>API: Decision and current generation
  alt Denied or unverifiable
    API-->>C: Denial or temporary failure
  else Allowed and valid input
    API->>DB: Begin, claim scoped key and validate local grant
    alt Existing key
      DB-->>API: Saved result or fingerprint conflict
      API-->>C: Authorized replay or 409
    else New key
      API->>DB: Lock room and check interval and generation
      alt Conflict or revoked grant
        API->>DB: Finish without creating a booking
        API-->>C: Conflict or denial
      else Free
        API->>DB: Commit booking, request result and outbox
        DB-->>API: Booking ID
        API-->>C: 201 confirmed
        W->>DB: Claim committed event and verify recipient scope
        W-->>C: Deliver notification once per event and recipient
      end
    end
  end
```

A network timeout after commit leaves the booking intact. Retry the same key. A notification failure retries delivery independently. Recheck current grants before releasing a saved result. Do not hold database locks during remote calls. Reject a stale local authorization epoch and reacquire a fresh decision outside the transaction.

#### Data-flow diagram · context

```mermaid
flowchart LR
  C[Coordinator] -->|Room and requested interval| S((Scheduling))
  S -->|Booking ID or conflict| C
  S -->|Actor and product scope| P[Shared platform]
  P -->|Grant and route generation| S
  S -->|Approved recipient and minimal notice| N[Delivery provider]
  N -->|Delivery receipt| S
```

#### Data-flow diagram · level 1

```mermaid
flowchart LR
  C[Coordinator] -->|Room and interval| A((1 Validate))
  A -->|Actor and scope| P[Shared platform]
  P -->|Grant and route| A
  subgraph T[Verified tenant boundary]
    B((2 Reserve))
    D1[(Rooms and bookings)]
    D2[(Request results and outbox)]
    W((3 Notify))
    B -->|Confirmed interval| D1
    D1 -->|Calendar and active intervals| B
    B -->|Result and event| D2
    D2 -->|Prior result| B
    D2 -->|Pending event| W
    W -->|Delivery status| D2
  end
  A -->|Verified command| B
  B -->|ID or conflict| C
  W -->|Minimal notice| N[Delivery provider]
  N -->|Receipt| W
```

Store booking details only in the routed tenant database. Keep shared billing free of room names, attendees and notes. Record a recipient reference in the outbox and resolve it at delivery. Exclude raw tokens, names and free text from logs. Set retention and deletion rules for booking history, request results, events, backups and provider receipts under chapters 33 and 50 before using real data.

#### BK01 decision logic and algorithm

Use half-open intervals. A booking ending at 10:00 permits a new one starting at 10:00. Two active intervals overlap exactly when existing.start < requested.end and requested.start < existing.end.

```text
reserve(actor, room, start, end, key):
    verify current tenant, product grant, route and input shape
    normalize instants and reject start >= end
    begin transaction in the verified tenant store
    claim (tenant, product, actor, BK01, key) and compare normalized input
    if existing: reauthorize, finish and replay or return key conflict
    lock room by tenant and room ID
    verify local grant, route generation, room status and current calendar
    if invalid: roll back and return denial or validation error
    if any confirmed booking overlaps: roll back and return ROOM_BUSY
    write confirmed booking, audit, request result and one outbox event
    commit and return booking ID
```

Store room ID, owner, interval, status and revision. Enforce start before end and a database exclusion constraint for overlapping confirmed intervals per tenant and room, or serialize every mutation on that same room lock. BK02 and BK04 use the same lock order. Treat a concurrent exclusion violation as ROOM_BUSY. Keep a unique scoped request key and unique delivery identity per event and recipient. Deduplicate downstream using that identity, and reconcile uncertain sends before resending.

A reference scan of n room bookings costs O(n) time and O(1) extra memory. For production index the active intervals by tenant, room and time range. Measure query plans, lock wait and latency under contention against the product target. For BK03 sort occupied intervals, merge overlaps and return gaps within the calendar, O(n log n) time. Recheck at write time.

| Test | Input | Expected evidence |
|---|---|---|
| BK01-A | Existing 09:00–10:00, request 10:00–11:00 | One new booking |
| BK01-B | Two coordinators race for 09:30–10:30 in an empty room | One commit, one conflict and one event |
| BK01-C | Lose the success response. Retry the same key, then change its end time | Same ID, then key conflict. One booking |
| BK01-D | Another tenant uses the same room ID. Revoke original access before replay | Isolated data and denied replay |
| BK02-A | Cancel a future booking twice using the same key | One state transition and one released interval |
| BK03-A | Calendar 09:00–12:00 with bookings 09:00–10:00 and 11:00–12:00 | Only 10:00–11:00 is free |
| BK04-A | Shorten the calendar over a confirmed booking | Reject and retain prior calendar revision |

### Adapt the example to the next domain

| Product | Main use case | Core decision | Adverse test |
|---|---|---|---|
| Inventory | Reserve stock | Available quantity equals on-hand less active holds under a warehouse and item lock | Two requests for the last unit |
| HR leave | Approve leave | Count eligible workdays using the employee calendar and remaining entitlement | Two overlapping approvals against one balance |
| CRM | Convert lead | Resolve customer identity within tenant and record a unique conversion per lead | Retry after a lost response without duplicating a customer |

Replace the booking model with the new domain’s decisions and failure paths. Add its regulatory, integration, offline and data-residency requirements where applicable. Keep the shared service contracts and the product’s own API versioned separately.
