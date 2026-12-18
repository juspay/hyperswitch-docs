---
description: >-
  Decrypt Apple Pay and Google Pay tokens with managed keys, vault the device
  PAN, and use the one-time cryptogram through retrieval, the proxy, or a
  payment
icon: vault
---

# Vault Apple Pay and Google Pay Tokens

In this flow Hyperswitch decrypts the Apple Pay or Google Pay token with the certificate or key linked from [Managed Apple Pay Certificates and Google Pay Keys](managed-apple-pay-certificates-and-google-pay-keys.md), and stores the card details in the Hyperswitch vault. No connector is needed to vault the token.

#### **Mechanism:**

1. Your server or app sends the **encrypted Apple Pay or Google Pay token** to Hyperswitch.
2. Hyperswitch decrypts the token with the key linked to your profile, or to your merchant if the profile has none.
3. Hyperswitch stores the device PAN (DPAN) and expiry in the vault and keeps the cryptogram and ECI for a short time under a one-time **retrieval token** (`payment_method_token`).
4. Hyperswitch returns only masked wallet data _(last four digits, network, type and expiry)_ along with the retrieval token.
5. You use the retrieval token to read the decrypted data, send it to your processor through the proxy, or pay through Hyperswitch.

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

### **Configuration :**

#### **Prerequisites**

Before beginning, below prerequisites need to be fulfilled. _Please feel free to reach out to Hyperswitch support if you are stuck at any stage._

