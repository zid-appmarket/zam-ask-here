---
# Synced from https://docs.zid.sa/cashbackrule-19009715d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-cashbackrule
title: "CashbackRule"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/cashbackrule-19009715d0
tags: [from-docs-site, partner-docs]
language: en
---

> CashbackRule - Zid Docs
# CashbackRule

A cashback rule. Amounts are in the store's currency and are returned as decimal strings.

###

```
` {
"id" : "497f6eca-6276-4993-bfeb-53cbbbba6f08" ,
"store_id" : 0 ,
"name" : "string" ,
"minimum_order_amount" : "string" ,
"cashback_amount" : "string" ,
"cashback_percentage" : "string" ,
"max_cashback_amount" : "string" ,
"expiry_days" : 0 ,
"sale_channels" : [
"catalog"
] ,
"starts_at" : "2019-08-24T14:15:22.123Z" ,
"ends_at" : "2019-08-24T14:15:22.123Z" ,
"is_active" : true ,
"apply_to" : "all" ,
"apply_to_array" : [
"string"
] ,
"exclude_on_sale_products" : true ,
"application_method" : "automatic" ,
"codes" : [
{
"code" : "string" ,
"coupon_id" : "string"
}
] ,
"uses_total" : 0 ,
"uses_customer" : 0 ,
"free_shipping" : true ,
"created_at" : "2019-08-24T14:15:22.123Z" ,
"updated_at" : "2019-08-24T14:15:22.123Z" ,
"cashback_type" : "percentage" ,
"status" : "active"
} `
```
