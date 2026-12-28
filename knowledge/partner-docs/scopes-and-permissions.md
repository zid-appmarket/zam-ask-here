---
# Synced from https://docs.zid.sa/scopes-and-permissions-2537307m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-scopes-and-permissions
title: "Scopes and permissions"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/scopes-and-permissions-2537307m0
tags: [from-docs-site, partner-docs]
language: en
---

> Scopes and permissions - Zid Docs
# Scopes and permissions

What your app may do on a store is decided by two things: the scopes the merchant approved for your app, and what the store's plan and the approving merchant user are allowed to do. This page explains both, and the error each one produces when it refuses a call.

## Scopes #

You choose your app's scopes in the partner dashboard; the merchant approves them when installing the app, and the `authorization` token from the installation carries them. Each scope is a group and an access level, for example **Customer Wallet** (Read) or (Read and Write). Read and Write includes Read. How to choose and justify scopes is covered on the Justifying your scopes page in the Apps tab.

Each endpoint page lists the scopes it accepts; any one of them is enough. Pages that say "No app scope is checked on this endpoint" accept every installed app's token. That is the case for most product, inventory and category endpoints, which check that the token can manage the store instead (see Credentials and headers ).

### When a scope is missing #

Situation Status Body

The token lacks every scope the endpoint accepts (`/v1/managers/…` endpoints) `401` Zid error envelope, `description` "Invalid scope(s) provided."

Your app added a scope after this store installed it, and the merchant has not approved it yet `403` Zid error envelope, `code` `APP_PERMISSIONS_PENDING_APPROVAL`

The token lacks the scope (product and other endpoints whose errors use `detail`) `403` `{"detail": "Permission Denied!"}`, or a generic `detail` message

A missing scope is not an expired token

On `/v1/managers/…` endpoints a missing scope returns `401`, the same status as an expired token. Read the `description` before refreshing: refreshing the token does not add a scope, so a client that refreshes on every `401` will loop.

### Adding scopes to a live app #

The token keeps the scopes the merchant approved. When you add a scope to your app later, each store that installed it must approve the new scope. Until then, the endpoints that need the new scope refuse with `APP_PERMISSIONS_PENDING_APPROVAL`, and everything the merchant already approved keeps working. A token that holds every scope (`*`) is the exception: it is refused on every endpoint until the merchant approves. Handle that `403` by telling the merchant to approve the update, not by retrying or refreshing. After the merchant approves, a token without `*` still lacks the new scope: send the merchant through authorization again. The whole flow is in Authorization › When you change scopes .

## Store and user limits #

A valid token with the right scope can still be refused, with `403`:

**Store plan:** some endpoints and fields need a feature of the store's Zid plan. Each such page says which; the error says the package does not include the feature.

**Store subscription:** when the store's Zid subscription is not active, `/v1/managers/…` endpoints refuse with "Subscription is not active.".

**Dashboard permissions:** the token acts as the merchant user who approved the installation. Endpoints that check a dashboard permission refuse when that user does not have it.

**Demo stores:** Zid's read-only demo stores refuse every change ("This action is not allowed on demo store"); reads work, with shopper names, emails, phone numbers and addresses masked.

The `Role` header is not a permission: it tells product endpoints to answer in the merchant shape. Send `Role: Manager` on every request (see Credentials and headers ).

## Dashboard permissions #

Merchants give each staff member dashboard permissions. Your token acts as the merchant user who approved the installation, so an endpoint that checks a permission answers `403` when that user does not have it. A staff member has only the permissions the store owner granted. If a merchant installs your app from a staff account, ask them to grant the permissions in this table for the endpoints you use, or to install from the owner account.

Permission Name in the dashboard الاسم في لوحة التحكم Checked by

`automatic.discounts.manage` Manage Automatic Discounts إدارة الخصومات التلقائية Create discount rule , Update discount rule

`automatic.discounts.view` View Automatic Discounts عرض الخصومات التلقائية List discount rules , View discount rule

`bundle.offers.manage` Manage Bundle Offers إدارة الحزم التسويقية Bulk delete bundle offers , Create bundle offer , Delete bundle offer , Update bundle offer

`bundle.offers.view` View Bundle Offers عرض الحزم التسويقية List bundle offers , View bundle offer

`core.mazeed.manage` Manage Mazeed إدارة مزيد Add a tag to an order , Add order comment , List customers (primary data) , List delivery options , List order credit notes , List order fulfillment inventories , List order tags , List orders , View order

`coupons.manage` Manage Coupons إدارة قسائم التخفيض Create coupon , Delete coupon , Delete coupons in bulk , Duplicate coupon , Duplicate coupons in bulk , Generate coupons in bulk , Update coupon , Update coupon note , Update coupon status , Update coupons in bulk , Update coupons status in bulk

`coupons.view` View Coupons عرض قسائم التخفيض List coupons , View coupon

`customers.create` Create Customers إضافة العملاء Add bulk customers , Add customer , Adjust customer points

`customers.delete` Delete customers حذف العملاء Delete customer

`customers.edit` Edit Customers تعديل على العملاء Add customer tag , Adjust customer points , Remove customer tag , Replace customer tags , Update customer

`customers.import` Import استيراد Import customers

`customers.view` View Customers عرض العملاء Find customer by phone number , Get customer loyalty summary , Get customer profile , Get loyalty program analytics , Get loyalty program details , Get loyalty program settings , Get loyalty program status , List customer points history , List customer tags , List customers , List customers (primary data) , View customer

