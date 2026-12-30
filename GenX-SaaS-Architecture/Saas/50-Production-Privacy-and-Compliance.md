# 50 Production Privacy and Compliance

**GenxSolutions · Revision 9** · [Index](00-Architecture-Index.md) · [Previous](49-Commercial-Transaction-Concurrency.md) · [Next](51-Infrastructure-and-Deployment.md)

දත්ත ආරක්ෂණය සහ අනුකූලතාව

**Owner** · Privacy lead, assurance lead and each market owner

## Market activation manifest

This is an implementation template. Synthetic settings are suitable for the pilot. Real market and legal approvals remain unset. A missing decision blocks the affected production operation. Never substitute test retention values for an approved customer agreement.

```json
{"market":"SYNTHETIC","environment":"sandbox","dataClass":"fixture","primary":"local-test","replicas":["local-test"],"backup":"isolated-test","supplierIds":[],"exportHours":24,"diagnosticDays":14,"backupDays":35,"exitReviewDays":30,"productionApproved":false}
```

| Required production setting | Authority | Enforcement |
|---|---|---|
| Jurisdiction, controller and processor roles, processing purpose and applicable obligations | Market and privacy leads | Verify before collecting real identity or telemetry data |
| Product, data class, primary, replica, backup, recovery and support access regions | Operations and privacy | Reject placement, migration and failover outside approved locations |
| Suppliers, transfers, effective agreements and exit arrangements | Procurement | Suspend new supplier flows after expiry |
| Retention by store and trigger, legal hold authority, disposal evidence | Privacy and finance | Legal hold overrides normal disposal for named records only |
| Verified requester, case deadlines, escalation and notices | Privacy lead | Calculate deadlines from the approved rule. Alert before expiry |
| Incident recipients, severity, contractual and jurisdiction-specific timers | Incident commander and market reviewer | Start independent clocks. Preserve decision and delivery evidence |
| Approved control scope, evidence IDs, reviewers, release and expiry | Assurance lead | Never publish pending evidence or inherit another product’s claim |

Store a versioned manifest per environment, market, product and data class. Use draft, review, approved, effective and retired states. A new version cannot shorten a hold or move existing data without a reviewed migration. Record the exact manifest revision on provisioning, export, disposal and backup restore.

## Operational verification

Verify a privacy case using a separately verified identity even if normal product access has ended. Restrict exports to the verified company. Confirm correction and disposal across local stores, indexes, caches, suppliers and reinstated backups. Escalate unconfirmed supplier deletion. Remove unapproved assurance claims immediately on evidence expiry. Keep a restricted incident log with reviewer, affected scope, remediation and timing. Review after material changes and quarterly for the pilot.

## W3 · Former-member intake

1. Accept a rate-limited contact through a dedicated privacy channel. Issue a neutral receipt without confirming membership. Store the receipt time and opaque request reference. Start applicable market deadlines from the approved trigger, preserving the original receipt time.
2. A privacy officer independently validates identity and company relationship against authorized historical evidence. Record only verification reference, subject, company, requested right and permitted scope. Escalate uncertain matches without disclosure. A duplicate reference reopens the same tracking record.
3. The officer uses privacy.intake to create a scoped case and rights_claim with expiry and evidence. A reviewer uses privacy.review to record the decision, exclusions, holds, due date and notice. Export preparation uses export.prepare. No product session, billing grant or recovery credential is issued.
4. Reverify the recipient through the approved channel. Check subject, expiry, company and case status at delivery. Consume the retrieval claim atomically. Reject replay and issue a new claim only after re-verification. Record delivery, refusal or escalation and apply retention to evidence. Test a former member, an unrelated requester and an expired retrieval.

## Verification evidence

Use a verified principal link to compare owner and payer across realms. Store the verification reference and decision under the approved retention rule. An unverified match cannot authorize appointment. A privacy case cannot activate portal permissions.
