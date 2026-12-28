---
# Synced from https://docs.zid.sa/countries-and-cities-2535315m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-countries-and-cities
title: "Countries and cities"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/countries-and-cities-2535315m0
tags: [from-docs-site, partner-docs]
language: en
---

> Countries and cities - Zid Docs
# Countries and cities

Zid's reference lists of countries and their cities, with the integer IDs used across the shipping endpoints. The lists are the same for every store and do not say where a particular store ships.

## Endpoints #

Job Endpoint

Get every country enabled on Zid List countries

Get the active cities of one country List cities for a country

## Order of calls #

1 .

Call List countries and keep each country's `id`.

2 .

Call List cities for a country with that `id` for each country you need.

## Rules across the folder #

**Not store-specific.** Both lists come from Zid's own reference data. A store that ships only inside Saudi Arabia still gets every country.

**No pagination, no filters.** Each call returns the whole list in one response (162 countries and 497 Saudi cities at the time of writing).

**Order:** countries by priority, countries without a priority last; cities by priority (highest first), then by Arabic name, then by English name.

**Language:** names follow `Accept-Language`.

**"Other":** for Saudi Arabia, Oman, the United Arab Emirates, Kuwait, Qatar and Bahrain the placeholder city named "Other" is left out. It can appear for other countries.

**Headers and scope:** only `Authorization` is needed. The scope is **Countries & Cities** (Read). These two endpoints are not rate limited per app.

## Country cities and tier cities are different lists #

The cities a custom shipping method's tiers can use come from that method's List cities available for tiers , not from this folder. The two sets differ: at the time of writing Saudi Arabia had 497 cities here and 498 in the available-cities list, and some city IDs are not allowed in tiers. When you work with tiers, take city IDs from the method's available-cities list.

## FAQ #

How do I get the city IDs that appear in delivery options and tiers?

Does the countries list tell me where the store ships?

Can I cache these lists?

What happens if I send a country ID that does not exist?

Why is there no "Other" city for Saudi Arabia?

Previous

List custom shipping methods

Next

List cities for a country
