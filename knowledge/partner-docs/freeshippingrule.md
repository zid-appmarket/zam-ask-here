---
# Synced from https://docs.zid.sa/freeshippingrule-19031527d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-freeshippingrule
title: "FreeShippingRule"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/freeshippingrule-19031527d0
tags: [from-docs-site, partner-docs]
language: en
---

> FreeShippingRule - Zid Docs
# FreeShippingRule

Progress towards the store's free-shipping rule, worked out from `discount_rules`. `code` is `null` when the store has no free-shipping rule.

###

```
` {
"code" : "string" ,
"subtotal_condition" : {
"min" : 0 ,
"max" : 0 ,
"min_string" : "string" ,
"max_string" : "string" ,
"products_subtotal" : 0 ,
"cart_total" : 0 ,
"products_subtotal_percentage_from_min" : 0 ,
"remaining" : 0 ,
"status" : "applied"
} ,
"shipping_cities_condition" : [
null
]
} `
```
