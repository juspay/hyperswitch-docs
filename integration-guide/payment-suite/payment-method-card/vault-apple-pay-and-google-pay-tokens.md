---
description: >-
  Decrypt Apple Pay and Google Pay tokens in the Hyperswitch payment methods
  modular service with managed keys, vault the device PAN, and pay through your
  self-hosted Hyperswitch with the one-time cryptogram
icon: vault
---

# Vault Apple Pay and Google Pay Tokens

In this flow the Hyperswitch payment methods modular service decrypts the Apple Pay or Google Pay token with the certificate or key linked from [Managed Apple Pay Certificates and Google Pay Keys](managed-apple-pay-certificates-and-google-pay-keys.md), and stores the card details in the Hyperswitch vault. No connector is needed to vault the token.

You can then pay through your self-hosted Hyperswitch with the modular service as the external vault, so the card details never reach your servers. If you are PCI compliant, you can also read the decrypted data or call your processor through the proxy yourself.

#### **Mechanism:**

1. Your app sends the **encrypted Apple Pay or Google Pay token** to your server.
2. Your server vaults the token in the modular service, on your **modular service profile**.
3. The modular service decrypts the token with the key linked to the modular service profile, or to its merchant if the profile has none.
4. It stores the device PAN (DPAN) and expiry in the vault, and keeps the cryptogram and ECI for a short time under a one-time **retrieval token** (`payment_method_token`). Only masked wallet data _(last four digits, network, type and expiry)_ is returned with the retrieval token.
5. Your server creates the payment on your **self-hosted profile** with the retrieval token in place of the card details.
6. Your self-hosted Hyperswitch routes the payment and sends the processor request with placeholders through the modular service, which fills in the DPAN, expiry, cryptogram and ECI on its way to the processor.

```mermaid
sequenceDiagram
  participant App as Your app
  participant Server as Your server
  participant PM as Modular service (modular service profile)
  participant HS as Self-hosted Hyperswitch (self-hosted profile)
  participant PSP as Processor

  App->>Server: Encrypted Apple Pay / Google Pay token
  Server->>PM: Create payment method
  PM->>PM: Decrypt with the linked certificate or key, store DPAN and expiry
  PM-->>Server: Masked wallet data + payment_method_token
  Server->>HS: Payments Create with vault_wallet
  HS->>PM: Processor request with placeholders
  PM->>PSP: DPAN, expiry, cryptogram and ECI filled in
  PSP-->>PM: Processor response
  PM-->>HS: Processor response
  HS-->>Server: Payment result with masked wallet data
```

### **Configuration :**

#### **Prerequisites**

You work with two profiles in this guide. _Please feel free to reach out to Hyperswitch support if you are stuck at any stage._

* The **modular service profile**, on the Hyperswitch payment methods modular service. The wallets are decrypted and stored here.
* The **self-hosted profile**, on your self-hosted Hyperswitch. It takes the payment, routes it to your processor, and uses the modular service profile as its external vault.

**For the modular service profile:**

