---
# Synced from https://docs.zid.sa/customoptionfield-19031561d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-customoptionfield-fd9110
title: "CustomOptionField"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/customoptionfield-19031561d0
tags: [from-docs-site, partner-docs]
language: en
---

> CustomOptionField - Zid Docs
# CustomOptionField

A list of extra choices (checkboxes or a dropdown) that may add to the price.

###

```
` {
"id" : "string" ,
"type" : "CHECKBOX" ,
"hint" : "string" ,
"label" : "string" ,
"display_order" : 0 ,
"min_choices" : 0 ,
"max_choices" : 0 ,
"is_required" : true ,
"can_choose_multiple_options" : true ,
"choices" : [
{
"id" : "string" ,
"name" : "string" ,
"image_url" : "string" ,
"price" : 0 ,
"formatted_price" : "string"
}
]
} `
```
