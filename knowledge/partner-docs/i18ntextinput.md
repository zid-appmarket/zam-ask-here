---
# Synced from https://docs.zid.sa/i18ntextinput-19009658d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-i18ntextinput
title: "I18nTextInput"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/i18ntextinput-19009658d0
tags: [from-docs-site, partner-docs]
language: en
---

> I18nTextInput - Zid Docs
# I18nTextInput

Text in the store's languages. Send an object keyed by language code; the only keys accepted are `ar` and `en`, any other key is a validation error. A `null` value for a language is stored as an empty string. A plain string is also accepted and is then used for both languages.

###

```
` {
"ar" : "string" ,
"en" : "string"
} `
```
