---
# Synced from https://docs.zid.sa/language-market-and-delivery-location-2542216m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-language-market-and-delivery-location
title: "Language, market and delivery location"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/language-market-and-delivery-location-2542216m0
tags: [from-docs-site, partner-docs]
language: en
---

> Language, market and delivery location - Zid Docs
# Language, market and delivery location

Three choices shape what your app shows: the language, the market (the country the shopper buys in, which sets the currency) and, on some stores, the delivery location. This page shows how to offer them, what each one changes, and how to keep the store's checkout page in step. It does not cover addresses and shipping methods, which the shopper chooses in checkout.

## What each choice controls #

Choice How you set it What follows it

Language Language part of `Accept-Language` Texts and names in every response

Market Country part of `Accept-Language` Currency of all amounts, the cart, the store's theme for that market

Delivery location Set delivery location Which products are listed and can be added, on stores that filter by city or use delivery zones

Language and market travel with each request; the delivery location is saved in cookies and stays until it is replaced.

## Language and market: the `Accept-Language` value #

Build the value from Get store settings : a code from `languages[].code`, a hyphen, and a code from `countries[].code`, for example `ar-SA` or `en-AE`. `language` and `country` in the same response are the store's defaults. Offer only those lists in your pickers. Send the value with `Zid-Client-Platform: mobile-app` on every call; without the app header, `Accept-Language` is ignored.

You send Language Market

`en-AE`, both offered by the store English United Arab Emirates

`fr-SA`, language not offered Store's default language Saudi Arabia

`en-US`, country not offered English Store's home country

`en`, no country English Store's home country

Nothing Last saved by a store page in your WebView, else default Same as language

The API never refuses a value: a part it does not recognise falls back to the default, and the call answers as usual. In a weighted list such as `en-US,en;q=0.9` only the first language is used and the country falls back to the home country, so send one value.

After the shopper changes language or market, call Get store settings and Get theme section settings again, and reload the screens you show: names, prices and currency all change, and a store can use a different theme in some markets.

## Delivery location #

Ask for a location only when the store uses it. In Get store settings , check `settings.products.filter_by_city` and `settings.zones.selection_enabled`; when both are off, skip the picker. Delivery area shows when to ask (`settings.zones.selection_mode`), how to fill the picker and when to send a map point.

A saved city hides products on stores that do not use it

Product lists and product pages in the API filter by the saved city whatever the store's settings. On a store without city filtering or delivery zones, a city saved with Set delivery location can leave the catalog empty and make product pages answer `404`. Do not call it on those stores.

There is no call that clears the location. To drop it, delete the `destination_city` and `destination_coordinates` cookies from your cookie store, or save another city. Products already in the cart stay there when the location changes.

## One cart per country #

The session keeps a separate cart for each market country:

Switching the country part of `Accept-Language` (for example from `en-SA` to `en-AE`) switches to that country's cart, which is empty the first time. The other cart is kept; switching back returns it with its items.

Switching only the language (`ar-SA` to `en-SA`) keeps the same cart.

A country the store does not sell to falls back to the home country, so it gets the home country's cart.

The session remembers carts for up to five countries; using a sixth drops the oldest.

Before you switch the shopper's country, tell them that the cart will change if it has items.

## Keep the store's pages in step #

The pages you open in a WebView (login, checkout) do not read `Accept-Language`. A page address can name the language, as in `/en/...` or `/en-ae/...`:

With a language the store offers in the address, the page shows that language, even if another one is saved. A country in the address sets the market; without one, the saved market is kept. The page does not save this choice: the next page without a language in its address goes back to the saved one.

Without a language in the address, the page uses the language and market saved earlier, and on a first visit may pick the market from the shopper's network location.

If the market the page uses differs from your app's, checkout shows that market's cart, not the one your app built.

Open checkout through the locale page

Open `https://<store-domain>/locales/<language>-<country>?redirect_to=/checkout` instead of `/checkout`, with the same value you send in `Accept-Language` (for example `/locales/en-ae`). The page saves that language and market for the store's pages and redirects to checkout in them. Opening `/en/checkout` instead shows English once but saves nothing, and keeps the saved market.

## Worked sequence #

1 .

**App start.** Create the cookie store and call Get store settings with the store's defaults (`<language.code>-<country.code>`). Build the language and market pickers from `languages` and `countries`.

2 .

**Pick language and market.** Store the shopper's choice, send it as `Accept-Language` from now on, and call Get store settings and Get theme section settings again.

3 .

**Pick country and city,** only when city filtering or delivery zones are on: fill the picker from List shipping destinations , optionally check coverage with Get delivery zone , then call Set delivery location with the `city_id` (and the map point when `settings.zones.precision` is `coordinates`).

4 .

**Browse.** Load the Catalog : prices come in the market's currency, and the products follow the saved location.

5 .

**Cart.** Add items with Add cart item and show them with Get cart ; they go into the cart of the current market.

6 .

**Checkout.** Open `/locales/<language>-<country>?redirect_to=/checkout` in the WebView, as in step 5 of Mobile apps .

## FAQ #

The shopper changed country and the cart is empty. Did they lose their items?

I sent en-AE but prices are still in riyals. Why?

Why is the product list empty after I set the delivery location?

Checkout opens in another language than my app. How do I fix it?

Previous

Cart screen and its errors

Next

Login, guest and logout
