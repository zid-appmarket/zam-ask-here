---
# Synced from https://docs.zid.sa/cart-19031535d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-cart-1b313e
title: "Cart"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/cart-19031535d0
tags: [from-docs-site, partner-docs]
language: en
---

> Cart - Zid Docs
# Cart

The shopper's cart. Other fields can appear besides the ones listed; rely only on these.

###

```
` {
"id" : "string" ,
"session_id" : "string" ,
"is_reserved" : true ,
"created_at" : "2019-08-24T14:15:22.123Z" ,
"currency" : {
"cart_currency" : {
"id" : 0 ,
"name" : "string" ,
"code" : "string" ,
"symbol" : "string" ,
"country" : {
"id" : 0 ,
"name" : "string" ,
"code" : "string"
}
} ,
"cart_store_currency" : {
"id" : 0 ,
"name" : "string" ,
"code" : "string" ,
"symbol" : "string" ,
"country" : {
"id" : 0 ,
"name" : "string" ,
"code" : "string"
}
}
} ,
"products" : [
{
"id" : null ,
"product_id" : "string" ,
"parent_id" : "string" ,
"parent_name" : "string" ,
"product_class" : "string" ,
"sku" : "string" ,
"name" : "string" ,
"url" : "string" ,
"images" : [
{
"id" : "string" ,
"origin" : "string" ,
"thumbs" : {
"property1" : "string" ,
"property2" : "string"
}
}
] ,
"quantity" : 0 ,
"custom_fields" : [
{
"name" : "string" ,
"label" : "string" ,
"type" : "TEXT" ,
"value" : null ,
"formatted_value" : "string"
}
] ,
"sub_items" : [
{
"product_name" : "string" ,
"quantity" : 0
}
] ,
"is_published" : true ,
"is_taxable" : true ,
"is_discounted" : true ,
"price" : 0 ,
"price_string" : "string" ,
"total" : 0 ,
"total_string" : "string" ,
"price_before" : 0 ,
"price_before_string" : "string" ,
"total_before" : 0 ,
"total_before_string" : "string" ,
"additions_price" : 0 ,
"net_price" : 0 ,
"gross_price" : 0 ,
"tax_percentage" : 0 ,
"tax_amount" : 0 ,
"tax_amount_string" : "string" ,
"is_product_price_updated" : true ,
"is_original_product_available" : true ,
"original_product_quantity" : 0 ,
"is_requested_quantity_enough" : true ,
"is_original_quantity_finished" : true ,
"error_message" : "string"
}
] ,
"products_count" : 0 ,
"products_weight" : 0 ,
"products_subtotal" : 0 ,
"requires_shipping" : true ,
"totals" : [
{
"code" : "string" ,
"title" : "string" ,
"value" : 0 ,
"value_string" : "string"
}
] ,
"total" : {
"code" : "string" ,
"title" : "string" ,
"value" : 0 ,
"value_string" : "string"
} ,
"total_value" : 0 ,
"coupon" : {
"id" : null ,
"code" : "string" ,
"name" : "string" ,
"type" : "string" ,
"coupon_type" : "merchant" ,
"discount" : 0 ,
"discount_string" : "string" ,
"discount_amount" : 0 ,
"discount_amount_string" : "string" ,
"free_shipping" : true ,
"free_cod" : true ,
"date_start" : "string" ,
"date_end" : "string"
} ,
"compliment_coupon" : {
"id" : null ,
"code" : "string" ,
"name" : "string" ,
"type" : "string" ,
"coupon_type" : "merchant" ,
"discount" : 0 ,
"discount_string" : "string" ,
"discount_amount" : 0 ,
"discount_amount_string" : "string" ,
"free_shipping" : true ,
"free_cod" : true ,
"date_start" : "string" ,
"date_end" : "string"
} ,
"coupon_error_message" : "string" ,
"discount_rules" : [
{
"id" : null ,
"name" : "string" ,
"description" : "string" ,
"code" : "string" ,
"conditions" : [
{
"field" : "string" ,
"operator" : "string" ,
"value" : null ,
"product_ids" : [
"string"
]
}
] ,
"actions" : [
{
"type" : "string" ,
"field" : "string" ,
"value" : null ,
"product_ids" : [
"string"
] ,
"products_quantity" : 0
}
] ,
"conditions_criteria" : "all" ,
"enabled" : true ,
"start_date" : "2019-08-24T14:15:22.123Z" ,
"end_date" : "2019-08-24T14:15:22.123Z"
}
] ,
"bundle_offers" : [
{
"id" : null ,
"name" : "string" ,
"description" : "string" ,
"bundle_mode" : "string" ,
"usage_count" : 0 ,
"discount_total" : 0 ,
"discount_total_string" : "string"
}
] ,
"has_bundle_offer" : true ,
"free_shipping_rule" : {
"code" : "string" ,
"subtotal_condition" : {
"min" : 0 ,
"max" : 0 ,
"min_string" : "string" ,
"max_string" : "string" ,
"products_subtotal" : 0 ,
"cart_total" : 0 ,
"products_subtotal_percentage_from_min" : 0 ,
"remaining" : 0 ,
"status" : "applied"
} ,
"shipping_cities_condition" : [
null
]
} ,
"checkout_restrictions" : {
"maximum_allowed_subtotal" : 0 ,
"minimum_required_subtotal" : 0
} ,
"gift_card_details" : {
"sender_name" : "string" ,
"receiver_name" : "string" ,
"gift_message" : "string" ,
"media_link" : "string" ,
"card_design" : "string" ,
"card_product_id" : "string"
} ,
"loyalty_applied_redemption_method" : { }
} `
```
