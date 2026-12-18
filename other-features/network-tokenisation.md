---
description: >-
  Network Tokenization in Hyperswitch: Increase Security and Authorization Rates
  with Minimal Changes
icon: shield-check
metaLinks:
  alternates:
    - network-tokenisation.md
---

# Network Tokenisation

### What is Network Tokenization?

Network tokenization is the process of replacing sensitive card details (like PAN) with a unique, merchant-specific token issued and managed by card networks (Visa, Mastercard, etc.). These tokens can be safely used in transactions and stored without increasing PCI scope.

As more issuers and networks prioritize token-first infrastructure, network tokenization is rapidly becoming the standard for secure and high-converting card payments globally.

A network token is scoped to a Merchant, Customer & Token Requestor ensuring a more secure payment experience. Every entity to the left of Network will transact using a token and the entities to the right will have card details. Each token is also unique to the Network provider.

<div data-full-width="false"><figure><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXdTTFA15C5uBOpzeRHfpxLyVSOXUgTzo8hhhECmHMzVp_Tg8NvSQ2PBi1ptG99ZhinPI5seKzESVf4IBoku_NYKe-CYn6zfV4gnC9yTMevLJmETNa8U8D39B8eNZOBisNzBGmPSXw?key=L_7zrdqKs_cTzmvGXIqAyQ" alt="Network tokenization flow from consumer to merchant, acquirer, network and issuer, with the network converting the token to a card number"><figcaption></figcaption></figure></div>

### Key Advantages for Merchants:

1. **Reduced Security Vulnerability:** By using network tokens instead of sensitive card information, you minimize the impact of data breaches, as the network token is specific to a merchant and is of no use to malicious actors. This helps you maintain customer trust and avoid the financial and reputational damage associated with security incidents.
2. **Up-to-date Cardholder Information:** Tokenization automatically updates cardholder information if the card is lost, expired, or reissued. This ensures uninterrupted recurring payments, increasing customer retention and reducing payment disruptions.
3. **Improved Authorization Rates:** Transactions using network tokens are considered more authentic by networks due to richer metadata. This leads to fewer declines and significantly improves your authorization rates by up to 3-5%
4. **Reduced Fraud:** Network tokens are less prone to frauds and have been shown to reduce fraud by up to 26%, which means fewer chargebacks and losses for your business, ultimately improving your bottom line.
5. **Simplified Compliance:** With tokenization, your business doesn't need to store sensitive card data, reducing the scope and cost of compliance efforts.
6. **Reduced Interchange costs:** Networks in certain geographies provide interchange cost savings to merchants up to 10bps in case of using network tokenization

### Supported Networks via Hyperswitch

Currently supported: Visa, Mastercard, American Express

(Additional networks may be added based on merchant needs and network readiness.)

Payment connectors that accept network tokens directly include Adyen, Cybersource, Peach Payments, TrustPay, Checkout and Nuvei. Which of them Hyperswitch uses for tokenised payments depends on the connector allow-list configured for your deployment; on Hyperswitch Cloud, ask support which connectors are enabled for your account.


### Juspay as Token Requestor / Token Service Provider

Juspay is certified as both a Token Requestor (TR) and Token Service Provider (TSP). This means:

* As a Token Requestor, we initiate token provisioning with card networks on your behalf.
* As a TSP, we securely manage token lifecycle events: provisioning, detokenization, refresh, suspension, and deletion.

Juspay's tokenization suite is capable of handling the complete token lifecycle management. We've issued more than 150 million network tokens globally.

By leveraging Juspay's infrastructure through Juspay Hyperswitch, you get seamless access to tokenization features without having to integrate with each network independently or worry about certifications.

#### Bring your own Token Requestor credentials

We also offer you the flexibility to bring your own Token Requestor credentials and configure them within our system so that all network tokenization requests are made using your own credentials. This could ensure better control, compliance alignment, and consistency across your systems.

### Hyperswitch: Network Tokenization Support Modes

Juspay Hyperswitch supports three distinct Network Tokenization flows, depending on how you're integrated:

#### 1. Network Tokenization during Payments (via Hyperswitch Orchestration)

