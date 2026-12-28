---
# Synced from https://docs.zid.sa/merchantapiproductscategoriescategory-19009827d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-merchantapiproductscategoriescategory
title: "MerchantApiProductsCategoriesCategory"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/merchantapiproductscategoriescategory-19009827d0
tags: [from-docs-site, partner-docs]
language: en
---

> MerchantApiProductsCategoriesCategory - Zid Docs
# MerchantApiProductsCategoriesCategory

A single category, as returned when you view, create or update a category or change its products. Entries inside `sub_categories` use the same object in a shorter form: `description` is null, `metafields` is empty, and `cover_image` and `image_full` are absent.

###

```
` {
"id" : 0 ,
"name" : "string" ,
"uuid" : "string" ,
"slug" : "string" ,
"SEO_category_title" : "string" ,
"SEO_category_description" : "string" ,
"url" : "string" ,
"image" : "string" ,
"image_full_size" : "string" ,
"img_alt_text" : "string" ,
"parent_id" : 0 ,
"is_published" : true ,
"names" : {
"property1" : "string" ,
"property2" : "string"
} ,
"i18n_SEO_category_title" : {
"property1" : "string" ,
"property2" : "string"
} ,
"i18n_SEO_category_description" : {
"property1" : "string" ,
"property2" : "string"
} ,
"i18n_img_alt_text" : {
"property1" : "string" ,
"property2" : "string"
} ,
"description" : {
"property1" : "string" ,
"property2" : "string"
} ,
"products_count" : 0 ,
"sub_categories" : [
{
"id" : 0 ,
"name" : "string" ,
"uuid" : "string" ,
"slug" : "string" ,
"SEO_category_title" : "string" ,
"SEO_category_description" : "string" ,
"url" : "string" ,
"image" : "string" ,
"image_full_size" : "string" ,
"img_alt_text" : "string" ,
"parent_id" : 0 ,
"is_published" : true ,
"names" : {
"property1" : "string" ,
"property2" : "string"
} ,
"i18n_SEO_category_title" : {
"property1" : "string" ,
"property2" : "string"
} ,
"i18n_SEO_category_description" : {
"property1" : "string" ,
"property2" : "string"
} ,
"i18n_img_alt_text" : {
"property1" : "string" ,
"property2" : "string"
} ,
"description" : {
"property1" : "string" ,
"property2" : "string"
} ,
"products_count" : 0 ,
"sub_categories" : [ ] ,
"flat_name" : "string" ,
"metafields" : [
{
"id" : "string" ,
"name" : { } ,
"slug" : "string" ,
"data_type" : "text" ,
"display_order" : 0 ,
"structure_definition" : { } ,
"value" : null
}
] ,
"cover_image" : "string" ,
"image_full" : "string"
}
] ,
"flat_name" : "string" ,
"metafields" : [
{
"id" : "string" ,
"name" : { } ,
"slug" : "string" ,
"data_type" : "text" ,
"display_order" : 0 ,
"structure_definition" : { } ,
"value" : null
}
] ,
"cover_image" : "string" ,
"image_full" : "string"
} `
```
