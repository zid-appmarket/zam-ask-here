---
# Synced from https://docs.zid.sa/private-apps-2556976m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-private-apps
title: "Private apps"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/private-apps-2556976m0
tags: [from-docs-site, partner-docs]
language: en
---

> Private apps - Zid Docs
# Private apps

**Can I connect my system to my Zid store?** Yes. If the other system has an API, accepts files, or runs a script on a web page, you can connect it to a Zid store. Zid does not approve or limit which systems you connect. It gives you a set of tools, and you use them your way. A private app is how you do it for one store: yours, or the store of a merchant you build for.

## Ask an AI assistant about your integration #

Copy this prompt into Claude, ChatGPT or any AI assistant that can read web pages, then describe what you want to connect. It reads this page and the published API pages, and tells you what is available, what is not, and how your integration could look.

```
`You are helping me plan an integration between a Zid store (Zid is a Saudi e-commerce platform)
and other systems. Base every answer on Zid's published documentation, not on memory.

1. Read the index of Zid's documentation: https://docs.zid.sa/llms.txt
Every link in it has a Markdown version (the URLs ending in .md). Open the pages you need.
- Read the page titled "Private apps" first. It explains the tools, the setup steps and what
goes through Zid.
- The endpoints listed under "API Docs" are the published, available endpoints. Treat an
endpoint, field or webhook event as available only if you found it on a published page.
If you cannot find it, say "not found in the published docs"; do not guess or invent one.
- Before you rely on an endpoint, open its page and check its method, path, required scope,
request fields and limits.
- Merchant API endpoints are called on https://api.zid.sa. Storefront API endpoints are called
on the store's own domain, https://<store-domain>/api/v1, even where a page's Markdown copy
lists https://api.zid.sa.
2. Ask me what I need if it is not clear: which systems, what should happen, in which direction,
how often, and how many orders, products or customers are involved.
3. Split my need into separate requirements. For each one, decide:
- Available: which Zid tool does it (Merchant API endpoint, webhook event, storefront script or
event, embedded app screen, Storefront API), with the page link.
- Possible with a workaround: what the workaround is and its trade-off.
- Goes through Zid: the need is on the "What goes through Zid" list of the Private apps page.
- Not found: nothing in the published docs covers it.
Mention that a ready app may already exist in the Zid App Market, without judging it.
4. Then describe how the integration could look:
- the systems and which one owns each kind of data (products, stock, prices, orders, customers);
- the data flows: trigger, direction, Zid endpoint or webhook event, and timing;
- the scopes to request (only those the endpoints you chose require);
- the setup steps from the Private apps page, in order;
- the limits that affect the design (rate limit, webhook retries, token refresh) with links.
5. Keep it neutral: present options and their trade-offs, and let me choose. Link every Zid claim
to the page it came from.`
```

## Step 0: look for a ready app first #

