---
# Synced from https://docs.zid.sa/order-19031521d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-order-b82bcc
title: "Order"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/order-19031521d0
tags: [from-docs-site, partner-docs]
language: en
---

> Order - Zid Docs
# Order

An order. The fields below are the ones the API defines; the object can carry more fields that Zid adds, which can change without notice. Rely only on the fields listed here. An order never includes the shopper's IP address.

###

```
` {
"id" : 0 ,
"code" : "string" ,
"invoice_number" : 0 ,
"store_id" : 0 ,
"store_name" : "string" ,
"store_url" : "string" ,
"order_url" : "string" ,
"order_status" : {
"code" : "new" ,
"name" : "string"
} ,
"payment_status" : "string" ,
"currency_code" : "string" ,
"order_total" : "string" ,
"order_total_string" : "string" ,
"transaction_amount" : null ,
"transaction_amount_string" : "string" ,
"issue_date" : "string" ,
"created_at" : "2019-08-24T14:15:22.123Z" ,
"updated_at" : "2019-08-24T14:15:22.123Z" ,
"source" : "string" ,
"source_code" : "string" ,
"customer" : {
"id" : 0 ,
"name" : "string" ,
"email" : "string" ,
"mobile" : "string" ,
"verified" : true ,
"note" : "string" ,
"type" : "string"
} ,
"is_guest_customer" : true ,
"has_different_consignee" : true ,
"consignee" : {
"name" : "string" ,
"mobile" : "string" ,
"email" : "string"
} ,
"is_gift_order" : true ,
"is_referral_order" : true ,
"is_on_demand" : true ,
"requires_shipping" : true ,
"should_merchant_set_shipping_method" : true ,
"shipping_method_code" : "string" ,
"shipping" : {
"method" : {
"id" : 0 ,
"name" : "string" ,
"code" : "string" ,
"estimated_delivery_time" : "string" ,
"icon" : "string" ,
"is_system_option" : true ,
"tracking" : {
"number" : "string" ,
"status" : "string" ,
"url" : "string"
}
} ,
"address" : {
"formatted_address" : "string" ,
"street" : "string" ,
"district" : "string" ,
"short_address" : "string" ,
"city" : {
"id" : 0 ,
"name" : "string"
} ,
"country" : {
"id" : 0 ,
"name" : "string"
}
}
} ,
"payment" : {
"method" : {
"name" : "string" ,
"code" : "string" ,
"type" : "string" ,
"transaction_status" : "string" ,
"transaction_status_name" : "string"
} ,
"invoice" : [
{ }
]
} ,
"cod_confirmed" : true ,
"sadad_bill" : {
"bill_number" : "string" ,
"biller_name" : "string" ,
"biller_category" : "string" ,
"amount" : 0 ,
"currency" : "string" ,
"amount_string" : "string" ,
"issued_at" : "2019-08-24T14:15:22.123Z" ,
"expires_at" : "2019-08-24T14:15:22.123Z" ,
"paid_at" : "2019-08-24T14:15:22.123Z" ,
"cancellation_requested_at" : "2019-08-24T14:15:22.123Z" ,
"status" : "pending" ,
"status_name" : "string"
} ,
"products" : [
{
"id" : "string" ,
"order_product_id" : 0 ,
"parent_id" : "string" ,
"name" : "string" ,
"sku" : "string" ,
"quantity" : 0 ,
"price" : "string" ,
"total" : "string" ,
"total_string" : "string" ,
"is_discounted" : true ,
"is_taxable" : true ,
"product_class" : "string" ,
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
"custom_fields" : [
{ }
]
}
] ,
"can_request_return" : true ,
"return_request" : {
"id" : 0 ,
"status" : {
"code" : "pending_approval" ,
"name" : "string"
} ,
"products_count" : 0 ,
"created_at" : "2019-08-24T14:15:22.123Z"
}
} `
```
