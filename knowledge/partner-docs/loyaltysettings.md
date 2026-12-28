---
# Synced from https://docs.zid.sa/loyaltysettings-19009787d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-loyaltysettings
title: "LoyaltySettings"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/loyaltysettings-19009787d0
tags: [from-docs-site, partner-docs]
language: en
---

> LoyaltySettings - Zid Docs
# LoyaltySettings

The store's loyalty program configuration.

###

```
` {
"cashback_rules" : [
{
"id" : "497f6eca-6276-4993-bfeb-53cbbbba6f08" ,
"loyalty_provider" : "string" ,
"external_id" : "string" ,
"store_id" : "7fe87115-950c-4ae8-bd7e-970406bc9ac0" ,
"points_rewarded" : 0 ,
"amount_to_spend" : 0 ,
"available_to" : { } ,
"is_active" : true ,
"created_at" : "2019-08-24T14:15:22.123Z" ,
"updated_at" : "2019-08-24T14:15:22.123Z" ,
"deleted_at" : "2019-08-24T14:15:22.123Z"
}
] ,
"redemption_rules" : [
{
"id" : "497f6eca-6276-4993-bfeb-53cbbbba6f08" ,
"external_id" : "string" ,
"store_id" : "7fe87115-950c-4ae8-bd7e-970406bc9ac0" ,
"name" : "string" ,
"points_to_redeem" : 0 ,
"rule_type" : "percentage_discount_settings" ,
"reward" : {
"discount_value" : 0
} ,
"conditions" : { } ,
"is_active" : true ,
"created_at" : "2019-08-24T14:15:22.123Z" ,
"updated_at" : "2019-08-24T14:15:22.123Z" ,
"deleted_at" : "2019-08-24T14:15:22.123Z"
}
] ,
"expiration_peroid" : 0 ,
"redemption_sort_direction" : "asc" ,
"is_active" : true ,
"is_trial" : true ,
"end_trial" : true
} `
```
