---
description: Accept debit and credit card payments on your application
icon: credit-card
metaLinks:
  alternates:
    - cards.md
---

# Cards

![logo\_discord](https://hyperswitch.io/logos/logo_diners.svg) ![logo\_discord](https://hyperswitch.io/logos/logo_visa.svg) ![logo\_discord](https://hyperswitch.io/logos/logo_mastercard.svg) ![logo\_discord](https://hyperswitch.io/logos/logo_amex.svg)

Juspay Hyperswitch supports credit and debit card payments through all our payment processor connectors. We accept cards from all major global and local card networks, such as Visa, Mastercard, American Express, Diners, Discover, JCB, Union Pay, etc. While Hyperswitch supports card payments in 135+ currencies and 150+ countries, each of these connectors and networks has limitations in terms of the number of countries and currencies they support.

Apart from regular one-time payments, Hyperswitch supports saving a card, recurring payments, and placing a hold for later capture.

### Integration Steps

1. Go to Hyperswitch dashboard and to connectors tab [here](https://app.hyperswitch.io/dashboard/connectors) and enable card.

When you send card details to create or confirm a payment, include `"payment_method": "card"` and set `payment_method_type` to `credit` or `debit`. Without the subtype, the payment can succeed but a refund or a later off-session charge can fail.

### Saved Cards

You could use Hyperswitch's PCI Compliant secure vault to safely store your customers' card data and retrieve them when they return to pay on your website/app. In addition, our hyper SDK has a checkbox on the payment page that you can use to take customers' consent to store their card data. To save a card through the API, send `customer_id`, `setup_future_usage` and `customer_acceptance` when you create and confirm the payment. Without the customer's consent, the payment can succeed without saving the card. This feature comes with [Unified Checkout](../../../../integration-guide/payment-experience/payment/web/).

The Saved cards feature comes out of the box without any additional integration steps. The Unified Checkout SDK will fetch the saved cards details and show them to your users. All you need to do is create a customer or send a customer id when you call the Payments API. The cards belonging to that customer ID are securely stored and retrived from the card vault.

Follow the below guide to learn how to make a saved card payment using Hyperswitch

{% content-ref url="../../../tokenization-and-saved-cards/" %}
[tokenization-and-saved-cards](../../../tokenization-and-saved-cards/)
{% endcontent-ref %}

### Recurring Payments - Mandate through cards

Hyperswitch supports the creation of mandates for card transactions through various payment processors to collect card information from the customer and authorize a mandate. The mandate can then be charged against at specific intervals and specific amounts based on the mandate setup.

Follow the below guide to learn how to make a recurring payment with Hyperswitch

{% content-ref url="../../../../integration-guide/payment-suite/payments/save-a-payment-method/" %}
[save-a-payment-method](../../../../integration-guide/payment-suite/payments/save-a-payment-method/)
{% endcontent-ref %}

### Auth and Capture

By default, all payments are auto-captured during authorization in Hyperswitch, but you can choose to separate capture from authorization by manually capturing an authorized payment later. Set `capture_method` to `manual` when you create the payment for a single capture or `manual_multiple` for several captures. After authorization, call `POST /payments/{payment_id}/capture` with `amount_to_capture` for each capture.
