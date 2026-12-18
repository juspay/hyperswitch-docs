---
description: >-
  Understand how to place a hold on your customers' funds and capture them later
  either fully or partially and either in one-go or multiple times
hidden: true
icon: sack-dollar
metaLinks:
  alternates:
    - manual-capture.md
---

# Manual Capture

{% embed url="https://youtu.be/XtOMZVhvLwQ" %}

In most online payments use-cases, a merchant would want to capture the funds from their customers' accounts in one-step after the issuer authorizes the payment. This is called '**one-step'** payments flow and at Juspay Hyperswitch we term this the '**Automatic Capture**' flow.

But in some cases, merchants would like to place a hold on the customer's funds post authorization so that they can capture the funds at a later time once they deliver the goods and services. This is called the '**two-step**' flow or '**Auth and Capture**' flow in general payments parlance. Here at Hyperswitch, we call this the '**Manual Capture'** flow.

### Benefits of Manual Capture

1. **Improved Control**: Funds are captured only after goods or services are delivered.
2. **Flexibility**: You can capture the full amount or a partial amount as per the delivery.
3. **Customer Satisfaction**: Builds trust by charging customers only after fulfilling the order.

### How to do Manual Capture?

#### 1. Create a payment from your server with "`capture_method" = "manual"`

The default `capture_method` is `automatic`. Use `manual` for one capture. If you need several captures on one authorization, set `"capture_method": "manual_multiple"` at creation and send `amount_to_capture` in each capture request.

**Sample curl:**

```bash
curl --location 'https://sandbox.hyperswitch.io/payments' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'api-key: <your_api_key>' \
--data '{
    "amount": 6540,
    "currency": "USD",
    "confirm": false,
    "capture_method": "manual",
    "authentication_type": "no_three_ds",
    "return_url": "https://duck.com",
    "billing": {
        "address": {
            "line1": "1467",
            "line2": "Harrison Street",
            "line3": "Harrison Street",
            "city": "San Fransico",
            "state": "California",
            "zip": "94122",
            "country": "US",
            "first_name": "John"
        }
    }
}'
```

#### 2. Confirm the payment after collecting payment\_method details

Confirm the payment after collecting the payment\_method details from your customer and informing them that the funds in their account would be blocked and charged later once the goods and services are delivered. Unified checkout handles this for automatically. On successful authorization, the payment would transition to `'requires_capture'` status.

**Sample curl:**

```bash
curl --location 'https://sandbox.hyperswitch.io/payments/<original_payment_id>/confirm' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'api-key: <your_publishable_key>' \
--data '{
    "payment_method": "card",
    "payment_method_type": "credit",
    "client_secret": "<client_secret_of_the_original_payment>",
    "payment_method_data": {
        "card": {
            "card_number": "4242424242424242",
            "card_exp_month": "10",
            "card_exp_year": "2030",
            "card_holder_name": "joseph Doe",
            "card_cvc": "123"
        }
    }
}'
```

#### 3. Capture the payment after delivering the goods and services:

After delivering the goods and services, call `POST /payments/{payment_id}/capture` with the payment ID from the previous step. A successful full capture moves the payment from `requires_capture` to `succeeded`.

**Sample curl:**

```bash
curl --location 'https://sandbox.hyperswitch.io/payments/<original_payment_id>/capture' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'api-key: <your_api_key>' \
--data '{
    "amount_to_capture": 6540,
    "statement_descriptor_suffix": "JS"
}'
```

### 'Full' vs 'Partial' Capture:

Now, the merchant can either:

* capture the full amount that was authorized - '**Full capture'**. Here the payments status transitions to 'SUCCEEDED'.
* **Partial capture** with `manual` leaves the payment `partially_captured`. You cannot capture the rest.
* **Partial capture** with `manual_multiple` lets you capture again while the payment is `partially_captured_and_capturable` and `amount_capturable` is positive. To stop capturing and request a void of the remaining authorization, send `POST /payments/{payment_id}/cancel`. With Checkout.com, the payment becomes `partially_captured`, `amount_capturable` becomes `0`, and `amount_received` keeps the captured amount.

See [what happens to the uncaptured amount](../../../integration-guide/payment-suite/payments/manual-capture/README.md#what-happens-to-the-amount-you-did-not-capture) before cancelling a partially captured `manual` payment.
