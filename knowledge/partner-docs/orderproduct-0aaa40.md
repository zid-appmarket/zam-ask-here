---
# Synced from https://docs.zid.sa/orderproduct-19009750d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-orderproduct-0aaa40
title: "OrderProduct"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/orderproduct-19009750d0
tags: [from-docs-site, partner-docs]
language: en
---

> OrderProduct - Zid Docs
# OrderProduct

One product line of the order.

###

```
` {
"id" : "string" ,
"order_product_id" : 0 ,
"parent_id" : null ,
"parent_name" : null ,
"parent_sku" : null ,
"product_class" : null ,
"name" : null ,
"short_description" : {
"ar" : "string" ,
"en" : "string"
} ,
"sku" : null ,
"barcode" : null ,
"hs_code" : "string" ,
"added_via" : "string" ,
"custom_fields" : [
{ }
] ,
"quantity" : null ,
"weight" : {
"value" : 0 ,
"unit" : "kg"
} ,
"is_taxable" : true ,
"is_discounted" : true ,
"vouchers" : [
{
"id" : null ,
"product_id" : null ,
"status" : null ,
"order_id" : null ,
"serial_number" : null ,
"key" : null ,
"pin_code" : null ,
"expires_at" : "string" ,
"updated_at" : "string" ,
"created_at" : "string" ,
"expires_at_formatted" : "string"
}
] ,
"downloadables" : [
{
"download_url" : null ,
"download_limit" : null ,
"download_requests_count" : null ,
"expiration_period" : null ,
"is_external" : null ,
"display_name" : null
}
] ,
"downloadables_zipped" : null ,
"meta" : null ,
"is_external_product" : true ,
"discounts" : null ,
"net_price_with_additions" : null ,
"net_price_with_additions_string" : "string" ,
"price_with_additions" : 0 ,
"price_with_additions_string" : "string" ,
"net_price" : null ,
"net_price_string" : "string" ,
"net_sale_price" : null ,
"net_sale_price_string" : "string" ,
"net_additions_price" : null ,
"net_additions_price_string" : "string" ,
"gross_price" : null ,
"gross_price_string" : "string" ,
"gross_sale_price" : null ,
"gross_sale_price_string" : "string" ,
"price_before" : null ,
"price_before_string" : "string" ,
"total_before" : null ,
"total_before_string" : "string" ,
"gross_additions_price" : 0 ,
"gross_additions_price_string" : "string" ,
"discount_percentage" : 0 ,
"tax_percentage" : 0 ,
"tax_amount" : null ,
"tax_amount_string" : "string" ,
"tax_amount_string_per_item" : "string" ,
"discounted_tax_amount" : 0 ,
"discounted_tax_amount_string" : "string" ,
"discounted_tax_amount_string_per_item" : "string" ,
"price" : null ,
"price_string" : "string" ,
"additions_price" : 0 ,
"additions_price_string" : "string" ,
"total" : null ,
"total_string" : "string" ,
"discounted_total" : 0 ,
"discounted_total_string" : "string" ,
"images" : [
{
"id" : null ,
"origin" : null ,
"thumbs" : { }
}
] ,
"options" : [
null
] ,
"inventory_allocations" : null ,
"review_url" : "string" ,
"group_products" : [
{ }
] ,
"bundle_products" : { }
} `
```
