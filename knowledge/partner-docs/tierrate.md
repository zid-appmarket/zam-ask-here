---
# Synced from https://docs.zid.sa/tierrate-19009926d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-tierrate
title: "TierRate"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/tierrate-19009926d0
tags: [from-docs-site, partner-docs]
language: en
---

> TierRate - Zid Docs
# TierRate

The price rule of a tier, as stored. Fields that do not apply to the tier's `pricing_type` are null. Tiers saved before a field existed may lack that key.

###

```
` {
"cost" : "string" ,
"cod_cost" : "string" ,
"base_weight" : 0 ,
"base_weight_cost" : "string" ,
"additional_weight" : 0 ,
"additional_weight_cost" : "string" ,
"additional_distance_cost" : "string" ,
"base_distance_km" : 0 ,
"base_cost" : "string" ,
"additional_distance_km" : 0 ,
"cost_string" : "string" ,
"base_weight_cost_string" : "string"
} `
```