1. An Apple Pay certificate or a Google Pay key linked to your merchant or profile. Follow [Managed Apple Pay Certificates and Google Pay Keys](managed-apple-pay-certificates-and-google-pay-keys.md) to set it up.
2. Your Hyperswitch API key and Profile ID. See [Vault Configuration](https://docs.hyperswitch.io/integration-guide/workflows/vault/configuration) for where to find them.

#### **Vaulting the Token**

You can vault the Apple Pay or Google Pay token by following the steps mentioned below -

* Collect the token from the wallet:
  * For **Apple Pay**, **base64 encode** the `paymentData` object of the Apple Pay payment token and pass it as `payment_data`
  * For **Google Pay**, pass `paymentMethodData.tokenizationData.token` as it is in `tokenization_data.token`, with `type` set to `DIRECT`
* To vault from your server, call [Create Payment Method](https://api-reference.hyperswitch.io/v2/payment-methods/payment-method--create-v1) with `payment_method_type` as `wallet` and `payment_method_subtype` as `apple_pay` or `google_pay`
* To vault from your app instead, create a [Payment Method Session](https://api-reference.hyperswitch.io/v2/payment-method-session/payment-method-session--create-v1) on your server and [confirm it](https://api-reference.hyperswitch.io/v2/payment-method-session/payment-method-session--confirm-a-payment-method-session-v1) from your app using your publishable key and the session's client secret
* Set `storage_type` to `volatile` to keep the card details for a short time, or to `persistent` to save them for a customer _(persistent needs a `customer_id`)_
* Save the retrieval token from the response. It is in `payment_method_token` for Create Payment Method, and in `associated_payment_methods` for the session confirm

{% hint style="warning" %}
A profile with an external vault enabled can store wallets as `volatile` only. Vault wallets you want to keep on a profile that uses the Hyperswitch vault.
{% endhint %}

#### **Using the Retrieval Token**

Keep the following in mind when you use the retrieval token -

* The cryptogram and ECI can be read **only once**. The first retrieval, proxy call or payment with the token gets them; after that they are returned as `null`
* The retrieval token expires after your profile's order fulfillment time _(15 minutes by default)_
* The payment method ID never returns the cryptogram or ECI, only the DPAN and expiry
* To get a new cryptogram, vault the wallet again. A failed payment does not give the cryptogram back

**Note:** Apple Pay tokens for some cards _(for example, American Express)_ do not carry an ECI, so `eci` is `null` even on the first read. Google Pay `PAN_ONLY` tokens have no cryptogram.

You can use the retrieval token in one of the three ways mentioned below.

#### **Retrieving the Decrypted Data**

If you are PCI compliant and build the processor request yourself, you can read the decrypted data by following the steps mentioned below -

* Call [Retrieve Payment Method](https://api-reference.hyperswitch.io/v2/payment-methods/payment-method--retrieve-v1) with the retrieval token and `fetch_raw_detail=true`
* The DPAN, expiry, cryptogram and ECI are in `raw_payment_method_data`, under `apple_pay_decrypted_data` or `google_pay_decrypted_data`. For Google Pay, `auth_method` tells you whether the token is `CRYPTOGRAM_3DS` or `PAN_ONLY`

**Note:** With `fetch_raw_detail=false`, you get only the masked data and the cryptogram is not used up.

#### **Sending the Token to your Processor through the Proxy**

If you want Hyperswitch to fill the card details into your processor request, you can use the proxy by following the steps mentioned below -

* Call [Proxy](https://api-reference.hyperswitch.io/v2/proxy/proxy-v1) with your processor's request, URL and headers
* Set `token` to the retrieval token and `token_type` to `payment_method_token`
* In your request body, use the placeholders below where your processor expects each value

| Placeholder | Value |
| --- | --- |
| `{{$application_primary_account_number}}` | DPAN |
| `{{$expiry_month}}` | Expiry month _(MM)_ |
| `{{$expiry_year}}` | Expiry year _(YYYY)_ |
| `{{$cryptogram}}` | Cryptogram _(one time)_ |
| `{{$eci}}` | ECI _(one time; JSON `null` if the wallet did not send one)_ |

**Note:** If the cryptogram was already used or has expired, Hyperswitch rejects the request without calling your processor. A proxy call with the payment method ID can fill only the DPAN and expiry.

#### **Paying through Hyperswitch with an External Vault**

If you want to run the payment through Hyperswitch routing and connectors without handling the card details, use the Hyperswitch vault as the external vault of the profile that takes the payment.

**Enabling the Required Configs**

The payment goes through the Hyperswitch payment methods service and the Unified Connector Service, so the configs below must be enabled for your organization:

| Config | Value |
| --- | --- |
| `system.should_call_pm_modular_service` | `true` |
| `ucs_enabled` | `true` |
| `ucs_rollout_config_<organization_id>` | `{"rollout_percent":1.0,"execution_mode":"primary"}` |

**Note:** On Hyperswitch Cloud, please reach out to Hyperswitch support to enable these for your organization. If you self-host Hyperswitch, set them yourself.

**Adding the Hyperswitch Vault as a Vault Processor**

You can add the Hyperswitch vault as a vault processor by following the steps mentioned below -

* Login to [Hyperswitch dashboard](https://app.hyperswitch.io/)
* Go to **Connectors → Vault Processor** and click on Connect next to **Juspay Hosted Vault**

<figure><img src="../.gitbook/assets/wallet-external-vault-processor-list.png" alt="Vault Processor page listing Juspay Hosted Vault and VGS"><figcaption></figcaption></figure>

* Select the profile that takes the payment, and enter the details of the profile where you vault the wallets:
  * In API Key, enter an API key of that merchant
  * In Publishable Key, enter the publishable key of that merchant
  * In Profile ID, enter the ID of that profile

<figure><img src="../.gitbook/assets/wallet-external-vault-juspay-hosted-vault-credentials.png" alt="Juspay Hosted Vault form with Profile, API Key, Publishable Key and Profile ID fields"><figcaption></figcaption></figure>

* Click on **Connect and Proceed**. The vault processor will show as **Active**

<figure><img src="../.gitbook/assets/wallet-external-vault-juspay-hosted-vault-connected.png" alt="Juspay Hosted Vault connected with status ACTIVE"><figcaption></figcaption></figure>

**Enabling the External Vault**

You can enable the external vault by following the steps mentioned below -

* Go to **Developers → Payment Settings** and open the **Vault** tab
* Turn on **Enable External Vault**
* In Vault Connectors, select the Juspay Hosted Vault you added. Leave Vault Token empty
* Click on Update

<figure><img src="../.gitbook/assets/wallet-external-vault-payment-settings-enabled.png" alt="Payment Settings Vault tab with Enable External Vault on and the hyperswitch_vault connector selected"><figcaption></figcaption></figure>

**Connecting a Processor**

* On the same profile, connect **Fiserv**, **Fiserv CommerceHub** or **Worldpay (XML)** with Apple Pay and Google Pay enabled, and make sure routing selects it

**Making the Payment**

You can make the payment by following the steps mentioned below -

* Call [Payments Create](https://api-reference.hyperswitch.io/v1/payments/payments--create) on the profile with the external vault, with `payment_method` as `wallet` and `payment_method_type` as `apple_pay` or `google_pay`
* Pass the wallet in `payment_method_data.vault_wallet`, and put the retrieval token in every token field _(DPAN, expiry month, expiry year, cryptogram and ECI)_
* You can also create the payment first and pass `payment_method_data` later with [Payments Confirm](https://api-reference.hyperswitch.io/v1/payments/payments--confirm)
* The response shows only masked wallet data _(network, type and last four digits)_

{% hint style="warning" %}
* Every token field must carry the same retrieval token. A request with different tokens is rejected before your processor is called.
* A retrieval token can be used for **one payment only**. If the payment fails, vault the wallet again to retry.
{% endhint %}
