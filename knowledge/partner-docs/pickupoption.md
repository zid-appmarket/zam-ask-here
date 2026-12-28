---
# Synced from https://docs.zid.sa/pickupoption-19009928d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-pickupoption
title: "PickupOption"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/pickupoption-19009928d0
tags: [from-docs-site, partner-docs]
language: en
---

> PickupOption - Zid Docs
# PickupOption

One pickup option, in the shape shared with the store's other shipping options.

###

```
` {
"shipping_method_id" : 0 ,
"courier_id" : 0 ,
"type" : "pickup" ,
"driver_code" : "pickup" ,
"is_fulfillment_courier" : true ,
"name" : {
"ar" : "string" ,
"en" : "string"
} ,
"logo" : "string" ,
"delivery_cost" : {
"type" : "single_amount" ,
"text" : {
"ar" : "string" ,
"en" : "string"
} ,
"single_amount" : {
"amount" : 0 ,
"currency_code" : "string"
} ,
"range" : {
"start_value" : { } ,
"end_value" : { }
}
} ,
"is_customization_enabled" : true ,
"pickup_city_name" : {
"ar" : "string" ,
"en" : "string"
} ,
"pickup_option_street" : "string" ,
"pickup_option_is_cod_enabled" : true ,
"status" : "not_activated" ,
"cities_counts" : {
"cod" : 0 ,
"delivery" : 0 ,
"pickup" : 0
} ,
"courier_features" : [
"string"
] ,
"featured_label" : "string" ,
"description" : "string" ,
"created_by" : "string"
} `
```
