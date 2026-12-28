---
# Synced from https://docs.zid.sa/storesettings-19031595d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-storesettings
title: "StoreSettings"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/storesettings-19031595d0
tags: [from-docs-site, partner-docs]
language: en
---

> StoreSettings - Zid Docs
# StoreSettings

The store's settings that an app needs. Texts are in the requested language; amounts are in the currency of the requested market.

###

```
` {
"general" : {
"currency" : {
"id" : 0 ,
"name" : "string" ,
"code" : "string" ,
"symbol" : "string" ,
"country" : {
"id" : 0 ,
"name" : "string" ,
"code" : "string" ,
"country_code" : "string" ,
"flag" : "string" ,
"currency_code" : "string" ,
"iso_code_2" : "string" ,
"iso_code_3" : "string"
}
} ,
"availability" : {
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
} ,
"tax_settings" : {
"tax_percentage" : 0 ,
"tax_percentage_formatted" : "string" ,
"tax_number" : "string" ,
"is_tax_number_visible" : true ,
"is_tax_included_in_product_price" : true
} ,
"commercial_registration_number" : "string"
} ,
"branding" : {
"colors" : {
"primary" : "string" ,
"on_primary" : "string" ,
"primary_variant" : "string" ,
"secondary" : "string" ,
"on_secondary" : "string" ,
"secondary_variant" : "string"
} ,
"logo" : "string" ,
"icon" : "string" ,
"cover" : "string" ,
"mobile_app_logo" : "string" ,
"copyrights" : "string" ,
"description" : "string" ,
"seo" : {
"title" : "string" ,
"description" : "string" ,
"hide_from_search_engines" : true
}
} ,
"contact" : {
"title" : "string" ,
"facebook" : "string" ,
"twitter" : "string" ,
"instagram" : "string" ,
"snapchat" : "string" ,
"tiktok" : "string" ,
"business_center" : "string" ,
"website" : "string" ,
"phone" : "string" ,
"email" : "string"
} ,
"about_us" : {
"title" : "string" ,
"text" : "string"
} ,
"announcement_bar" : {
"display_in_homepage" : true ,
"display_in_all_pages" : true ,
"text" : "string" ,
"link" : "string" ,
"style" : {
"background_color" : "string" ,
"foreground_color" : "string"
}
} ,
"menus" : {
"main_menu" : {
"id" : null ,
"label" : "string" ,
"title" : "string" ,
"slug" : "string" ,
"type" : "string" ,
"enabled" : true ,
"items" : [
{
"id" : null ,
"label" : "string" ,
"slug" : "string" ,
"url" : "string" ,
"is_system_page" : true ,
"items" : [
{ }
]
}
]
}
} ,
"products" : {
"wishlist_enabled" : true ,
"reviews_enabled" : true ,
"questions_enabled" : true ,
"low_stock_label_enabled" : true ,
"low_stock_quantity_threshold" : 0 ,
"filter_by_city" : true ,
"city_selection_required" : true ,
"filter_by_nearest_inventory" : true
} ,
"checkout" : {
"is_buy_as_a_guest_enabled" : true ,
"reorder_enabled" : true ,
"is_gift_order_enabled" : true ,
"is_customer_wallets_enabled" : true ,
"is_customer_referral_enabled" : true ,
"is_loyalty_enabled" : true ,
"is_buy_as_b2b_enabled" : true ,
"checkout_restrictions" : {
"minimum_required_subtotal" : 0 ,
"maximum_allowed_subtotal" : 0
}
} ,
"blog" : {
"is_enabled" : true
} ,
"brands" : {
"is_enabled" : true
} ,
"zones" : {
"selection_enabled" : true ,
"selection_mode" : "automatic" ,
"precision" : "city"
}
} `
```
