---
description: Send your own payment ID, retrieve the payment with it and avoid duplicate payments
icon: fingerprint
---

# Use Your Own Payment ID

By default Hyperswitch generates the payment ID, for example `pay_mbabizu24mvu3mela5njyhpit4`. To use your own identifier, such as an order number, send it as `payment_id` when you create the payment.

## Which Field To Use

| Field | What it does |
| --- | --- |
| `payment_id` | Becomes the ID of the payment. Use it in the URL of every later call, for example `GET /payments/{payment_id}`. It must be unique in your merchant account. |
| `merchant_order_reference_id` | A reference stored on the payment and passed to the processor where supported. Hyperswitch still generates the `payment_id`. You cannot retrieve a payment with this value. |

If you want to fetch, confirm, capture or refund a payment with your own identifier, use `payment_id`.

## Create The Payment

```bash
curl --request POST \
  --url https://sandbox.hyperswitch.io/payments \
  --header 'Content-Type: application/json' \
  --header 'api-key: <your_secret_key>' \
  --data '{
    "payment_id": "order_8841",
    "amount": 10000,
    "currency": "USD",
    "confirm": true,
    "payment_method": "card",
    "payment_method_type": "credit",
    "payment_method_data": {
      "card": {
        "card_number": "4242424242424242",
        "card_exp_month": "10",
        "card_exp_year": "30",
        "card_holder_name": "Jo Doe",
        "card_cvc": "123"
      }
    }
  }'
```

The response returns `"payment_id": "order_8841"`.

## Rules For The Value

* Use letters, digits, underscores and hyphens. A value with a space, a dot or a slash is refused with `400` `IR_06`.
* Keep it to 62 characters or fewer.
* It is case sensitive.

## Retrieve The Payment

```bash
curl --request GET \
  --url https://sandbox.hyperswitch.io/payments/order_8841 \
  --header 'api-key: <your_secret_key>'
```

The same ID works in the other payment calls, for example `POST /payments/order_8841/confirm`.

## What Happens With A Duplicate

A second `POST /payments` with a `payment_id` that already exists is refused. The server answers `400` with code `HE_01` and the message `The payment with the specified payment_id already exists in our records`. This is true even when the rest of the request is identical.

The server does not return the earlier payment in this case. To handle a retry safely, treat `HE_01` as "this payment already exists" and fetch it with `GET /payments/{payment_id}` to read its status.

## Check That It Worked

* The create response has your value in `payment_id`.
* `GET /payments/{your_id}` returns the payment and its `status`.
* If `payment_id` in the response starts with `pay_`, your value was not sent as `payment_id`. Check that you did not send it as `merchant_order_reference_id`.
