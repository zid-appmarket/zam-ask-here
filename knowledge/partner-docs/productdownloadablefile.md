---
# Synced from https://docs.zid.sa/productdownloadablefile-19009838d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-productdownloadablefile
title: "ProductDownloadableFile"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/productdownloadablefile-19009838d0
tags: [from-docs-site, partner-docs]
language: en
---

> ProductDownloadableFile - Zid Docs
# ProductDownloadableFile

The file behind a product downloadable. For an external link only `url` is present. For a file uploaded to Zid storage, `key`, `url` and `meta` are present.

###

```
` {
"url" : "string" ,
"key" : "string" ,
"meta" : {
"content_length" : 0 ,
"content_type" : "string" ,
"content_encoding" : "string"
}
} `
```
