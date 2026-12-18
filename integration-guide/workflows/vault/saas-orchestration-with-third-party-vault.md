---
description: Connect third-party vaults to store cards
icon: plug
metaLinks:
  alternates:
    - saas-orchestration-with-third-party-vault.md
---

# SaaS Orchestration with Third-Party Vault

Merchants using Juspay Hyperswitch SaaS can still integrate a third-party PCI-compliant vault. This setup is ideal for merchants who already have existing token infrastructure (e.g., VGS, Tokenex and more).

### Key Highlights

* Combines the scalability of SaaS orchestration with third-party vault flexibility.
* Supports Vault Proxy APIs for tokenization/de-tokenization.
* Merchant retains token portability across platforms.

### Third party vault integration options

<table data-view="cards"><thead><tr><th align="center"></th><th align="center"></th></tr></thead><tbody><tr><td align="center"><strong>Merchant managed client with third-party vault's card form</strong></td><td align="center">The merchant directly integrates with the third-party vault SDK and card data is captured and tokenized using the third-party vault SDK</td></tr><tr><td align="center"><strong>Hyperswitch managed client with Third-Party Vault's card form</strong></td><td align="center">The Third-Party Vault SDK is loaded onto the Hyperswitch Unified Checkout SDK. The card data is captured and tokenized using the third-party vault SDK</td></tr><tr><td align="center"><strong>Hyperswitch managed client with native card form</strong></td><td align="center">In this approach, the Hyperswitch SDK is used to capture card details, but card storage and tokenization are handled by a third-party vault</td></tr></tbody></table>

### **Configuring Third-Party Vault on Hyperswitch**

For Third-Party Vaults to work with Hyperswitch you need to configure the required API credentials on the Hyperswitch dashboard. You can do this by navigating to _Orchestrator > Connector > Vault Processor_ and entering the required details.

#### 1. Juspay Hyperswitch managed client and card form

In this approach, the Hyperswitch SDK is used to capture card details, but card storage and tokenization are handled by a third-party vault. Hyperswitch backend orchestrates payments using tokens issued by the third-party vault.

**New user payments flow**

