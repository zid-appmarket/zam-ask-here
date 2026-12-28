---
# Synced from https://docs.zid.sa/bundleoffer-19031545d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-bundleoffer-926588
title: "BundleOffer"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/bundleoffer-19031545d0
tags: [from-docs-site, partner-docs]
language: en
---

> BundleOffer - Zid Docs
# BundleOffer

A bundle offer (buy these, get a discount).

###

```
` {
"id" : "string" ,
"name" : "string" ,
"description" : "string" ,
"code" : "string" ,
"conditions" : [
{ }
] ,
"actions" : [
{ }
] ,
"conditions_criteria" : "string" ,
"bundle_mode" : "standard" ,
"start_date" : "string" ,
"end_date" : "string" ,
"set_price" : null ,
"set_price_string" : "string" ,
"products_quantity" : 0 ,
"products" : {
"results" : [
{
"id" : "string" ,
"product_class" : "string" ,
"sku" : "string" ,
"barcode" : "string" ,
"name" : "string" ,
"slug" : "string" ,
"price" : 0 ,
"sale_price" : 0 ,
"formatted_price" : "string" ,
"formatted_sale_price" : "string" ,
"currency" : "string" ,
"currency_symbol" : "string" ,
"display_order" : 0 ,
"images" : [
{
"id" : "string" ,
"image" : {
"full_size" : "string" ,
"large" : "string" ,
"medium" : "string" ,
"small" : "string" ,
"thumbnail" : "string"
} ,
"alt_text" : "string" ,
"display_order" : 0
}
] ,
"structure" : "standalone" ,
"created_at" : "2019-08-24T14:15:22.123Z" ,
"updated_at" : "2019-08-24T14:15:22.123Z" ,
"quantity" : 0 ,
"is_infinite" : true ,
"badge" : null ,
"shipping_badges" : [
{
"badge_type" : "quick_delivery" ,
"text" : "string" ,
"description" : "string"
}
] ,
"is_taxable" : true ,
"brand" : {
"id" : "497f6eca-6276-4993-bfeb-53cbbbba6f08" ,
"name" : "string" ,
"display_name" : "string" ,
"slug" : "string" ,
"logo" : "string" ,
"url" : "string" ,
"products_count" : 0 ,
"description" : "string" ,
"seo" : {
"title" : "string" ,
"description" : "string" ,
"hide_from_search_engines" : true
}
} ,
"brand_name" : "string" ,
"has_options" : true ,
"discount_percentage" : 0 ,
"in_stock" : true ,
"effective_price" : 0 ,
"main_image" : {
"id" : "string" ,
"image" : {
"full_size" : "string" ,
"large" : "string" ,
"medium" : "string" ,
"small" : "string" ,
"thumbnail" : "string"
} ,
"alt_text" : "string" ,
"display_order" : 0
} ,
"parent_id" : "string" ,
"short_description" : "string" ,
"description" : "string" ,
"attributes" : [
{
"id" : "string" ,
"attribute_id" : "string" ,
"slug" : "string" ,
"name" : "string" ,
"value" : "string" ,
"type" : "string" ,
"display_order" : 0
}
] ,
"options" : [
{
"id" : "string" ,
"name" : "string" ,
"slug" : "string" ,
"choices" : [
"string"
] ,
"choices_metadata" : {
"property1" : {
"id" : "string" ,
"value" : null ,
"type" : "string" ,
"type_value" : "string"
} ,
"property2" : {
"id" : "string" ,
"value" : null ,
"type" : "string" ,
"type_value" : "string"
}
}
}
] ,
"variants" : [
null
] ,
"default_variant_id" : "81ef1e66-b885-4067-9cc1-558eb6fe1d60" ,
"selected_variant" : null ,
"categories" : [
{
"id" : 0 ,
"name" : "string" ,
"slug" : "string" ,
"description" : "string" ,
"url" : "string" ,
"image" : "string" ,
"image_full_size" : "string" ,
"img_alt_text" : "string" ,
"cover_image" : "string" ,
"products_count" : 0 ,
"seo" : {
"title" : "string" ,
"description" : "string" ,
"hide_from_search_engines" : true
} ,
"parent_id" : 0 ,
"parent_category" : { } ,
"sub_categories" : [
{ }
] ,
"is_published" : true ,
"metafields" : [
{
"id" : "string" ,
"name" : { } ,
"slug" : "string" ,
"data_type" : "string" ,
"display_order" : 0 ,
"value" : null
}
]
}
] ,
"has_fields" : true ,
"custom_user_input_fields" : [
{
"id" : "string" ,
"type" : "TEXT" ,
"hint" : "string" ,
"label" : "string" ,
"display_order" : 0 ,
"is_required" : true ,
"price" : 0 ,
"formatted_price" : "string" ,
"configs" : { }
}
] ,
"custom_option_fields" : [
{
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
}
] ,
"custom_input_fields" : [
{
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
}
] ,
"videos" : [
{
"id" : "string" ,
"link" : "string" ,
"provider" : "string" ,
"display_order" : 0 ,
"alt_text" : "string" ,
"image" : {
"full_size" : "string" ,
"large" : "string" ,
"medium" : "string" ,
"small" : "string" ,
"thumbnail" : "string"
}
}
] ,
"media" : [
{
"id" : "string" ,
"image" : {
"full_size" : "string" ,
"large" : "string" ,
"medium" : "string" ,
"small" : "string" ,
"thumbnail" : "string"
} ,
"alt_text" : "string" ,
"display_order" : 0
}
] ,
"html_url" : "string" ,
"weight" : {
"value" : 0 ,
"unit" : "string"
} ,
"keywords" : [
"string"
] ,
"requires_shipping" : true ,
"seo" : {
"title" : "string" ,
"description" : "string" ,
"hide_from_search_engines" : true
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
"purchase_restrictions" : {
"min_quantity_per_cart" : 0 ,
"max_quantity_per_cart" : 0 ,
"availability_period_start" : "2019-08-24T14:15:22.123Z" ,
"availability_period_end" : "2019-08-24T14:15:22.123Z" ,
"sale_price_period_start" : "2019-08-24T14:15:22.123Z" ,
"sale_price_period_end" : "2019-08-24T14:15:22.123Z"
} ,
"metafields" : [
{
"id" : "string" ,
"name" : { } ,
"slug" : "string" ,
"data_type" : "string" ,
"display_order" : 0 ,
"value" : null
}
] ,
"meta" : { } ,
"related_products_settings" : "string" ,
"related_products_title" : "string" ,
"related_products" : [
null
] ,
"group_products" : [
{
"id" : "string" ,
"origin_product_id" : "string" ,
"item_id" : "string" ,
"item_quantity" : 0 ,
"in_stock" : true
}
] ,
"stocks" : [
{
"id" : "string" ,
"location" : {
"id" : "string" ,
"name" : "string" ,
"type" : "string" ,
"full_address" : "string"
} ,
"available_quantity" : 0 ,
"is_infinite" : true ,
"is_available" : true
}
] ,
"sold_products_count" : 0 ,
"preorder_campaign" : {
"id" : "string" ,
"name" : "string" ,
"start_date" : "string" ,
"end_date" : "string" ,
"release_note" : "string" ,
"show_countdown" : true ,
"slot" : {
"id" : "string" ,
"available" : 0 ,
"is_unlimited" : true
} ,
"stock_behavior" : "IN_STOCK_ONLY"
} ,
"effective_preorder_campaign" : {
"id" : "string" ,
"name" : "string" ,
"start_date" : "string" ,
"end_date" : "string" ,
"release_note" : "string" ,
"show_countdown" : true ,
"slot" : {
"id" : "string" ,
"available" : 0 ,
"is_unlimited" : true
} ,
"stock_behavior" : "IN_STOCK_ONLY"
} ,
"preorder_slot" : {
"id" : "string" ,
"available" : 0 ,
"is_unlimited" : true
} ,
"preorder_slots_exhausted" : true ,
"preorder_slots_available" : true ,
"preorder_stock_behavior" : "IN_STOCK_ONLY" ,
"can_be_preordered" : true ,
"additions_price" : 0 ,
"formatted_additions_price" : "string"
}
] ,
"count" : 0 ,
"page" : 0 ,
"page_size" : 0 ,
"pages_count" : 0 ,
"filters" : {
"attributes" : [
{
"name" : "string" ,
"slug" : "string" ,
"display_order" : 0 ,
"is_enabled" : true ,
"data" : [
{
"id" : "string" ,
"value" : "string" ,
"type" : "string" ,
"type_value" : "string" ,
"count" : 0
}
]
}
]
}
}
} `
```
