---
# Synced from https://docs.zid.sa/referrerreward-19009700d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-referrerreward
title: "ReferrerReward"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/referrerreward-19009700d0
tags: [from-docs-site, partner-docs]
language: en
---

> ReferrerReward - Zid Docs
# ReferrerReward

Reward for the customer who refers. When `enabled` is true, `type`, `rate_type` and `rate` are required. Decimal fields are accepted as a number or a numeric string and returned as strings.

###

```
` {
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
} `
```
