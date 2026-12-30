# 22 User License Management

පරිශීලක බලපත්‍ර ඉතිහාසය

[Index](00-Architecture-Index.md) · [Previous](21-Product-Data-Isolation-Architecture.md) · [Next](23-Billing-Engine-Architecture.md)

**Revision 9 · Proposed design** · Owner — Identity lead · Related chapters — [03](03-SaaS-Company-Onboarding-Architecture.md), [04](04-SaaS-Subscription-Entitlements-Architecture.md), [18](18-Monthly-User-Billing-and-Addons.md), [34](34-Usage-Metering-Engine-Architecture.md)

Use a stable tenant person ID across invitation, directory synchronization and rehire. Treat email as mutable contact data. Store source directory and external ID mappings. Route ambiguous matches to review. Never merge people solely on a name or email match.

## Assignment ledger

Record assignment ID, tenant, person, product, seat type, effective start and end, recorded time, actor and request ID. Keep eligibility history even when a login changes. Enforce one active base assignment per person and product. Count optional modules separately.

- Bulk import validates duplicates, eligibility and plan capacity before committing. Show row errors and retry only rejected rows with stable IDs.
- Schedule activation after acceptance. Convert any valid seat reservation or secure new capacity atomically with activation. Neither a pending invitation nor accepted setup consumes a paid day. If capacity cannot be acquired at activation, report a capacity conflict and create no assignment or billable day.
- On departure revoke access immediately. A transfer between companies closes the old grant and requires independent onboarding in the new company. A rehire needs a fresh grant.
- Reassign an available seat in one transaction. Under person-day billing a handoff between two people on the same date can bill two person-days. Preview this cost and allow a next-day start. An annual seat transfer within committed capacity adds no annual unit.

## Reconciliation

Deduplicate monthly charges by tenant, product, person and local date. Inactivity prompts a review and never silently cancels a license. A reviewed identity merge or late change affecting a posted period creates an adjustment proposal.

## Capacity versus charges

Use simultaneous intervals for seat ceilings and eligible distinct person-days for monthly volume tiers. A 49-seat handoff can create 50 people for one day. Show the new cost before accepting. Annual reassignment never increases committed quantity by itself. A change to person aliases after posting requires a linked correction.

Related implementation chapters — [18](18-Monthly-User-Billing-and-Addons.md), [40 · Database ERD and Data Dictionary](40-Database-ERD-and-Data-Dictionary.md), [42 · Billing Calculation and Payment States](42-Billing-Calculation-and-Payment-States.md)

## Revision 9 · Implementation rules

Bind capacity holds to the stable tenant and product identity, invitation and expiry. Two offers cannot reserve the same final capacity. Granting a company service or accepting a portal invitation never consumes a seat.

[45 · Identity and Session Architecture](45-Identity-and-Session-Architecture.md) · [49 · Commercial Transaction Concurrency](49-Commercial-Transaction-Concurrency.md)

## Acceptance checks

| ID | Exercise | Expected evidence |
|---|---|---|
| V22A | Remove and reinvite a person via two channels on one day | One eligible base person-day for that product |
| V22B | Two imports compete for the last seat | One succeeds, the other reports capacity and retry creates no duplicate |

## Membership removal

Close the assignment once, recompute the eligible person-day under chapter 18 and advance the affected grant revision. Send the revised grant through ENTITLE. Replaying removal cannot charge a second day or restore a former session. A new invitation follows normal acceptance checks.

## Initial roles and assignments

Initial role acceptance grants setup authority only. Reserve capacity separately if agreed and consume it once on actual product activation. Owner and administrator identities require explicit assignments to incur monthly charges. A payer role never consumes a seat.
