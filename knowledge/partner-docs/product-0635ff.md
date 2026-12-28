---
# Synced from https://docs.zid.sa/product-19009884d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-product-0635ff
title: "Product"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/product-19009884d0
tags: [from-docs-site, partner-docs]
language: en
---

> Product - Zid Docs
# Product

A product in full, as returned to management requests (`Role: Manager`) by retrieve, create and update.

###

```
` {
"id" : "497f6eca-6276-4993-bfeb-53cbbbba6f08" ,
"product_class" : "crowdfunding_project" ,
"sku" : "string" ,
"barcode" : "string" ,
"hs_code" : "string" ,
"parent_id" : "1c6ca187-e61f-4301-8dcb-0e9749e89eef" ,
"name" : {
"ar" : "string" ,
"en" : "string"
} ,
"slug" : "string" ,
"price" : 0 ,
"short_description" : {
"ar" : "string" ,
"en" : "string"
} ,
"sale_price" : 0 ,
"formatted_price" : "string" ,
"formatted_sale_price" : "string" ,
"currency" : "string" ,
"currency_symbol" : "string" ,
"attributes" : [
{
"id" : "497f6eca-6276-4993-bfeb-53cbbbba6f08" ,
"slug" : "string" ,
"name" : "string" ,
"name_ar" : "string" ,
"value" : null ,
"type" : "default" ,
"type_value" : null ,
"product_id" : "string" ,
"attribute_image_id" : "string" ,
"display_order" : 0 ,
"attribute_id" : "string" ,
"attribute_display_order" : 0 ,
"use_as_filter" : true
}
] ,
"categories" : [
{
"id" : "string" ,
"name" : null ,
"slug" : null ,
"description" : null ,
"cover_image" : null ,
"image" : null ,
"display_order" : 0 ,
"meta" : null
}
] ,
"brand" : {
"id" : null ,
"name" : null ,
"display_name" : {
"ar" : "string" ,
"en" : "string"
} ,
"slug" : "string" ,
"logo" : "string" ,
"url" : "string"
} ,
"display_order" : 0 ,
"has_options" : true ,
"has_fields" : true ,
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
"videos" : [
{
"id" : "497f6eca-6276-4993-bfeb-53cbbbba6f08" ,
"link" : "string" ,
"provider" : "youtube" ,
"display_order" : 0 ,
"alt_text" : null ,
"i18n_alt_text" : {
"ar" : "string" ,
"en" : "string"
} ,
"image" : { }
}
] ,
"is_draft" : true ,
"quantity" : 0 ,
"is_infinite" : true ,
"html_url" : "string" ,
"weight" : {
"value" : 0 ,
"unit" : "kg"
} ,
"keywords" : [
"string"
] ,
"requires_shipping" : true ,
"is_taxable" : true ,
"structure" : "standalone" ,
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
"rating" : {
"average" : 0 ,
"total_count" : 0 ,
"1_ratings" : {
"percentage" : 0 ,
"count" : 0
} ,
"2_ratings" : {
"percentage" : 0 ,
"count" : 0
} ,
"3_ratings" : {
"percentage" : 0 ,
"count" : 0
} ,
"4_ratings" : {
"percentage" : 0 ,
"count" : 0
} ,
"5_ratings" : {
"percentage" : 0 ,
"count" : 0
}
} ,
"store_id" : 0 ,
"purchase_restrictions" : {
"min_quantity_per_cart" : 1 ,
"max_quantity_per_cart" : 1 ,
"availability_period_start" : "2019-08-24T14:15:22.123Z" ,
"availability_period_end" : "2019-08-24T14:15:22.123Z" ,
"sale_price_period_start" : "2019-08-24T14:15:22.123Z" ,
"sale_price_period_end" : "2019-08-24T14:15:22.123Z"
} ,
"metafields" : null ,
"meta" : null ,
"related_products_settings" : "AUTO_GENERATED" ,
"related_products_title" : {
"ar" : "string" ,
"en" : "string"
} ,
"badge" : {
"body" : {
"ar" : "string" ,
"en" : "string"
} ,
"icon" : "string"
} ,
"created_at" : "2019-08-24T14:15:22.123Z" ,
"updated_at" : "2019-08-24T14:15:22.123Z" ,
"cost" : 0 ,
"is_published" : true ,
"waiting_customers_count" : 0 ,
"is_low_stock" : true ,
"group_products" : [
{
"id" : "497f6eca-6276-4993-bfeb-53cbbbba6f08" ,
"item" : null ,
"origin_product_id" : "string" ,
"item_id" : "string" ,
"item_quantity" : 0 ,
"in_stock" : true
}
] ,
"preorder_campaign" : {
"id" : null ,
"name" : null ,
"start_date" : null ,
"end_date" : null ,
"stock_behavior" : null ,
"cart_rule" : null ,
"order_status_code" : null ,
"badge_text" : null ,
"release_note" : null ,
"show_countdown" : null
} ,
"stocks" : [
{
"id" : "497f6eca-6276-4993-bfeb-53cbbbba6f08" ,
"location" : {
"id" : "497f6eca-6276-4993-bfeb-53cbbbba6f08" ,
"name" : null ,
"type" : "PHYSICAL" ,
"full_address" : null
} ,
"available_quantity" : 0 ,
"is_infinite" : true
}
] ,
"sold_products_count" : null ,
"deleted" : "2019-08-24T14:15:22.123Z" ,
"vouchers_count" : 0 ,
"description" : {
"ar" : "string" ,
"en" : "string"
} ,
"variants" : [
{ }
] ,
"default_variant_id" : "81ef1e66-b885-4067-9cc1-558eb6fe1d60" ,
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
"related_products" : [
{ }
] ,
"next_product" : null ,
"previous_product" : null ,
"return_setting" : {
"is_returnable" : true ,
"window_days" : 1
}
} `
```
