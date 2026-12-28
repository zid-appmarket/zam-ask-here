---
# Synced from https://docs.zid.sa/abandonedcartdetails-19009794d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-abandonedcartdetails
title: "AbandonedCartDetails"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/abandonedcartdetails-19009794d0
tags: [from-docs-site, partner-docs]
language: en
---

> AbandonedCartDetails - Zid Docs
# AbandonedCartDetails

An abandoned cart as returned by the view endpoint.

###

```
` {
"id" : "497f6eca-6276-4993-bfeb-53cbbbba6f08" ,
"url" : "string" ,
"store_id" : "7fe87115-950c-4ae8-bd7e-970406bc9ac0" ,
"store_name" : "string" ,
"store_logo" : null ,
"store_url" : "string" ,
"products_count" : 0 ,
"products" : [
{
"id" : null ,
"product_id" : "string" ,
"product_url" : "string" ,
"sku" : "string" ,
"name" : "string" ,
"custom_field" : [
{ }
] ,
"price" : 0 ,
"price_string" : "string" ,
"additions_price" : 0 ,
"additions_price_string" : "string" ,
"quantity" : 0 ,
"total" : 0 ,
"total_string" : "string" ,
"images" : [
{
"id" : null ,
"origin" : null ,
"thumbs" : null
}
]
}
] ,
"city" : {
"id" : 0 ,
"national_id" : null ,
"name" : "string" ,
"priority" : 0 ,
"country_id" : 0 ,
"country_name" : "string" ,
"country_code" : "string" ,
"ar_name" : "string" ,
"en_name" : "string" ,
"parent_id" : 0 ,
"region_id" : null
} ,
"order_id" : 0 ,
"history" : [
{
"uuid" : "095be615-a8ad-4c33-8e9c-c7612fbf6c9f" ,
"abandoned_cart_id" : "fcf4e118-bae9-47c4-b284-c17b04b434a9" ,
"type" : "string" ,
"channel" : "whatsapp" ,
"created_at" : "string" ,
"updated_at" : "string"
}
] ,
"phase" : "new" ,
"customer_id" : 0 ,
"customer_name" : "string" ,
"customer_email" : "string" ,
"customer_mobile" : "string" ,
"reminders_count" : 0 ,
"last_reminder_at" : "string" ,
"last_reminder_channel" : "whatsapp" ,
"cart_total" : 0 ,
"cart_total_string" : "string" ,
"whatsapp_message" : null ,
"created_at" : "string" ,
"updated_at" : "string" ,
"source" : "api" ,
"is_guest_cart" : true
} `
```