`list.store.orders` View Orders عرض الطلبات Get order details for return , Get orders highlights , List order credit notes

`loyalty.manage` Manage Loyalty Program إدارة برنامج الولاء Activate or deactivate the loyalty program , Adjust customer points , Create points redemption method , Delete points redemption method , Set points expiration period , Update points collection rule , Update points redemption method , Update redemption method status

`loyalty.view` View Loyalty Program عرض برنامج الولاء Get customer loyalty summary , Get loyalty program analytics , Get loyalty program details , Get loyalty program info page , Get loyalty program settings , Get loyalty program status , List customer points history

`manage.abandoned.carts` — — Send abandoned cart reminder , Send test abandoned cart messages

`orders.create` Create Orders إنشاء الطلبات Add customer , Create order , Create order payment link , Send order payment link , Validate order request

`orders.custom.statuses.manage` Manage Custom Order Statuses إدارة حالات الطلب المخصصة Replace custom order statuses

`orders.custom.statuses.view` View Custom Order Statuses عرض حالات الطلب المخصصة List custom order statuses

`orders.edit` Edit Orders تعديل الطلبات Create return waybill

`orders.manage.status` Manage Order Status تغيير حالة الطلب Change order status , Create return waybill

`orders.return.requests.view` View Customer Return Requests عرض طلبات الاسترجاع Get return request , List return requests

`orders.status.change` — — Change order status

`orders.view` View Orders عرض الطلبات Add a tag to an order , Add order comment , Create order , Create order payment link , Find customer by phone number , List customer tags , List customers , List delivery options , List order fulfillment inventories , List order tags , List orders , Send order payment link , Validate order request , View customer , View order

`shipping.and.delivery.manage` Manage Shipping and Delivery Options إدارة خيارات الشحن والتوصيل List cities available for tiers , List countries available for tiers , List custom shipping method tiers , List custom shipping methods , List pickup options

`shipping.and.delivery.view` View Shipping and Delivery Options عرض خيارات الشحن والتوصيل List delivery options

`store.info.view` View Store Information عرض بيانات المتجر Get full user and store profile

`theme.market.store.identity.manage` Manage Store Identity إدارة هوية المتجر Delete store cover image , Delete store icon , Delete store logo , Upload store cover image , Upload store icon

`view.abandoned.carts` — — List abandoned carts , View abandoned cart

`zam.install.js.app` Install JavaScript Apps JavaScript تثبيت تطبيقات Create app script , Delete app script , List app scripts , Update app script

## Scope names and codes #

The docs name each scope as the partner dashboard does. The token carries codes; this table maps them, for when you read the scopes on a token.

Scope in the partner dashboard Access level Code on the token

Account Read `third_account_read`

Account Identity Read `third_account_identity_read`

Store Core Details Read `third_store_details_read`

Store Core Details Read and Write `third_store_details_write`

Store Business Details Read `third_store_business_read`

Vats Read `third_vat_read`

Categories Read `third_categories_read`

Categories Read and Write `third_categories_write`

Customers Read `third_customers_read`

Customers Read and Write `third_customers_write`

Orders Read `third_order_read`

Orders Read and Write `third_order_write`

Coupons Read `third_coupons_read`

Coupons Read and Write `third_coupons_write`

Delivery Options Read `third_delivery_options_read`

Delivery Options Read and Write `third_delivery_options_write`

Abandoned Carts Read `third_abandoned_carts_read`

Payments Read `third_payment_read`

Products Read `third_product_read`

Products Read and Write `third_product_write`

Webhooks Read `third_webhook_read`

Webhooks Read and Write `third_webhook_write`

Countries & Cities Read `third_countries_read`

Catalog Read and Write `third_catalog_write`

Subscriptions Read `third_subscription_read`

Subscriptions Read and Write `third_subscription_write`

Inventory Read `third_inventory_read`

Inventory Read and Write `third_inventory_write`

Extra Addons Read and Write `third_js_write`

Bundle Offers Read `third_bundle_offers_read`

Bundle Offers Read and Write `third_bundle_offers_write`

Order Create Read and Write `third_create_order`

Product Inventory Stock Read `third_product_stock_read`

Product Inventory Stock Read and Write `third_product_stock_write`

Embedded Apps Read and Write `embedded_apps_tokens_write`

Loyalty Read `third_loyalty_read`

Loyalty Read and Write `third_loyalty_write`

Reverse Orders Read `third_order_reverse_read`

Reverse Orders Read and Write `third_order_reverse_write`

Product Availability Notifications Read `third_product_availability_notifications_read`

Product Availability Notifications Read and Write `third_product_availability_notifications_write`

Blog Read `third_blog_read`

Blog Read and Write `third_blog_write`

OneSignal Notifications Read and Write `third_one_signal_write`

Customer Wallet Read `third_customer_wallet_read`

Customer Wallet Read and Write `third_customer_wallet_write`

Customer Referrals Read `third_customer_referrals_read`

Customer Referrals Read and Write `third_customer_referrals_write`

Store Domain Read `third_store_domain_read`

Store Domain Read and Write `third_store_domain_write`

Languages & Currencies Read `third_languages_currencies_read`

Languages & Currencies Read and Write `third_languages_currencies_write`

Store Insights Read `third_store_insights_read`

## FAQ #

My token works on orders but one endpoint returns 401 "Invalid scope(s) provided." Why?

I added a scope to my app. Why do merchants who installed it earlier get 403?

Which scopes do product endpoints need?

Why does a call with every scope still return 403?

Previous

Responses and errors

Next

Credentials and headers
