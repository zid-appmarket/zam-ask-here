---
# Synced from https://docs.zid.sa/availability-notifications-2535303m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-availability-notifications
title: "Availability notifications"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/availability-notifications-2535303m0
tags: [from-docs-site, partner-docs]
language: en
---

> Availability notifications - Zid Docs
# Availability notifications

Availability notifications are back-in-stock requests: a customer leaves an email address on a product that is out of stock and is told when it returns. This folder covers the requests themselves, sending a back-in-stock email to one customer, the store's notification settings, monthly statistics, and the export. Stock levels themselves are in Stock .

## Endpoints #

**Requests**

Job Endpoint

List the store's requests, newest first List availability notifications

Subscribe an email address to a product Create availability notification

Email one customer that a product is back now Send availability notification email

Export requests as a spreadsheet sent by email Export availability notifications

**Settings and statistics**

Job Endpoint

Read the delay, email title and text, and coupon code Get availability notification settings

Save those settings Save availability notification settings

Counts for one calendar month Get availability notification statistics

## Order of calls #

**Set up the store's back-in-stock email**

1 .

Get availability notification settings ; defaults are returned for settings never saved.

2 .

Change what you need and send the complete set to Save availability notification settings . The delay must be 15 to 59 minutes, or 1 to 24 hours.

**Notify one customer by hand**

1 .

Find the request with List availability notifications (filter by `product_id`).

2 .

Send availability notification email with the email, name and `product_id`. Set `Accept-Language` to the language the email should be written in.

**Report on requests**

1 .

Get availability notification statistics for a month's counts.

2 .

Export availability notifications for the full list; the link arrives by email.

## Rules across the folder #

**Headers:** `X-Manager-Token` and `Store-Id`. Live: without `X-Manager-Token` 403 "Authentication credentials were not provided."; without `Store-Id` 401 "No such user". `Authorization` and `Role` are not needed, except that Create availability notification only finds unpublished products with `Role: Manager`.

**Scopes differ per endpoint:** list and statistics need **Product Availability Notifications** (Read); send, save settings and export need **Product Availability Notifications** (Read and Write). Reading the settings also needs **Product Availability Notifications** (Read and Write). Create checks no scope.

**Plan:** the export needs a Zid plan that includes availability notifications.

**No body on writes:** create, send, save settings and export all return no body.

**Trailing slash:** paths end with `/`.

**`delay_value` changes type:** a number by default, a string such as `"2"` once saved.

## Behaviour to expect #

Sending an email adds a second record

Send availability notification email does not mark the existing request as notified. It adds a separate record with `is_notified: true` and no code; the original subscription for the same email and product stays `is_notified: false`.

Export availability notifications returns 204 and emails the link; there is nothing to poll.

`coupon_code` comes back as `""`, not `null`, when the store has none.

## FAQ #

Why do I see two rows for the same customer and product after sending an email?

Can I delete a subscription?

Who receives the export?

Why does reading the settings return 403 with Product Availability Notifications (Read)?

Can I change only the coupon code?

What happens if I send an email for a product that does not exist?

How are statistics grouped by month?

Previous

List store product questions

Next

Create availability notification
