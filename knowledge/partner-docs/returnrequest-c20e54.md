---
# Synced from https://docs.zid.sa/returnrequest-19031580d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-returnrequest-c20e54
title: "ReturnRequest"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/returnrequest-19031580d0
tags: [from-docs-site, partner-docs]
language: en
---

> ReturnRequest - Zid Docs
# ReturnRequest

A return request in full.

###

```
` {
"id" : 0 ,
"order_id" : 0 ,
"status" : {
"code" : "pending_approval" ,
"name" : "string"
} ,
"total" : 0 ,
"total_string" : "string" ,
"products_count" : 0 ,
"created_at" : "2019-08-24T14:15:22.123Z" ,
"updated_at" : "2019-08-24T14:15:22.123Z" ,
"address_id" : 0 ,
"address" : {
"country_id" : 0 ,
"city_id" : 0 ,
"city_name" : "string" ,
"city_names" : {
"property1" : "string" ,
"property2" : "string"
} ,
"address_1" : "string" ,
"address_2" : "string"
} ,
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
"payment_link_url" : "string" ,
"created_at" : "2019-08-24T14:15:22.123Z"
} ,
"shipment" : {
"courier" : {
"name" : "string" ,
"logo" : "string"
} ,
"tracking_number" : "string" ,
"tracking_url" : "string" ,
"status" : {
"code" : "string" ,
"name" : "string"
}
} ,
"products" : [
{
"id" : 0 ,
"order_product_id" : 0 ,
"name" : "string" ,
"product_image" : {
"thumbnail" : "string" ,
"small" : "string" ,
"medium" : "string" ,
"large" : "string" ,
"fullSize" : "string"
} ,
"quantity" : 0 ,
"unit_price" : 0 ,
"unit_price_string" : "string" ,
"reason_id" : "e93b00b6-69c5-47ba-b0e6-cff780f2f878" ,
"reason_text" : "string" ,
"decision" : {
"code" : "pending" ,
"name" : "string"
} ,
"merchant_note" : "string" ,
"received_quantity" : 0 ,
"not_received_quantity" : 0 ,
"damaged_quantity" : 0 ,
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
