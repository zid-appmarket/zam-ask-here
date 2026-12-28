---
# Synced from https://docs.zid.sa/validationerrorbody-19009648d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-validationerrorbody
title: "ValidationErrorBody"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/validationerrorbody-19009648d0
tags: [from-docs-site, partner-docs]
language: en
---

> ValidationErrorBody - Zid Docs
# ValidationErrorBody

Envelope-1 validation failure.

###

```
` {
"status" : "validation_error" ,
"message" : {
"type" : "validation_errors" ,
"code" : "string" ,
"name" : "string" ,
"description" : "string" ,
"validations" : [
{
"field" : "string" ,
"errors" : [
"string"
]
}
]
}
} `
```
