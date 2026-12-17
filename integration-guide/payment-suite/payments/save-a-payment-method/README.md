---
description: Setting up and managing recurring payments
icon: repeat
metaLinks:
  alternates:
    - ./
---

# Saving Payment Method

Juspay Hyperswitch supports the following ways of saving a payment method used in a successful payment:

1. Saving for future customer on-session payments (COF-CIT)
2. Saving for future customer off-session payments (MIT)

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
    "profile_id": <enter the relevant profile id>,
    "setup_future_usage":"on_session", 
    "customer_id": "customer123",
    "description": "Its my first payment request",
    "return_url": "https://example.com", // 
}'
```

{% hint style="info" %}
**Note:** Ensure to enable this functionality using the [_displaySavedPaymentMethodsCheckbox_](https://docs.hyperswitch.io/hyperswitch-cloud/integration-guide/web/customization#id-6.-handle-saved-payment-methods) property during SDK integration
{% endhint %}

If you are using the Hyperswitch SDK, the `customer_acceptance` is sent in the `/payments/:id:/confirm` request on the basis of customer clicking the save card radio button

<figure><img src="../../../../.gitbook/assets/Screenshot 2024-04-18 at 12.49.35 PM.png" alt="Card payment form with an arrow pointing to the Save card details checkbox" width="375"><figcaption><p>The customer's consent to save their card is expressed through this checkbox</p></figcaption></figure>

</details>

<details>

<summary>Follow Steps For API Integration</summary>

**Step 1 --**

Pass the following field in the `/payments` create request to indicate your intention to save the payment method

```bash
curl --location 'https://sandbox.hyperswitch.io/payments' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'api-key: <enter your Hyperswitch API key here>' \
--data-raw '{
    "amount": 6540,
    "currency": "USD",
    "profile_id": <enter the relevant profile id>,
    "setup_future_usage":"on_session", 
    "customer_id": "customer123",
    "description": "Its my first payment request",
    "return_url": "https://example.com", // 
}'
```

**Step 2 --**

During the payment confirm call pass the customer's consent to store the card in the request

```bash
"customer_acceptance": {
        "acceptance_type": "online",
        "accepted_at": "1963-05-03T04:07:52.723Z",
        "online": {
            "ip_address": "in sit",
            "user_agent": "amet irure esse"
        }
    }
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
    "profile_id": <enter the relevant profile id>,
    "setup_future_usage":"off_session", 
    "customer_id": "customer123",
    "description": "Its my first payment request",
    "return_url": "https://example.com", // 
}'
```

If you are using the Hyperswitch SDK, the `customer_acceptance` is sent in the `/payments/:id:/confirm` request on the basis of customer clicking the save card radio button

{% hint style="info" %}
**Note:** Ensure to enable this functionality using the [_displaySavedPaymentMethodsCheckbox_](https://docs.hyperswitch.io/hyperswitch-cloud/integration-guide/web/customization#id-6.-handle-saved-payment-methods) property during SDK integration
{% endhint %}

Retrieve the `payment_method_id` that was created against the above payment by retrieving the payment. You will get the payment\_method\_id in the response. Store this ID for making subsequent MIT payments.

```bash
curl --location 'https://sandbox.hyperswitch.io/payments/<pass the payment_id>' \
--header 'Accept: application/json' \
--header 'api-key: <enter your Hyperswitch API key here>' \
```

</details>

<details>

<summary>Follow Steps for API integration</summary>

Pass the following field in the `/payments` create request to indicate your intention to save the payment method

```bash
curl --location 'https://sandbox.hyperswitch.io/payments' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'api-key: <enter your Hyperswitch API key here>' \
--data-raw '{
    "amount": 6540,
    "currency": "USD",
    "profile_id": <enter the relevant profile id>,
    "setup_future_usage":"off_session", 
    "customer_id": "customer123",
    "description": "Its my first payment request",
    "return_url": "https://example.com", // 
}'
```

During the payment confirm call pass the customer's consent to store the card in the request

```bash
"customer_acceptance": {
        "acceptance_type": "online",
        "accepted_at": "1963-05-03T04:07:52.723Z",
        "online": {
            "ip_address": "in sit",
            "user_agent": "amet irure esse"
        }
    }