The Zid App Market (https://apps.zid.sa) has more than 600 apps that connect stores to accounting and ERP systems, POS, shipping, WhatsApp and SMS, marketing, reviews, loyalty, ads and analytics. A ready app is installed in minutes and is maintained and supported by its developer. Search for the system you use in your Zid dashboard under Apps, or on apps.zid.sa.

Build your own when no app does what you need, when you need it to work your way, or when the system is your own.

## The tools #

Tool Use it when Start here

Merchant API You read or change the store's data: products, stock, orders, customers, coupons and more Introduction

Webhooks You want Zid to tell your system when something happens: a new order, a status change, a stock change Webhooks

Storefront scripts and events You run code on the store's website, or react when a shopper views a product, adds to cart, starts checkout or buys App scripts

Embedded app The merchant needs a screen of yours inside the Zid dashboard Embedded app tokens

Storefront API You build your own shopper-facing app or site, such as a mobile app About the Storefront API

## Find your tool in one question #

Your need starts with… Tool

"When something happens in Zid, do something in my system" Webhooks, then the Merchant API for details

"When something happens in my system, change Zid" Merchant API

"Keep two systems the same" Both: webhooks for Zid's changes, the Merchant API for yours

"On the shopper's screen, show or measure something" Storefront scripts and events

"The merchant needs to see or set something" Embedded app

"My own app or website for shoppers" Storefront API

## Build a private app step by step #

1 .

**Check the store's plan.** A private app works on stores with API access: included in the Professional, Elite and Enterprise plans. On other plans, the merchant subscribes to the Direct Integration (APIs) add-on.

2 .

**Open a partner account** in the Partner Dashboard (https://partners.zid.sa). Merchants can open one and build for their own store. Create a development store there to build and try things safely. For how to do anything in a store's merchant dashboard (products, shipping, payments, settings), use the Zid Help Desk (https://help.zid.sa/en) and its Zid Assistant.

3 .

**Create the app as Private** and choose its stores: one merchant store and one of your development stores. A private app is not listed in the App Market and needs no review.

4 .

**Choose scopes:** only those the endpoints you use require. See Scopes and permissions .

5 .

**Get the tokens:** build the OAuth flow, or use the Zid Bridge tool (both are in the Apps tab). Refresh them before they expire; see Credentials, scopes and the install journey .

6 .

**Subscribe to the webhooks** you need with Create webhook .

7 .

**Build and try it** on the development store.

8 .

**The merchant activates the app** from their Zid dashboard and approves its permissions.

9 .

**Run it:** stay within the rate limits , and plan for missed webhooks (see Webhook receiver ). To see errors and missed webhooks on one dashboard, see Monitor your integration .

Building one app for many merchants? Make it a public app and list it in the App Market instead; see Create your First App in the Apps tab.

## What merchants connect #

Kind of system (examples) What merchants do with it Zid tools

ERP and accounting (SAP, Odoo, Microsoft Dynamics) Orders become invoices, stock and prices come from the ERP Webhooks, Merchant API. Full guide: ERP and accounting

Point of sale (Foodics, Rewaa) One stock for the shop and the website, one product list Merchant API, product and stock webhooks

Warehouse or 3PL Send paid orders to be packed, return the status and tracking Order webhooks, Merchant API

CRM and marketing (HubSpot, Salesforce, Klaviyo) Customer profiles, purchase history, segments, campaigns Customer and order webhooks, Merchant API

WhatsApp, SMS and chat (respond.io, Unifonic) Order updates, abandoned cart reminders, agents see a customer's orders Order and abandoned cart webhooks, Merchant API, storefront script for a chat widget

Helpdesk (Zendesk, Freshdesk) Tickets show the customer's orders and returns Merchant API, embedded app

Reviews and loyalty (Yotpo) Ask for a review after delivery, give points, redeem them as coupons Order webhooks, Coupons, storefront script for widgets

Digital cards (OneCard, LikeCard) Sell gift cards and game or app codes, delivered after payment Digital products, order webhooks

Analytics and tracking (GA4, Datahash) Send views, carts and purchases to analytics and ad platforms Storefront events, order webhooks

Ads and feeds (Google, Meta, TikTok, Snapchat) Keep a product catalogue in an ad platform up to date Product webhooks, Merchant API

Fraud and identity (Fingerprint) Score orders, detect coupon abuse and fake accounts Storefront script, order and customer webhooks, order tags and statuses

Marketplaces (Amazon, Noon) List products elsewhere, bring the orders back Merchant API, Create order, stock webhooks

BI and data warehouse (BigQuery, Power BI) Reports across all sales data Webhooks for new data, Merchant API for history

AI assistants Answer shoppers, help the merchant run the store Merchant API, Storefront API, storefront script

B2B and custom pricing Wholesale customers, custom orders and quotes Customers, Create order, payment links

## Examples #

Tools are named as examples of what merchants ask for. Some already have a ready app in the App Market: check there first.

### Digital card distributors: OneCard, LikeCard #

**Deliver codes automatically:** load the distributor's codes into a digital product with Digital products . Zid gives the shopper a code after payment.

**Never run out:** on each new order, count the codes left and buy more from the distributor when they run low.

**Sync catalogue and prices** from the distributor to Zid products.

**Stop selling** a card by setting its stock to 0 when the distributor runs out or your balance with them is low.

**Use cards as rewards:** give a code to loyal customers or as a refund.

Codes must be in the product before the shopper buys: Zid does not fetch a code from another system at the moment of purchase. The Digital cards guide covers it step by step.

### Fraud and device identification: Fingerprint #

**Score each order:** your storefront script collects a device ID; the order webhook sends the order to your system, which scores it and marks risky orders with an order tag or a custom status ( Orders ).

**Stop coupon abuse:** spot one device using a first-order coupon on many accounts.

**Catch fake sign-ups** from the customer webhook.

**Show the results** to the merchant in an embedded app screen.

Your system acts after the order is placed; it cannot stop an order before payment.

### Reviews and loyalty: Yotpo #

**Ask for a review** when an order's status changes to delivered.

**Show reviews and widgets** on the store with a storefront script.

**Give points** for each paid order, and turn redeemed points into single-use coupons .

### WhatsApp and omnichannel inboxes: respond.io #

**Send order updates** on each order status change.

**Recover abandoned carts** from the abandoned cart webhook ( Abandoned carts ).

**Let agents see** a customer's orders through the Merchant API while they chat.

**Add a chat widget** to the store with a storefront script.

### Server-side tracking: Datahash #

**Send browser events** (product view, add to cart, purchase) from storefront events.

**Send the purchase from your server** when the order webhook arrives, with the same event ID as the browser event so it is counted once.

**Send offline conversions** such as delivered or cash-collected orders from status changes.

### ERPs: SAP, Odoo, Microsoft Dynamics #

Orders to sales orders and invoices, stock per warehouse, items and price lists, customers, returns to credit notes, and status back to Zid. The ERP and accounting guide covers it from start to finish.

## What goes through Zid #

You need How

A new payment method at checkout Payment providers join through Zid Payments (Payments tab). An app reads the store's payment methods but does not add one

A shipping or fulfilment company A public shipping app in the App Market. Shipping apps cannot be private

A changed checkout page Not available. Storefront scripts run on checkout and can observe it, but there is no way to change its steps or fields

Stopping an order before payment Not available. Apps act on an order after it is placed: tag it, change its status, or cancel it

A code fetched from another system when the shopper pays Not available. Load codes into the digital product in advance

## FAQ #

Do I need Zid's approval for a private app?

Does it cost anything?

Can a merchant build a private app without a developer company?

Can one private app connect several systems?

Can a private app be installed on more than one merchant store?

Where do I try things without touching real orders?

Can I use a no-code tool instead of building an app?

Previous

Build a secure embedded app

Next

Monitor your integration
