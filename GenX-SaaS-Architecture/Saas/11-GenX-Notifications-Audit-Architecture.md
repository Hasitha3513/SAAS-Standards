# 11 GenxSolutions Notifications Audit Architecture

දැනුම්දීම්, audit history සහ වගකීම් සටහන්

[Index](00-Architecture-Index.md) · [Previous](10-GenX-Support-Recovery-Architecture.md) · [Next](12-GenX-Reporting-Settings-Architecture.md)

## Proposed event routing

| Trigger | Recipient | Safe message content |
|---|---|---|
| Registration failed | Operations queue | Request ID and failed step |
| Renewal approaching | Assigned manager and approved billing contact | Service, end date and next action |
| Invoice issued | Verified billing contact | Invoice reference, currency, total and due date |
| Settlement mismatch | Finance queue | Invoice ID and mismatch category |
| Recovery requested | GenxSolutions support and company approver | Case reference and review action |
| Access suspended | Operations lead and authorized company contact | Effective date and support route |
| Staff grant changed | Staff manager and audit queue | Role, scope, expiry and approval ID |

## Delivery workflow

Persist an event with the successful change. A delivery worker resolves recipients, rechecks their current scope and selects a versioned template. Deduplicate on event ID, recipient and channel. Record Pending, Sent, Failed or Suppressed. A failed email retries delivery only. It cannot repeat a payment, reset or renewal.

The inbox supports unread, assigned team, severity, company and date filters. Read status belongs to the recipient. Acknowledgement identifies who took ownership. Closing a notification does not close the underlying case.

## Audit evidence

Keep event ID, UTC timestamp, actor type and ID, tenant or provider scope, action, target, outcome, reason, changed field names, permitted before and after values, request ID and approval reference. Exclude passwords, recovery tokens, connection strings and unrestricted attachments.

Append a correction event instead of editing earlier evidence. Restrict exports to approved fields and record the requesting staff member, filter, row count and expiration. Retention duration, destination channels and escalation timing need GenxSolutions approval.

## Verification example

A receipt is confirmed but the email provider is unavailable. Finance sees one receipt and the resulting allocation status. Operations sees a failed delivery with the same correlation ID. Retrying the notification produces no additional settlement.

## Enterprise requirements · Audit and detection

**Proposed GenxSolutions control E11** · Security operations · [Reference register](17-Enterprise-Standards.md) · R01, R09, R21, R23

Send structured audit events to restricted tamper-evident storage with synchronized clocks. Separate audit retention from diagnostic logs. Alert on tenant mismatch, mass exports and privilege changes. Correlate events without passwords, tokens or sensitive payloads.

**Acceptance E11** — Trigger a tenant mismatch. Confirm one traceable alert, deny audit editing by an operator and check logs for synthetic secret markers.

**Evidence to retain** — Alert timeline, integrity check and redaction results. Record the build, date, scope, reviewer and outcome. Redact sensitive values.

## Monthly subscriptions · [Monthly pricing and add-ons](18-Monthly-User-Billing-and-Addons.md)

Notify billing contacts of paid assignments, add-on changes, spending thresholds, invoices, failed collection and upcoming restriction. Deduplicate notices by tenant, event and recipient. Preserve the approval snapshot.

## Configurable offers · [Admin pricing and offers](19-GenxSolutions-Admin-Pricing-and-Offers.md)

Schedule configurable trial reminders, conversion confirmations, expiring discounts, price-change notices, bundle changes, renewal quotes, spending alerts and failed-payment reminders. Cancel obsolete jobs when terms change. Deduplicate on tenant, subscription, event, revision and scheduled occurrence.

## Revision 9 · Design decisions

Track order, publication, settlement and incident events with a stable event ID. Separate internal evidence, scoped webhook deliveries and approved public summaries. A failed delivery retries the message only. Never publish a raw diagnostic timeline to the trust center.

[28 Central Service Failure Management](28-Central-Service-Failure-Management-Architecture.md) · [31 High Availability and Disaster Recovery](31-High-Availability-and-Disaster-Recovery-Architecture.md) · [38 Developer Portal and Integrations](38-Developer-Portal-and-Integrations-Architecture.md) · [39 Compliance and Trust Center](39-Compliance-and-Trust-Center-Architecture.md)

## Delivery integrity

Persist one event per domain transition. Deduplicate delivery independently per event, recipient and channel. Record attempts, next retry and quarantine reason. Recheck recipient authority at replay. Redact payment and personal data before event publication.

Related implementation chapters — [28](28-Central-Service-Failure-Management-Architecture.md), [40 · Database ERD and Data Dictionary](40-Database-ERD-and-Data-Dictionary.md), [43 · API Contracts and End-to-End Testing](43-API-Contracts-and-End-to-End-Testing.md)

## Revision 9 · Implementation rules

Validate the topic-specific payload and required scope before dispatch. Reject missing product context on routed work. Never infer a tenant-level hold from an incomplete product event. Use a new delivery attempt ID but preserve the original business event ID.

[43](43-API-Contracts-and-End-to-End-Testing.md) · [49 · Commercial Transaction Concurrency](49-Commercial-Transaction-Concurrency.md)

## Durable notices

Write the outbox in the same commit as attribution, scheduled activation, statement issue or correction. Deduplicate by transition ID and recipient grant. Recheck the destination before delivery. A revoked payer receives no queued statement. Log the decision without identity evidence or payment credentials.

## Trial reminder delivery

Resolve reminderOffsets against the exclusive trial end in the agreement timezone. Deduplicate by claim, expiry revision, offset and recipient. On approved extension cancel obsolete tasks and schedule only future reminders. Recheck active trial, recipient scope and delivery preference on send.
