---
# Synced from https://docs.zid.sa/referralprogram-19009706d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-referralprogram
title: "ReferralProgram"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/referralprogram-19009706d0
tags: [from-docs-site, partner-docs]
language: en
---

> ReferralProgram - Zid Docs
# ReferralProgram

The store's referral program. A store has at most one.

###

```
` {
"id" : "497f6eca-6276-4993-bfeb-53cbbbba6f08" ,
"store_id" : 0 ,
"is_active" : true ,
"referrer_reward" : {
"enabled" : true ,
"type" : "loyalty_points" ,
"rate_type" : "percentage" ,
"rate" : "string" ,
"max_amount" : "string" ,
"max_total" : 1 ,
"max_per_referee" : 1 ,
"points_config" : {
"mode" : "inherit" ,
"points_rewarded" : 1 ,
"amount_to_spend" : "string"
}
} ,
"referee_reward" : {
"enabled" : false ,
"type" : "loyalty_points" ,
"rate_type" : "percentage" ,
"rate" : "string" ,
"max_amount" : "string" ,
"points_config" : {
"mode" : "inherit" ,
"points_rewarded" : 1 ,
"amount_to_spend" : "string"
}
} ,
"referee_discount" : {
"enabled" : false ,
"rate_type" : "percentage" ,
"rate" : "string" ,
"max_amount" : "string"
} ,
"min_order_value" : "string" ,
"first_order_only" : true ,
"reward_expiry_days" : 0 ,
"cooling_period_days" : 0 ,
"release_policy" : "created" ,
"code_redemption_methods" : [
"link"
] ,
"code_prefix" : "string" ,
"code_format_pattern" : "string" ,
"activated_at" : "2019-08-24T14:15:22.123Z" ,
"deactivated_at" : "2019-08-24T14:15:22.123Z" ,
"created_at" : "2019-08-24T14:15:22.123Z" ,
"updated_at" : "2019-08-24T14:15:22.123Z"
} `
```
