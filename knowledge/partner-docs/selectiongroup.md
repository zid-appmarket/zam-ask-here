---
# Synced from https://docs.zid.sa/selectiongroup-19009911d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-selectiongroup
title: "SelectionGroup"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/selectiongroup-19009911d0
tags: [from-docs-site, partner-docs]
language: en
---

> SelectionGroup - Zid Docs
# SelectionGroup

One selection group of a dynamic bundle: a set of products the customer chooses from, and how many must be chosen.

###

```
` {
"selection_group_id" : "124cf184-9435-4324-bea6-79e73430cf97" ,
"name" : {
"ar" : "string" ,
"en" : "string"
} ,
"required_selection_count" : 0 ,
"allow_duplicate_items" : true ,
"items" : [
{
"item_id" : "4d8cd62e-a579-4dae-af8c-3172f96f8f7c" ,
"name" : {
"ar" : "string" ,
"en" : "string"
} ,
"formatted_price" : "string" ,
"formatted_sale_price" : "string" ,
"options" : [
{
"id" : "string" ,
"name" : "string" ,
"name_i18n" : {
"ar" : "string" ,
"en" : "string"
} ,
"slug" : "string" ,
"choices" : [
"string"
] ,
"choices_metadata" : {
"property1" : {
"id" : null ,
"value" : null ,
"type" : "string" ,
"type_value" : null
} ,
"property2" : {
"id" : null ,
"value" : null ,
"type" : "string" ,
"type_value" : null
}
}
}
] ,
"images" : [
{
"id" : "497f6eca-6276-4993-bfeb-53cbbbba6f08" ,
"image" : {
"full_size" : "string" ,
"thumbnail" : "string" ,
"small" : "string" ,
"medium" : "string" ,
"large" : "string"
} ,
"alt_text" : "string" ,
"i18n_alt_text" : {
"ar" : "string" ,
"en" : "string"
} ,
"display_order" : 0
}
] ,
"quantity" : 0 ,
"is_infinite" : true ,
"variants" : [
{
"item_id" : "4d8cd62e-a579-4dae-af8c-3172f96f8f7c" ,
"name" : {
"ar" : "string" ,
"en" : "string"
} ,
"formatted_price" : "string" ,
"formatted_sale_price" : "string" ,
"quantity" : 0 ,
"is_infinite" : true
}
] ,
"selected_variant_ids" : [
"497f6eca-6276-4993-bfeb-53cbbbba6f08"
]
}
]
} `
```
