---
description: Quick answers to commonly asked questions about Hyperswitch
metaLinks:
  alternates:
    - faqs.md
---

# FAQs

{% hint style="info" %}
This section covers the frequently asked questions you might have around Juspay Hyperswitch product, features, payment process, PCI compliance, WooCommerce, etc. We regularly update the common questions here.
{% endhint %}

**Is my customer information shared with other plugin users?**

No. Hyperswitch WooCommerce plugin does not share customer data across other plugin users. Your customers' cards will be stored in a PCI compliant card vault powered by [Hyperswitch](https://hyperswitch.io/)

**What will happen to my customers' saved cards, if I move out of Hyperswitch?**

If for any reason you happen to move out of Hyperswitch, you will be facilitated with the process of migrating the cards to any PCI compliant entity as you might wish.

**Who built and maintains the plugin?**

The plugin is built and maintained by Juspay Technologies - a leading payment orchestrator processing 50 Million transactions per day and backed by funding from Accel Partners and Softbank.

**How can I customize the payment sheet as per my branding?**

The plugin ensures that the payment sheet automatically blends into the website's theme by fetching the basic style attributes from the page. However, attributes of the payment sheet such as font family, text and background color etc can be customized by modifying the _"Appearance"_ object present in the Payment settings.

**How will I receive chargeback notifications?**

This feature is currently being developed by Hyperswitch where any chargeback/refund notifications would be sent via Webhooks to your WordPress server, which would then update the order status accordingly. Provided that Webhooks are enabled and Payment Response Hash Key is correctly configured, you would be able to receive these notifications realtime.

**How do I cancel orders and trigger refunds with the Hyperswitch plugin?**

Orders can be refunded from the Order Details page in your WP Admin dashboard. Click "Refund", enter the amount, and choose "Refund via Hyperswitch" (not "Refund manually"). When the full amount is refunded, the order status is automatically updated to _"Refunded."_

**Does the Hyperswitch plugin support multiple languages?**

Currently, en-US is the only supported language.

**How much will Hyperswitch charge me for using the plugin?**

The plugin is free to install. Hyperswitch pricing depends on your plan. See the current plans [here](https://hyperswitch.io/pricing).

**How do I enable/ disable payment methods on the plugin?**

Different payment methods across Payment Processors can be enabled/disabled on the Hyperswitch Dashboard.

**Are my other plugins compatible with the Hyperswitch plugin?**

This plugin can be used along with other payment plugins. However, we would advise **not** to use other payment plugins for better customer experience.

WooCommerce is not explicitly built to handle embedded checkouts so we had to build support for this in our plugin. Different extensions implement/expand the functionality in slightly different ways and there is always a small risk that compatibility problems may arise.

Our ambition is always that our plugins should be compatible with as many functions and extensions as possible. We work actively with this and release regular updates that lead to a better experience, both for you as an e-retailer but also for your customers.

Please feel free to drop a request to [support.global@juspay.io](mailto:support.global@juspay.io) with the name of the plugin for which you need compatibility.
