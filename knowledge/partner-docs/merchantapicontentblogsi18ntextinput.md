---
# Synced from https://docs.zid.sa/merchantapicontentblogsi18ntextinput-19009670d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-merchantapicontentblogsi18ntextinput
title: "MerchantApiContentBlogsI18nTextInput"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/merchantapicontentblogsi18ntextinput-19009670d0
tags: [from-docs-site, partner-docs]
language: en
---

> MerchantApiContentBlogsI18nTextInput - Zid Docs
# MerchantApiContentBlogsI18nTextInput

Text per language: an object with the keys `ar` and/or `en`. Any other key is rejected with 400. A plain string is also accepted and is stored as the text of both languages. A `null` language value is stored as an empty string.

###

```
` {
"ar" : "string" ,
"en" : "string"
} `
```
