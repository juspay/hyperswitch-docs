---
description: >-
  Secure card vaulting with Hyperswitch SDK for PCI-DSS compliant payment
  processing
icon: floppy-disk-circle-arrow-right
metaLinks:
  alternates:
    - saved-card.md
---

# Saved Card

In this approach, the Juspay Hyperswitch SDK is used on the frontend to capture card details. Card data is securely sent to the Hyperswitch backend and stored in Hyperswitch Vault. Payment orchestration, routing, and connector logic are handled entirely by the Hyperswitch backend.

The merchant uses the Hyperswitch Dashboard to configure connectors, routing rules, and orchestration logic. All payment requests are initiated using vault tokens, and raw card data never reaches merchant systems. Since card details are handled entirely by Hyperswitch, merchants are not required to be PCI DSS compliant for card data handling.

### **New User (Payments SDK)**

<figure><img src="../../../../.gitbook/assets/HS_SDK&#x26;Vaulting.svg" alt="Sequence diagram of a new customer paying through the Payments SDK, after which the card is stored in the Hyperswitch Vault"><figcaption></figcaption></figure>

#### **1. Create Payment (Server-Side)**

The merchant server creates a payment by calling the Hyperswitch [`POST /payments`](https://api-reference.hyperswitch.io/v1/payments/payments--create) API with transaction details such as amount and currency. Hyperswitch responds with a `payment_id`, `customer_id` and `client_secret`, which are required for client-side processing.

```bash
curl --location 'https://sandbox.hyperswitch.io/payments' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'api-key: <enter your Hyperswitch API key here>' \
--data-raw '{
    "amount": 6540,
    "currency": "USD",
    "profile_id": "<profile_id>",
    "customer_id": "customer123",
    "setup_future_usage": "on_session",
    "description": "Its my first payment request",
    "return_url": "https://example.com"
}'
```

{% hint style="info" %}
Include a customer ID when you send `setup_future_usage`. Use the same customer ID when the customer returns.
{% endhint %}

#### **2. Initialize SDK (Client-Side)**

The merchant client initializes the Hyperswitch SDK using the `client_secret` and `publishable_key`. The SDK fetches eligible payment methods from Hyperswitch and renders a secure payment UI.

```js
// Fetches a payment intent and captures the client secret
async function initialize() {
  const response = await fetch("/create-payment", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({currency: "USD",amount: 100}),
  });
  const { clientSecret } = await response.json();
  
  // Initialise Hyperloader.js
  var script = document.createElement('script');
  script.type = 'text/javascript';
  script.src = "https://beta.hyperswitch.io/v1/HyperLoader.js";
 
  let hyper; 
  script.onload = () => {
      hyper = window.Hyper("YOUR_PUBLISHABLE_KEY",{
      customBackendUrl: "YOUR_BACKEND_URL",
      //You can configure this as an endpoint for all the api calls such as session, payments, confirm call.
      })
      const appearance = {
          theme: "midnight",
      };
      const widgets = hyper.widgets({ appearance, clientSecret });
      const unifiedCheckoutOptions = {
          layout: "tabs",
          wallets: {
              walletReturnUrl: "https://example.com/complete",
              //Mandatory parameter for Wallet Flows such as Googlepay, Paypal and Applepay
          },
      };
      const unifiedCheckout = widgets.create("payment", unifiedCheckoutOptions);
      unifiedCheckout.mount("#unified-checkout");
  };
  document.body.appendChild(script);
}
```

#### **3. Collect Card Details**

The customer selects a card payment method and enters their card details directly within the SDK-managed interface, ensuring sensitive data never passes through merchant systems.

#### **4. Authorize and Store Card**

The SDK submits a [`POST /payments/{payment_id}/confirm`](https://api-reference.hyperswitch.io/v1/payments/payments--confirm) request to Hyperswitch. When the customer chooses to save the card, check that the SDK includes `customer_acceptance` in this request. Without consent, authorization can succeed without saving the card. A saved card has a reusable `payment_method_id`.

#### **5. Return Status**

The final payment and vaulting status is returned to the SDK, which redirects the customer to the merchant's configured `return_url`.

### **Returning or Repeat User (Payments SDK)**

<figure><img src="../../../../.gitbook/assets/HS_SDK&#x26;Stored.svg" alt="Sequence diagram of a returning customer paying with a saved card through the Payments SDK, with card data retrieved from the Hyperswitch Vault"><figcaption></figcaption></figure>

#### **1. Create Payment (Server-Side)**

The merchant server initiates the payment by calling the [`POST /payments`](https://api-reference.hyperswitch.io/v1/payments/payments--create) API with transaction details such as amount and currency. Hyperswitch responds with a `payment_id`, `customer_id` and `client_secret`, which are required for client-side processing.

```bash
curl --location 'https://sandbox.hyperswitch.io/payments' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'api-key: <enter your Hyperswitch API key here>' \
--data-raw '{
    "amount": 6540,
    "currency": "USD",
    "profile_id": "<profile_id>",
    "customer_id": "customer123",
    "description": "Its my first payment request",
    "return_url": "https://example.com"
}'
```

{% hint style="info" %}
Use the same customer ID as when the card was saved. For a checkout without the SDK, list cards with `GET /customers/payment_methods?client_secret={client_secret}` using the `client_secret` from this payment and your publishable key in `api-key`. Sending the merchant secret key with this query returns `422` `IR_06`.
{% endhint %}

#### **2. Initialize SDK and Fetch Saved Cards**

The merchant client initializes the Hyperswitch SDK. The SDK requests eligible payment methods from Hyperswitch, including any saved cards associated with the customer.

```js
// Fetches a payment intent and captures the client secret
async function initialize() {
  const response = await fetch("/create-payment", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({currency: "USD",amount: 100}),
  });
  const { clientSecret } = await response.json();
  
  // Initialise Hyperloader.js
  var script = document.createElement('script');
  script.type = 'text/javascript';
  script.src = "https://beta.hyperswitch.io/v1/HyperLoader.js";
 
  let hyper; 
  script.onload = () => {
      hyper = window.Hyper("YOUR_PUBLISHABLE_KEY",{
      customBackendUrl: "YOUR_BACKEND_URL",
      //You can configure this as an endpoint for all the api calls such as session, payments, confirm call.
      })
      const appearance = {
          theme: "midnight",
      };
      const widgets = hyper.widgets({ appearance, clientSecret });
      const unifiedCheckoutOptions = {
          layout: "tabs",
          wallets: {
              walletReturnUrl: "https://example.com/complete",
              //Mandatory parameter for Wallet Flows such as Googlepay, Paypal and Applepay
          },
      };
      const unifiedCheckout = widgets.create("payment", unifiedCheckoutOptions);
      unifiedCheckout.mount("#unified-checkout");
  };
  document.body.appendChild(script);
}
```

#### **3. Customer Selects a Saved Card**

The SDK displays the saved cards in the payment UI, customer enters the CVV.

#### **4. Retrieve Card Data and Authorize**

The SDK [confirms the payment](https://api-reference.hyperswitch.io/v1/payments/payments--confirm) with the selected card. Hyperswitch retrieves the card data from the Hyperswitch Vault and submits the authorization request to the processor.

For a checkout without the SDK, send `POST /payments/{payment_id}/confirm` with your merchant secret key in `api-key`. Replace `token_...` with the selected card's `customer_payment_methods[].payment_token` from the list for this payment. For a saved credit card, send the following body.

```json
{
    "payment_method": "card",
    "payment_method_type": "credit",
    "payment_token": "token_...",
    "payment_method_data": { "card_token": { "card_cvc": "123" } }
}
```

You can also list saved cards from your server with `GET /customers/{customer_id}/payment_methods` and your merchant secret key in `api-key`. Use the token from either list in the confirm request above. Sending it to `POST /payments` with `confirm: true` can return `404` `HE_02`. For a [charge without the customer present](../recurring-payments.md), use `recurring_details` instead.

#### **5. Return Status**

The processor returns the authorization result to Hyperswitch, which forwards the final status to the SDK. The customer is redirected to the merchant's `return_url` with the payment outcome.

#### Integration Guide :

[Unified Checkout](https://docs.hyperswitch.io/~/revisions/DXTxY8PvOykOfdbFcGmW/explore-hyperswitch/payment-experience/payment/web)

[Payments API](https://api-reference.hyperswitch.io/v1/payments/payments--create)
