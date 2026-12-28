---
# Synced from https://docs.zid.sa/customoptionfieldstorefront-19009920d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-customoptionfieldstorefront
title: "CustomOptionFieldStorefront"
product: theme_market
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/customoptionfieldstorefront-19009920d0
tags: [from-docs-site, partner-docs]
language: en
---

> CustomOptionFieldStorefront - Zid Docs
# CustomOptionFieldStorefront

A custom option field as returned when the request is not a management request (no `Role: Manager`, or the token cannot manage the store).

###

```
` {
"id" : "497f6eca-6276-4993-bfeb-53cbbbba6f08" ,
"type" : "CHECKBOX" ,
"hint" : null ,
"label" : null ,
"min_choices" : 0 ,
"max_choices" : 0 ,
"is_required" : true ,
"can_choose_multiple_options" : true ,
"choices" : [
{
"name" : null ,
"price" : 0 ,
"formatted_price" : "string"
}
] ,
"display_order" : 0 ,
"visibility_condition" : {
"id" : "497f6eca-6276-4993-bfeb-53cbbbba6f08" ,
"condition_field_type" : "custom_option_field" ,
"condition_field_id" : "c1da6dfd-2109-4076-954e-29e70d67a768" ,
"operator" : "=" ,
"value" : null
}
} `
```
