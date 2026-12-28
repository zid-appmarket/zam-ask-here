---
# Synced from https://docs.zid.sa/ordermarketingsource-19009738d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-ordermarketingsource
title: "OrderMarketingSource"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/ordermarketingsource-19009738d0
tags: [from-docs-site, partner-docs]
language: en
---

> OrderMarketingSource - Zid Docs
# OrderMarketingSource

Marketing attribution of the order. In list items (simple payload) it is null when the order has no referrer record and carries only the first group of keys. On the full order it also carries the second group; when there is no referrer record but the order has an IP it is `{ip}` only, and null when there is neither.

###

```
` {
"utm_id" : null ,
"utm_source" : null ,
"utm_medium" : null ,
"utm_campaign" : null ,
"utm_term" : null ,
"utm_content" : null ,
"referer" : null ,
"referer_code" : null ,
"platform" : null ,
"ip" : null ,
"ip_country" : null ,
"click_ids" : { } ,
"visitor_id" : null ,
"device_type" : null ,
"browser" : null ,
"os" : null ,
"ip_continent" : null ,
"ip_city" : null ,
"ip_region" : null ,
"ip_timezone" : null ,
"click_timeline" : {
"first_touch" : {
"network" : "string" ,
"param" : "string" ,
"value" : "string" ,
"first_seen_at" : "string" ,
"last_seen_at" : "string"
} ,
"last_touch" : {
"network" : "string" ,
"param" : "string" ,
"value" : "string" ,
"first_seen_at" : "string" ,
"last_seen_at" : "string"
} ,
"touches" : [
{
"network" : "string" ,
"param" : "string" ,
"value" : "string" ,
"first_seen_at" : "string" ,
"last_seen_at" : "string"
}
]
}
} `
```
