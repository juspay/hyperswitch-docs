---
description: >-
  Collect and tokenize card details in a JavaScript web page with the
  Hyperswitch Card Form SDK, then execute payments through the REST API.
icon: globe-pointer
---

# Card Form SDK - JS with REST API Integration

Secure card collection using Hyperswitch's PCI compliant Card Form SDK, integrated with plain JavaScript.

The Card Form SDK renders each card field (card number, expiry and CVC) inside a Hyperswitch-hosted iframe. Card data is entered and transmitted entirely within the Hyperswitch origin and never reaches your page or your server, which keeps raw card data out of your PCI scope. Your server creates the session with its secret API key and passes only a short-lived credential to the page.

This guide covers two flows:

1. **Save a card** — collect the full card form and tokenize it into the vault without charging it.
2. **Re-collect CVC for a saved card** — collect only the CVC for a card the customer has already saved.

{% hint style="info" %}
The Card Form SDK tokenizes cards; it does not move money. After tokenization, execute the payment from your server, as described in [Use the token to pay](card-form-sdk-js-with-rest-api-integration.md#use-the-token-to-pay).
{% endhint %}

{% hint style="info" %}
If your checkout is built with React, follow the [Card Form SDK - React with REST API Integration](card-form-sdk-react-with-rest-api-integration.md) guide instead. The SDK, security model and events are identical; only the bindings differ.
{% endhint %}

#### Integration flow

```mermaid
sequenceDiagram
    participant Browser as Customer browser
    participant Server as Merchant server
    participant SDK as Card Form SDK (hyper-js)
    participant HS as Hyperswitch API

    Browser->>SDK: loadHyper(publishableKey)
    Browser->>Server: Open the save-card page
    Server->>HS: POST /v1/payment-method-sessions (api-key, X-Profile-Id, customer_id)
    HS-->>Server: id, sdk_authorization, expires_at, vault_details
    Server-->>Browser: vault_details
    Browser->>SDK: initPaymentMethodSession({ vaultDetails })
    SDK-->>Browser: Card fields mounted in Hyperswitch-hosted iframes
    Browser->>SDK: Customer enters card details and submits
    SDK->>HS: tokenize() — card data sent from the iframe origin
    HS-->>SDK: API response
    SDK-->>Browser: tokenize() result
    Browser->>Server: tokenize() result
    Server->>HS: POST /payments/{payment_id}/confirm with payment_token
    HS-->>Server: Payment response
```

#### Prerequisites

* A Hyperswitch account. From the [Hyperswitch Dashboard](https://app.hyperswitch.io) (Developers → API keys; Payment settings → Profile) collect:
  * **API key** (secret) — used only on your server. Never expose it in the browser.
  * **Publishable key** (for example `pk_snd_...`) — safe to embed in the page.
  * **Profile ID** (for example `pro_...`).
* **Base URL** — `https://app.hyperswitch.io/api` for sandbox. The publishable key and the base URL used by your server must belong to the same environment.
* **HTTPS** — in production the page that embeds the SDK must be served over HTTPS. `http://localhost` is supported for local development.

#### 1. Server-side setup

Your server holds the API key and creates the session. The examples below use Express.

**1.1 Create a payment method session**

Set `storage_type` to `persistent` so that saved cards are listed in later sessions, and pass the identifier of your authenticated customer.

```javascript
// POST {BASE}/v1/payment-method-sessions
app.post("/api/payment-method-session", async (_req, res) => {
  const response = await fetch(`${API_BASE_URL}/v1/payment-method-sessions`, {
    method: "POST",
    headers: {
      Authorization: `api-key=${API_KEY}`,
      "X-Profile-Id": PROFILE_ID,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      customer_id: "YOUR_CUSTOMER_ID",
      storage_type: "persistent",
    }),
  });
  const session = await response.json();
  // session: { id, sdk_authorization, expires_at, vault_details }
  res.json({
    vault_details: session.vault_details,
    sdk_authorization: session.sdk_authorization,
  });
});
```

**1.2 List a customer's saved cards**

Call `GET {BASE}/v1/payment-method-sessions/{session_id}/list-payment-methods` from your server, using the session's `sdk_authorization` as the `Authorization` header. Each entry carries the card network and the token you need for CVC re-collection and for the payment.

#### 2. Client-side integration

**2.1 Install and load** [**`hyper-js`**](https://www.npmjs.com/package/@juspay-tech/hyper-js)

```bash
npm install @juspay-tech/hyper-js
```

Call `loadHyper` with your publishable key. It loads `HyperLoader.js` for the key's environment and returns a promise that resolves to the Hyper instance. Call it once per page and reuse the instance.

```javascript
import { loadHyper } from "@juspay-tech/hyper-js";

const hyper = await loadHyper("YOUR_PUBLISHABLE_KEY");
```

**2.2 Add the card field containers**

```html
<div id="card-number"></div>
<div id="card-expiry"></div>
<div id="card-cvc"></div>
<button id="save-button" disabled>Save card</button>
```

**2.3 Save a card**

Fetch a session from your server and initialize a payment method session with the `hyper` instance from step 2.1 and the session's `vault_details`. Then mount the three fields and call `tokenize()` on submit.

```javascript
const session = await (await fetch("/api/payment-method-session", { method: "POST" })).json();

// Maps the session's vault_details to the SDK's vaultDetails (see "Vault providers")
const toVaultDetails = ({ vault_type, vault_data }) =>
  vault_type === "vgs"
    ? { vaultType: "vgs", vaultData: { vaultId: vault_data.vault_id, environment: vault_data.environment } }
    : { vaultType: "hyperswitch", vaultData: { sdkAuthorization: vault_data.sdk_authorization } };

const pmSession = hyper.initPaymentMethodSession({
  vaultDetails: toVaultDetails(session.vault_details),
  // sdkAuthorization: session.sdk_authorization, // alternative to vaultDetails
  // appearance: { ... } — see "Appearance"
});
const cardForm = pmSession.createCardForm();

cardForm.create("cardNumber", { subscriptionEvents: ["cardDetailsChange"] }).mount("#card-number");
cardForm.create("cardExpiry", { subscriptionEvents: ["cardDetailsChange"] }).mount("#card-expiry");
cardForm.create("cardCvc",    { subscriptionEvents: ["cardDetailsChange"] }).mount("#card-cvc");

const saveButton = document.getElementById("save-button");
saveButton.disabled = false;
saveButton.addEventListener("click", async () => {
  saveButton.disabled = true;
  const result = await cardForm.tokenize();
  if (result.error) {
    // result.error — see "Handle results and errors"
  } else {
    // result — the Hyperswitch API response for the saved card
  }
  saveButton.disabled = false;
});
```

{% hint style="info" %}
`vaultDetails` is the recommended option. `sdkAuthorization` is an alternative: if you pass it instead of `vaultDetails`, the SDK looks up the vault provider from the session.
{% endhint %}

**2.4 Re-collect CVC for a saved card**

Mount only the `cardCvc` field and pass the saved card's network. When `cardCvc` is the only mounted field, `tokenize()` runs the CVC re-collection flow.

```javascript
const pmSession = hyper.initPaymentMethodSession({
  vaultDetails: toVaultDetails(session.vault_details),
  // sdkAuthorization: session.sdk_authorization, // alternative to vaultDetails
});
const cardForm = pmSession.createCardForm();

// savedCard.card_network comes from your saved-card list (section 1.2).
// It determines the expected CVC length.
const cvcField = cardForm.create("cardCvc", {
  savedCard: { paymentMethodData: { card: { cardNetwork: savedCard.card_network } } },
  subscriptionEvents: ["cardDetailsChange"],
});
cvcField.mount("#card-cvc");

const result = await cardForm.tokenize();
// result.error on failure; otherwise the Hyperswitch API response with the CVC token
```

When the customer selects a different saved card, update the field in place instead of remounting it:

```javascript
cvcField.update({
  savedCard: { paymentMethodData: { card: { cardNetwork: newCard.card_network } } },
});
cvcField.clear();
```

#### Use the token to pay

Tokenization does not move money. Confirm the payment from your server with `POST {BASE}/payments/{payment_id}/confirm`, authenticated with your secret API key, using the saved card's `payment_token` from the saved-card list (section 1.2). Only the required fields are shown below; see the [API reference](https://api-reference.hyperswitch.io) for optional fields such as `return_url` and `browser_info`.

These examples use a saved credit card. Set `payment_method_type` to the selected card's actual type (`credit` or `debit`).

**Saved card, no CVC required**

```json
{
  "payment_method": "card",
  "payment_method_type": "credit",
  "payment_token": "token_..."
}
```

**Saved card with re-collected CVC**

Pass the CVC token returned by `tokenize()` (section 2.4) in `payment_method_data`:

```json
{
  "payment_method": "card",
  "payment_method_type": "credit",
  "payment_token": "token_...",
  "payment_method_data": {
    "card_token": {
      "card_cvc_token": "token_..."
    }
  }
}
```

See [Vault-Then-Pay](../../vault-then-pay/) for the full server-side payment flow.

#### 3. Handle results and errors

`tokenize()` does not throw; it resolves with a result object. Check the result for an `error` object, and keep the submit button disabled while a call is in progress.

* **Success** — the Hyperswitch API response, returned as is: `POST /v1/payment-method-sessions/{session_id}/confirm` when saving a card, or `PUT /v1/payment-method-sessions/{session_id}/update-saved-payment-method` when re-collecting a CVC.
* **Hyperswitch API error** — the API's error response, returned as is. See the [API reference](https://api-reference.hyperswitch.io) for the error format.
* **SDK error** — raised by the SDK itself, for example when a field is incomplete or invalid, or the session has expired:

```json
{
  "error": {
    "type": "validation_error",
    "message": "..."
  }
}
```

`error.type` is `validation_error`, `api_error` or `card_error`. Show `error.message` to the customer or log it.

#### API reference

| Method                                                         | Description                                                                                               |
| -------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `loadHyper(publishableKey)`                                    | Loads the SDK. Returns a promise that resolves to the Hyper instance.                                     |
| `hyper.initPaymentMethodSession({ vaultDetails, appearance })` | Creates a payment method session. `sdkAuthorization` can be passed instead of `vaultDetails`.             |
| `pmSession.createCardForm()`                                   | Creates a card form.                                                                                      |
| `cardForm.create(type, options)`                               | Creates a field. `type` is `cardNumber`, `cardExpiry` or `cardCvc`.                                       |
| `field.mount(selector)`                                        | Mounts the field into the given container.                                                                |
| `field.update(options)`                                        | Updates a mounted field's options in place.                                                               |
| `field.clear()`                                                | Clears the field.                                                                                         |
| `field.focus()`                                                | Moves focus to the field.                                                                                 |
| `field.blur()`                                                 | Removes focus from the field.                                                                             |
| `cardForm.tokenize()`                                          | Tokenizes the card.                                                                                       |
| `cardForm.on("change", callback)`                              | Subscribes to the aggregated `cardDetailsChange` event. See [Customization](customization.md).            |
| `field.on(event, callback)`                                    | Subscribes to a field event: `ready`, `focus`, `blur` or `change`. See [Customization](customization.md). |
| `cardForm.update(options)` / `cardForm.deinit()`               | Updates or tears down the card form.                                                                      |

#### Events

Field events (`ready`, `focus`, `blur` and `change`) and the aggregated `cardDetailsChange` event are described in [Customization](customization.md).

#### Appearance

Pass an `appearance` object to `initPaymentMethodSession(...)` to style every field, or to an individual field's `create` options. A field-level `appearance` replaces the session-level one for that field; the two are not merged.

```javascript
const appearance = {
  variables: {
    inputFieldHeight: "56px", // height of the field container (default 48px)
  },
  rules: {                     // CSS applied to the input inside the iframe
    ".Input": {
      border: "none",
      "border-radius": "0px",
      "font-size": "18px",
      "font-family": "Menlo, monospace",
    },
    ".Input:focus": { outline: "none" },
  },
};
```

* `variables` carries the theme values shared by every field, such as `colorPrimary`, `colorText`, `colorDanger`, `colorTextPlaceholder`, `colorBackground`, `borderColor`, `borderRadius`, `fontFamily` and `inputFieldHeight`.
* `rules` controls the typography, borders and focus styles of the input inside the iframe. The input background is transparent by default, so the styling of your container element shows through.
* `labels` accepts `above`, `floating` or `never`.
* Background, padding and border radius of the container are controlled by your own CSS on the mount element.
* `placeholder` is supported in the field's `create` options.

#### Vault providers

The vault used for a session is determined by your Hyperswitch profile configuration. The session response indicates it through `vault_details`, which you map to `vaultDetails` (the `toVaultDetails` helper in section 2.3 does this):

| `vault_details` in the session response                            | Vault             | `vaultDetails` to pass to `initPaymentMethodSession`                               |
| ------------------------------------------------------------------ | ----------------- | ---------------------------------------------------------------------------------- |
| `{ vault_type: "hyperswitch", vault_data: { sdk_authorization } }` | Hyperswitch vault | `{ vaultType: "hyperswitch", vaultData: { sdkAuthorization: sdk_authorization } }` |
| `{ vault_type: "vgs", vault_data: { vault_id, environment } }`     | VGS               | `{ vaultType: "vgs", vaultData: { vaultId: vault_id, environment } }`              |

The API field names and the SDK option names differ; map them as shown. Session expiry (`expires_at`) is enforced by Hyperswitch; create a new session when the current one expires.

{% hint style="info" %}
Support for Skyflow, Basis Theory and Evervault vaults is in progress and not yet available for production integrations.
{% endhint %}

#### Troubleshooting

| Symptom                                                                           | Cause and resolution                                                                                                                                                                    |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `TypeError: pmSession.createCardForm is not a function`                           | An outdated `HyperLoader.js` is cached. Hard-refresh the page.                                                                                                                          |
| Console warning: `There is already an existing script tag for .../HyperLoader.js` | `HyperLoader.js` was also added manually, or `loadHyper` was called more than once. Remove any manual script tag and call `loadHyper` once per page.                                    |
| SDK requests target the wrong host, or `undefined` appears in a request URL       | The publishable key and the server base URL belong to different environments, or the base URL is malformed. Use a full URL such as `https://app.hyperswitch.io/api` and a matching key. |
| Saved cards are not returned for a returning customer                             | The session was not created with `storage_type: "persistent"`, or a different `customer_id` was used when saving and when listing.                                                      |
| Submit button never enables on the CVC-only page                                  | Enable the button from the `cardCvc` field's own `ready` event.                                                                                                                         |

#### Resources

* [Customization](customization.md) — field and card details events
* [Card Form SDK - React with REST API Integration](card-form-sdk-react-with-rest-api-integration.md)
* [Hyperswitch Dashboard](https://app.hyperswitch.io)
* [Hyperswitch API reference](https://api-reference.hyperswitch.io)
* [hyper-js on npm](https://www.npmjs.com/package/@juspay-tech/hyper-js)
* [hyperswitch-web on GitHub](https://github.com/juspay/hyperswitch-web)
