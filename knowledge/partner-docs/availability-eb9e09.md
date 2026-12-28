---
# Synced from https://docs.zid.sa/availability-19031597d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-availability-eb9e09
title: "Availability"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/availability-19031597d0
tags: [from-docs-site, partner-docs]
language: en
---

> Availability - Zid Docs
# Availability

The merchant's store closing settings. Use `closed_now` and `is_store_browsable` rather than working the schedule out yourself.

###

```
` {
"is_store_closed" : true ,
"notify_customer" : true ,
"closing_type" : "string" ,
"closing_time_type" : "string" ,
"is_time_counter_displayed" : true ,
"is_available_hours_visible" : true ,
"title" : "string" ,
"message" : "string" ,
"timezone" : "string" ,
"recurring_windows" : {
"property1" : [
{
"start_min" : 0 ,
"end_min" : 0
}
] ,
"property2" : [
{
"start_min" : 0 ,
"end_min" : 0
}
]
} ,
"period_start_at" : "2019-08-24T14:15:22.123Z" ,
"period_end_at" : "2019-08-24T14:15:22.123Z" ,
"time_until_reopening" : {
"date" : "2019-08-24T14:15:22.123Z" ,
"remaining_days" : 0 ,
"remaining_hours" : 0 ,
"remaining_minutes" : 0
} ,
"time_until_closure" : {
"date" : "2019-08-24T14:15:22.123Z" ,
"remaining_days" : 0 ,
"remaining_hours" : 0 ,
"remaining_minutes" : 0
} ,
"closed_now" : true ,
"is_store_browsable" : true
} `
```
