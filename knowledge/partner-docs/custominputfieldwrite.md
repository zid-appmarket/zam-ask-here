---
# Synced from https://docs.zid.sa/custominputfieldwrite-19009915d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-custominputfieldwrite
title: "CustomInputFieldWrite"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/custominputfieldwrite-19009915d0
tags: [from-docs-site, partner-docs]
language: en
---

> CustomInputFieldWrite - Zid Docs
# CustomInputFieldWrite

Body of a custom input field for requests sent with `Role: Manager`. Without that header `price` and `is_published` are ignored.

###

```
` {
"type" : "TEXT" ,
"label" : {
"ar" : "string" ,
"en" : "string"
} ,
"hint" : {
"ar" : "string" ,
"en" : "string"
} ,
"display_order" : 0 ,
"is_required" : false ,
"is_published" : true ,
"price" : 0 ,
"configs" : {
"is_multiline" : true
}
} `
```