1. Its API key, publishable key and profile ID. See [Vault Configuration](https://docs.hyperswitch.io/integration-guide/workflows/vault/configuration) for where to find them.
2. An Apple Pay certificate or a Google Pay key linked to the modular service profile or its merchant. Follow [Managed Apple Pay Certificates and Google Pay Keys](managed-apple-pay-certificates-and-google-pay-keys.md) to set it up.

**For the self-hosted profile** _(needed only to pay through your self-hosted Hyperswitch)_**:**

1. The modular service profile set up as the external vault of the self-hosted profile. Follow the steps mentioned below -

##### **Step 1: Enabling the Required Configs**

Vault wallet payments go through the modular service and UCS. Set these configs for your organization on your self-hosted Hyperswitch:

| Config | Value |
| --- | --- |
| `system.should_call_pm_modular_service` | `true` |
| `ucs_enabled` | `true` |
| `ucs_rollout_config_<organization_id>` | `{"rollout_percent":1.0,"execution_mode":"primary"}` |

Set `system.should_call_pm_modular_service` in Superposition, or as `should_call_pm_modular_service_<organization_id>` in the configs table. Set the two UCS configs in the configs table.

In your Hyperswitch config file, set `base_url` under `[connectors.hyperswitch_vault]` to the URL of the modular service, and `base_url` under `[grpc_client.unified_connector_service]` to the address of your UCS. Restart Hyperswitch after the change.

In your Hyperswitch Control Center config, set `vault_processor = true` under `[default.features]` to show **Connectors → Vault Processor** and the **Vault** tab in Payment Settings. If you set `vaultProcessors` under `[default.connector_list_for_live]`, include `hyperswitch_vault` in it, or Juspay Hosted Vault is not listed.

##### **Step 2: Adding the Modular Service Profile as a Vault Processor**

You can add the modular service profile as a vault processor by following the steps mentioned below -

* Login to your Hyperswitch Control Center
* Go to **Connectors → Vault Processor** and click on Connect next to **Juspay Hosted Vault**

<figure><img src="../../../.gitbook/assets/wallet-external-vault-processor-list.png" alt="Vault Processor page listing Juspay Hosted Vault and VGS"><figcaption></figcaption></figure>

* Select your self-hosted profile, and enter the details of the modular service profile:
  * In API Key, enter an API key of the modular service profile's merchant
  * In Publishable Key, enter the publishable key of the modular service profile's merchant
  * In Profile ID, enter the ID of the modular service profile

<figure><img src="../../../.gitbook/assets/wallet-external-vault-juspay-hosted-vault-credentials.png" alt="Juspay Hosted Vault form with Profile, API Key, Publishable Key and Profile ID fields"><figcaption></figcaption></figure>

* Click on **Connect and Proceed**. The vault processor will show as **Active**

<figure><img src="../../../.gitbook/assets/wallet-external-vault-juspay-hosted-vault-connected.png" alt="Juspay Hosted Vault connected with status ACTIVE"><figcaption></figcaption></figure>

**Note:** Through the API, use [Merchant Connector Create](https://api-reference.hyperswitch.io/v1/merchant-connector-account/merchant-connector--create) on the self-hosted profile with `connector_type` as `vault_processor`, `connector_name` as `hyperswitch_vault`, and the API key, publishable key and profile ID in `api_key`, `key1` and `api_secret` of `connector_account_details` _(`auth_type` as `SignatureKey`)_.

{% hint style="warning" %}
Use the API key of the merchant that vaults the wallets. The modular service looks up the retrieval token under that merchant, so a token vaulted under another merchant is not found and the payment fails.
{% endhint %}

##### **Step 3: Enabling the External Vault**

You can enable the external vault on your self-hosted profile by following the steps mentioned below. The **Vault** tab shows only after the profile has a vault processor, so finish Step 2 first -

* Select your self-hosted profile, go to **Developers → Payment Settings** and open the **Vault** tab
* Turn on **Enable External Vault**
* In Vault Connectors, select the Juspay Hosted Vault you added. Leave Vault Token empty
* Click on Update

<figure><img src="../../../.gitbook/assets/wallet-external-vault-payment-settings-enabled.png" alt="Payment Settings Vault tab with Enable External Vault on and the hyperswitch_vault connector selected"><figcaption></figcaption></figure>

**Note:** Through the API, use [Profile Update](https://api-reference.hyperswitch.io/v1/business-profile/business-profile--update) with `is_external_vault_enabled` as `enable` and the vault processor's `merchant_connector_id` in `external_vault_connector_details.vault_connector_id`.

{% hint style="info" %}
The processor and the external vault must be on the same self-hosted profile. Hyperswitch takes the external vault from the profile of the payment, so a payment on a profile without it is not sent through the modular service.
{% endhint %}

### **Vaulting the Token**

You vault the token on the **modular service profile**. Follow the steps mentioned below -

* Collect the token from the wallet:
  * For **Apple Pay**, **base64 encode** the `paymentData` object of the Apple Pay payment token and pass it as `payment_data`
  * For **Google Pay**, pass `paymentMethodData.tokenizationData.token` as it is in `tokenization_data.token`, with `type` set to `DIRECT`
* To vault from your server, call [Create Payment Method](https://api-reference.hyperswitch.io/v2/payment-methods/payment-method--create-v1) with the modular service profile's API key and profile ID, `payment_method_type` as `wallet` and `payment_method_subtype` as `apple_pay` or `google_pay`
* To vault from your app instead, create a [Payment Method Session](https://api-reference.hyperswitch.io/v2/payment-method-session/payment-method-session--create-v1) on your server and [confirm it](https://api-reference.hyperswitch.io/v2/payment-method-session/payment-method-session--confirm-a-payment-method-session-v1) from your app using the publishable key and the session's client secret
* Set `storage_type` to `volatile` to keep the card details for a short time, or to `persistent` to save them for a customer _(persistent needs a `customer_id`)_
* Save the retrieval token from the response. It is in `payment_method_token` for Create Payment Method, and in `associated_payment_methods` for the session confirm

{% hint style="warning" %}
A profile with an external vault enabled can store wallets as `volatile` only. Vault the wallets on the modular service profile, not on the self-hosted profile.
{% endhint %}

### **Using the Retrieval Token**

Keep the following in mind when you use the retrieval token -

* The cryptogram and ECI can be read **only once**. The first payment, retrieval or proxy call with the token gets them; after that they are returned as `null`
* The retrieval token expires after the modular service profile's order fulfillment time _(15 minutes by default)_
* The payment method ID never returns the cryptogram or ECI, only the DPAN and expiry
* To get a new cryptogram, vault the wallet again. A failed payment does not give the cryptogram back

**Note:** Apple Pay tokens for some cards _(for example, American Express)_ do not carry an ECI, so `eci` is `null` even on the first read. Google Pay `PAN_ONLY` tokens have no cryptogram.

You can use the retrieval token in one of the three ways mentioned below.

#### **Paying through your Self-hosted Hyperswitch**

You can make the payment by following the steps mentioned below -

* Call [Payments Create](https://api-reference.hyperswitch.io/v1/payments/payments--create) on your self-hosted Hyperswitch with the self-hosted profile ID, `payment_method` as `wallet` and `payment_method_type` as `apple_pay` or `google_pay`
* Pass the wallet in `payment_method_data.vault_wallet`, and put the retrieval token in every token field:
  * For **Google Pay**, under `vault_wallet.google_pay.tokenization_data`: `application_primary_account_number`, `card_exp_month`, `card_exp_year`, `cryptogram`, `eci_indicator` and `auth_method`. Pass `type`, `description` and `info` as the wallet returned them
  * For **Apple Pay**, under `vault_wallet.apple_pay.payment_data`: `application_primary_account_number`, `application_expiration_month`, `application_expiration_year`, `device_manufacturer_identifier`, and `online_payment_cryptogram` and `eci_indicator` inside the nested `payment_data`. Pass `payment_method` and `transaction_identifier` as the wallet returned them
* You can also create the payment first and pass `payment_method_data` later with [Payments Confirm](https://api-reference.hyperswitch.io/v1/payments/payments--confirm)
* The response shows only masked wallet data _(network, type and last four digits)_

{% hint style="warning" %}
* Every token field must carry the same retrieval token. A request with different tokens is rejected before your processor is called.
* A retrieval token can be used for **one payment only**. If the payment fails, vault the wallet again to retry.
{% endhint %}

#### **Retrieving the Decrypted Data**

If you are PCI compliant and build the processor request yourself, you can read the decrypted data by following the steps mentioned below -

* Call [Retrieve Payment Method](https://api-reference.hyperswitch.io/v2/payment-methods/payment-method--retrieve-v1) with the modular service profile's API key and profile ID, the retrieval token and `fetch_raw_detail=true`
* The DPAN, expiry, cryptogram and ECI are in `raw_payment_method_data`, under `apple_pay_decrypted_data` or `google_pay_decrypted_data`. For Google Pay, `auth_method` tells you whether the token is `CRYPTOGRAM_3DS` or `PAN_ONLY`

**Note:** With `fetch_raw_detail=false`, you get only the masked data and the cryptogram is not used up.

#### **Sending the Token to your Processor through the Proxy**

If you want the modular service to fill the card details into your own processor request, you can use the proxy by following the steps mentioned below -

* Call [Proxy](https://api-reference.hyperswitch.io/v2/proxy/proxy-v1) with the modular service profile's API key and profile ID, and your processor's request, URL and headers
* Set `token` to the retrieval token and `token_type` to `payment_method_token`
* In your request body, use the placeholders below where your processor expects each value

| Placeholder | Value |
| --- | --- |
| `{{$application_primary_account_number}}` | DPAN |
| `{{$expiry_month}}` | Expiry month _(MM)_ |
| `{{$expiry_year}}` | Expiry year _(YYYY)_ |
| `{{$cryptogram}}` | Cryptogram _(one time)_ |
| `{{$eci}}` | ECI _(one time; JSON `null` if the wallet did not send one)_ |

**Note:** If the cryptogram was already used or has expired, the modular service rejects the request without calling your processor. A proxy call with the payment method ID can fill only the DPAN and expiry.
