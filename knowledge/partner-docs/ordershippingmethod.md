---
# Synced from https://docs.zid.sa/ordershippingmethod-19009739d0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-ordershippingmethod
title: "OrderShippingMethod"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/ordershippingmethod-19009739d0
tags: [from-docs-site, partner-docs]
language: en
---

> OrderShippingMethod - Zid Docs
# OrderShippingMethod

Shipping method of the order. When the shipping method record can no longer be found, `id` is null and `order_shipping_status` and `inventory_address` are absent. In list responses tracking and waybill are not looked up, so `tracking.*` and `waybill_tracking_id` are null and `waybill` only carries a label already stored on the order.

###

```
` {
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
} `
```
