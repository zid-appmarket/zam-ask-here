---
# Synced from https://docs.zid.sa/coupon-19009771d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-coupon
title: "Coupon"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/coupon-19009771d0
tags: [from-docs-site, partner-docs]
language: en
---

> Coupon - Zid Docs
# Coupon

A coupon. List Coupons returns the short form: `orders`, `total_sales`, `total_customers`, `note` and `apply_to_data` are absent there.

###

```
` {
"id" : 0 ,
"coupon_id" : 0 ,
"store_id" : null ,
"store_name" : null ,
"store_logo" : "string" ,
"name" : "string" ,
"code" : "string" ,
"applying_method" : "CODE" ,
"purpose" : "cashback" ,
"discount_type" : "f" ,
"discount" : 0 ,
"maximum_discount_value" : 0 ,
"discount_strategy" : "standard" ,
"progressive_config" : {
"basis" : "quantity" ,
"tiers" : [
{
"threshold" : "string" ,
"value" : "string" ,
"maximum_discount_value" : "string"
}
]
} ,
"conditions" : [
{
"field" : "customer_location" ,
"operator" : "in" ,
"action" : "INCLUDE" ,
"value" : null
}
] ,
"conditions_criteria" : "all" ,
"free_shipping" : true ,
"free_cod" : true ,
"logged" : true ,
"apply_to" : "all" ,
"apply_to_data" : [
{
"id" : "string" ,
"url" : "string" ,
"quantity" : 0 ,
"name" : null ,
"sku" : null ,
"has_options" : true ,
"images" : [
{
"id" : null ,
"origin" : null ,
"thumbs" : null
}
] ,
"price" : 0 ,
"price_string" : "string" ,
"sale_price" : 0 ,
"sale_price_string" : "string"
}
] ,
"total" : 0 ,
"max_total" : 0 ,
"max_weight" : 0 ,
"date_start" : "string" ,
"date_end" : "string" ,
"uses_total" : 0 ,
"uses_customer" : 0 ,
"total_usage" : 0 ,
"coupon_status" : true ,
"is_mazeed_active" : true ,
"is_pos_active" : true ,
"is_shown_in_pos" : true ,
"is_mobile_app_active" : true ,
"status_code" : "coupon_active" ,
"is_manageable" : true ,
"is_active" : true ,
"enabled" : true ,
"created_at" : "string" ,
"note" : "string" ,
"total_sales" : 0 ,
"total_customers" : 0 ,
"orders" : [
{
"id" : 0 ,
"invoice_number" : 0 ,
"invoice_ready" : true ,
"code" : null ,
"store_id" : null ,
"order_url" : "string" ,
"store_name" : null ,
"shipping_method_code" : null ,
"store_url" : null ,
"order_status" : {
"name" : null ,
"code" : "new"
} ,
"display_status" : {
"id" : null ,
"code" : "string" ,
"color" : "string" ,
"name" : null
} ,
"currency_code" : null ,
"customer" : {
"id" : null ,
"name" : null ,
"email" : null ,
"mobile" : null ,
"note" : null ,
"verified" : null ,
"type" : null ,
"business_name" : null ,
"tax_number" : null ,
"commercial_registration" : null ,
"orders_count" : null ,
"order_total_payments" : null ,
"order_total_payments_string" : "string"
} ,
"has_different_consignee" : null ,
"is_guest_customer" : null ,
"is_gift_order" : null ,
"gift_card_details" : null ,
"is_quick_checkout_order" : null ,
"order_total" : null ,
"order_total_string" : "string" ,
"has_different_transaction_currency" : true ,
"transaction_reference" : null ,
"transaction_amount" : 0 ,
"transaction_amount_string" : "string" ,
"issue_date" : "string" ,
"payment_status" : "pending" ,
"is_potential_fraud" : null ,
"source" : "string" ,
"source_code" : "string" ,
"is_reseller_transaction" : true ,
"created_at" : "string" ,
"updated_at" : "string" ,
"is_on_demand" : null ,
"import_id" : null ,
"point_type" : 0 ,
"tags" : [
{
"id" : null ,
"name" : null ,
"store_id" : null ,
"user_id" : null ,
"orders" : [
null
]
}
] ,
"marketing_source" : {
"utm_id" : null ,
"utm_source" : null ,
"utm_medium" : null ,
"utm_campaign" : null ,
"utm_term" : null ,
"utm_content" : null ,
"referer" : null ,
"referer_code" : null ,
"platform" : null ,
"ip" : null ,
"ip_country" : null ,
"click_ids" : { } ,
"visitor_id" : null ,
"device_type" : null ,
"browser" : null ,
"os" : null ,
"ip_continent" : null ,
"ip_city" : null ,
"ip_region" : null ,
"ip_timezone" : null ,
"click_timeline" : {
"first_touch" : {
"network" : "string" ,
"param" : "string" ,
"value" : "string" ,
"first_seen_at" : "string" ,
"last_seen_at" : "string"
} ,
"last_touch" : {
"network" : "string" ,
"param" : "string" ,
"value" : "string" ,
"first_seen_at" : "string" ,
"last_seen_at" : "string"
} ,
"touches" : [
{
"network" : "string" ,
"param" : "string" ,
"value" : "string" ,
"first_seen_at" : "string" ,
"last_seen_at" : "string"
}
]
}
} ,
"requires_shipping" : true ,
"should_merchant_set_shipping_method" : null ,
"is_quick_commerce" : true ,
"inventory_location_id" : null ,
"shipping" : {
"method" : {
"id" : null ,
"name" : "string" ,
"display_name" : null ,
"code" : "string" ,
"estimated_delivery_time" : null ,
"icon" : "string" ,
"is_system_option" : true ,
"waybill" : null ,
"had_errors_while_fetching_waybill" : true ,
"waybill_tracking_id" : null ,
"has_waybill_and_packing_list" : true ,
"tracking" : {
"number" : null ,
"status" : null ,
"url" : null
} ,
"order_shipping_status" : "string" ,
"inventory_address" : null ,
"courier" : null ,
"return_shipment" : null ,
"packages_count" : null ,
"courier_pickup_branch" : {
"identifier" : null ,
"full_address" : "string"
}
} ,
"address" : {
"formatted_address" : null ,
"street" : null ,
"district" : null ,
"lat" : null ,
"lng" : null ,
"short_address" : null ,
"meta" : null ,
"city" : {
"id" : null ,
"name" : null
} ,
"country" : {
"id" : null ,
"name" : null
}
}
} ,
"cod_confirmed" : true ,
"reverse_order_label_request" : {
"id" : null ,
"store_id" : null ,
"order_id" : null ,
"is_partial" : null ,
"consignee_name" : null ,
"consignee_mobile" : null ,
"consignee_city" : null ,
"consignee_address_1" : null ,
"consignee_address_2" : null ,
"inventory_address_id" : null ,
"inventory_location_id" : null ,
"inventory" : null ,
"reason" : null ,
"shipping_method" : null ,
"waybill" : null ,
"products" : [
{ }
] ,
"reverse_total" : 0 ,
"refund_total" : 0 ,
"refund" : { } ,
"available_refund_payment_methods" : null ,
"shipment_status" : "string"
} ,
"reverse_order_label_requests" : [
{
"id" : null ,
"store_id" : null ,
"order_id" : null ,
"is_partial" : null ,
"consignee_name" : null ,
"consignee_mobile" : null ,
"consignee_city" : null ,
"consignee_address_1" : null ,
"consignee_address_2" : null ,
"inventory_address_id" : null ,
"inventory_location_id" : null ,
"inventory" : null ,
"reason" : null ,
"shipping_method" : null ,
"waybill" : null ,
"products" : [
{ }
] ,
"reverse_total" : 0 ,
"refund_total" : 0 ,
"refund" : { } ,
"available_refund_payment_methods" : null ,
"shipment_status" : "string"
}
] ,
"marketplace_meta" : { } ,
"requires_national_address" : true ,
"national_address_requires_review" : true ,
"national_address_review_reason" : "price_changed" ,
"national_address_link_available" : true ,
"sadad_bill" : { } ,
"is_awaiting_payment" : true ,
"payment" : {
"method" : {
"name" : null ,
"code" : "string" ,
"type" : "prepaid" ,
"transaction_status" : null ,
"transaction_status_name" : "string"
}
}
}
]
} `
```