1. Load the Hyperswitch [Payments SDK ](../../payment-experience/payment/)via [Payments Create API request ](https://api-reference.hyperswitch.io/v1/payments/payments--create). The end-user enters their payment credentials for the selected payment option
2. The [Payment Confirm API request](https://api-reference.hyperswitch.io/v1/payments/payments--confirm) containing the payment method is sent to the PSP from Hyperswitch
3. Once the PSP responds with the outcome `approved` or `declined` along with the PSP token, Hyperswitch then proceeds to store and tokenize the card.
4. The card is stored in third-party vault, which returns a `vault_token`
5. Upon receiving the `vault_token`, Hyperswitch generates a `payment_method_id`. A `payment_method_id` is a versatile token and connects a lot of entities together like `customer_id`, `psp_token`, `vault_token`
6. This `payment_method_id` is returned to the merchant via webhooks

**Repeat user payments flow**

1. In a repeat-user payment, the Hyperswitch SDK will load the stored payment methods of the customer based the `customer_id` sent as part of the [Payments Create API request ](https://api-reference.hyperswitch.io/v1/payments/payments--create).
2. The end-user can select the desired payment option and add their `CVV`
3. The SDK sends the [Payment Confirm API request](https://api-reference.hyperswitch.io/v1/payments/payments--confirm) when the user hits `Pay`
4. The Hyperswitch backend resolves the `payment_method_id` to identify available `vault_token`
   1. Hyperswitch can use the `detokenize` flow to obtain the raw card in exchange for the `vault_token`. It will then send payload with the raw card credential to the payment provider or PSP downstream.

**Merchant Initiated Transaction (MIT) flow**

1. The merchant can perform the [MIT or Recurring transactions](../../payment-suite/payments/recurring-payments.md) using `payment_method_id`

<figure><img src="../../../.gitbook/assets/vault-saas-pay-third-party-vault.png" alt="Sequence diagram of hosted Hyperswitch with a third-party vault, covering new card and saved card payments"><figcaption></figcaption></figure>

#### 2. Juspay Hyperswitch managed client with Third-Party Vault's card form

In this flow, the Third-Party Vault SDK is layered directly onto the Hyperswitch Unified Checkout SDK. The Third-Party Vault SDK captures card details and tokenizes them immediately at the vault. This ensures that sensitive card data never touches the Hyperswitch server.

**New user payments flow**

1. Load the Hyperswitch [Payments SDK ](../../payment-experience/payment/)via [Payments Create API request ](https://api-reference.hyperswitch.io/v1/payments/payments--create). The end-user enters their payment credentials for the selected payment option. The Hyperswitch SDK in-turn loads the third-party vault SDK that has been configured in the merchant account.
2. The end-user enters their payment credentials for card payment method directly in the third-party vault SDK
3. The third-party vault SDK returns a `vault_token` and associated card metadata to the Hyperswitch SDK
4. The [Payment Confirm API request](https://api-reference.hyperswitch.io/v1/payments/payments--confirm) containing the `vault_token` and associated card metadata is sent to Hyperswitch server by the Hyperswitch SDK
5. Hyperswitch server then creates the PSP payload based on the payment providers or PSPs configured for the merchant
6. This PSP Payload containing the `vault_token` is sent to the Proxy endpoint of the third-party vault
7. The third-party vault replaces the `vault_token` with the raw card and sends the request to the PSP
8. Once the PSP responds with the outcome `approved` or `declined` along with the PSP token, the Proxy endpoint of the external vault sends the response back to Hyperswitch server
9. Upon receiving the `vault_token`, Hyperswitch generates a `payment_method_id`. A `payment_method_id` is a versatile token and connects a lot of entities together like `customer_id`, `psp_token`, `vault_token`
10. This `payment_method_id` and `vault_token` are returned to the merchant via webhooks

**Repeat user payments flow**

1. In a repeat-user payment, the Hyperswitch SDK will load the stored payment methods of the customer based the `customer_id` sent as part of the [Payments Create API request](https://api-reference.hyperswitch.io/v1/payments/payments--create).
2. The end-user can select the desired payment option and add their `CVV`
3. The SDK sends the [Payment Confirm API request](https://api-reference.hyperswitch.io/v1/payments/payments--confirm) API request to the Hyperswitch server when the user hits `Pay`
4. The Hyperswitch backend resolves the `payment_method_id` to identify available `vault_token`
   1. Hyperswitch can use the `detokenize` flow to obtain the raw card in exchange for the `vault_token`. It will then send payload with the raw card credential to the payment provider or PSP downstream.

**Merchant Initiated Transaction (MIT) flow**

1. The merchant can perform the [MIT or Recurring transactions](../../payment-suite/payments/recurring-payments.md) using `payment_method_id`

<figure><img src="../../../.gitbook/assets/vault-saas-pay-third-party-vault-2.png" alt="Sequence diagram of hosted Hyperswitch loading a third-party vault SDK to collect and tokenize a card before payment"><figcaption></figcaption></figure>

#### 3. Merchant managed client with third-party vault's card form

The merchant integrates with third-party vault SDK which manages the card data and user experience entirely independent of the Hyperswitch. The card is tokenized directly with the chosen vault, after which merchant will have to pass the token returned by third-party vault along with the card metadata to Hyperswitch to process the payment.

**New user payments flow**

1. Load the third-party vault SDK that has been integrated directly by the merchant.
2. The end-user enters their payment credentials for card payment method directly in the third-party vault SDK.
3. The third-party vault SDK returns a `vault_token` and associated card metadata.
4. The merchant will use [Payments Create API request](https://api-reference.hyperswitch.io/v1/payments/payments--create) to send the `vault_token` and associated card metadata to Hyperswitch server.
5. Hyperswitch server then creates the PSP payload based on the payment providers or PSPs configured for the merchant
6. This PSP Payload containing the `vault_token` is sent to the Proxy endpoint of the third-party vault
7. The third-party vault replaces the `vault_token` with the raw card and sends the request to the PSP
8. Once the PSP responds with the outcome `approved` or `declined` along with the PSP token, the Proxy endpoint of the third-party vault sends the response back to Hyperswitch server
9. Upon receiving the `vault_token`, Hyperswitch generates a `payment_method_id`. A `payment_method_id` is a versatile token and connects a lot of entities together like `customer_id`, `psp_token`, `vault_token`
10. This `payment_method_id` and `vault_token` are returned to the merchant via webhooks

**Repeat user payments flow**

1. In a repeat-user payment, the merchant needs to load the stored payment methods of the customer based the `customer_id` sent as part of the [Payment Method - List Customer Saved Payment Methods](https://api-reference.hyperswitch.io/v2/payment-methods/payment-method--list-customer-saved-payment-methods-v1) API request.
2. The end-user can select the desired payment option and add their `CVV`. This `CVV` is entered directly into the elements provided by third-party vault.
3. The third-party vault tokenizes the CVV temporarily and returns a `temp_vault_token`
4. The merchant will use [Payments Create API request](https://api-reference.hyperswitch.io/v1/payments/payments--create) to send the `vault_token` and the `temp_vault_token` of the card selected by the end user.
5. Hyperswitch server then creates the PSP payload based on the payment providers or PSPs configured for the merchant
6. This PSP Payload containing the `vault_token` and `temp_vault_token` is sent to the Proxy endpoint of the third-party vault
7. The third-party vault replaces the `vault_token` with raw card, the `temp_vault_token` with CVV and sends the request to the PSP
8. Once the PSP responds with the outcome `approved` or `declined` along with the PSP token, the Proxy endpoint of the third-party vault sends the response back to Hyperswitch server

**Merchant Initiated Transaction (MIT) flow**

1. The merchant can perform the [MIT or Recurring transactions](../../payment-suite/payments/recurring-payments.md) using `vault_token`
