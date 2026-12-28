---
# Synced from https://docs.zid.sa/couponwrite-19009768d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-couponwrite
title: "CouponWrite"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/couponwrite-19009768d0
tags: [from-docs-site, partner-docs]
language: en
---

> CouponWrite - Zid Docs
# CouponWrite

Body of Create Coupon and Update Coupon. Defaults below are what Create stores when a field is omitted. Update replaces the whole coupon: an omitted field is reset to the same default instead of keeping its stored value, except where a field says otherwise.

###

```
` {
"name" : "string" ,
"code" : "string" ,
"applying_method" : "CODE" ,
"discount_type" : "f" ,
"discount" : 0 ,
"maximum_discount_value" : 0 ,
"free_shipping" : false ,
"free_cod" : false ,
"total" : 0 ,
"max_total" : 0 ,
"max_weight" : 0 ,
"date_start" : "string" ,
"date_end" : "string" ,
"uses_total" : 0 ,
"uses_customer" : 0 ,
"status" : false ,
"is_mazeed_active" : false ,
"is_pos_active" : false ,
"is_shown_in_pos" : false ,
"is_mobile_app_active" : false ,
"apply_to" : "all" ,
"apply_to_array" : [
null
] ,
"conditions" : [
{
"field" : "customer_location" ,
"operator" : "in" ,
"action" : "INCLUDE" ,
"value" : null
}
] ,
"conditions_criteria" : "all" ,
"discount_strategy" : "standard" ,
"progressive_config" : {
"basis" : "quantity" ,
"tiers" : [
{
"threshold" : "string" ,
"value" : "string" ,
"maximum_discount_value" : "string"
}
]
}
} `
```
