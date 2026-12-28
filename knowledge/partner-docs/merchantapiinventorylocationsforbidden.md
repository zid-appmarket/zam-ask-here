---
# Synced from https://docs.zid.sa/merchantapiinventorylocationsforbidden-19009758d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-merchantapiinventorylocationsforbidden
title: "MerchantApiInventoryLocationsForbidden"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/merchantapiinventorylocationsforbidden-19009758d0
tags: [from-docs-site, partner-docs]
language: en
---

> MerchantApiInventoryLocationsForbidden - Zid Docs
# MerchantApiInventoryLocationsForbidden

HTTP 403. Either the token is missing, invalid, expired or revoked, its user has no access to the store, or `Store-Id` is not an integer (the body is then an HTML page, not JSON); or the request was resolved but not as a manager, for example a customer token or `Store-Id` alone; or the store is a demo store and the request would change data (generic JSON body). Rely on the status code.

###

```
` null `
```
