---
# Synced from https://docs.zid.sa/about-the-storefront-api-2537161m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-about-the-storefront-api
title: "About the Storefront API"
product: theme_market
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/about-the-storefront-api-2537161m0
tags: [from-docs-site, partner-docs]
language: en
---

> About the Storefront API - Zid Docs
# About the Storefront API

The Storefront API is the API of one Zid store as its shoppers see it: its catalog, the shopper's cart, account, orders and returns. Use it to build a native mobile app for a store, or to show a store's catalog on another site. It is not the Merchant API: it acts for a shopper, not for the merchant, and it does not use your app's OAuth tokens.

## What you need before you start #

Nothing to register. You do not need an app in the Partner Dashboard, an API key or a token to build a mobile app on the Storefront API: you need the store's domain, and the store must be open. A Partner Dashboard app comes in only when your app also needs the merchant's side of the store.

You want to Partner Dashboard app Scripts What you need

Build the app: catalog, cart, login, checkout, orders, account Not needed Not needed The store's domain and the `Zid-Client-Platform: mobile-app` header

Keep the merchant's tracking apps working in your app Not needed Not needed: you only read those apps' scripts Tracking and storefront events

Use merchant data the Storefront API does not give, such as order status changes for push notifications Needed: a public app, or a private app for one merchant Not needed The merchant installs your app; you call the Merchant API with its tokens

An app in the Partner Dashboard can be created without any scripts. Scripts are only for apps that run code on the store's website, such as tracking or chat widgets.

The merchant can also set their own app's name, icon, developer name and promotional text in their Zid dashboard. These show a "get our app" banner on the store's website. They are the merchant's settings, and your app works without them.

## What is an API call and what is a web page #

Some steps of a purchase must happen in the store's own web pages, opened in a WebView inside your app. The WebView and your API calls share one session, so the shopper sees the same cart and stays logged in on both sides.

Step How Where it is explained

Store settings, theme sections, catalog, reviews, delivery area API The sections of this tab

Cart: items, coupons, gift cards, loyalty points API Cart

Log in or register Store's login page in a WebView Mobile apps

Check out and pay Store's checkout page in a WebView Mobile apps

Log out Store's logout page in a WebView Mobile apps

Orders, returns, account, addresses, wishlist, wallet API Orders and returns , Account

## How a request looks #

**Base URL:** the store's own domain, `https://<store-domain>/api/v1`. The domain tells Zid which store you are calling; there is no store ID header and no app token.

**Session:** the first response sets a `session` cookie. Send it back on every call: it holds the shopper's login and cart.

**Mobile apps** add `Zid-Client-Platform: mobile-app` to every request, and `Accept-Language` to choose language and market.

Details: Requests and sessions . Error formats and pagination: Responses and errors .

## Where to start #

You are building Start with

A native mobile app for one store Mobile apps

A site that shows a store's catalog Headless web

A theme for the store's own website The Themes tab; themes call the same API from the store's pages

## FAQ #

I already have a Zid app. Should I send its tokens to the Storefront API?

Does the merchant have to install anything for my mobile app to work?

Can my app log the shopper in, or place an order, through the API?

Does the API work for every Zid store?

Next

Requests and sessions
