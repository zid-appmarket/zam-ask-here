---
# Synced from https://docs.zid.sa/monitor-your-integration-2556977m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-monitor-your-integration
title: "Monitor your integration"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/monitor-your-integration-2556977m0
tags: [from-docs-site, partner-docs]
language: en
---

> Monitor your integration - Zid Docs
# Monitor your integration

Build one dashboard that shows when your integration with Zid has a problem: failed calls, rate limits, webhooks that stopped arriving, and stores that need attention. This page uses Data Studio (formerly Looker Studio), Google's free dashboard tool, as the example. The same tables work with any dashboard tool.

## How it works #

1 .

**Your app writes a row** for every call it makes to Zid and every webhook it receives.

2 .

**The rows go into a table** in the database you already use (MySQL, PostgreSQL), or in BigQuery or a Google Sheet.

3 .

**Data Studio reads the table** and draws the charts.

Data Studio only shows data: your app collects it. The steps below take about an hour.

## Step 1: create three tables #

Table One row for each

`zid_api_calls` Call your app makes to the Zid API

`zid_webhooks_received` Webhook your app receives from Zid

`zid_daily_checks` Store, once a day: webhook health and a count check

```
``
```

Store IDs only. Do not write tokens, customer details, voucher codes or whole payloads into these tables: the dashboard does not need them.

## Step 2: log every call #

Wrap the function your app uses to call Zid, so every call writes one row. Example in JavaScript:

```
``
```

Group the status codes into a few types, so the charts read easily:

`error_type` Status Usually means

`ok` `2xx` Success

`auth` `401` Token expired or revoked, or a scope missing. See Responses and errors

`forbidden` `403` Scope not approved, plan feature, or a missing header

`not_found` `404` Wrong ID or `Store-Id`

`validation` `400`, `422` Your request has a field problem

`rate_limit` `429` Over 60 requests per minute for this store. See Rate limits

`zid_error` `5xx` A problem on Zid's side

`no_response` `0` Timeout or network failure

Do the same in your webhook receiver: write one row to `zid_webhooks_received` for each delivery, with `processed_ok` set after your app has handled it.

## Step 3: run a daily check per store #

Once a day, for each store, write one row to `zid_daily_checks`:

1 .

**Webhook health:** call Get webhook health summary and save the three counts.

2 .

**Missing webhooks:** count yesterday's orders with List orders (`date_from` and `date_to`), and count your `order.create` rows for the same day. A gap means webhooks were missed: fetch those orders from the API.

3 .

**Token age:** save how many days are left before the refresh token's one year runs out ( Credentials, scopes and the install journey ).

## Step 4: build the dashboard in Data Studio #

Data Studio is Google's free dashboard tool (it was called Looker Studio until April 2026). Try it first with sample data: in about 10 minutes you see the finished dashboard, then you point it at your own table.

### Try it with sample data #

1 .

Copy these rows into a text file and save it as `zid_api_calls.csv`:

```
`called_at,store_id,endpoint,status_code,error_type,duration_ms,is_error
2025-03-10 08:43:00,1000002,/v1/products/,429,rate_limit,337,1
2025-03-10 09:03:00,1000001,/v1/products/{pk}/,200,ok,1017,0
2025-03-10 10:33:00,1000002,/v1/managers/store/orders/{order}/change-order-status,429,rate_limit,341,1
2025-03-10 11:42:00,1000001,/v1/managers/store/orders,404,not_found,341,1
2025-03-10 11:49:00,1000003,/v1/products/{pk}/,200,ok,842,0
2025-03-10 13:31:00,1000002,/v1/managers/store/customers,429,rate_limit,414,1
2025-03-10 14:51:00,1000002,/v1/managers/store/orders,200,ok,120,0
2025-03-10 15:43:00,1000002,/v1/managers/store/orders/{order}/change-order-status,429,rate_limit,354,1
2025-03-10 17:40:00,1000003,/v1/managers/store/orders,429,rate_limit,221,1
2025-03-10 18:51:00,1000001,/v1/products/,200,ok,649,0
2025-03-10 19:05:00,1000001,/v1/managers/store/orders,422,validation,225,1
2025-03-10 20:28:00,1000002,/v1/managers/store/orders/{order}/view,429,rate_limit,307,1
2025-03-10 21:08:00,1000001,/v1/managers/store/orders,200,ok,173,0
2025-03-10 21:14:00,1000001,/v1/products/,200,ok,437,0
2025-03-10 22:03:00,1000002,/v1/products/,429,rate_limit,435,1
2025-03-10 22:33:00,1000003,/v1/products/,200,ok,474,0
2025-03-11 00:19:00,1000002,/v1/managers/store/orders/{order}/change-order-status,429,rate_limit,100,1
2025-03-11 01:48:00,1000001,/v1/products/{pk}/,429,rate_limit,388,1
2025-03-11 03:01:00,1000002,/v1/managers/store/customers,429,rate_limit,320,1
2025-03-11 04:02:00,1000001,/v1/managers/store/orders,422,validation,278,1
2025-03-11 05:01:00,1000001,/v1/managers/store/orders,422,validation,497,1
2025-03-11 05:11:00,1000001,/v1/managers/store/orders/{order}/view,200,ok,273,0
2025-03-11 12:26:00,1000001,/v1/products/,200,ok,497,0
2025-03-11 12:40:00,1000001,/v1/managers/store/orders/{order}/change-order-status,201,ok,514,0
2025-03-11 19:13:00,1000002,/v1/managers/store/orders/{order}/change-order-status,201,ok,400,0
2025-03-11 19:21:00,1000001,/v1/products/,200,ok,359,0
2025-03-11 19:45:00,1000003,/v1/products/{pk}/,200,ok,358,0
2025-03-11 20:07:00,1000001,/v1/managers/store/customers,200,ok,478,0
2025-03-11 22:39:00,1000002,/v1/managers/store/orders/{order}/view,200,ok,135,0
2025-03-11 23:42:00,1000002,/v1/products/{pk}/,200,ok,497,0`
```

