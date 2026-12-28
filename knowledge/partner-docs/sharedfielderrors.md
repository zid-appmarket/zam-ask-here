---
# Synced from https://docs.zid.sa/sharedfielderrors-19009652d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-sharedfielderrors
title: "SharedFieldErrors"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/sharedfielderrors-19009652d0
tags: [from-docs-site, partner-docs]
language: en
---

> SharedFieldErrors - Zid Docs
# SharedFieldErrors

Validation errors keyed by field. Each value is an array of messages. A field inside a nested object or list is addressed with a dotted path, such as `items.0.price`. Errors that concern the whole body are under `non_field_errors`.

###

```
` {
"non_field_errors" : [
"string"
] ,
"property1" : [
"string"
] ,
"property2" : [
"string"
]
} `
```
