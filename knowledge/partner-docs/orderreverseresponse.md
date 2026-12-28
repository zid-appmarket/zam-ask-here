---
# Synced from https://docs.zid.sa/orderreverseresponse-19009803d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-orderreverseresponse
title: "OrderReverseResponse"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/orderreverseresponse-19009803d0
tags: [from-docs-site, partner-docs]
language: en
---

> OrderReverseResponse - Zid Docs
# OrderReverseResponse

Envelope-1 response carrying one return.

###

```
` {
"status" : "object" ,
"order_reverse" : {
"id" : "string" ,
"store_id" : null ,
"order_id" : null ,
"is_partial" : null ,
"consignee_name" : null ,
"consignee_mobile" : null ,
"consignee_city" : { } ,
"consignee_address_1" : null ,
"consignee_address_2" : null ,
"inventory_address_id" : null ,
"inventory_location_id" : null ,
"inventory" : { } ,
"reason" : null ,
"shipping_method" : null ,
"waybill" : null ,
"products" : [
{
"id" : "string" ,
"order_reverse_id" : null ,
"order_product_id" : null ,
"product_uuid" : null ,
"quantity" : null ,
"reversed_quantity" : null ,
"received_quantity" : null ,
"not_received_quantity" : null ,
"damaged_quantity" : null ,
"product" : { } ,
"product_class" : null ,
"order_product" : { } ,
"created_at" : "string" ,
"updated_at" : "string"
}
] ,
"reverse_total" : 0 ,
"refund_total" : 0 ,
"refund" : {
"id" : "string" ,
"amount" : "string" ,
"payment_method" : null ,
"reference" : null ,
"notes" : null ,
"receipt_link" : "string" ,
"created_at" : null ,
"updated_at" : null
} ,
"available_refund_payment_methods" : [
{
"name" : "string" ,
"code" : "zidpay"
}
] ,
"shipment_status" : "string"
} ,
"message" : {
"type" : "object" ,
"code" : "string" ,
"name" : "string" ,
"description" : "string"
}
} `
```
