---
description: Setting up and managing recurring payments
metaLinks:
  alternates:
    - ./
---

# Saving Payment Method

Juspay Hyperswitch supports the following ways of saving a payment method used in a successful payment:

1. Saving for future customer on-session payments (COF-CIT)
2. Saving for future customer off-session payments (MIT)

{% hint style="info" %}
A payment can succeed without saving the card. To save it, provide the customer ID and the customer's consent (`customer_acceptance`) by confirmation. In a single server-side request, send consent alongside `setup_future_usage`. If you confirm separately, send consent with the card in `POST /payments/{payment_id}/confirm`. Use the actual time, IP address and user agent for online consent.

To check that the card was saved, list the customer's payment methods with `GET /customers/{customer_id}/payment_methods` and your secret key. The card appears in `customer_payment_methods`. If the list is empty after a `succeeded` payment, the request usually did not include `customer_acceptance` or `customer_id`. The `payment_method_id` field of the payment response can be `null` for a card saved with `"setup_future_usage": "on_session"`, so do not use it as the only check.
{% endhint %}

### Saving a payment method for future on-session payments (COF CIT)

To improve conversion rates and eliminate friction for the customer during checkout, you can save the customer's card so that they wouldn't have to enter the card details every time. This also minimises the risk of the customer entering incorrect card details.

Saving for future on-session payments implies that the customer will be available online during the checkout and can authenticate the payment by entering CVV or complete 3DS verification. These are known as Card-on-File Customer Initiated Transactions (COF-CIT).

This is typically limited for card payment methods and not for wallets (viz. Apple Pay) and other APMs.

### To save a customer's payment method used in a successful transaction for future CIT payments:

<details>

<summary>Follow Steps for SDK integration</summary>

Pass the following field in the `/payments` create request to indicate your intention to save the payment method

```bash
curl --location 'https://sandbox.hyperswitch.io/payments' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'api-key: <enter your Hyperswitch API key here>' \
--data-raw '{
    "amount": 6540,
    "currency": "USD",
    "profile_id": "<profile_id>",
    "setup_future_usage": "on_session",
    "customer_id": "customer123",
    "description": "Its my first payment request",
    "return_url": "https://example.com"
}'
```

{% hint style="info" %}
**Note:** Ensure to enable this functionality using the [_displaySavedPaymentMethodsCheckbox_](../../../payment-experience/pay-then-vault/web/customization.md) property during SDK integration
{% endhint %}

When the customer selects the save card checkbox, check that the SDK sends `customer_acceptance` in `POST /payments/{payment_id}/confirm`.

<figure><img src="../../../../.gitbook/assets/Screenshot 2024-04-18 at 12.49.35 PM.png" alt="Card payment form with an arrow pointing to the Save card details checkbox" width="375"><figcaption><p>The customer's consent to save their card is expressed through this checkbox</p></figcaption></figure>

</details>

<details>

<summary>Follow Steps For API Integration</summary>

Create and confirm the payment in one request. This example uses a test credit card.

```bash
curl --location 'https://sandbox.hyperswitch.io/payments' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'api-key: <enter your Hyperswitch API key here>' \
--data-raw '{
    "amount": 10000,
    "currency": "USD",
    "confirm": true,
    "customer_id": "customer123",
    "setup_future_usage": "on_session",
    "customer_acceptance": {
        "acceptance_type": "online",
        "accepted_at": "2026-12-11T10:00:00Z",
        "online": {
            "ip_address": "127.0.0.1",
            "user_agent": "Mozilla/5.0"
        }
    },
    "payment_method": "card",
    "payment_method_type": "credit",
    "payment_method_data": {
        "card": {
            "card_number": "4242424242424242",
            "card_exp_month": "10",
            "card_exp_year": "2030",
            "card_holder_name": "Jo Doe",
            "card_cvc": "123"
        }
    }
}'
```

</details>

***

### Saving a payment method for future MIT payments

Let's say, you want to save a customer's payment method to charge them at a later point without the need for additional cardholder authentication. This is done by raising an MIT (Merchant Initiated Transaction) exemption to the card network by the payment processor with reference to an initial transaction where the customer has authorised recurring charges. These are typically used when you want to charge a customer periodically/sporadically with a flexibility on the amount to be charged and number of charges.

Based on the payment processors support, this functionality is also available for other payment methods like Apple Pay and Google Pay Wallets.

#### To save a customer's payment method used in a successful transaction for future MIT payments:

<details>

<summary>Follow Steps for SDK integration</summary>

Pass the following field in the `/payments` create request to indicate your intention to save the payment method

```bash
curl --location 'https://sandbox.hyperswitch.io/payments' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'api-key: <enter your Hyperswitch API key here>' \
--data-raw '{
    "amount": 6540,
    "currency": "USD",
    "profile_id": "<profile_id>",
    "setup_future_usage": "off_session",
    "customer_id": "customer123",
    "description": "Its my first payment request",
    "return_url": "https://example.com"
}'
```

When the customer selects the save card checkbox, check that the SDK sends `customer_acceptance` in `POST /payments/{payment_id}/confirm`.

{% hint style="info" %}
**Note:** Ensure to enable this functionality using the [_displaySavedPaymentMethodsCheckbox_](../../../payment-experience/pay-then-vault/web/customization.md) property during SDK integration
{% endhint %}

After successful confirmation, store the `payment_method_id` for subsequent MIT payments. You can also retrieve the payment to check for this ID.

```bash
curl --location 'https://sandbox.hyperswitch.io/payments/<payment_id>' \
--header 'Accept: application/json' \
--header 'api-key: <enter your Hyperswitch API key here>'
```

</details>

<details>

