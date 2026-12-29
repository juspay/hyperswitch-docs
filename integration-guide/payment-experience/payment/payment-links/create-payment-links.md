---
description: Create Payment Links
metaLinks:
  alternates:
    - create-payment-links.md
---

# Create Payment Links

Use [Payments Create](https://api-reference.hyperswitch.io/v1/payments/payments--create) to create a payment link. Send `"payment_link": true` and `return_url` in the same request. Replace `https://example.com/done` with your redirect URL. Omit `confirm` or set it to `false`. The hosted URL is in `payment_link.link` in the response.

Payment link UI settings use the following order of preference.

* Config sent during payment link creation
* Config set for the business profile
* Default values for payment link config

See the [default payment link UI settings](configurations.md#list-of-defaults-for-the-payment-link-ui-config).

### Create Payment link using business profile config

Creating a payment link uses the UI config set for the given profile in the request.

```
curl --location '{{BASE_URL}}/payments' \
    --header 'Content-Type: application/json' \
    --header 'api-key: {{API_KEY}}' \
    --data '{
        "amount": 100,
        "currency": "USD",
        "payment_link": true,
        "return_url": "https://example.com/done",
        "profile_id": "{{PROFILE_ID}}"
    }'
```

### Configure UI during Payment link creation

You can set payment link's UI during payment link creation.

```
curl --location '{{BASE_URL}}/payments' \
    --header 'Content-Type: application/json' \
    --header 'api-key: {{API_KEY}}' \
    --data '{
        "amount": 100,
        "currency": "USD",
        "payment_link": true,
        "return_url": "https://example.com/done",
        "profile_id": "{{PROFILE_ID}}",
        "payment_link_config": {
            "theme": "#4E6ADD",
            "logo": "https://hyperswitch.io/favicon.ico",
            "seller_name": "Juspay Hyperswitch Inc.",
            "sdk_layout": "accordion",
            "display_sdk_only": true,
            "enabled_saved_payment_method": true,
            "hide_card_nickname_field": true,
            "show_card_form_by_default": true,
            "payment_button_text": "Proceed to Payment!",
            "transaction_details": [
                {
                    "key": "Policy Number",
                    "value": "297472368473924",
                    "ui_configuration": {
                        "position": 5,
                        "is_key_bold": true,
                        "is_value_bold": true
                    }
                }
            ]
        }
    }'
```

### For using a specific style ID

If you've set multiple payment link configs in the profile, the style ID can be sent in `payment_link_config_id` during payment link creation.

```
curl --location '{{BASE_URL}}/payments' \
    --header 'Content-Type: application/json' \
    --header 'api-key: {{API_KEY}}' \
    --data '{
        "amount": 100,
        "currency": "USD",
        "payment_link": true,
        "return_url": "https://example.com/done",
        "profile_id": "{{PROFILE_ID}}",
        "payment_link_config_id": "style1"
    }'
```

### Next step:

{% content-ref url="secure-payment-links.md" %}
[secure-payment-links.md](secure-payment-links.md)
{% endcontent-ref %}