```

Retrieve the `payment_method_id` that was created against the above payment by retrieving the payment. You will get the payment\_method\_id in the response. Store this ID for making subsequent MIT payments.

```bash
curl --location 'https://sandbox.hyperswitch.io/payments/<pass the payment_id>' \
--header 'Accept: application/json' \
--header 'api-key: <enter your Hyperswitch API key here>' \
```

</details>

***

### Using a saved payment method to do a MIT payment

Once a customer's payment method is saved for MIT payments you can start charging the customer by sending the following details in the `/payments` request

<pre class="language-bash"><code class="lang-bash"><strong>"off_session": true,
</strong>"recurring_details": {
        "type": "payment_method_id",
        "data": "pm_lmTnIO5EdCiiMgRPrV9x" //pass the payment method id here
}
</code></pre>

You would be using the same `payment_method_id` that was returned in the `/payments/:id:/retrieve` response for the initial transaction where the customer authorized saving for future use.

To get all the payment methods saved for a customer use the[ List Customer Payment Methods](https://api-reference.hyperswitch.io/v1/payment-methods/list-payment-methods-for-a-customer) API.

```bash
curl --request GET \
  --url https://sandbox.hyperswitch.io/customers/{customer_id}/payment_methods \
  --header 'api-key: <api-key>'
```

***

### Processing MIT Payments Without a Saved Payment Method

If a merchant is PCI-compliant and has the customer payment method details stored, an MIT payment can be performed by passing the card details and the network transaction id directly in the confirm call.

<pre class="language-bash"><code class="lang-bash"><strong>"off_session": true,
</strong>"recurring_details": {
        "type": "network_transaction_id_and_card_details",
        "data": {
            "card_number": "4242424242424242",
            "card_exp_month": "10",
            "card_exp_year": "25",
            "card_holder_name": "joseph Doe",
            "network_transaction_id": "MCC5ZRGMI0925" //scheme transaction id
        }
}
</code></pre>

***

### MIT with an externally vaulted card

If you hold the customer's card in an external vault, you can run MIT payments by referencing the card through its vault alias instead of passing the card number. Send the vault alias together with the network transaction id from the initial transaction, and for Mastercard payments the transaction link id:

<pre class="language-bash"><code class="lang-bash"><strong>"off_session": true,
</strong>"recurring_details": {
        "type": "network_transaction_id_and_vault_card_details",
        "data": {
            "vault_card_data": {
                "card_number": "token_card_number", //vault alias that refers to the card number
                "card_exp_month": "10",
                "card_exp_year": "25",
                "card_holder_name": "joseph Doe"
            },
            "network_transaction_id": "MCC5ZRGMI0925", //scheme transaction id
            "transaction_link_id": "TL123456789" //Mastercard Transaction Link Identifier, optional
        }
}
</code></pre>

The `card_number` field inside `vault_card_data` carries the vault alias rather than the card number itself, per the `NetworkTransactionIdAndVaultCardDetails` contract. Alongside the alias it accepts the card expiry and optional descriptors such as `card_holder_name`, `card_network`, and `card_issuer`.

***

### MIT with a network token and external vault card fallback

If you hold both a network token and the card in an external vault, you can attempt the MIT with the network token first. If the token attempt is declined in a way the network flags as retryable on the card, Hyperswitch retries the payment using the vault card alias. The fallback runs only when clear-PAN retries are enabled on the business profile (`is_clear_pan_retries_enabled`); with it off, a declined token attempt is final. Both attempts share the same network transaction id:

<pre class="language-bash"><code class="lang-bash"><strong>"off_session": true,
</strong>"recurring_details": {
        "type": "network_token_with_vault_card_fallback",
        "data": {
            "network_token": {
                "network_token": "4604000460040787",
                "token_exp_month": "05",
                "token_exp_year": "25",
                "card_holder_name": "joseph Doe"
            },
            "network_transaction_id": "MCC5ZRGMI0925", //scheme transaction id, shared by both attempts
            "transaction_link_id": "TL123456789", //Mastercard Transaction Link Identifier, optional
            "vault_card_data": {
                "card_number": "token_card_number", //vault alias that refers to the card number
                "card_exp_month": "10",
                "card_exp_year": "25",
                "card_holder_name": "joseph Doe"
            }
        }
}
</code></pre>

***

### All supported recurring_details types

The `recurring_details` object accepts the following `type` values: `mandate_id`, `payment_method_id`, `processor_payment_token`, `network_transaction_id_and_card_details`, `network_transaction_id_and_network_token_details`, `network_transaction_id_and_decrypted_wallet_token_details`, `network_transaction_id_and_vault_card_details`, `card_with_limited_data`, and `network_token_with_vault_card_fallback`. This guide walks through the most common ones. The [confirm payment API reference](https://api-reference.hyperswitch.io/v1/payments/payments--confirm) carries the full request and response schemas.
