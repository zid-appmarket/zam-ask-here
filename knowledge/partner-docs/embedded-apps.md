---
# Synced from https://docs.zid.sa/embedded-apps-2569152m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-embedded-apps
title: "Embedded apps"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/embedded-apps-2569152m0
tags: [from-docs-site, partner-docs]
language: en
---

> Embedded apps - Zid Docs
# Embedded apps

An embedded app is your own web page that opens inside the Zid merchant dashboard, in an iframe. The merchant uses your app without leaving Zid and without a separate sign-in. This page explains how it works; Build a secure embedded app gives every step in full, with the security reasons, a checklist and troubleshooting.

## How it works #

1 .

**Set up your app.** In the Partner Dashboard, grant the **Embedded Apps** (Read and Write) scope, switch on **Run this app embedded inside the dashboard**, and set the **App URL** to the page Zid loads in the iframe.

2 .

**The merchant installs your app.** Your app goes through the usual OAuth install, with `state` and PKCE ( Authorization ), and your server keeps the store's tokens.

3 .

**Your server registers a launch token.** It creates a random value and sends it to Zid with Set embedded app token . Zid keeps it for that store.

4 .

**You send the merchant into the dashboard.** Your callback ends with a redirect to `https://dashboard.zid.sa/{language}/stores/{store_id}/apps/{app_id}/embedded`.

5 .

**The merchant opens your app.** Zid loads your App URL with `token` (the value you registered) and `language` (`ar` or `en`).

6 .

**Your server starts a session.** It finds the store from the token, uses the token once and registers a new one, and gives your page a short session. Only your server calls Zid's API, with the store's OAuth tokens.

The launch token tells your server which store opened your page. It is not an API credential, it does not identify the team member, and it travels in a URL, so treat it as a one-time value.

## Endpoints #

Endpoint What it does

Set embedded app token Stores the value Zid adds to your App URL

Delete embedded app token Stops passing a value; rarely needed, because uninstalling removes it

Both need the **Embedded Apps** (Read and Write) scope. More in Embedded app tokens .

## Sample app #

The Zid embedded app sample (https://github.com/zidsa/embedded-app-sample) is an Express and React app that implements every step: OAuth install with `state` and PKCE, one-time launch tokens, short sessions, scheduled OAuth refresh, many stores and safe uninstall. It runs on your machine against a fake Zid and ships with end-to-end tests. Sample code under the MIT license.

## FAQ #

Does the merchant sign in to my app?

My app shows "refused to connect" inside the dashboard. Why?

My App URL opens without token. Why?

Previous

Track subscriptions

Next

Build a secure embedded app
