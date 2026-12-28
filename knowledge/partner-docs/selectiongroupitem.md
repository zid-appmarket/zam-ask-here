---
# Synced from https://docs.zid.sa/selectiongroupitem-19009912d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-selectiongroupitem
title: "SelectionGroupItem"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/selectiongroupitem-19009912d0
tags: [from-docs-site, partner-docs]
language: en
---

> SelectionGroupItem - Zid Docs
# SelectionGroupItem

A product offered in a selection group. The shape depends on whether variants were selected for it: `options`, `quantity` and `is_infinite` are present only when the item has no selected variants. Storefront requests get a slightly different shape: no `selected_variant_ids`, `options` is always present, `variants` holds only the selected variants, and each variant also has `attributes`.

###

```
` {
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
} `
```
