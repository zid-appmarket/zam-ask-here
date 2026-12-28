---
# Synced from https://docs.zid.sa/notificationsettingsinput-19009793d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-notificationsettingsinput
title: "NotificationSettingsInput"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/notificationsettingsinput-19009793d0
tags: [from-docs-site, partner-docs]
language: en
---

> NotificationSettingsInput - Zid Docs
# NotificationSettingsInput

A reminder definition. It is used for this request only; it is not saved.

###

```
` {
"type" : "abandoned_cart_notifications" ,
"id" : "497f6eca-6276-4993-bfeb-53cbbbba6f08" ,
"title" : "string" ,
"settings" : {
"support_multilanguage" : true ,
"email" : {
"is_active" : null ,
"content" : [
{
"lang" : "string" ,
"subject" : "string" ,
"message" : "string"
}
]
} ,
"sms" : {
"is_active" : true ,
"content" : [
{
"lang" : "string" ,
"message" : "string"
}
]
} ,
"whatsapp" : {
"is_active" : true ,
"content" : [
{
"lang" : "string" ,
"message" : "string"
}
]
} ,
"extra_data" : {
"type" : "manually" ,
"save_as_draft" : true ,
"discount" : {
"coupon_id" : 0 ,
"code" : "string" ,
"discount_type" : "string" ,
"discount" : 0 ,
"free_shipping" : true
} ,
"trigger" : {
"cartTotal" : 0 ,
"phase" : [
"new"
]
} ,
"receiver_name" : {
"use_customer_name" : true ,
"fixed_name" : "string"
}
}
}
} `
```
