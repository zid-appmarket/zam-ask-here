---
# Synced from https://docs.zid.sa/productwrite-19009870d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-productwrite
title: "ProductWrite"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/productwrite-19009870d0
tags: [from-docs-site, partner-docs]
language: en
---

> ProductWrite - Zid Docs
# ProductWrite

Body for creating or updating a product. Requires `Role: Manager`. On create, `name` and `price` are required; on partial update (PATCH) nothing is required. Unknown keys are ignored.

###

```
` {
"name" : {
"ar" : "string" ,
"en" : "string"
} ,
"price" : 0 ,
"sale_price" : null ,
"cost" : null ,
"sku" : null ,
"barcode" : null ,
"hs_code" : "string" ,
"slug" : null ,
"product_class" : "crowdfunding_project" ,
"short_description" : {
"ar" : "string" ,
"en" : "string"
} ,
"description" : {
"ar" : "string" ,
"en" : "string"
} ,
"display_order" : 0 ,
"is_draft" : false ,
"is_published" : true ,
"requires_shipping" : true ,
"is_taxable" : true ,
"structure" : "standalone" ,
"quantity" : 0 ,
"is_infinite" : false ,
"stocks" : [
{
"location" : "15f20760-76a7-41ee-b509-705d3ffd8eb5" ,
"available_quantity" : 0 ,
"is_infinite" : true
}
] ,
"weight" : {
"value" : 0 ,
"unit" : "kg"
} ,
"keywords" : [ ] ,
"seo" : {
"title" : {
"ar" : "string" ,
"en" : "string"
} ,
"description" : {
"ar" : "string" ,
"en" : "string"
}
} ,
"return_setting" : {
"is_returnable" : true ,
"window_days" : 1
} ,
"purchase_restrictions" : {
"min_quantity_per_cart" : 1 ,
"max_quantity_per_cart" : 1 ,
"availability_period_start" : "2019-08-24T14:15:22.123Z" ,
"availability_period_end" : "2019-08-24T14:15:22.123Z" ,
"sale_price_period_start" : "2019-08-24T14:15:22.123Z" ,
"sale_price_period_end" : "2019-08-24T14:15:22.123Z"
} ,
"meta" : null ,
"related_products_settings" : "AUTO_GENERATED" ,
"related_products_title" : {
"ar" : "string" ,
"en" : "string"
} ,
"brand_id" : null ,
"badge" : {
"body" : {
"ar" : "string" ,
"en" : "string"
}
} ,
"variants" : [
{
"id" : "497f6eca-6276-4993-bfeb-53cbbbba6f08" ,
"sku" : "string" ,
"price" : 0 ,
"sale_price" : null ,
"barcode" : "string" ,
"quantity" : 0 ,
"is_infinite" : true ,
"weight" : {
"value" : 0 ,
"unit" : "kg"
} ,
"is_published" : true ,
"is_deleted" : true ,
"attributes" : [
{ }
] ,
"stocks" : [
{
"location" : "15f20760-76a7-41ee-b509-705d3ffd8eb5" ,
"available_quantity" : 0 ,
"is_infinite" : true
}
]
}
] ,
"custom_user_input_fields" : [
{
"id" : "497f6eca-6276-4993-bfeb-53cbbbba6f08" ,
"type" : "TEXT" ,
"hint" : {
"ar" : "string" ,
"en" : "string"
} ,
"label" : {
"ar" : "string" ,
"en" : "string"
} ,
"display_order" : 0 ,
"is_required" : false ,
"is_published" : true ,
"price" : 0 ,
"formatted_price" : "string" ,
"configs" : {
"is_multiline" : true
} ,
"visibility_condition" : {
"id" : "497f6eca-6276-4993-bfeb-53cbbbba6f08" ,
"condition_field_type" : "custom_option_field" ,
"condition_field_id" : "c1da6dfd-2109-4076-954e-29e70d67a768" ,
"operator" : "=" ,
"value" : null
}
}
] ,
"custom_option_fields" : [
{
"id" : "497f6eca-6276-4993-bfeb-53cbbbba6f08" ,
"type" : "CHECKBOX" ,
"hint" : {
"ar" : "string" ,
"en" : "string"
} ,
"label" : {
"ar" : "string" ,
"en" : "string"
} ,
"min_choices" : 1 ,
"max_choices" : 100 ,
"is_required" : false ,
"can_choose_multiple_options" : true ,
"is_published" : true ,
"choices" : [
{ }
] ,
"display_order" : 0 ,
"visibility_condition" : {
"id" : "497f6eca-6276-4993-bfeb-53cbbbba6f08" ,
"condition_field_type" : "custom_option_field" ,
"condition_field_id" : "c1da6dfd-2109-4076-954e-29e70d67a768" ,
"operator" : "=" ,
"value" : null
}
}
] ,
"group_products" : [
{
"item_id" : "4d8cd62e-a579-4dae-af8c-3172f96f8f7c" ,
"item_quantity" : 1
}
]
} `
```
