---
# Synced from https://docs.zid.sa/managerreview-19009903d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-managerreview
title: "ManagerReview"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/managerreview-19009903d0
tags: [from-docs-site, partner-docs]
language: en
---

> ManagerReview - Zid Docs
# ManagerReview

A product review as returned to the merchant.

###

```
` {
"id" : "string" ,
"customer" : {
"id" : 0 ,
"name" : "string"
} ,
"product" : {
"id" : "string" ,
"name" : "string" ,
"bought_this_item" : true ,
"image" : {
"fullSize" : "string" ,
"thumbnail" : "string" ,
"small" : "string" ,
"medium" : "string" ,
"large" : "string"
}
} ,
"status" : "pending" ,
"is_anonymous" : true ,
"rating" : 0 ,
"comment" : "string" ,
"edit_requested" : true ,
"original_snapshot" : {
"comment" : "string" ,
"rating" : 0 ,
"images" : [
"string"
] ,
"previous_status" : "pending"
} ,
"reply" : {
"id" : "string" ,
"text" : "string" ,
"images" : [
{
"path" : "string" ,
"key" : "string"
}
] ,
"created_at" : "string" ,
"updated_at" : "string"
} ,
"images" : [
{
"path" : "string" ,
"key" : "string"
}
] ,
"created_at" : "string" ,
"updated_at" : "string"
} `
```
