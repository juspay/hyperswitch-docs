---
description: Best way to validate customer payment data and charge the customer later
icon: circle-0
metaLinks:
  alternates:
    - zero-amount-authorization-1.md
---

# $0 Authorization

{% hint style="info" %}
An amount of zero alone does not select the setup flow. Without `payment_type`, a zero-amount card payment can succeed on Checkout.com but fail on Stripe. Send `"payment_type": "setup_mandate"` in the request that confirms the payment. If you create and confirm separately, include it in the confirm request even if you sent it at creation.
{% endhint %}

The zero amount authorization flow in Juspay Hyperswitch allows the merchant to validate customer payment data and charge the customer later. On customer registration, the merchant can initiate a zero-auth flow transaction with Hyperswitch to authenticate the customer payment method (card, bank account etc.) and receive authorization from the customer to use the payment method to charge them at a later point. A payment\_method\_id would be created and issued to the merchant. And in the future they can charge against this payment\_method\_id.

The following API cURLs demonstrate the usage of the zero-auth flow. The example below uses the credit card payment method. But this can be extended to bank debits and other payment methods as well.

### How to use the zero amount authorization flow?

1. Create a customer-initiated transaction (CIT) with `"amount": 0` and `"payment_type": "setup_mandate"`. Set `setup_future_usage` to `off_session` for later charges. Use your profile ID in place of `<profile_id>` throughout.

```shell
curl --location 'https://sandbox.hyperswitch.io/payments' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'api-key: <enter your Hyperswitch API key here>' \
--data-raw '{
"amount": 0,
"payment_type": "setup_mandate",
"currency": "USD",
"confirm": false,
"customer_id": "zero_auth_test_customer",
"email": "jo.doe@example.com",
"name": "Jo Doe",
"phone": "999999999",
"phone_country_code": "+1",
"description": "Its my first payment request",
"profile_id": "<profile_id>",
"setup_future_usage": "off_session"
}'
```

2. Confirm the payment after collecting the card details and the customer's consent. Use the `payment_id` from step 1 and the same `customer_id`. Send the actual consent details in `customer_acceptance`. If Unified Checkout confirms the payment for you, skip this API call.

```bash
curl --location 'https://sandbox.hyperswitch.io/payments/<payment_id>/confirm' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'api-key: <enter your Hyperswitch API key here>' \
--data-raw '{
    "confirm": true,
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
    },
    "customer_id": "zero_auth_test_customer",
    "setup_future_usage": "off_session",
    "payment_type": "setup_mandate",
    "customer_acceptance": {
        "acceptance_type": "online",
        "accepted_at": "2026-12-11T10:00:00Z",
        "online": {
            "ip_address": "127.0.0.1",
            "user_agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/70.0.3538.110 Safari/537.36"
        }
    },
    "browser_info": {
        "ip_address": "127.0.0.1"
    },
    "billing": {
        "address": {
            "line1": "1467",
            "line2": "Harrison Street",
            "line3": "Harrison Street",
            "city": "San Francisco",
            "state": "California",
            "zip": "94122",
            "country": "US",
            "first_name": "Jo",
            "last_name": "Doe"
        },
        "phone": {
            "number": "9000000001",
            "country_code": "+1"
        }
    }
}'
```

3. Retrieve the payment using the `payment_id` from step 1. Check for `"status": "succeeded"` and copy the saved card's `payment_method_id`.

```bash
curl --location 'https://sandbox.hyperswitch.io/payments/<payment_id>' \
--header 'Accept: application/json' \
--header 'api-key: <enter your Hyperswitch API key here>'
```

4. Charge the customer later by passing the payment\_method\_id **(Called as 'MIT': Merchant initiated Transaction)**

Replace `pm_...` in `recurring_details.data` with the `payment_method_id` from step 3. Send `off_session: true` and confirm the payment. Use the same customer and business profile as in the CIT. This example sends `profile_id` explicitly. You can omit it if both payments use the default profile.

```bash
curl --location 'https://sandbox.hyperswitch.io/payments' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'api-key: <enter your Hyperswitch API key here>' \
--data-raw '{
    "amount": 10000,
    "currency": "USD",
    "confirm": true,
    "customer_id": "zero_auth_test_customer",
    "profile_id": "<profile_id>",
    "off_session": true,
    "recurring_details": {
        "type": "payment_method_id",
        "data": "pm_..."
    }
}'
```