When you process payments using Hyperswitch's orchestration layer, you can perform tokenized payments directly - Hyperswitch handles provisioning and using the network token dynamically at payment time. We also take care of optimizing authorization rates and latency by switching between network tokens and clear PAN.

#### 2. Network Tokenization during Vaulting (via Hyperswitch Vault service)

You can network tokenize cards at the time of storage in Hyperswitch's Vault service. These network tokens can later be used for recurring payments, subscriptions, or one-click checkouts in combination with NTID or cryptogram.

#### 3. Standalone Network Tokenization API Service

Use Juspay's standalone Network Tokenization API service to provision, manage, or detokenize network tokens - without using Hyperswitch's payment orchestration or vault services.

***

### 1. Network Tokenization during Payments (via Hyperswitch Orchestration)

_No changes required to your PSP integrations. Hyperswitch handles the token lifecycle, retries, and PAN fallback automatically._

In this flow:

* Hyperswitch dynamically provisions a network token at the time of payment.
* The network token is used in real-time to complete the transaction.
* If a payment fails when using a network token for a reason the network flags as retryable on the card, Hyperswitch retries it on the same connector with the clear PAN from the vault (plus the network transaction id for merchant-initiated payments). This retry, like the vault-card fallback in mode 2, runs only when clear-PAN retries are enabled on the business profile (`is_clear_pan_retries_enabled`), which has no dashboard control and is set through the profile API or by [support](https://hyperswitch.io/contact-us).
* Hyperswitch also optimizes for latency by falling back to Clear PAN + CVV/NTI
* When a Payment Account Reference (PAR) is available, Hyperswitch surfaces it: the network-token data carries `par` when the token service returns it, and a PSP that returns a PAR on a payment (today Checkout, Worldpay XML and Archipel) has it stored on the payment attempt and returned as `payment_account_reference` in the payments response. Both are optional, so don't assume every token or response includes one.

#### Flow Summary:

```mermaid
%%{init: {
  "theme": "base",
  "themeVariables": {
    "primaryColor": "#ffffff",
    "primaryBorderColor": "#2563EB",
    "lineColor": "#2563EB",
    "secondaryColor": "#EFF6FF",
    "tertiaryColor": "#DBEAFE",
    "fontFamily": "Inter, system-ui, sans-serif",
    "fontSize": "14px",
    "textColor": "#000000",

    "actorBkg": "#346DDB",
    "actorBorder": "#999999",
    "actorTextColor": "#ffffff",

    "signalColor": "#000000",
    "signalTextColor": "#696969",

    "labelBoxBkgColor": "#346DDB",
    "labelBoxBorderColor": "#2563EB",
    "loopTextColor": "#000080"
  }
}}%%
sequenceDiagram
    participant MS as Merchant Server
    participant UI as Hyperswitch UI/Checkout
    participant HS as Hyperswitch Server
    participant HV as Hyperswitch Vault
    participant CN as Card Network
    participant PSP as PSP

    rect rgb(240, 240, 240)
        Note over MS,PSP: Setup
        Note over MS,HS: Enable NT on orchestration account
        Note over MS,HS: Choose Juspay TR ID or bring your own
    end

    rect rgb(240, 240, 240)
        Note over MS,PSP: During Checkout
        Note over UI: End user enters card details
        UI->>HS: Submit card details
        HS->>CN: Request network token
        CN-->>HS: Return token + cryptogram (if eligible)

        alt Tokenization successful
            HS->>PSP: Send network token + cryptogram
            PSP-->>HS: success_response
        else Tokenization failed / Payments using Tokenization failed
            HS->>PSP: Send clear PAN + CVV
        end

        alt Card to be stored
            HS->>HV: Store network token (and optionally PAN)
            HS-->>UI: Return token (optional)
        end
    end
```

1. Enable **Network Tokenization** for your business profile in the Hyperswitch control center, under Developers → Payment Settings → Payment Behaviour. In sandbox you can switch it on yourself; if the toggle is greyed out in your environment, reach out to our support team to have network tokenization enabled for your account. The same setting is `is_network_tokenization_enabled` on the business profile API.
   1. You can either bring your own TRID or use Juspay's TRID to request network tokens
2. The end user enters their card details on your checkout
3. Hyperswitch provisions a network token and cryptogram if the card is eligible for tokenization
4. If tokenization succeeds, Hyperswitch passes the network token + cryptogram to the PSPs for payments processing
5. If tokenization fails, Hyperswitch uses clear PAN + CVV to process payments through the PSPs
6. If the end user had agreed to store the card, the card is saved in the Hyperswitch vault together with the network token from step 3. If no token was obtained before the authorization, Hyperswitch schedules a background task after the save that provisions the token and attaches it to the saved card, retrying if the token service fails; a payment made before that task completes uses the stored card instead. Optionally, the token can be returned to the merchant for future use.

{% hint style="info" %}
**Guest checkout in India.** For business profiles whose business country is India, a card that the customer is not saving is still tokenised at payment time: Hyperswitch fetches an Alt-ID and cryptogram for the card and pays with those instead of the card number, as the RBI requires, on the card network and connector pairs your deployment has configured for it. The card is not stored. Network Tokenization must be on for the profile; if it is off, these payments fail rather than falling back to the card. Merchants outside India are not affected.
{% endhint %}


#### How to Try:

Contact our support team to enable Network Tokenization on your merchant account and receive access. You can test tokenized payment flows in sandbox before going live.

***

### 2. Network Tokenization during Vaulting (via Hyperswitch Vault)

In this flow:

* You integrate with [Hyperswitch's standalone Vault service](../integration-guide/workflows/vault/).
* Card details are securely captured and stored alongside PSP tokens and network tokens
* The tokens can be used across multiple gateways. Retrieve the network token with a fresh cryptogram before each payment and send it through your own payments setup, or let Hyperswitch make the later payment by referencing the vaulted card (see step 6 below).

#### Flow Summary:

```mermaid
%%{init: {
  "theme": "base",
  "themeVariables": {
    "primaryColor": "#ffffff",
    "primaryBorderColor": "#2563EB",
    "lineColor": "#2563EB",
    "secondaryColor": "#EFF6FF",
    "tertiaryColor": "#DBEAFE",
    "fontFamily": "Inter, system-ui, sans-serif",
    "fontSize": "14px",
    "textColor": "#000000",

    "actorBkg": "#346DDB",
    "actorBorder": "#999999",
    "actorTextColor": "#ffffff",

    "signalColor": "#000000",
    "signalTextColor": "#696969",

    "labelBoxBkgColor": "#346DDB",
    "labelBoxBorderColor": "#2563EB",
    "loopTextColor": "#000080"
  }
}}%%

sequenceDiagram
    participant MS as Merchant Server
    participant UI as Hyperswitch UI SDK
    participant HV as Hyperswitch Vault Server
    participant HS as Hyperswitch Server
    participant CN as Card Network
    participant PSP as PSP

    Note over MS,HV: Sign up for Standalone Vault
    Note over MS,HV: Initiate payment method session with Network Tokenization request

    alt Using UI SDK
        Note over UI: End user enters card details
        UI->>HV: Send card details securely
    else Using Server API
        MS->>HV: Send card details (S2S)
    end

    HV->>PSP: Tokenize with PSP
    PSP-->>HV: Return PSP token + NTI (if any)
    Note over HV: Store PAN + PSP tokens
    HV-->>MS: Return payment method id + PSP tokens + NTI

    rect rgb(230, 238, 240)
        Note over HV,CN: Background task after the save, retried on failure
        HV->>CN: Provision network token
        CN-->>HV: Token
        Note over HV: Token references stored on the payment method
    end

    rect rgb(240, 240, 240)
        Note over MS,PSP: Later usage
        alt Through your own payments system
            MS->>HV: /retrieve_payment_method
            HV-->>MS: Return NT + cryptogram
            MS->>PSP: Use NT + cryptogram or NTI to process payments
        else Through Hyperswitch (MIT)
            MS->>HS: Confirm with vault alias + NTI, or NT with vault alias fallback
            HS->>PSP: Pay with NT, then retry on the vault card if the decline is retryable
        end
    end
```

1. Merchant signs up for [Hyperswitch's standalone vault service](../integration-guide/workflows/vault/) and enables **Network Tokenization** for the business profile in the control center (Developers → Payment Settings → Payment Behaviour). Each payment method session create request then asks for tokenization with `network_tokenization: { "enable": "Enable" }`; a session without it saves the card untokenized.
2. Card details are captured from the end users via Hyperswitch's PCI-compliant UI SDK or merchant passes them using the Server to Server APIs.
3. Hyperswitch provisions a network token and stores it securely along with the card details if the merchant chooses to vault clear PAN in Hyperswitch vault
4. The network token along with PSP tokens and NTI (if returned by the PSP) is passed back to the merchant
5. Token can be retrieved later by the merchant along with cryptogram using the Retrieve payment method endpoint
6. Merchant can use the retrieved Network token + cryptogram or NTI to process payments later through their own payments system, or through Hyperswitch by sending the vault alias with the network transaction id (`network_transaction_id_and_vault_card_details`) or the network token with the vault alias as a fallback (`network_token_with_vault_card_fallback`); see [Save a payment method](../integration-guide/payment-suite/payments/save-a-payment-method/README.md#mit-with-an-externally-vaulted-card). Both need an external vault configured on the business profile; the fallback also needs clear-PAN retries enabled on the profile.

#### How to Try?

Contact our support team to enable Network Tokenization on your merchant account and receive access. You can test tokenized payment flows in sandbox before going live. You can learn more and try out our Vault service here.

***

### 3. Standalone Network Tokenization Service (via Juspay Tokenization service)

This is a lightweight, standalone integration when you:

* Already have your own PCI compliant vault or orchestration system but want to add Network Tokenization for better auth rates and lower costs
* You only want to use Juspay to provision and manage network tokens

#### Flow Summary:

```mermaid
%%{init: {
  "theme": "base",
  "themeVariables": {
    "primaryColor": "#ffffff",
    "primaryBorderColor": "#2563EB",
    "lineColor": "#2563EB",
    "secondaryColor": "#EFF6FF",
    "tertiaryColor": "#DBEAFE",
    "fontFamily": "Inter, system-ui, sans-serif",
    "fontSize": "14px",
    "textColor": "#000000",

    "actorBkg": "#346DDB",
    "actorBorder": "#999999",
    "actorTextColor": "#ffffff",

    "signalColor": "#000000",
    "signalTextColor": "#696969",

    "labelBoxBkgColor": "#346DDB",
    "labelBoxBorderColor": "#2563EB"
  }
}}%%
sequenceDiagram
    participant MS as Merchant Server
    participant JS as Juspay Server
    participant CN as Card Network
    participant PSP as PSP

    Note over MS,JS: Sign up for Network Tokenization
    Note over MS,JS: Choose to use Juspay TR ID or own TR ID

    rect rgb(240, 240, 240)
        Note over MS,PSP: Token Lifecycle APIs
        MS->>JS: /generate_token (PAN, expiry, etc.)
        JS->>CN: Provision network token
        CN-->>JS: Return network token + cryptogram
        JS-->>MS: Return token + cryptogram
        MS->>JS: /update_token or /delete_token
        CN-->>JS: Webhooks to update token details
    end

    rect rgb(240, 240, 240)
        Note over MS,PSP: Token Retrieval and Usage
        MS->>JS: /retrieve_token (token_ref)
        JS-->>MS: Return token + cryptogram
        MS->>PSP: Use token + cryptogram to make payment
    end
```

* You sign up for Juspay's Network Tokenization service by reaching out to our support team
* You can either use Juspay's TR ID or setup your own TR ID
* You use [Juspay's Tokenization APIs](https://juspay.io/in/docs/api-reference/docs/tokenization-apis/generate-network-token) to:
  * Generate Network Tokens for a given PAN
  * Update or delete tokens
  * Retrieve Network tokens and cryptogram to make payment through your own payments system

#### How to Try?

Contact our support to set up your credentials and get access to our Token Provisioning and Cryptogram APIs.
