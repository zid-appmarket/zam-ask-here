---
# Synced from https://docs.zid.sa/customoptionfieldwrite-19009918d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-customoptionfieldwrite
title: "CustomOptionFieldWrite"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/customoptionfieldwrite-19009918d0
tags: [from-docs-site, partner-docs]
language: en
---

> CustomOptionFieldWrite - Zid Docs
# CustomOptionFieldWrite

Body of a custom option field. It must be sent with `Role: Manager`: without that header `choices` and `is_published` are not read.

###

```
` {
"label" : {
"ar" : "string" ,
"en" : "string"
} ,
"hint" : {
"ar" : "string" ,
"en" : "string"
} ,
"min_choices" : 1 ,
"max_choices" : 100 ,
"can_choose_multiple_options" : true ,
"is_required" : false ,
"is_published" : true ,
"choices" : [
{
"id" : "string" ,
"ar" : "string" ,
"en" : "string" ,
"price" : null ,
"image_id" : "84c230fd-5520-4984-8119-37365b66fd80"
}
] ,
"display_order" : 0
} `
```
