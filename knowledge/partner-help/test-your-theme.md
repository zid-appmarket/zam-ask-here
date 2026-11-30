---
# Synced from https://help-partner.zid.sa/en/articles/11461482-test-your-theme
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: ph-test-your-theme
title: "Test Your Theme"
product: theme_market
audience: all
status: verified
updated: 2025-05-28
source_url: https://help-partner.zid.sa/en/articles/11461482-test-your-theme
tags: [from-docs-site, partner-help-center]
language: en
---

> This article explains how to test your Zid theme before launch for both public and private themes.
# Step-by-Step: How to Test Your Theme

## 1. Create a Development Store

- Navigate to your **Partner Dashboard** → **Development Stores**.

- Click **Create Store** to generate your dedicated testing environment.

- Once created, your development store will automatically link to your partner account.

💡 Your development store behaves exactly like a merchant store but is intended solely for theme and app testing.

### Benefits of Using the Development Store

By leveraging the development store, you can:

- Identify and fix layout inconsistencies early

- Ensure your theme adheres to merchant expectations

- Catch schema/data errors before submission

- Experience your theme just like an actual merchant would

(https://downloads.intercomcdn.com/i/o/u7vuis4c/1542467158/160a3f6ef1ccffbb8db014ac0118/image+%285%29.png?expires=1796059800&signature=6109db0ad2a5aa3d09814114e49d7d3494eb53fa320afe07576f86f30ae53a68&req=dSUjFM14moBaUfMW1HO4zQRtsRowdV2Jt3xbdjINPX6lqHyVctBQMTyAUcXl%0AYHEiRYd6y6Q5WslcS08%3D%0A)

## 2. Access Your Development Store

- Go to Zid.sa (https://zid.sa/) and log in using your **Development Store credentials** (email and password).

- Alternatively, you can click **Access Dashboard** from the Partner Portal.

## 3. Prepare the Store for Testing

To simulate a fully functional storefront, set up your development store with necessary data:

- **Upload sample product file:**

- Navigate to the **Products** section and import sample products using the provided upload tool.

- This helps you verify how product cards, collections, and filters render.

(https://downloads.intercomcdn.com/i/o/u7vuis4c/1542468666/698d7e8d8cb9c2b6fdc75bd56758/image.png?expires=1796059800&signature=ca18527a499d173da0d5bf0f337b53d8f3bea1f9bfd3be81f0944d8cb120b121&req=dSUjFM14lYdZX%2FMW1HO4ze6pZlZQg2yiyCPByyWXaPtjZZbQ7ZC0aWuBwsMC%0A3GxKmBsZ1QcRGFQn3uY%3D%0A)

- Activate Zid features in the store

- Enable settings such as payment gateways, shipping methods, promotions, and cart rules.

- This allows you to test theme behavior under different store configurations.

## 4. Upload Your Theme to the Store

- Visit the Zid Theme Market (https://web.zid.sa/theme-market)

- Scroll to the **bottom of the page** and click **Upload Theme**

(https://downloads.intercomcdn.com/i/o/u7vuis4c/1542469799/e972ae28669f86d61bb06ef9a08c/image.png?expires=1796059800&signature=85020dd30dd9fa5221091ac48fa2a8d3bec85849907b5dee2d89ad7744ae037f&req=dSUjFM14lIZWUPMW1HO4zUE5gtNs0QQ%2B2qWSmCsTJY%2FY%2FeT%2FrFiQDNdnDhsJ%0AsgLpWDqEXK9GUDsD%2FJk%3D%0A)

Fill out the theme upload form:

- **Theme Name** – Choose a name that clearly identifies your theme.

- **Theme Code** – Provide a unique identifier (e.g., `custom-furniture-v1`).

- **Theme File** – Upload your `.zip` package created using the Zid Theme Packager.

(https://downloads.intercomcdn.com/i/o/u7vuis4c/1542495449/59d3b0512d8d0de812fdbdb42df9/image+%288%29.png?expires=1796059800&signature=ae6db8dbf3e810428df48c40706fcc7d35deef200b7b5844f97d1c78237f1624&req=dSUjFM13mIVbUPMW1HO4zb4nt28dLHZf3u9VWlpZZJCpbGJJa3Tn7mQlbDEo%0ATFwxyROolsnYTk1Bq%2F4%3D%0A)

## 5. Validate Theme Behavior

Once your theme is uploaded, begin a full-cycle test to validate using the testing cases guide (https://www.notion.so/145e2450d22280be9718ce6a426d6f12?pvs=21):

- **Visual Layout**:

- Test responsiveness across devices (mobile, tablet, desktop).

- Check alignment, spacing, fonts, and imagery.

- **Core Components**:

- Product grid, product details page, collections, search results.

- Header and footer configurations.

- Navigation menus and category filters.

- **Custom Blocks**:

- Ensure any custom HTML/Twig blocks render correctly.

- **Interactive Elements**:

- Validate button actions, sliders, tabs, collapsible sections, etc.

- **Checkout Flow**:

- Simulate a full order from cart to checkout using test data.

- **Merchant Settings Compatibility**:

- Adjust store settings and observe how your theme adapts (e.g., store logos, banners, custom CSS, RTL support).

(https://downloads.intercomcdn.com/i/o/u7vuis4c/1542494558/b043c6761380429d77b0dfc2f572/image+%289%29.png?expires=1796059800&signature=ccf3775cbd07d146a59944015ae8e9f07a2076c1c7a67b8e7a0c632bc0bfdff0&req=dSUjFM13mYRaUfMW1HO4zfGERz%2Blhztutsj4BihDp5xzcgbuE0QvfV1V3fom%0Amw9eg4PHPmfkJsg2tVg%3D%0A)

# **Private Themes Flow**

Private themes are not listed publicly and are used by specific stores only. There is **no need to use the Partner Dashboard** for submission or management.

## As a private theme developer, you should:

- Use the Zid theme documentation to **develop your theme**

- Test the theme as public

- Once ready, ask the **target merchant** to:

- Log in to their own store dashboard

- Go to Theme Market (https://web.zid.sa/theme-market)

- Upload the theme from the **Upload Theme** section

- The merchant can now preview and test the theme directly in their store

💡 Note: The testing flow for private themes is the same as public themes—just conducted directly inside a real store, not a dev store.

Related Articles

- Integration and Development Cycle

(https://help-partner.zid.sa/en/articles/8716995-integration-and-development-cycle)

- Theme Type and Appearance

(https://help-partner.zid.sa/en/articles/11471758-theme-type-and-appearance)

- Create & Update Your Public Theme

(https://help-partner.zid.sa/en/articles/11471777-create-update-your-public-theme)

- Create a Private Theme

(https://help-partner.zid.sa/en/articles/11471800-create-a-private-theme)

- Publish Your Theme

(https://help-partner.zid.sa/en/articles/11471817-publish-your-theme)