<summary>Follow Steps for API integration</summary>

Create and confirm the payment in one request. This example uses a test credit card.

```bash
curl --location 'https://sandbox.hyperswitch.io/payments' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'api-key: <enter your Hyperswitch API key here>' \
--data-raw '{
    "amount": 10000,
    "currency": "USD",
    "confirm": true,
    "customer_id": "customer123",
    "setup_future_usage": "off_session",
    "customer_acceptance": {
        "acceptance_type": "online",
        "accepted_at": "2026-12-11T10:00:00Z",
        "online": {
            "ip_address": "127.0.0.1",
            "user_agent": "Mozilla/5.0"
        }
    },
    "payment_method": "card",
    "payment_method_type": "credit",
    "payment_method_data": {
        "card": {
            "card_number": "4242424242424242",
            "card_exp_month": "10",
            "card_exp_year": "2030",
            "card_holder_name": "Jo Doe",
            "card_cvc": "123"
        }
    }
}'
```

After successful confirmation, store the `payment_method_id` for subsequent MIT payments. You can also retrieve the payment to check for this ID.

```bash
curl --location 'https://sandbox.hyperswitch.io/payments/<payment_id>' \
--header 'Accept: application/json' \
--header 'api-key: <enter your Hyperswitch API key here>'
```

</details>

***

### Using a saved payment method to do a MIT payment

Use the same business profile for setup and later charges. If that profile is not the default, send its `profile_id` in both requests.

Use the same customer ID and the `payment_method_id` from the initial payment. Send the ID in `recurring_details.data` in a new `POST /payments` request.

```json
{
    "amount": 10000,
    "currency": "USD",
    "confirm": true,
    "customer_id": "customer123",
    "off_session": true,
    "recurring_details": {
        "type": "payment_method_id",
        "data": "pm_..."
    }
}
```

To get all the payment methods saved for a customer use the [List Customer Payment Methods](https://api-reference.hyperswitch.io/v1/payment-methods/list-payment-methods-for-a-customer) API.

```bash
curl --request GET \
  --url https://sandbox.hyperswitch.io/customers/{customer_id}/payment_methods \
  --header 'api-key: <api-key>'
```

***

### Processing MIT Payments Without a Saved Payment Method

If you are PCI-compliant and store the customer's card details, you can charge the card with its original network transaction ID. The examples below show the body for `POST /payments/{payment_id}/confirm` on an unconfirmed payment. Replace the placeholders with the values for your transaction.

```json
{
    "off_session": true,
    "payment_method": "card",
    "payment_method_type": "credit",
    "recurring_details": {
        "type": "network_transaction_id_and_card_details",
        "data": {
            "card_number": "4242424242424242",
            "card_exp_month": "10",
            "card_exp_year": "2030",
            "card_holder_name": "joseph Doe",
            "network_transaction_id": "<network_transaction_id>"
        }
    }
}
```

***

### MIT with an externally vaulted card

If you hold the customer's card in an external vault, you can run MIT payments by referencing the card through its vault alias instead of passing the card number. Send the vault alias together with the network transaction id from the initial transaction, and for Mastercard payments include the transaction link ID if available.

```json
{
    "off_session": true,
    "payment_method": "card",
    "payment_method_type": "credit",
    "recurring_details": {
        "type": "network_transaction_id_and_vault_card_details",
        "data": {
            "vault_card_data": {
                "card_number": "<vault_alias>",
                "card_exp_month": "10",
                "card_exp_year": "2030",
                "card_holder_name": "joseph Doe"
            },
            "network_transaction_id": "<network_transaction_id>",
            "transaction_link_id": "<transaction_link_id>"
        }
    }
}
```

The `card_number` field inside `vault_card_data` carries the vault alias rather than the card number itself, per the `NetworkTransactionIdAndVaultCardDetails` contract. Alongside the alias it accepts the card expiry and optional descriptors such as `card_holder_name`, `card_network`, and `card_issuer`.

***

### MIT with a network token and external vault card fallback

If you hold both a network token and the card in an external vault, you can attempt the MIT with the network token first. If the token attempt is declined in a way the network flags as retryable on the card, Hyperswitch retries the payment using the vault card alias. The fallback runs only when clear-PAN retries are enabled on the business profile (`is_clear_pan_retries_enabled`); with it off, a declined token attempt is final. Both attempts share the same network transaction ID. Omit the optional `transaction_link_id` if unavailable.

```json
{
    "off_session": true,
    "payment_method": "card",
    "payment_method_type": "credit",
    "recurring_details": {
        "type": "network_token_with_vault_card_fallback",
        "data": {
            "network_token": {
                "network_token": "<network_token>",
                "token_exp_month": "05",
                "token_exp_year": "30",
                "card_holder_name": "joseph Doe"
            },
            "network_transaction_id": "<network_transaction_id>",
            "transaction_link_id": "<transaction_link_id>",
            "vault_card_data": {
                "card_number": "<vault_alias>",
                "card_exp_month": "10",
                "card_exp_year": "2030",
                "card_holder_name": "joseph Doe"
            }
        }
    }
}
```

***

### All supported recurring_details types

The `recurring_details` object accepts the following `type` values: `mandate_id`, `payment_method_id`, `processor_payment_token`, `network_transaction_id_and_card_details`, `network_transaction_id_and_network_token_details`, `network_transaction_id_and_decrypted_wallet_token_details`, `network_transaction_id_and_vault_card_details`, `card_with_limited_data`, and `network_token_with_vault_card_fallback`. This guide walks through the most common ones. The [confirm payment API reference](https://api-reference.hyperswitch.io/v1/payments/payments--confirm) carries the full request and response schemas.
