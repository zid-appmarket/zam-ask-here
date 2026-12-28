---
# Synced from https://docs.zid.sa/refereereward-19009704d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-refereereward
title: "RefereeReward"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/refereereward-19009704d0
tags: [from-docs-site, partner-docs]
language: en
---

> RefereeReward - Zid Docs
# RefereeReward

Reward paid to the referred customer after their purchase. When `enabled` is true, `type`, `rate_type` and `rate` are required. Decimal fields are accepted as a number or a numeric string and returned as strings.

###

```
` {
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
} `
```
