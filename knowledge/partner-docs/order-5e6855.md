---
# Synced from https://docs.zid.sa/order-19009745d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-order-5e6855
title: "Order"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/order-19009745d0
tags: [from-docs-site, partner-docs]
language: en
---

> Order - Zid Docs
# Order

The full order. Returned by View order, and per item by List orders with `payload_type=default`. In list mode (`payload_type=default`) the keys marked "single-order only" are absent, product `inventory_allocations` are empty and shipping tracking is not looked up.

###

```
` {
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
"reseller_transaction" : {
"id" : null ,
"reseller" : { } ,
"order_id" : null ,
"currency_code" : null ,
"settlement_status" : null ,
"products" : [
{ }
] ,
"invoice_lines" : [
{ }
] ,
"created_at" : "string" ,
"updated_at" : "string"
} ,
"customer_note" : null ,
"gift_message" : null ,
"checkout_disclaimer" : {
"target" : null ,
"required" : null ,
"accepted" : true ,
"content" : null
} ,
"payment" : {
"method" : {
"name" : null ,
"code" : "string" ,
"type" : "prepaid" ,
"transaction_status" : null ,
"transaction_status_name" : "string" ,
"transaction_bank" : null ,
"transaction_slip" : "string" ,
"transaction_sender_name" : null ,
"updated_at" : "string" ,
"cart_payment_request_token" : null
} ,
"invoice" : [
{
"code" : null ,
"value" : null ,
"value_string" : "string" ,
"title" : null
}
] ,
"split_payments" : [
{
"name" : null ,
"code" : null ,
"amount" : 0 ,
"amount_string" : "string"
}
]
} ,
"payment_link" : null ,
"consignee" : {
"name" : null ,
"email" : null ,
"mobile" : null ,
"requires_recipient_address" : true ,
"address_collection_link" : null
} ,
"national_address_capability" : "string" ,
"national_address_review_context" : { } ,
"weight" : null ,
"weight_cost_details" : null ,
"currency" : {
"order_currency" : {
"id" : null ,
"code" : null ,
"exchange_rate" : 0
} ,
"order_store_currency" : {
"id" : null ,
"code" : null ,
"exchange_rate" : 0
}
} ,
"coupon" : {
"code" : null ,
"name" : null ,
"id" : null ,
"is_compliment" : true ,
"free_shipping" : true ,
"discount" : null ,
"discount_string" : "string"
} ,
"coupons" : [
{
"code" : null ,
"name" : null ,
"id" : null ,
"is_compliment" : true ,
"free_shipping" : true ,
"discount" : null ,
"discount_string" : "string"
}
] ,
"is_referral_order" : true ,
"products" : [
{
"id" : "string" ,
"order_product_id" : 0 ,
"parent_id" : null ,
"parent_name" : null ,
"parent_sku" : null ,
"product_class" : null ,
"name" : null ,
"short_description" : {
"ar" : "string" ,
"en" : "string"
} ,
"sku" : null ,
"barcode" : null ,
"hs_code" : "string" ,
"added_via" : "string" ,
"custom_fields" : [
{ }
] ,
"quantity" : null ,
"weight" : {
"value" : 0 ,
"unit" : "kg"
} ,
"is_taxable" : true ,
"is_discounted" : true ,
"vouchers" : [
{
"id" : null ,
"product_id" : null ,
"status" : null ,
"order_id" : null ,
"serial_number" : null ,
"key" : null ,
"pin_code" : null ,
"expires_at" : "string" ,
"updated_at" : "string" ,
"created_at" : "string" ,
"expires_at_formatted" : "string"
}
] ,
"downloadables" : [
{
"download_url" : null ,
"download_limit" : null ,
"download_requests_count" : null ,
"expiration_period" : null ,
"is_external" : null ,
"display_name" : null
}
] ,
"downloadables_zipped" : null ,
"meta" : null ,
"is_external_product" : true ,
"discounts" : null ,
"net_price_with_additions" : null ,
"net_price_with_additions_string" : "string" ,
"price_with_additions" : 0 ,
"price_with_additions_string" : "string" ,
"net_price" : null ,
"net_price_string" : "string" ,
"net_sale_price" : null ,
"net_sale_price_string" : "string" ,
"net_additions_price" : null ,
"net_additions_price_string" : "string" ,
"gross_price" : null ,
"gross_price_string" : "string" ,
"gross_sale_price" : null ,
"gross_sale_price_string" : "string" ,
"price_before" : null ,
"price_before_string" : "string" ,
"total_before" : null ,
"total_before_string" : "string" ,
"gross_additions_price" : 0 ,
"gross_additions_price_string" : "string" ,
"discount_percentage" : 0 ,
"tax_percentage" : 0 ,
"tax_amount" : null ,
"tax_amount_string" : "string" ,
"tax_amount_string_per_item" : "string" ,
"discounted_tax_amount" : 0 ,
"discounted_tax_amount_string" : "string" ,
"discounted_tax_amount_string_per_item" : "string" ,
"price" : null ,
"price_string" : "string" ,
"additions_price" : 0 ,
"additions_price_string" : "string" ,
"total" : null ,
"total_string" : "string" ,
"discounted_total" : 0 ,
"discounted_total_string" : "string" ,
"images" : [
{
"id" : null ,
"origin" : null ,
"thumbs" : { }
}
] ,
"options" : [
null
] ,
"inventory_allocations" : null ,
"review_url" : "string" ,
"group_products" : [
{ }
] ,
"bundle_products" : { }
}
] ,
"products_count" : 0 ,
"products_sum_total_string" : "string" ,
"is_preorder" : true ,
"is_preorder_allocated" : true ,
"language" : null ,
"histories" : [
{
"order_status_id" : null ,
"order_status_name" : "string" ,
"changed_by_id" : null ,
"changed_by_type" : "string" ,
"changed_by_details" : null ,
"comment" : null ,
"created_at" : "string" ,
"humanized_created_at" : "string"
}
] ,
"refunds" : [
{
"id" : "string" ,
"source" : "order_reverse" ,
"order_reverse_id" : null ,
"payment_method" : null ,
"amount" : 0 ,
"currency_code" : null ,
"gateway_refund_id" : null ,
"payment_reference" : null ,
"created_at" : null
}
] ,
"is_reactivated" : true ,
"return_policy" : null ,
"packages_count" : null ,
"inventory_address" : { } ,
"expected_shipping_method_type" : null ,
"reseller_meta" : null ,
"zidship_ticket_number" : null ,
"edits_count" : 0 ,
"can_request_order_due_payment" : true ,
"payments" : [
{
"name" : null ,
"code" : null ,
"type" : "checkout" ,
"status" : "pending" ,
"amount" : 0 ,
"amount_string" : "string" ,
"transaction_reference" : null ,
"payment_link" : { } ,
"created_at" : "string"
}
] ,
"payment_summary" : {
"is_multi_payment" : true ,
"total" : 0 ,
"total_string" : "string" ,
"paid_amount" : 0 ,
"paid_amount_string" : "string" ,
"remaining_amount" : null ,
"remaining_amount_string" : "string"
} ,
"delivered_at" : null ,
"is_marketplace_order" : true ,
"marketplace_commission" : { } ,
"pos_transaction_data" : { } ,
"pos_invoice_number" : null ,
"return_invoice_number" : null ,
"near_pay_transaction_uuid" : null ,
"near_pay_transaction_details" : { } ,
"pos_payment_method_editable" : true ,
"invoice_link" : "string" ,
"payment_network" : null ,
"cashback" : null ,
"digital_products_access_token" : null ,
"preorder_campaign" : {
"id" : null ,
"name" : null ,
"start_date" : null ,
"end_date" : null ,
"release_note" : null
} ,
"nd_cashback" : { } ,
"nd2026" : null
} `
```
