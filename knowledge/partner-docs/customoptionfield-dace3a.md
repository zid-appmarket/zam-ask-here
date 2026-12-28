---
# Synced from https://docs.zid.sa/customoptionfield-19009883d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-customoptionfield-dace3a
title: "CustomOptionField"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/customoptionfield-19009883d0
tags: [from-docs-site, partner-docs]
language: en
---

> CustomOptionField - Zid Docs
# CustomOptionField

A choice field the customer selects from when buying the product (management shape).

###

```
` {
"id" : "497f6eca-6276-4993-bfeb-53cbbbba6f08" ,
"type" : "CHECKBOX" ,
"hint" : {
"ar" : "string" ,
"en" : "string"
} ,
"label" : {
"ar" : "string" ,
"en" : "string"
} ,
"min_choices" : 1 ,
"max_choices" : 100 ,
"is_required" : false ,
"can_choose_multiple_options" : true ,
"is_published" : true ,
"choices" : [
{ }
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
