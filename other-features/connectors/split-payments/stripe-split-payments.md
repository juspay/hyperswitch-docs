---
description: >-
  Configure Stripe Split Settlement in Hyperswitch to distribute payments
  between your platform and connected accounts using direct or destination
  charges.
metaLinks:
  alternates:
    - stripe-split-payments.md
---

<!-- truth manifest; hyperswitch 59c3249bf29bc3800ce391de49fab00590c0cf9e
     symbols: SplitPaymentsRequest.stripe_split_payment externally tagged shape = crates/common_types/src/payments.rs:35-66
     symbols: StripeSplitPaymentRequest.charge_type, application_fees, transfer_account_id, on_behalf_of = crates/common_types/src/payments.rs:68-103
     symbols: PaymentChargeType.Stripe untagged wrapper; StripeChargeType direct, destination = crates/common_enums/src/enums.rs:11230-11269
     symbols: stripe application_fees validation = crates/router/src/core/payments/helpers.rs:9595-9627
     symbols: ConnectorChargeResponseData.stripe_split_payment = crates/common_types/src/payments.rs:436-468
     checked: 2026-10-05 -->

# Stripe Split Settlement

### Before you start

1. Enable split transactions for the Business Profile. In the [Hyperswitch control center](https://app.hyperswitch.io/), go to **Payment Settings → Payment Behaviour** and turn on the **Split Transactions** toggle.
2. Configure a Stripe merchant connector account for that profile.

### Overview

Juspay Hyperswitch supports Stripe's Split Settlements functionality, allowing you to create charges and distribute payments between your platform and connected accounts (sellers or service providers). This feature is implemented in Hyperswitch through the `SplitPaymentsRequest` and supports both payment authorization and [refund processing](https://api-reference.hyperswitch.io/v1/refunds/refunds--create).

### Payment Authorization

In the [Payment Create](https://api-reference.hyperswitch.io/v1/payments/payments--create) request, include the Stripe split rule as provided below to dictate fund distribution at the time of transaction.

```json
"split_payments": {
    "stripe_split_payment": {
        "charge_type": "direct",
        "application_fees": 100,
        "transfer_account_id": "{{CONNECTED_ACCOUNT_ID}}"
    }
}
```

#### Request Parameters

| **Parameter**         | **Type**  | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| --------------------- | --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| transfer\_account\_id | `string`  | Identifier of a [Connected Account](https://docs.stripe.com/connect/accounts) created using Stripe's API or Dashboard.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| charge\_type          | `enum`    | <p>1. <a href="https://docs.stripe.com/connect/direct-charges">Direct</a>: Customers transact directly with your connected account. The charge is created on the connected account, and you can choose whether Stripe fees are debited from the connected account or your platform.</p><p><br><br></p><p>2. <a href="https://docs.stripe.com/connect/destination-charges">Destination</a>: Customers transact with your platform for products/services provided by your connected account. Stripe fees are debited from your platform account. The funds are then transferred to the destination account.</p> |
| application\_fees     | `integer` | Platform fee amount deducted from the transaction (in minor currency units). The `application_fee_amount` is transferred to the platform.                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| on\_behalf\_of        | `string`  | Optional Stripe account ID that the payment is made on behalf of.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |

Use `stripe_split_payment` as the object key inside `split_payments`. Within it, `charge_type` is the string `direct` or `destination`; `transfer_account_id` is required, while `application_fees` and `on_behalf_of` are optional. For a non-zero payment, `application_fees` cannot exceed the payment amount. For a zero-amount payment, it must be zero or omitted.

#### Payment Response

The response includes charge details for [Split Settlements](https://docs.hyperswitch.io/integrations/connectors-integrations/split-payments) to verify distribution:

```json
"split_payments": {
    "stripe_split_payment": {
        "charge_id": "ch_3QSzoAIhl7EEkW0O12IPHRiC",
        "charge_type": "direct",
        "application_fees": 100,
        "transfer_account_id": "acct_1PDftAIhl7EEkW0O"
    }
}
```

### Split Refunds via Hyperswitch

For [Refunds](https://api-reference.hyperswitch.io/v1/refunds/refunds--create#refunds-create), include the appropriate split refund configuration based on the original `charge_type`.

**1. For "charge\_type": "direct"**

```json
"split_refunds": {
    "stripe_split_refund": {
        "revert_platform_fee": true
    }
}
```

**2. For "charge\_type": "destination"**

```json
"split_refunds": {
    "stripe_split_refund": {
        "revert_platform_fee": true,
        "revert_transfer": true
    }
}
```

#### Refund Parameters

* `revert_platform_fee` (`boolean`): Indicates whether the application fee should be refunded. If a full charge refund is given, the full fee is refunded; otherwise, it is proportional. Only the application that created the charge can refund it.
* `revert_transfer` (`boolean`): Indicates whether the transfer should be reversed. Reversal is proportional to the amount being refunded (either the entire or partial amount). Only the application that created the charge can reverse the transfer.

### Recurring Payments (CIT/MIT)

#### Customer-Initiated Transaction (CIT)

In a CIT call, passing `customer_id` is mandatory along with the Stripe Split settlements object. The split settlement metadata is stored in the mandate for future MIT calls.

```json
{  
    "customer_id": "StripeCustomer123",  
    "split_payments": {  
        "stripe_split_payment": {  
            "charge_type": "direct",  
            "application_fees": 100,  
            "transfer_account_id": "acct_123456789"  
        }  
    },  
    "customer_acceptance": {  
        "acceptance_type": "offline",  
        "accepted_at": "1963-05-03T04:07:52.723Z",  
        "online": {  
            "ip_address": "125.0.0.1",  
            "user_agent": "amet"  
        }  
    }  
}
```

### Implementation Notes

* For **direct** charges, the `transfer_account_id` must be the connected account ID, not your platform account ID.
* For **destination** charges, the `transfer_account_id` cannot be your platform account ID as Stripe doesn't allow charges to your own account.
* The system validates that MIT calls match the split settlement configuration from the original CIT call.

<details>

<summary>Request for CIT Call</summary>

```bash
{
    "amount": 200,
    "currency": "USD",
    "confirm": true,
    "capture_method": "automatic",
    "amount_to_capture": 200,
    "customer_id": "cus_idxxxxxxx",
    "setup_future_usage": "off_session",
    "customer_acceptance": {
        "acceptance_type": "offline",
        "accepted_at": "1963-05-03T04:07:52.723Z",
        "online": {
            "ip_address": "125.0.0.1",
            "user_agent": "amet irure esse"
        }
    },
    "authentication_type": "no_three_ds",
    "return_url": "https://example.com",
    "name": "John Doe",
    "phone": "999999999",
    "phone_country_code": "+65",
    "description": "Its my first payment request",
    "payment_method": "card",
    "payment_method_type": "debit",
    "payment_method_data": {
        "card": {
            "card_number": "4242424242424242",
            "card_exp_month": "09",
            "card_exp_year": "2030",
            "card_holder_name": "joseph Doe",
            "card_cvc": "123"
        }
    },
    "billing": {
        "address": {
            "line1": "1467",
            "line2": "Harrison Street",
            "line3": "Harrison Street",
            "city": "San Fransico",
            "state": "California",
            "zip": "94122",
            "country": "US",
            "first_name": "joseph",
            "last_name": "Doe"
        },
        "phone": {
            "number": "8056XXX427",
            "country_code": "+91"
        }
    },
    "split_payments": {
        "stripe_split_payment": {
            "charge_type": "direct",
            "application_fees": 10,
            "transfer_account_id": "STRIPE_CONNECT_ACCOUNT_ID"
        }
    }
}
```

</details>

<details>

<summary>Response of MIT Call</summary>

```bash
{
    "amount": 200,
    "currency": "USD",
    "customer_id": "cus_vnkxxxxxxxxjk",    // customer_id field received in CIT response
    "description": "Subsequent Mandate Test Payment (MIT from New CIT Demo)",
    "confirm": true,
    "off_session": true,
    "recurring_details": {
        "type": "payment_method_id",
        "data": "pm_hxxxxxxxxoqw7"    // payment_method_id field received in CIT response    
    },
    "split_payments": {
        "stripe_split_payment": {
            "charge_type": "direct",
            "application_fees": 10,
            "transfer_account_id": "STRIPE_CONNECT_ACCOUNT_ID"
        }
    }
}

```

</details>
