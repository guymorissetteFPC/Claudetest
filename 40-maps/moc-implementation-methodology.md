---
id: MOC-METHODOLOGY
title: Implementation methodology
type: moc
created: 2026-12-11
tags: [type/moc]
---

# Implementation methodology

Stages used in the [[NetSuite_ERP_Implementation_SOW_Template|implementation SOW]]. Link atomic notes under each stage as you write them.

## Initiate
## Analyze
## Build
## Validate
## Convert
## Optimize

## Notes by stage

```dataview
TABLE type, tags
FROM #stage/initiate OR #stage/analyze OR #stage/build OR #stage/validate OR #stage/convert OR #stage/optimize
WHERE type != "moc"
SORT file.name ASC
```
