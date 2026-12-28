---
# Synced from https://docs.zid.sa/bulkadjustmentresult-19009720d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-bulkadjustmentresult
title: "BulkAdjustmentResult"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/bulkadjustmentresult-19009720d0
tags: [from-docs-site, partner-docs]
language: en
---

> BulkAdjustmentResult - Zid Docs
# BulkAdjustmentResult

Per-customer outcome of a bulk credit or debit.

###

```
` {
"succeeded" : [
{
"customer_id" : 0 ,
"transaction_id" : "string" ,
"error" : "string"
}
] ,
"failed" : [
{
"customer_id" : 0 ,
"transaction_id" : "string" ,
"error" : "string"
}
] ,
"total" : 0 ,
"succeeded_count" : 0 ,
"failed_count" : 0
} `
```
