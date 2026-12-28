---
# Synced from https://docs.zid.sa/custominputfieldstorefront-19009917d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-custominputfieldstorefront
title: "CustomInputFieldStorefront"
product: theme_market
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/custominputfieldstorefront-19009917d0
tags: [from-docs-site, partner-docs]
language: en
---

> CustomInputFieldStorefront - Zid Docs
# CustomInputFieldStorefront

A custom input field as returned when the request is not a management request (no `Role: Manager`, or the token cannot manage the store).

###

```
` {
"id" : "497f6eca-6276-4993-bfeb-53cbbbba6f08" ,
"type" : "TEXT" ,
"hint" : null ,
"label" : null ,
"display_order" : 0 ,
"is_required" : true ,
"price" : 0 ,
"formatted_price" : "string" ,
"configs" : {
"is_multiline" : true
} ,
"visibility_condition" : {
"id" : "497f6eca-6276-4993-bfeb-53cbbbba6f08" ,
"condition_field_type" : "custom_option_field" ,
"condition_field_id" : "c1da6dfd-2109-4076-954e-29e70d67a768" ,
"operator" : "=" ,
"value" : null
}
} `
```
