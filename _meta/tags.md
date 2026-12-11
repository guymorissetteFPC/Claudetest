---
id: META-TAGS
title: Tag vocabulary
type: meta
tags: [type/meta]
updated: 2026-12-11
---

# Tag vocabulary

This is the controlled list. **Add a tag here before using it anywhere.**

Conventions:
- Lowercase kebab-case, singular, always nested under a facet (`process/order-to-cash`, never `#o2c`).
- Tags are for **browsing**. Values you sort or query (version, hours, dates, owner, client) go in **properties**.
- Never tag client names. Clients live in `30-engagements/<client>/` and the `client:` property.
- Relationships between notes are **links**, not tags.

## type/ — what kind of note (exactly one per note)
- `type/template` — reusable deliverable in `10-templates/`
- `type/note` — atomic note in `20-notes/`
- `type/engagement` — filled-in client copy in `30-engagements/`
- `type/moc` — Map of Content in `40-maps/`
- `type/reference` — notes on an outside source in `50-reference/`
- `type/meeting` — meeting or workshop notes
- `type/meta` — vault conventions in `_meta/`

## process/ — business process area
- `process/record-to-report`
- `process/design-to-build`
- `process/quality-mgmt`
- `process/procure-to-pay` (includes return to debit)
- `process/order-to-cash` (includes return to credit)
- `process/lead-to-quote`
- `process/call-to-resolution`
- `process/data-migration`
- `process/training`

## stage/ — implementation stage
- `stage/initiate`
- `stage/analyze`
- `stage/build`
- `stage/validate`
- `stage/convert`
- `stage/optimize`

## ns/ — NetSuite product area
- `ns/oneworld`
- `ns/suitesuccess`
- `ns/suitescript`
- `ns/suiteflow`
- `ns/suitecommerce`
- `ns/saved-search`
- `ns/arm` — Advanced Revenue Management
- `ns/wms`
- `ns/manufacturing` — work orders, routings, MRP
- `ns/integration`

## vendor/ — third-party products
- `vendor/avalara`
- `vendor/dima-1099`
- `vendor/shepherd-cmms`
- `vendor/cloud-extend`
- `vendor/squareworks`

## deliverable/ — deliverable kind
- `deliverable/sow`
- `deliverable/brd`
- `deliverable/design-doc`
- `deliverable/test-script`
- `deliverable/cutover-plan`
- `deliverable/training`
- `deliverable/status-report`

## Status
Status is a **property** (`status:`), not a tag. Allowed values: `draft`, `review`, `approved`, `deprecated`.
