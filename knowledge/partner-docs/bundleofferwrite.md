---
# Synced from https://docs.zid.sa/bundleofferwrite-19009761d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-bundleofferwrite
title: "BundleOfferWrite"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/bundleofferwrite-19009761d0
tags: [from-docs-site, partner-docs]
language: en
---

> BundleOfferWrite - Zid Docs
# BundleOfferWrite

Body fields shared by create and update.

###

```
` {
"code" : "string" ,
"name" : {
"property1" : "string" ,
"property2" : "string"
} ,
"description" : {
"property1" : "string" ,
"property2" : "string"
} ,
"uses_total" : 0 ,
"uses_customer" : 0 ,
"uses_cart" : 1 ,
"conditions_criteria" : "all" ,
"enabled" : true ,
"start_date" : "2019-08-24" ,
"end_date" : "2019-08-24" ,
"conditions" : [
{
"field" : "string" ,
"operator" : "string" ,
"value" : 1 ,
"applies_to" : "product" ,
"product_ids" : [
"string"
] ,
"category_ids" : [
null
] ,
"exclude_on_sale_products" : null
}
] ,
"actions" : [
{
"field" : "string" ,
"type" : "percentage" ,
"value" : null ,
"products_quantity" : 1 ,
"applies_to" : "product" ,
"product_ids" : [
"string"
] ,
"category_ids" : [
null
] ,
"free_item_selection_strategy" : "lowest" ,
"exclude_on_sale_products" : null
}
] ,
"auto_adding" : true ,
"category_id" : null
} `
```
