---
# Synced from https://docs.zid.sa/returnrequest-19009800d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-returnrequest-ca01cc
title: "ReturnRequest"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/returnrequest-19009800d0
tags: [from-docs-site, partner-docs]
language: en
---

> ReturnRequest - Zid Docs
# ReturnRequest

A return request with its products, pickup address, fee, fee payment and return shipment.

###

```
` {
"id" : 0 ,
"order_id" : 0 ,
"status" : {
"code" : "pending_approval" ,
"name" : "string"
} ,
"customer" : {
"id" : 0 ,
"name" : null ,
"mobile" : null ,
"email" : null
} ,
"total" : 0 ,
"total_string" : "string" ,
"products_count" : 0 ,
"created_at" : "2019-08-24T14:15:22.123Z" ,
"updated_at" : "2019-08-24T14:15:22.123Z" ,
"address_id" : 0 ,
"address" : {
"city_id" : null ,
"country_id" : null ,
"address_1" : null ,
"address_2" : null ,
"short_address" : null ,
"lat" : null ,
"lng" : null ,
"meta" : null ,
"city_names" : null ,
"city_name" : null
} ,
"order_reverse_id" : "string" ,
"fee" : {
"amount" : 0 ,
"amount_string" : "string"
} ,
"payment" : {
"amount" : 0 ,
"amount_string" : "string" ,
"paid_amount" : 0 ,
"paid_amount_string" : "string" ,
"status" : {
"code" : "pending" ,
"name" : "string"
} ,
"reference" : "string" ,
"payment_link_url" : null ,
"created_at" : "2019-08-24T14:15:22.123Z"
} ,
"shipment" : {
"courier" : {
"name" : null ,
"logo" : null
} ,
"tracking_number" : null ,
"tracking_url" : null ,
"status" : {
"code" : "string" ,
"name" : "string"
}
} ,
"products" : [
{
"id" : 0 ,
"order_product_id" : 0 ,
"name" : null ,
"product_image" : null ,
"sku" : null ,
"quantity" : 0 ,
"unit_price" : 0 ,
"unit_price_string" : "string" ,
"reason_id" : "string" ,
"reason_text" : "string" ,
"decision" : {
"code" : "pending" ,
"name" : "string"
} ,
"merchant_note" : "string" ,
"received_quantity" : null ,
"not_received_quantity" : null ,
"damaged_quantity" : null ,
"images" : [
{
"path" : "string" ,
"url" : "string"
}
]
}
]
} `
```