2 .

Open a new Google Sheet (sheet.new (https://sheet.new)), choose **File** > **Import** > **Upload**, upload the file, choose **Replace spreadsheet**, and name the sheet `zid_api_calls`.

### Build the report #

1 .

Open datastudio.google.com (https://datastudio.google.com), choose **Create** > **Report**.

2 .

In **Add data to report**, choose **Google Sheets**, pick the `zid_api_calls` sheet and its worksheet, keep **Use first row as headers**, and click **Add**.

3 .

Add the error rate: choose **Resource** > **Manage added data sources**, click **Edit** next to `zid_api_calls`, then **Add a field**. Name it `Error rate`, enter the formula `SUM(is_error) / COUNT(called_at)`, click **Save**, set its type to **Percent**, then **All fields**

**Done**.

4 .

Check that `called_at` has the type **Date & Time**; change it in the same field list if not.

5 .

Add the charts with **Insert**. For each one, set the dimension and metric in the **Setup** panel on the right:

Chart Insert Setup

Calls and error rate Scorecard (two) Metric: Record Count; then Error rate

Errors over time Time series Dimension: `called_at` (hour); breakdown: `error_type`; filter `is_error` = 1

Worst endpoints Table Dimension: `endpoint`; metrics: Record Count, Error rate; sort by Error rate

Stores with problems Table Dimension: `store_id`; metrics: Record Count, Error rate

Error types Pie chart Dimension: `error_type`; filter `is_error` = 1

Slow calls Bar chart Dimension: `endpoint`; metric: `duration_ms` (average)

6 .

Add a **Date range control** (**Insert** > **Date range control**) at the top: every chart then follows the dates you pick. The sample rows are from 10 and 11 March 2025: pick those days to see them.

With the sample rows you should see store `1000002` stand out with rate limits, and store `1000001` with validation errors on orders.

### Use your own data #

**Point the report at your table:** **Resource** > **Manage added data sources** > **Edit** > **Edit connection**, and choose your database (MySQL, PostgreSQL, BigQuery) or your own sheet. Keep the same column names and every chart keeps working.

**Add the other two tables** the same way as step 2 (**Resource** > **Manage added data sources**

**Add a data source**), then add a Time series of `zid_webhooks_received` by `received_at` and `event`, and a Table of `zid_daily_checks`, latest day first.

**Share it:** click **Share** to give your team access. In the data source, set **Data credentials** to the owner's, so people can see the charts without access to your database.

**Get it by email:** **Share** > **Schedule delivery** sends the report every morning.

**Freshness:** Data Studio reads Google Sheets again about every 15 minutes. After you add a column to a table, open the data source and click **Refresh fields**.

## Step 5: get told when something breaks #

Data Studio shows problems when you look; it does not watch for them. Have your app send an alert (email, Slack or WhatsApp) when one of these happens:

Check Suggested trigger First thing to do

Error rate Above 5% in the last hour Open the Worst endpoints chart

`auth` errors Any Refresh the token; if refresh fails, the merchant must authorize the app again

`rate_limit` errors More than a few per hour Spread your calls; use webhooks instead of polling

Broken webhooks Any Fix your receiver, then Recover broken webhooks

Webhook gap Orders in Zid above `order.create` received Fetch the missing orders from the API

Refresh token Fewer than 60 days left Refresh it now

## What Zid does with webhooks #

Knowing this helps you read the webhook charts:

Zid counts a delivery as received when your receiver answers `200`, `201`, `202` or `204` within 10 seconds.

A failed delivery is tried up to three times in all: again after about 5 minutes, then about 15 minutes later. After the third failure the event is dropped.

After 10 failed deliveries within an hour the webhook is `degraded`; after 30 it is `broken` and gets no more deliveries until you recover it.

Details: Webhook receiver .

## FAQ #

Do I need BigQuery or a paid tool?

Can I see Zid's own logs of my calls in the dashboard?

What should I send Zid support when a call fails?

My dashboard shows many 429s. Is something wrong with Zid?

The webhook gap is above zero. What did I miss?

Previous

Overview

Next

Authorization
