---
# Synced from https://docs.zid.sa/merchantapiproductsattributesi18ntext-19009811d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-merchantapiproductsattributesi18ntext
title: "MerchantApiProductsAttributesI18nText"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/merchantapiproductsattributesi18ntext-19009811d0
tags: [from-docs-site, partner-docs]
language: en
---

> MerchantApiProductsAttributesI18nText - Zid Docs
# MerchantApiProductsAttributesI18nText

Translated text. With `Role: Manager` (and a token that can manage the store) it is an object keyed by language code, `ar` and/or `en`; a language with no text is left out, and a field with no text at all is `{"ar": "", "en": ""}`. Without `Role: Manager` it is a single string in the language of `Accept-Language`, or null when there is no text; `Accept-Language: all-languages` returns the object form instead.

###

```
` {
"ar" : "string" ,
"en" : "string"
} `
```
