---
id: META-SCHEMA
title: Front matter schema
type: meta
tags: [type/meta]
updated: 2026-12-11
---

# Front matter schema

## Every note

| Property | Required | Format | Notes |
|---|---|---|---|
| `id` | yes | see ID rules below | Never changes, even if the file is renamed |
| `title` | yes | text | |
| `type` | yes | `template` · `note` · `engagement` · `moc` · `reference` · `meeting` · `meta` | Matches the `type/` tag |
| `tags` | yes | list from [[tags]] | No `#` in YAML |
| `created` | yes | `YYYY-MM-DD` | |
| `updated` | no | `YYYY-MM-DD` | |
| `aliases` | no | list | Other names the note can be linked by |
| `related` | no | list of `"[[links]]"` | Links must be quoted in YAML |

## Templates (`type: template`)

| Property | Required | Notes |
|---|---|---|
| `deliverable` | yes | Matches the `deliverable/` tag |
| `version` | yes | Semantic version: major = structure change, minor = new section or clause, patch = wording |
| `status` | yes | `draft` · `review` · `approved` · `deprecated` |
| `owner` | yes | Who maintains it |
| `review_cycle` | no | e.g. `6m`, `12m` |
| `applies_to` | no | `edition`, `methodology`, `phases` |
| `placeholders` | yes | Every `[PLACEHOLDER]` in the body, in UPPER_SNAKE_CASE. Used to check a client copy has none left. |

## Engagement copies (`type: engagement`)

| Property | Required | Notes |
|---|---|---|
| `client` | yes | Kebab-case folder name under `30-engagements/` |
| `template` | yes | `"[[TPL-…]]"` the copy was made from |
| `template_version` | yes | Version of the template at the time of copying |
| `status` | yes | |
| `phase` | no | e.g. `[pilot, phase-1]` |

## Atomic notes (`type: note`)

| Property | Required | Notes |
|---|---|---|
| `source` | no | `"[[ref-…]]"` or a URL |
| `est_hours` | no | For scope items reused in SOWs |

## ID rules

- Templates: `TPL-<DELIVERABLE>-NNN`, e.g. `TPL-SOW-001`, `TPL-BRD-001`
- Engagements: `ENG-<CLIENT>-<DELIVERABLE>`, e.g. `ENG-ACME-SOW`
- MOCs: `MOC-<TOPIC>`
- Atomic notes, references and meetings: timestamp `YYYYMMDDHHmm`

## Useful Dataview queries

Templates due for review, oldest first:

```dataview
TABLE version, status, updated
FROM #type/template
WHERE status != "deprecated"
SORT updated ASC
```

Engagement copies made from an older template version:

```dataview
TABLE template, template_version, status
FROM #type/engagement
SORT client ASC
```
