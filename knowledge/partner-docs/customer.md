---
# Synced from https://docs.zid.sa/customer-19009728d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-customer
title: "Customer"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/customer-19009728d0
tags: [from-docs-site, partner-docs]
language: en
---

> Customer - Zid Docs
# Customer

A customer of the store, as returned by List customers, View customer, Add customer, Update customer and Add bulk customers. Values come from the customer's record in this store and fall back to the customer's account where noted.

###

```
` {
"id" : 0 ,
"name" : null ,
"email" : null ,
"mobile" : null ,
"gender" : "male" ,
"birth_date" : null ,
"verified" : true ,
"is_active" : true ,
"is_cod_enabled" : true ,
"type" : "string" ,
"business_name" : null ,
"source" : null ,
"order_counts" : 0 ,
"tax_number" : null ,
"commercial_registration" : null ,
"points" : null ,
"order_total_payments" : null ,
"last_order_date" : null ,
"created_at" : null ,
"updated_at" : null ,
"city" : {
"id" : 0 ,
"national_id" : null ,
"name" : null ,
"priority" : 0 ,
"country_id" : 0 ,
"country_name" : null ,
"country_code" : null ,
"ar_name" : null ,
"en_name" : null ,
"parent_id" : 0 ,
"region_id" : null
} ,
"nickname" : null ,
"pivotEmail" : null ,
"pivotMobile" : null ,
"total_payments" : 0 ,
"orders_cost_average" : 0 ,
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
} ,
"split_payments" : [
{
"name" : null ,
"code" : null ,
"amount" : 0 ,
"amount_string" : "string"
}
]
} ,
"nd2026" : null
}
] ,
"tags" : [
{
"id" : "497f6eca-6276-4993-bfeb-53cbbbba6f08" ,
"name" : null ,
"store_id" : "string"
}
] ,
"is_added" : null
} `
```
