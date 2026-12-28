---
# Synced from https://docs.zid.sa/file-19009839d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-file
title: "file"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/file-19009839d0
tags: [from-docs-site, partner-docs]
language: en
---

> file - Zid Docs
# file

Either the storage key of a file uploaded with the upload URL endpoint (the `key` form field returned there), or an external link. A value that contains the text `product-downloadables` is treated as a storage key and must exist in storage. Any other value is treated as an external link, must be a valid URL (`http`, `https`, `ftp` or `ftps`), and is saved with `is_external` set to true.

###

```
` "string" `
```
