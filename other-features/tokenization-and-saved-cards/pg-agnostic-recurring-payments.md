---
description: Make recurring payments across processors
hidden: true
icon: arrows-repeat
metaLinks:
  alternates:
    - pg-agnostic-recurring-payments.md
---

# PG Agnostic Card Forwarding

### How does PG agnostic MITs work?

The CIT used to set up recurring payments via MIT uses the PG token. This introduces a connector stickiness since the recurring payments can only go through the connector which issued the token.

To mitigate this we would be storing the Network Transaction ID which will be a chaining identifier for the CIT in which the payment method was saved for off-session payments.

In the following MIT payments basis the enablement of the feature and the availability of Network Transaction ID Juspay Hyperswitch will route your payments to the eligible set of connectors. (This will also be used for retries)

<figure><img src="../../.gitbook/assets/Screenshot 2024-02-01 at 3.58.28 AM.png" alt=""><figcaption><p>MIT payment flow</p></figcaption></figure>

### Supported Payment processors

Processors that support card payments with a network transaction ID include the following.

* Stripe
* Adyen
* Cybersource
* Checkout.com
* Authorize.net

For example, you can save a card with Checkout.com and charge it later through Authorize.net. Use the same customer ID and send `"confirm": true`, `"off_session": true` and `"recurring_details": {"type": "payment_method_id", "data": "pm_..."}` with the saved card's ID. See [Recurring payments](../../integration-guide/payment-suite/payments/recurring-payments.md) for both requests.

#### Charge a saved card through another processor

1. Save the card on the first payment. Send `customer_id`, `"setup_future_usage": "off_session"` and `customer_acceptance`. Store the `payment_method_id` from the response.
2. Choose the processor for the later charge. Either activate a [routing rule](../../integration-guide/workflows/intelligent-routing/rule-based-routing.md#create-and-activate-a-rule-with-the-v1-api) for the second processor, or send `routing` in the charge with both `connector` and `merchant_connector_id`.
3. Charge the saved card.

```bash
curl --request POST \
  --url https://sandbox.hyperswitch.io/payments \
  --header 'Content-Type: application/json' \
  --header 'api-key: <your_secret_key>' \
  --data '{
    "amount": 10000,
    "currency": "USD",
    "confirm": true,
    "customer_id": "cus_123",
    "off_session": true,
    "recurring_details": { "type": "payment_method_id", "data": "pm_..." }
  }'
```

4. Check `connector` in the response. It names the processor that took the payment. A `routing` object without `merchant_connector_id` is accepted and has no effect, so the payment can go to the first processor and still return `succeeded`.

#### Charge a card with a network transaction ID from another processor

Use this when the card is not saved in Hyperswitch and you hold the card details and the network transaction ID from your earlier processor.

```bash
curl --request POST \
  --url https://sandbox.hyperswitch.io/payments \
  --header 'Content-Type: application/json' \
  --header 'api-key: <your_secret_key>' \
  --data '{
    "amount": 10000,
    "currency": "USD",
    "confirm": true,
    "off_session": true,
    "payment_method": "card",
    "payment_method_type": "credit",
    "recurring_details": {
      "type": "network_transaction_id_and_card_details",
      "data": {
        "card_number": "4242424242424242",
        "card_exp_month": "10",
        "card_exp_year": "30",
        "card_holder_name": "Jo Doe",
        "network_transaction_id": "<network_transaction_id>"
      }
    }
  }'
```

`"payment_method": "card"` is required at the top level of this request. Without it the server answers `400` `IR_39` with `No eligible connector was found for the current payment method configuration`, even when a supporting processor is connected. The card details go inside `recurring_details.data`, not in `payment_method_data`.

In case you wish more processors to be covered for PG Agnostic Recurring Payments, please submit a feature request [here](https://github.com/juspay/hyperswitch/discussions/new?category=ideas-feature-requests).

### How to enable PG agnostic MITs?

To start routing MIT payments across all supported connectors in addition to the connector through which the recurring payment was set up, use the below API to enable it for a business profile

```bash
curl --location 'https://sandbox.hyperswitch.io/account/<merchant_id>/business_profile/<profile_id>/toggle_connector_agnostic_mit' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'api-key: <enter your Hyperswitch API key here>' \
--data '{
    "enabled": true
}'
```

For card routing with a network transaction ID, save the card with `setup_future_usage: off_session` and ensure a network transaction ID is stored. The destination connector must be enabled for network transaction IDs in your deployment.

### FAQs

#### 1. How are authentication rates affected in PG agnostic MITs?

Network Transaction ID which is provided by the card network itself is a reference to the original payment authenticated by the customer and authorized for recurring payments. Hence the MIT exemption is expected to have better auth rates with this.

So the internal precedence would be to try the payment with Network Transaction ID if present else the corresponding PG token would be used.

#### 2. How do I configure a routing rule so that all CITs are routed through one connector and all MITs through another?

The [Hyperswitch dashboard](https://app.hyperswitch.io/dashboard/routing/rule) provides UI to configure routing rules for PG Agnostic Recurring Payments. You can choose the profile for which you wish to configure the rule in the Smart Routing Configuration.

Then, you can configure the rule as shown below using the metadata field in the Rule-Based Configuration.

<figure><img src="../../.gitbook/assets/Routing rule for pg agnostic recurring payments.png" alt=""><figcaption></figcaption></figure>

This rule would be used in conjunction with the other active routing rules that you have configured.

Once the rule is configured, you would need to send the following metadata as per the payment request:

-> Metadata to be sent in CITs

```
"metadata": {
    "is_cit": "true"
}
```

-> Metadata to be sent in MITs

```
"metadata": {
    "is_mit": "true"
}
```

According to the above configured rule all the CITs for the specific business profile should be routed through Stripe and MITs through Adyen.
