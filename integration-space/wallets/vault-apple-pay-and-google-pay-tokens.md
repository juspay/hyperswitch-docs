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

| Use | API | PCI scope |
| --- | --- | --- |
| [Retrieve the decrypted data](#retrieve-the-decrypted-data) | [Retrieve Payment Method](https://api-reference.hyperswitch.io/v2/payment-methods/payment-method--retrieve-v1) | You receive the DPAN and cryptogram |
| [Send it to your processor through the proxy](#send-it-to-your-processor-through-the-proxy) | [Proxy](https://api-reference.hyperswitch.io/v2/proxy/proxy-v1) | Hyperswitch fills the values into your processor request |
| [Pay through Hyperswitch with an external vault](#pay-through-hyperswitch-with-an-external-vault) | [Payments Create](https://api-reference.hyperswitch.io/v1/payments/payments--create) | Hyperswitch fills the values into the connector request |

```mermaid
sequenceDiagram
  participant App as Your app
  participant Server as Your server
  participant HS as Hyperswitch payment methods
  participant Vault as Vault
  participant PSP as Processor

  App->>Server: Encrypted Apple Pay / Google Pay token
  Server->>HS: Create payment method (or session confirm from the app)
  HS->>HS: Decrypt with the linked certificate or key
  HS->>Vault: Store DPAN and expiry
  HS-->>Server: Masked wallet data + payment_method_token
  Note over HS: Cryptogram and ECI kept once, under payment_method_token
  Server->>HS: Proxy or payment with payment_method_token
  HS->>PSP: Request with DPAN, expiry, cryptogram and ECI filled in
  PSP-->>Server: Processor response
```

## Before you start

* Link an Apple Pay certificate or a Google Pay key to the profile you call with, or to its merchant. Without one, decryption fails.
* Use a Hyperswitch API key and the profile ID in every server call. See [Vault Configuration](https://docs.hyperswitch.io/integration-guide/workflows/vault/configuration) for where to find them.
* Send the token exactly as the wallet returned it:
  * **Apple Pay:** base64-encode the `paymentData` object of the Apple Pay payment token and pass it as `payment_data`.
  * **Google Pay:** pass `paymentMethodData.tokenizationData.token` unchanged as `tokenization_data.token`, with `type` set to `DIRECT`.

## 1. Vault the token

Vault the token in either of two ways:

* **Server to server:** call [Create Payment Method](https://api-reference.hyperswitch.io/v2/payment-methods/payment-method--create-v1) with `payment_method_type` set to `wallet`, `payment_method_subtype` set to `apple_pay` or `google_pay`, and the encrypted token in `payment_method_data`. The response has the payment method ID, the retrieval token in `payment_method_token`, and the masked wallet data.
* **From your app:** create a [payment method session](https://api-reference.hyperswitch.io/v2/payment-method-session/payment-method-session--create-v1) on your server, then [confirm it](https://api-reference.hyperswitch.io/v2/payment-method-session/payment-method-session--confirm-a-payment-method-session-v1) from the app with the publishable key and the session's client secret. The retrieval token comes back in `associated_payment_methods`.

`storage_type` decides how long the DPAN stays in the vault:

* `volatile` keeps it for a short time and needs no customer.
* `persistent` saves it for the customer and needs `customer_id`.

{% hint style="warning" %}
A profile with an [external vault](https://docs.hyperswitch.io/integration-guide/workflows/vault/configuration) enabled can store wallets as `volatile` only. Vault wallets you want to keep on a profile that uses the Hyperswitch vault.
{% endhint %}

## 2. How the retrieval token works

| | Payment method ID | Retrieval token |
| --- | --- | --- |
| DPAN and expiry | Yes | Yes |
| Cryptogram and ECI | Never | Once |
| Lifetime | The stored payment method | The profile's order fulfillment time (15 minutes by default) |

The cryptogram is single use, so Hyperswitch hands it out once:

* The first raw retrieval, proxy call, or payment that reads the token gets the cryptogram and ECI, and Hyperswitch deletes them.
* Any later read, including a read by payment method ID, returns the DPAN and expiry with `cryptogram` and `eci` set to `null`.
* Vault the wallet again to get a new cryptogram. A failed payment does not give it back.

Apple Pay tokens for some cards (for example, American Express) carry no ECI; then `eci` is `null` even on the first read. Google Pay `PAN_ONLY` tokens have no cryptogram.

## 3. Use the vaulted wallet

### Retrieve the decrypted data

If you are PCI compliant and build the processor request yourself, call [Retrieve Payment Method](https://api-reference.hyperswitch.io/v2/payment-methods/payment-method--retrieve-v1) with the retrieval token and `fetch_raw_detail=true`. The DPAN, expiry, cryptogram and ECI are in `raw_payment_method_data`, under `apple_pay_decrypted_data` or `google_pay_decrypted_data`. Google Pay data also includes `auth_method`, which is `CRYPTOGRAM_3DS` or `PAN_ONLY`.

Call it again and `cryptogram` and `eci` are `null`. With `fetch_raw_detail=false`, the response has only the masked data and the cryptogram is not used up.

### Send it to your processor through the proxy

The [Proxy](https://api-reference.hyperswitch.io/v2/proxy/proxy-v1) sends your processor request with the wallet values filled in, so the DPAN and cryptogram never pass through your server. Set `token` to the retrieval token and `token_type` to `payment_method_token`, then put placeholders in your request body where the processor expects each value:

| Placeholder | Value | Source |
| --- | --- | --- |
| `{{$application_primary_account_number}}` | DPAN | Vault |
| `{{$expiry_month}}` | Expiry month, `MM` | Vault |
| `{{$expiry_year}}` | Expiry year, `YYYY` | Vault |
| `{{$cryptogram}}` | Cryptogram | One time, retrieval token only |
| `{{$eci}}` | ECI, or JSON `null` if the wallet sent none | One time, retrieval token only |

If the cryptogram was already used or has expired, Hyperswitch rejects the request with `IR_06` without calling the processor. A proxy call by payment method ID can fill the DPAN and expiry, but not the cryptogram or ECI.

### Pay through Hyperswitch with an external vault

To run the payment through Hyperswitch routing and connectors without receiving the DPAN or cryptogram, set the Hyperswitch vault as the **external vault** of the profile that takes the payment. Hyperswitch then sends the connector request through the vault proxy, which fills in the DPAN, expiry, cryptogram and ECI.

#### Set up the external vault

**1. Turn on the payment methods service and the connector service**

`vault_wallet` payments go through the payment methods (modular) service and the Unified Connector Service (UCS), so both must be on for your organization:

| Config | Where | Value |
| --- | --- | --- |
| `system.should_call_pm_modular_service` | Superposition, for your organization or merchant | `true` |
| `ucs_enabled` | Configs API (admin API key) | `true` |
| `ucs_rollout_config_<organization_id>` | Configs API (admin API key) | `{"rollout_percent":1.0,"execution_mode":"primary"}` |

On Hyperswitch Cloud, ask Hyperswitch support to enable these for your organization. When self-hosting, set them yourself.

**2. Add the Hyperswitch vault as a vault processor**

1. Go to **Connectors → Vault Processor** and click **Connect** on **Juspay Hosted Vault**.

<figure><img src="../.gitbook/assets/wallet-external-vault-processor-list.png" alt="Vault Processor page listing Juspay Hosted Vault and VGS"><figcaption></figcaption></figure>

2. Select the payment profile and enter the credentials of the profile where you vault the wallets:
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

Call [Payments Create](https://api-reference.hyperswitch.io/v1/payments/payments--create) on the profile with the external vault, with `payment_method` set to `wallet`, `payment_method_type` set to `apple_pay` or `google_pay`, and the wallet in `payment_method_data.vault_wallet`. Put the retrieval token in every token field: the DPAN, expiry month, expiry year, cryptogram and ECI. You can also create the payment first and send `payment_method_data` with [Payments Confirm](https://api-reference.hyperswitch.io/v1/payments/payments--confirm).

The response shows only masked wallet data: network, type and last four digits.

Things to know about `vault_wallet` payments:

* **Connectors:** Fiserv, Fiserv CommerceHub and Worldpay (XML).
* **Every token field must carry the same token.** A request that mixes tokens is rejected with HTTP 422 before the connector is called.
* **One payment per token.** The payment uses up the cryptogram, so a second payment with the same token fails, even if the first one was declined. Vault the wallet again to retry.
* The ECI field is optional.
