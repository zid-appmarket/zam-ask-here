---
# Synced from https://docs.zid.sa/forbiddengenericbody-19009656d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-forbiddengenericbody
title: "ForbiddenGenericBody"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/forbiddengenericbody-19009656d0
tags: [from-docs-site, partner-docs]
language: en
---

> ForbiddenGenericBody - Zid Docs
# ForbiddenGenericBody

Generic refusal. On these endpoints it means one of: the merchant user behind the token lacks the dashboard permission the endpoint needs; the app's token does not include the scope the endpoint needs; or the store is a demo store and the request would change data. The body does not say which.

###

```
` {
"detail" : "string"
} `
```
