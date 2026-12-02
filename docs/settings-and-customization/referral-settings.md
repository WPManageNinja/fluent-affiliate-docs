---
title: Referral Settings
description: Learn how to configure referral settings in FluentAffiliate. Set up commission rates, referral tracking, cost and tax settings, and recurring commission options for your affiliate program.
---

# Referral Settings

The Referral Settings section allows you to configure the core rules and formats for your affiliate program, including how commissions are calculated, links are structured, and tracking is handled.

## Accessing Referral Settings

To access this section, navigate from your WordPress dashboard to **FluentAffiliate → Settings → Referral Settings**.

### Link & Commission Settings

These settings define the structure of your affiliate links and the default commission rates.

Watch how to build a commission structure that keeps affiliates motivated:

<iframe class="video-embed" src="https://www.youtube.com/embed/Gz6Q8b_W4qk" title="How to Set Up a Commission Structure That Actually Motivates Affiliates | FluentAffiliate" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

* **Referral Variable:** Define the variable used in referral links. The example shown is `ref`.
* **Default Referral Format:** Choose the default format for how referral links will be generated. Here you will get two options for default referral format "Affiliate ID" and "WordPress Username".
* **Rate:** Set the standard commission rate for referrals, which can be a percentage or a fixed amount. The example value is 20 percent.

![Referral Settings](/images/settings-and-customization/referral/referral-settings-overview.webp)

### Financial Formatting

Configure how monetary values and numbers are displayed across the plugin.

* **Currency:** Select the primary currency for your store's transactions and affiliate payouts. "United States Dollar" is the example shown.
* **Payout Method:** This setting allows you to choose how your affiliates will receive their earnings. You can select your preferred method from the dropdown menu:
   * **PayPal:** A common method for sending automated or manual payments via email. Select this option if you want to send payouts through **PayPal Payouts**. To set it up, check out the [PayPal Payouts](/guide/settings-and-customization/paypal-payouts) guide.
   * **Bank Transfer:** If you select this option, affiliates will provide their bank details for payouts instead of an email address.
* **Number Format:** Choose the character style for separating thousands in numerical values. Options include US Style (1,000.00) and EU Style (1.000,00).
* **Currency Symbol Position:** Choose whether the currency symbol appears Before ($10) or After (10$) the amount.

### Tracking & Credit Rules

Define the logic for how affiliates are credited for referrals and how long they are tracked.

* **Credit:** Determine which affiliate receives credit for a referral. You can credit the **First Affiliate** or the **Last Affiliate**.
* **Cookie Duration:** Set the duration of the cookie used to track referrals, specified in days. The example shows a duration of 30 days.
* **Holding Period:** Set how many days a new referral must wait before it can be paid. You can enter any value from 0 to 365 days. Set it to **0** if you want to pay new referrals right away.

![Payout Method and Holding Period](/images/settings-and-customization/referral/holding-period-payout-method.webp)

#### How the Holding Period Works

A holding period gives you time to catch refunds and cancelled orders before you pay a commission. For example, if your store allows refunds within 30 days, you can set the holding period to 30 days.

Here's what happens when a holding period is set:

* A new unpaid referral stays on hold until the holding period ends. You'll see an **On hold until** date under its status on the Referrals page, and the affiliate sees the same date in their affiliate portal.
* When you create a payout, the referrals that are still on hold are left out. The review page tells you how many referrals are on hold and their total amount. Don't worry, they stay unpaid, so a later payout can pay them.
* If you need to pay the referrals that are on hold, check the **Ignore the holding period** option when you create the payout. To learn more, check out the [Payout Management](/guide/admin-portal/payout-management) guide.

### Page, Cost, & Subscription Settings

This section allows you to configure page assignments, cost exclusions, and rules for self-referrals and subscriptions.

* **Affiliate Area:** Select the page you want to use for your affiliate portal. You can use the `[fluent_affiliate_portal]` shortcode on this page. Clicking the plus icon will open an "Add Page" pop-up where you can enter a new "Page Title" and click "Add" to create it.

* **Exclude Shipping:** Enable this option to exclude shipping costs from the calculation of referral commissions.
* **Exclude Tax:** Enable this to exclude tax amounts from the calculation of referral commissions.
* **Disable Self Referral:** Enable this to prevent affiliates from earning commissions on their own purchases. When a self-referral is blocked on a WooCommerce order, FluentAffiliate adds this order note so you can see why no referral was created: `[FluentAffiliate] Self-referral detected. Referral is not recorded.`

#### Affiliate Commission on Subscription Renewal

This feature allows you to reward affiliates for recurring subscription payments. 

>[!Note]
>To use this feature, you need [FluentAffiliate Pro](https://fluentaffiliate.com/pricing/).

 * **Enable Option:** Check the box to award affiliate commissions for subscription renewals.
 * **Renewal Rate:** Set the specific commission rate (Flat or Percentage) for these recurring referrals.
 * **Maximum Renewal Referrals:** Set the maximum number of times an affiliate can earn from a single subscription. Enter 0 for unlimited renewal commissions.
 
 Once activated, you’ll find this feature available in WooCommerce and FluentCart integration settings.

>[!Note]
>Renewal commissions only work when **both** of these settings are turned on:
>
>| Where | Setting | What it controls |
>| --- | --- | --- |
>| **Settings → Referral Settings** | **Affiliate Commission on Subscription Renewal** | The main switch, plus the **Renewal Rate** and **Maximum Renewal Referrals** |
>| **Settings → Integration Settings → FluentCart** (or **WooCommerce**) | **Enable Referrals on Subscription Renewals** | Turns renewals on for that store specifically |


![Subscription Renewal](/images/settings-and-customization/referral/comission-Renewal.webp)

>[!Tip]
>The **Renewal Rate** here is the default for every affiliate. To give one group a different renewal rate, see [Custom Renewal Commissions for Groups](/guide/settings-and-customization/group-settings#custom-renewal-commissions-for-groups).

### Lifetime Commissions

The **Lifetime Commissions** feature allows affiliates to continue earning commissions from customers they originally referred. Once a customer is linked to an affiliate, that affiliate will receive commissions on future purchases made by the customer, even if they return and purchase directly without using a referral link.

>[!Note]
> You must have [FluentAffiliate Pro](https://fluentaffiliate.com/pricing/) installed and activated to use this feature.

 * **Enable Lifetime Commissions:** **Turn** on this option to enable lifetime commissions across your affiliate program. The customer's first purchase will follow your standard commission rules, while future direct purchases will use the lifetime commission settings.
 * **Lifetime Rate:** Set a dedicated lifetime commission rate (either a fixed amount or a percentage) applied to future direct purchases.
 * **Expiration:** Specify how long the affiliate-customer relationship remains active after the initial referral. Enter the number of days the tracking should remain valid. Leave the field empty or set it to **0** to keep the relationship active indefinitely.

After configuring all your choices, click the **Save Settings** button at the bottom of the screen to apply your changes.

![Lifetime Commission](/images/settings-and-customization/referral/lifetime-commission-7.webp)

>[!Tip]
>The **Lifetime Rate** here is the default for every affiliate. To give one group a different lifetime rate, see [Custom Lifetime Commissions for Groups](/guide/settings-and-customization/group-settings#custom-lifetime-commissions-for-groups).
