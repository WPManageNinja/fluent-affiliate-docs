---
title: WooCommerce Integration with FluentAffiliate
description: Learn how to integrate FluentAffiliate with WooCommerce. Set up affiliate commissions for product sales, configure commission rates, and track affiliate performance in your WooCommerce store.
---

# WooCommerce Integration with FluentAffiliate

WooCommerce is one of the most popular e-commerce plugins for WordPress, helping you build and manage a powerful online store. When you connect WooCommerce with FluentAffiliate, you can launch a full-featured affiliate program to boost your sales, track commissions, and manage affiliate payments with ease.

This guide will walk you through every step of integrating WooCommerce with FluentAffiliate.

> [!NOTE]
> WooCommerce is a pro feature of FluentAffiliate. To use it, you need FluentAffiliate Pro.
>              
> To get started, you first need to have the WooCommerce plugin installed and activated on your WordPress website.

Follow along with the full integration walkthrough:

<iframe class="video-embed" src="https://www.youtube.com/embed/4NhKb2wU1Sw" title="How to Integrate FluentAffiliate with WooCommerce in WordPress" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## Enable the WooCommerce Integration

The first step is to activate the WooCommerce module within your FluentAffiliate settings. Once WooCommerce is running on your site, you can connect it to FluentAffiliate.

1. Go to your **FluentAffiliate Dashboard** and click on the **Settings** tab in the top menu.
2. From the menu on the left, select **Integration Settings**.
3. You will see a list of available integrations. Find **WooCommerce** and click the **toggle** button next to it to turn it on.

Your WooCommerce integration is now active, allowing affiliates to earn referral commissions on your products.

Once the toggle is active, a **Manage** link will appear. Click this link to configure your WooCommerce-specific affiliate settings.

![Integration Settings](/images/integrations/woocommerce/integration-setup-options.webp)

## Configure WooCommerce Settings

In the management panel, you can fine-tune how commissions work for your WooCommerce store.

Here are the available options:

* **Enable Affiliate Integration for WooCommerce:** This checkbox acts as the master switch for the integration. Ensure it is checked.
* **Add Affiliate Dashboard in WooCommerce Account Menu:** Check this box to show the affiliate dashboard as a menu item in the customer's WooCommerce **My Account** area.
* **Enable Branded Coupon Codes for affiliates:** When you enable this, you can offer branded coupon codes to your affiliates. This allows them to promote products with unique discount codes, giving them another powerful marketing tool. You can manage these codes in the **Discount Codes** editor in WooCommerce.

![Branded Coupon Code](/images/integrations/woocommerce/enable-branded-coupon-code.webp)

For example, this is perfect if you want to give a special coupon code to a social media influencer who is also one of your affiliates. To assign a coupon to a specific affiliate, follow these steps:

 1. From your WordPress dashboard, navigate to **Marketing** > **Coupons**.

 2. You can either create a new coupon or edit an existing one.

 3. On the coupon editor page, scroll down to the **Coupon data** box and find the **FluentAffiliate Coupon** section.

 4. Click on the dropdown field and select the **affiliate's** name from the list.

 5. **Save** the coupon. Now, when this coupon is used for a purchase, the selected affiliate will automatically be credited with the referral.

  > [!Note] 
 > Before you can assign a coupon, the user must already be an approved affiliate in your FluentAffiliate program.

![Branded Coupon Code](/images/integrations/woocommerce/woocommerce-fluentaffiliate-coupon.webp)


* **Enable custom rate for specific product or categories:** This is a powerful feature that lets you override your default commission rate. Check this box if you want to set special commission rates for specific products or entire product categories.

After that, click on the **+ Add New Group** button. You will find two tabs to choose how you want to apply this custom rate: **By Specific Products** or **By Specific Categories**.

![Integration Settings](/images/integrations/woocommerce/configure-woocommerce-settings.webp)

>[!Note]
> This feature gives you the flexibility to offer different commission rates for different products. For example, you could offer a higher commission on a new product as an incentive for affiliates to promote it more heavily.

* **Select Products:** In the Select field, begin typing the name of the product you want to set a custom rate for and choose it from the list.

* **Select Rate:** Enter the new commission value (e.g., 20 for 20% or $20). Next, use the dropdown menu to choose if the rate is a Percentage (%) of the sale or a Fixed dollar amount.

* **Save Settings:** Once you have configured all your custom rates, click the **Save Settings** button to make them live.

You can select multiple custom rate types for products or categories by clicking the **+ Add New Group** button. Also, you can delete the affiliate rates by clicking the delete icon in the top right corner.

![Integration Settings](/images/integrations/woocommerce/select-product-rate.webp)

* **Enable Referrals on Subscription Renewals:** Check this box to also award commissions on subscription renewal payments. This requires the WooCommerce Subscriptions plugin, FluentAffiliate Pro, and the **Enable Option** under Affiliate Commission on Subscription Renewal in Referral Settings; otherwise this checkbox is hidden. Once enabled, you can also turn on a separate custom rate for specific products or categories on renewals. To learn how renewal rates work globally, see [Referral Settings](/guide/settings-and-customization/referral-settings).

## Generate an Affiliate Link

Once you've finished setting up your **WooCommerce** product settings, it's time to generate your [affiliate link](/guide/affiliate-portal/generating-affiliate-links).

Whenever a customer makes a purchase through this link, the affiliate will earn a commission based on the rates you’ve set up.

## Troubleshooting Common Issues

If you encounter any issues, here are some solutions to common problems:


* **Affiliate Links Not Generating:** Verify that the product URL you are using is correct and the page is publicly accessible.

* **Referral Not Recorded for an Order:** Open the order in **WooCommerce → Orders** and check the order notes. If you see `[FluentAffiliate] Self-referral detected. Referral is not recorded.`, the buyer is the affiliate themselves, and **Disable Self Referral** is on in [Referral Settings](/guide/settings-and-customization/referral-settings). This is expected behavior. Turn that option off if you want affiliates to earn on their own purchases.

* **Renewal Commissions Not Recorded:** Renewal commissions only work when **both** settings are on: **Affiliate Commission on Subscription Renewal** in **Settings → Referral Settings** (the main switch, plus the Renewal Rate and Maximum Renewal Referrals), and **Enable Referrals on Subscription Renewals** in **Settings → Integration Settings → WooCommerce**. The WooCommerce Subscriptions plugin is also required.

* **Conflicting Rates:** If a product-specific rate isn't being applied as expected, review your rules to ensure there isn't an overlap with a category-wide rate that might be taking precedence.