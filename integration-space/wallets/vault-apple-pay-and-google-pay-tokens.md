---
description: >-
  Decrypt Apple Pay and Google Pay tokens with managed keys, vault the device
  PAN, and use the one-time cryptogram through retrieval, the proxy, or a
  payment
icon: vault
---

# Vault Apple Pay and Google Pay Tokens

Once an Apple Pay certificate or a Google Pay DIRECT key is linked to your merchant or profile (see [Managed Apple Pay Certificates and Google Pay Keys](managed-apple-pay-certificates-and-google-pay-keys.md)), you can send the encrypted wallet token to the Hyperswitch payment methods API. You don't need a connector for this. Hyperswitch:

1. Decrypts the token with the key linked to the profile, or the merchant's key if the profile has none.
2. Stores the device PAN (DPAN) and expiry in the vault, like a card.
3. Keeps the cryptogram and ECI for a short time under a one-time **retrieval token** (`payment_method_token`).
4. Returns only masked wallet data: last four digits, network, type and expiry.

You then use the retrieval token in one of three ways:

| Use | Endpoint | PCI scope |
| --- | --- | --- |
| [Retrieve the decrypted data](#retrieve-the-decrypted-data) | `GET /v1/payment-methods/{token}?fetch_raw_detail=true` | You receive the DPAN and cryptogram |
| [Send it to your processor through the proxy](#send-it-to-your-processor-through-the-proxy) | `POST /v1/proxy` | Hyperswitch fills the values into your processor request |
| [Pay through Hyperswitch with an external vault](#pay-through-hyperswitch-with-an-external-vault) | `POST /payments` with `vault_wallet` | Hyperswitch fills the values into the connector request |

```mermaid
sequenceDiagram
  participant App as Your app
  participant Server as Your server
  participant HS as Hyperswitch payment methods
  participant Vault as Vault
  participant PSP as Processor

  App->>Server: Encrypted Apple Pay / Google Pay token
  Server->>HS: POST /v1/payment-methods (or session confirm from the app)
  HS->>HS: Decrypt with the linked certificate or key
  HS->>Vault: Store DPAN and expiry
  HS-->>Server: Masked wallet data + payment_method_token
  Note over HS: Cryptogram and ECI kept once, under payment_method_token
  Server->>HS: POST /v1/proxy or POST /payments with payment_method_token
  HS->>PSP: Request with DPAN, expiry, cryptogram and ECI filled in
  PSP-->>Server: Processor response
```

## Before you start

* Link an Apple Pay certificate or a Google Pay key to the profile you call with, or to its merchant. Without one, decryption fails.
* Use a Hyperswitch API key and the profile ID in every server call. See [Vault Configuration](https://docs.hyperswitch.io/integration-guide/workflows/vault/configuration) for where to find them.
* Send the token exactly as the wallet returned it:
  * **Apple Pay:** base64-encode the `paymentData` object of the Apple Pay payment token and pass it as `payment_data`.
  * **Google Pay:** pass `paymentMethodData.tokenizationData.token` unchanged as `tokenization_data.token`, with `type` set to `DIRECT`.

{% hint style="info" %}
The examples use the sandbox paths (`/v1/payment-methods`, `/v1/payment-method-sessions`, `/v1/proxy`). A self-hosted Hyperswitch serves the same APIs under `/v2/` by default.
{% endhint %}

## 1. Vault the token

### Server to server

Call [Create Payment Method](https://api-reference.hyperswitch.io/v2/payment-methods/payment-method--create-v1) with the encrypted token.

{% tabs %}
{% tab title="Apple Pay" %}
```bash
curl --request POST 'https://sandbox.hyperswitch.io/v1/payment-methods' \
--header 'Content-Type: application/json' \
--header 'Authorization: api-key=<api-key>' \
--header 'X-Profile-Id: <profile-id>' \
--data '{
  "payment_method_type": "wallet",
  "payment_method_subtype": "apple_pay",
  "storage_type": "volatile",
  "payment_method_data": {
    "wallet": {
      "apple_pay": {
        "payment_data": "<base64 of the Apple Pay paymentData>",
        "payment_method": {
          "display_name": "AmEx 2620",
          "network": "AmEx",
          "type": "credit"
        }
      }
    }
  }
}'
```
{% endtab %}

{% tab title="Google Pay" %}
```bash
curl --request POST 'https://sandbox.hyperswitch.io/v1/payment-methods' \
--header 'Content-Type: application/json' \
--header 'Authorization: api-key=<api-key>' \
--header 'X-Profile-Id: <profile-id>' \
--data '{
  "payment_method_type": "wallet",
  "payment_method_subtype": "google_pay",
  "storage_type": "volatile",
  "payment_method_data": {
    "wallet": {
      "google_pay": {
        "type": "CARD",
        "description": "Visa 1111",
        "info": {
          "card_network": "VISA",
          "card_details": "1111"
        },
        "tokenization_data": {
          "type": "DIRECT",
          "token": "<paymentMethodData.tokenizationData.token>"
        }
      }
    }
  }
}'
```
{% endtab %}
{% endtabs %}

The response has the payment method ID (`id`), the retrieval token (`payment_method_token`) and masked wallet data:

```json
{
  "id": "<payment_method_id>",
  "payment_method_token": "<payment_method_token>",
  "payment_method_type": "wallet",
  "payment_method_subtype": "google_pay",
  "storage_type": "volatile",
  "payment_method_data": {
    "wallet": {
      "google_pay": {
        "last4": "1111",
        "card_network": "VISA",
        "type": "CARD",
        "card_exp_month": "12",
        "card_exp_year": "2030"
      }
    }
  },
  "raw_payment_method_data": null
}
```

`storage_type` decides how long the DPAN stays in the vault:

* `volatile` keeps it for a short time and needs no customer.
* `persistent` saves it for the customer. Add `customer_id`, otherwise the request fails with `IR_04 Missing required param: customer_id`.

### From your app with a payment method session

To keep the token off your server, create a [payment method session](https://api-reference.hyperswitch.io/v2/payment-method-session/payment-method-session--create-v1) on your server and confirm it from the app with the publishable key and the session's client secret:

```bash
curl --request POST 'https://sandbox.hyperswitch.io/v1/payment-method-sessions/<session-id>/confirm' \
--header 'Content-Type: application/json' \
--header 'Authorization: publishable-key=<publishable-key>,client-secret=<client-secret>' \
--header 'X-Profile-Id: <profile-id>' \
--data '{
  "payment_method_type": "wallet",
  "payment_method_subtype": "apple_pay",
  "payment_method_data": {
    "wallet": {
      "apple_pay": {
        "payment_data": "<base64 of the Apple Pay paymentData>",
        "payment_method": {
          "display_name": "AmEx 2620",
          "network": "AmEx",
          "type": "credit"
        }
      }
    }
  }
}'
```

The retrieval token comes back in `associated_payment_methods`:

```json
{
  "id": "<payment_method_session_id>",
  "customer_id": "<customer_id>",
  "storage_type": "persistent",
  "associated_payment_methods": [
    {
      "payment_method_token": {
        "type": "payment_method_session_token",
        "data": "<payment_method_token>"
      }
    }
  ],
  "payment_method_data": {
    "wallet": {
      "apple_pay": {
        "last4": "2620",
        "card_network": "AmEx",
        "type": "credit",
        "card_exp_month": "11",
        "card_exp_year": "2026"
      }
    }
  }
}
```

{% hint style="warning" %}
A profile with an [external vault](https://docs.hyperswitch.io/integration-guide/workflows/vault/configuration) enabled can store wallets as `volatile` only; `persistent` returns `IR_00` (not implemented). Vault wallets you want to keep on a profile that uses the Hyperswitch vault.
{% endhint %}

## 2. How the retrieval token works

| | Payment method ID (`0a_pm_…`) | Retrieval token (`token_…`) |
| --- | --- | --- |
| DPAN and expiry | Yes | Yes |
| Cryptogram and ECI | Never | Once |
| Lifetime | The stored payment method | The profile's order fulfillment time (15 minutes by default) |

The cryptogram is single use, so Hyperswitch hands it out once:

* The first `fetch_raw_detail=true` retrieval, proxy call, or payment that reads the token gets the cryptogram and ECI, and Hyperswitch deletes them.
* Any later read, including a read by payment method ID, returns the DPAN and expiry with `cryptogram` and `eci` set to `null`.
* Vault the wallet again to get a new cryptogram. A failed payment does not give it back.

Apple Pay tokens for some cards (for example, American Express) carry no ECI; then `eci` is `null` even on the first read. Google Pay `PAN_ONLY` tokens have no cryptogram.

## 3. Use the vaulted wallet

### Retrieve the decrypted data

If you are PCI compliant and build the processor request yourself, read the decrypted data with the retrieval token:

```bash
curl --request GET 'https://sandbox.hyperswitch.io/v1/payment-methods/<payment_method_token>?fetch_raw_detail=true' \
--header 'Authorization: api-key=<api-key>' \
--header 'X-Profile-Id: <profile-id>'
```

{% tabs %}
{% tab title="Apple Pay" %}
```json
"raw_payment_method_data": {
  "wallet": {
    "apple_pay_decrypted_data": {
      "application_primary_account_number": "<DPAN>",
      "expiry_month": "11",
      "expiry_year": "2026",
      "cryptogram": "<online payment cryptogram>",
      "eci": null
    }
  }
}
```
{% endtab %}

{% tab title="Google Pay" %}
```json
"raw_payment_method_data": {
  "wallet": {
    "google_pay_decrypted_data": {
      "application_primary_account_number": "<DPAN>",
      "expiry_month": "12",
      "expiry_year": "2030",
      "cryptogram": "<cryptogram>",
      "eci": "05"
    }
  }
}
```
{% endtab %}
{% endtabs %}

Google Pay data also includes `auth_method`, which is `CRYPTOGRAM_3DS` or `PAN_ONLY`. Call it again and `cryptogram` and `eci` are `null`. With `fetch_raw_detail=false`, the response has only the masked data and the cryptogram is not used up.

### Send it to your processor through the proxy

The [proxy](https://api-reference.hyperswitch.io/v2/proxy/proxy-v1) sends your processor request with the wallet values filled in, so the DPAN and cryptogram never pass through your server. Set `token` to the retrieval token and `token_type` to `payment_method_token`, then put placeholders where the processor expects each value:

| Placeholder | Value | Source |
| --- | --- | --- |
| `{{$application_primary_account_number}}` | DPAN | Vault |
| `{{$expiry_month}}` | Expiry month, `MM` | Vault |
| `{{$expiry_year}}` | Expiry year, `YYYY` | Vault |
| `{{$cryptogram}}` | Cryptogram | One time, retrieval token only |
| `{{$eci}}` | ECI, or JSON `null` if the wallet sent none | One time, retrieval token only |

```bash
curl --request POST 'https://sandbox.hyperswitch.io/v1/proxy' \
--header 'Content-Type: application/json' \
--header 'Authorization: api-key=<api-key>' \
--header 'X-Profile-Id: <profile-id>' \
--data '{
  "request_body": {
    "source": {
      "type": "network_token",
      "token": "{{$application_primary_account_number}}",
      "expiry_month": "{{$expiry_month}}",
      "expiry_year": "{{$expiry_year}}",
      "token_type": "applepay",
      "cryptogram": "{{$cryptogram}}",
      "eci": "{{$eci}}"
    },
    "amount": 1000,
    "currency": "USD"
  },
  "destination_url": "https://<your-processor>/payments",
  "headers": {
    "Content-Type": "application/json",
    "Authorization": "<processor credentials>"
  },
  "method": "POST",
  "token": "<payment_method_token>",
  "token_type": "payment_method_token"
}'
```

The processor receives the real values:

```json
"source": {
  "type": "network_token",
  "token": "<DPAN>",
  "expiry_month": "11",
  "expiry_year": "2026",
  "token_type": "applepay",
  "cryptogram": "<online payment cryptogram>",
  "eci": null
}
```

If the cryptogram was already used or has expired, Hyperswitch rejects the request without calling the processor:

```json
{
  "error": {
    "type": "invalid_request",
    "message": "Missing or non-scalar vault field: cryptogram",
    "code": "IR_06"
  }
}
```

A proxy call by payment method ID (`token_type: payment_method_id` or `volatile_payment_method_id`) can fill the DPAN and expiry but not `{{$cryptogram}}` or `{{$eci}}`.

### Pay through Hyperswitch with an external vault

To run the payment through Hyperswitch routing and connectors without receiving the DPAN or cryptogram, set the Hyperswitch vault as the **external vault** of the profile that takes the payment. Hyperswitch then sends the connector request through the vault proxy, which fills in the DPAN, expiry, cryptogram and ECI.

#### Set up the external vault

**1. Turn on the payment methods service and the connector service**

`vault_wallet` payments go through the payment methods (modular) service and the Unified Connector Service (UCS), so both must be on for your organization:

| Config | Where | Value |
| --- | --- | --- |
| `system.should_call_pm_modular_service` | Superposition, for your organization or merchant | `true` |
| `ucs_enabled` | `POST /configs` (admin API key) | `true` |
| `ucs_rollout_config_<organization_id>` | `POST /configs` (admin API key) | `{"rollout_percent":1.0,"execution_mode":"primary"}` |

On Hyperswitch Cloud, ask Hyperswitch support to enable these for your organization. When self-hosting, set them yourself, for example:

```bash
curl --request POST 'https://<your-hyperswitch>/configs/' \
--header 'Content-Type: application/json' \
--header 'Authorization: admin-api-key=<admin-api-key>' \
--data '{
  "key": "ucs_rollout_config_<organization_id>",
  "value": "{\"rollout_percent\":1.0,\"execution_mode\":\"primary\"}"
}'
```

**2. Add the Hyperswitch vault as a vault processor**

1. Go to **Connectors → Vault Processor** and click **Connect** on **Juspay Hosted Vault**.

<figure><img src="../.gitbook/assets/wallet-external-vault-processor-list.png" alt="Vault Processor page listing Juspay Hosted Vault and VGS"><figcaption></figcaption></figure>

2. Select the payment profile and enter the credentials of the profile where you vault the wallets (the profile you call `/v1/payment-methods` with):
   * **API Key**: an API key of that merchant.
   * **Publishable Key**: the publishable key of that merchant.
   * **Profile ID**: the ID of that profile. The vault proxy checks that the wallet belongs to it.

<figure><img src="../.gitbook/assets/wallet-external-vault-juspay-hosted-vault-credentials.png" alt="Juspay Hosted Vault form with Profile, API Key, Publishable Key and Profile ID fields"><figcaption></figcaption></figure>

3. Click **Connect and Proceed**. The vault processor is created and shows as active.

<figure><img src="../.gitbook/assets/wallet-external-vault-juspay-hosted-vault-connected.png" alt="Juspay Hosted Vault connected with status ACTIVE"><figcaption></figcaption></figure>

**3. Enable the external vault on the payment profile**

Go to **Developers → Payment Settings → Vault**, turn on **Enable External Vault**, select the vault processor under **Vault Connectors**, and click **Update**. Leave **Vault Token** empty.

<figure><img src="../.gitbook/assets/wallet-external-vault-payment-settings-enabled.png" alt="Payment Settings Vault tab with Enable External Vault on and the hyperswitch_vault connector selected"><figcaption></figcaption></figure>

**4. Connect a processor that supports `vault_wallet`**

On the same profile, connect Fiserv, Fiserv CommerceHub or Worldpay (XML) with Apple Pay and Google Pay enabled, and make sure routing picks it.

#### Send the payment

Send the payment with `vault_wallet` to the profile with the external vault. Put the retrieval token in every token field:

{% tabs %}
{% tab title="Apple Pay" %}
```bash
curl --request POST 'https://sandbox.hyperswitch.io/payments' \
--header 'Content-Type: application/json' \
--header 'api-key: <api-key>' \
--data '{
  "amount": 1000,
  "currency": "USD",
  "confirm": true,
  "profile_id": "<payment-profile-id>",
  "capture_method": "automatic",
  "payment_method": "wallet",
  "payment_method_type": "apple_pay",
  "payment_method_data": {
    "vault_wallet": {
      "apple_pay": {
        "payment_data": {
          "application_primary_account_number": "<payment_method_token>",
          "application_expiration_month": "<payment_method_token>",
          "application_expiration_year": "<payment_method_token>",
          "payment_data": {
            "online_payment_cryptogram": "<payment_method_token>",
            "eci_indicator": "<payment_method_token>"
          }
        },
        "payment_method": {
          "display_name": "AmEx 2620",
          "network": "AmEx",
          "type": "credit"
        },
        "transaction_identifier": "<Apple Pay transactionIdentifier>"
      }
    }
  }
}'
```
{% endtab %}

{% tab title="Google Pay" %}
```bash
curl --request POST 'https://sandbox.hyperswitch.io/payments' \
--header 'Content-Type: application/json' \
--header 'api-key: <api-key>' \
--data '{
  "amount": 1000,
  "currency": "USD",
  "confirm": true,
  "profile_id": "<payment-profile-id>",
  "capture_method": "automatic",
  "payment_method": "wallet",
  "payment_method_type": "google_pay",
  "payment_method_data": {
    "vault_wallet": {
      "google_pay": {
        "type": "CARD",
        "description": "Visa 1111",
        "info": {
          "card_network": "VISA",
          "card_details": "1111"
        },
        "tokenization_data": {
          "application_primary_account_number": "<payment_method_token>",
          "card_exp_month": "<payment_method_token>",
          "card_exp_year": "<payment_method_token>",
          "cryptogram": "<payment_method_token>",
          "eci_indicator": "<payment_method_token>"
        }
      }
    }
  }
}'
```
{% endtab %}
{% endtabs %}

The response shows only masked wallet data:

```json
{
  "payment_id": "<payment_id>",
  "status": "succeeded",
  "amount": 1000,
  "currency": "USD",
  "connector": "fiserv",
  "payment_method": "wallet",
  "payment_method_type": "apple_pay",
  "payment_method_data": {
    "wallet": {
      "apple_pay": {
        "type": "credit",
        "card_network": "AmEx",
        "last4": "2620"
      }
    }
  }
}
```

Things to know about `vault_wallet` payments:

* **Connectors:** Fiserv, Fiserv CommerceHub and Worldpay (XML).
* **Every token field must carry the same token.** A request that mixes tokens is rejected with HTTP 422 before the connector is called.
* **One payment per token.** The payment uses up the cryptogram, so a second payment with the same token fails, even if the first one was declined. Vault the wallet again to retry.
* `eci_indicator` is optional. You can also create the payment first and send `payment_method_data` with `POST /payments/{payment_id}/confirm`.
