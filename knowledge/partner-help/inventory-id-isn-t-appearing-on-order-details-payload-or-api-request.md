---
# Synced from https://help-partner.zid.sa/en/articles/8718056-inventory-id-isn-t-appearing-on-order-details-payload-or-api-request
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: ph-inventory-id-isn-t-appearing-on-order-details-payload-or-api-request
title: "Inventory ID isn't appearing on order details payload or API request"
product: zam
audience: all
status: verified
updated: 2025-08-04
source_url: https://help-partner.zid.sa/en/articles/8718056-inventory-id-isn-t-appearing-on-order-details-payload-or-api-request
tags: [from-docs-site, partner-help-center]
language: en
---
## **Prerequisite**

## 1. **API Documentation Review:**

Start by revisiting the **API documentation (https://docs.zid.sa/)**. Ensure that you are well-acquainted with the expected response format, including the structure and presence of key objects. This step provides a baseline for identifying discrepancies.

## 2. **Verify API Call Parameters:**

Check your API call parameters against the documentation. Confirm that you are sending the correct data and that all required parameters are included. Misconfigurations here can lead to unexpected results.

## **How to solve it: **

## #1 Hint

- **Issue description**:

Inventory ID isn't shown on order details payload or API request

​

- **Reason:**

Please double-check the process of changing the order status if the order was not changed to ready then the inventory address wasn't selected and wouldn't be passed in order payload

​

- **How to solve it**:

- You need to check the history of order status change

## Need a further help?

connect with us via chat support and share the cURL command. This will enable us to conduct a more in-depth analysis and provide thorough support.

(https://downloads.intercomcdn.com/i/o/908115027/26b16809a6cf4ee47c4012ee/IMG_20231112_195857.png?expires=1796059800&signature=fded1f10a72f62c8492988a3bf2ee45611f6a09efcb2205eca0273b4ce653eb4&req=fSAvF8h7nYNYFb4f3HP0gK1Y6vUXb9tDnc2W4OjU4QluZirSciT8%2BJssB6CB%0AK52pXGxpCCQ%2BazLeeg%3D%3D%0A)

Related Articles

- If you got a bad request in Create a new product endpoint

(https://help-partner.zid.sa/en/articles/8718008-if-you-got-a-bad-request-in-create-a-new-product-endpoint)

- Error message Changing order status disallowed / لا يمكن تغيير حالة الطلب

(https://help-partner.zid.sa/en/articles/8718012-error-message-changing-order-status-disallowed-لا-يمكن-تغيير-حالة-الطلب)

- Inventory address not found in calling List Store Locations endpoint

(https://help-partner.zid.sa/en/articles/8718029-inventory-address-not-found-in-calling-list-store-locations-endpoint)

- No such user - Unauthorized request

(https://help-partner.zid.sa/en/articles/8718037-no-such-user-unauthorized-request)

- Invalid order status

(https://help-partner.zid.sa/en/articles/8718076-invalid-order-status)
