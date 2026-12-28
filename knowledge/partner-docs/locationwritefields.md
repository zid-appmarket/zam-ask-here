---
# Synced from https://docs.zid.sa/locationwritefields-19009753d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-locationwritefields
title: "LocationWriteFields"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/locationwritefields-19009753d0
tags: [from-docs-site, partner-docs]
language: en
---

> LocationWriteFields - Zid Docs
# LocationWriteFields

Fields accepted when creating or updating a location. Which of them are required depends on the request; each page states it.

###

```
` {
"name" : "string" ,
"city" : 0 ,
"type" : "PHYSICAL" ,
"coordinates" : {
"latitude" : 0 ,
"longitude" : 0
} ,
"full_address" : "string" ,
"short_address" : "string" ,
"district" : "string" ,
"street" : "string" ,
"fulfillment_priority" : 1 ,
"is_default" : true ,
"is_private" : true ,
"is_enabled" : true ,
"channels" : [
"string"
] ,
"meta" : {
"property1" : "string" ,
"property2" : "string"
}
} `
```
