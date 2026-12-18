---
description: >-
  Integrate the Hyperswitch Card Form SDK in your React Native app to collect
  and vault card details, then execute payments through the REST API.
icon: puzzle-piece
---

# React Native with REST API Integration

Secure card collection using Hyperswitch's PCI compliant Card Form SDK for React Native, provided by the `@juspay-tech/react-native-hyperswitch-payment-methods` package.

The SDK renders the card fields (card number, expiry, CVC and cardholder name) as native components. The values entered are held only inside the SDK; your application code receives events and a tokenization result, never the card number or CVC. Your server creates the payment method session with its secret API key and passes only a short-lived credential to the app.

This guide covers two flows:

1. **Save a card** — collect the full card form and tokenize it into the vault without charging it.
2. **Re-collect CVC for a saved card** — collect only the CVC for a card the customer has already saved.

{% hint style="info" %}
The React Native SDK tokenizes cards; it does not confirm payments. After tokenization, execute the payment from your server, as described in [Use the token to pay](react-native-with-rest-api-integration.md#use-the-token-to-pay).
{% endhint %}

A reference implementation is available in the [`juspay/react-native-hyperswitch`](https://github.com/juspay/react-native-hyperswitch) repository: the [`example/`](https://github.com/juspay/react-native-hyperswitch/tree/main/example) app together with [`example/mockServer.js`](https://github.com/juspay/react-native-hyperswitch/blob/main/example/mockServer.js), a minimal Express server.

#### Integration flow

```mermaid
sequenceDiagram
    participant App as React Native app
    participant Server as Merchant server
    participant SDK as Card Form SDK
    participant HS as Hyperswitch API
    participant Vault as Vault (Hyperswitch or VGS)

    App->>Server: Request a payment method session
    Server->>HS: POST /v1/payment-method-sessions (api-key, X-Profile-Id, customer_id)
    HS-->>Server: id, sdk_authorization, expires_at, vault_details
    Server-->>App: vault_details
    App->>SDK: Render HyperPaymentMethodSession with vaultDetails
    SDK-->>App: Card fields ready
    App->>SDK: Customer enters card details, app calls tokenize()
    SDK->>Vault: Tokenize card data
    Vault-->>SDK: Tokens, card summary
    SDK-->>App: tokenize() result
    App->>Server: Tokens
    Server->>HS: POST /payments/{payment_id}/confirm with payment_token
    HS-->>Server: Payment response
```

#### Choosing a package

Two React Native packages are published. This guide uses `@juspay-tech/react-native-hyperswitch-payment-methods`, which is the recommended package for merchants.

| Package                                                 | Description                                                                                                                                                                     | Use when                                                          |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| `@juspay-tech/react-native-hyperswitch-payment-methods` | Provider-agnostic card fields. One set of components works with the vault configured on your Hyperswitch profile, with no change to your app code.                              | Recommended for all integrations.                                 |
| `@juspay-tech/react-native-hyperswitch-vault`           | Hyperswitch-vault-only implementation with the same component names and event shapes, plus additional form state (co-badged networks, network restrictions, session lifecycle). | You use only the Hyperswitch vault and need the additional state. |

The provider SDK is an optional peer dependency of the payment-methods package. Install only the one that matches the vault configured on your profile:

| `vaultType`   | Peer dependency                               |
| ------------- | --------------------------------------------- |
| `hyperswitch` | `@juspay-tech/react-native-hyperswitch-vault` |
| `vgs`         | `@vgs/collect-react-native`                   |

If the profile resolves to a vault whose SDK is not installed, the form reports an error through `onError` that names the missing package.

{% hint style="info" %}
Support for Skyflow, Basis Theory and Evervault vaults is in progress and not yet available for production integrations.
{% endhint %}

#### Requirements

* `@juspay-tech/react-native-hyperswitch-payment-methods` version `1.0.2` or later.
* React and React Native are peer dependencies. The vault package requires `react` `>=19 <20` and `react-native` `>=0.79 <0.88`; check the peer ranges of the payment-methods package before upgrading either.
* Exactly one copy of `react` and `react-native` in the bundle. A duplicate copy typically surfaces as `Cannot read properties of null (reading 'useMemo')` at render time.
* A Hyperswitch account. From the [Hyperswitch Dashboard](https://app.hyperswitch.io) (Developers → API keys; Payment settings → Profile) collect the **API key** (secret, server only), the **Publishable key** and the **Profile ID**.

#### 1. Server-side setup

Your server holds the API key and creates the payment method session. Set `storage_type` to `persistent` so that saved cards are listed in later sessions, and pass the identifier of your authenticated customer.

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

To list a customer's saved cards, call `GET {BASE}/v1/payment-method-sessions/{session_id}/list-payment-methods` from your server, using the session's `sdk_authorization` as the `Authorization` header. Each entry includes `requires_cvv`: when `true`, collect the CVC with `CardCVCField` before charging the card (section 2.5); when `false`, the card can be charged from your server without collecting anything in the app.

#### 2. Client-side integration

**2.1 Install the SDK**

```sh
npm install @juspay-tech/react-native-hyperswitch-payment-methods
```

Then install the peer dependency for your vault from the table above.

**2.2 Initialize the SDK**

Create the `Hyperswitch` instance once, outside your components.

```tsx
import {
  Hyperswitch,
  HyperPaymentMethodSession,
  CardForm,
  CardNumberField,
  CardExpiryField,
  CardCVCField,
  CardholderNameField,
  type CardFormHandle,
  type VaultDetails,
} from '@juspay-tech/react-native-hyperswitch-payment-methods';

const hyper = Hyperswitch.init({
  publishableKey: 'YOUR_PUBLISHABLE_KEY',
  profileId: 'YOUR_PROFILE_ID',   // optional; defaults to the profile in sdkAuthorization
  environment: 'SANDBOX',         // 'PROD' (default) | 'SANDBOX' | 'INTEG'
});
```

`environment` selects the Hyperswitch API host:

| `environment`    | Host                                                                                               |
| ---------------- | -------------------------------------------------------------------------------------------------- |
| `PROD` (default) | `https://live.hyperswitch.io/api`                                                                  |
| `SANDBOX`        | `https://app.hyperswitch.io/api`                                                                   |
| `INTEG`          | No default. Provide the host through `customEndpoints`; also use this for self-hosted deployments. |

**2.3 Session options**

`HyperPaymentMethodSession` takes a `hyper` instance and an `options` object. Pass `vaultDetails`, built from the session's `vault_details`; `sdkAuthorization` is an alternative when you do not pass `vaultDetails`. The rest are optional.

| Option             | Type           | Description                                                                                                                                                                         |
| ------------------ | -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `vaultDetails`     | `VaultDetails` | Recommended. The vault provider and its configuration, mapped from the session's `vault_details`. See [Vault providers](react-native-with-rest-api-integration.md#vault-providers). |
| `sdkAuthorization` | `string`       | Alternative to `vaultDetails`. The session credential returned by your server; the SDK looks up the vault provider from it.                                                         |
| `appearance`       | `Appearance`   | Styling for every field in the session. See [Appearance](react-native-with-rest-api-integration.md#appearance).                                                                     |
| `locale`           | `string`       | Locale for field labels and error messages.                                                                                                                                         |

`options` also accepts a promise that resolves to this object, which lets you render the session before the credential has arrived. `onError` on the component reports a rejected promise or a failed vault lookup.

**2.4 Save a card**

Render `HyperPaymentMethodSession` with the session's vault details and a `CardForm` containing the fields. Call `tokenize()` through the `CardForm` ref.

```tsx
// Maps the session's vault_details to the SDK's vaultDetails (see "Vault providers")
function toVaultDetails(vault: { vault_type: string; vault_data: Record<string, string> }): VaultDetails {
  return vault.vault_type === 'vgs'
    ? { vaultType: 'vgs', vaultData: { vaultId: vault.vault_data.vault_id, environment: vault.vault_data.environment } }
    : { vaultType: 'hyperswitch', vaultData: { sdkAuthorization: vault.vault_data.sdk_authorization } };
}

// vaultDetails = toVaultDetails(session.vault_details)
function SaveCardScreen({ vaultDetails }: { vaultDetails: VaultDetails }) {
  const cardFormRef = useRef<CardFormHandle>(null);

  const onSave = async () => {
    const result = await cardFormRef.current?.tokenize();
    if (result?.status === 'success') {
      // result.data.tokens — the vault's tokens; send to your server
      // result.card — { bin, last4, brand, expiryMonth, expiryYear } when reported by the vault
    } else if (result?.error) {
      // result.error — { code, message, type }
    }
  };

  return (
    <HyperPaymentMethodSession
      hyper={hyper}
      options={{
        vaultDetails,
        // sdkAuthorization, // alternative to vaultDetails
      }}
    >
      <CardForm ref={cardFormRef}>
        <CardNumberField />
        <CardExpiryField />
        <CardCVCField />
        <CardholderNameField />
      </CardForm>
      <Button title="Save card" onPress={onSave} />
    </HyperPaymentMethodSession>
  );
}
```

**2.5 Re-collect CVC for a saved card**

Render only `CardCVCField`, with the saved card's token and network from the saved-card list.

```tsx
<HyperPaymentMethodSession hyper={hyper} options={{ vaultDetails }}>
  <CardForm ref={cardFormRef}>
    <CardCVCField
      options={{
        savedCard: {
          paymentMethodToken: entry.payment_method_token,
          paymentMethodData: {
            card: { cardNetwork: entry.payment_method_data.card.card_network },
          },
        },
      }}
    />
  </CardForm>
</HyperPaymentMethodSession>
```

```ts
const result = await cardFormRef.current?.tokenize();
// result.data.tokens    — the vault's tokens for the CVC
// result.data.savedCard — the saved card passed in options
```

Validation rules, applied before any request is sent:

* A `CardCVCField` with `savedCard` must be the only field in the form. Any other field results in `unsupported_configuration`.
* `savedCard` on a field other than `CardCVCField` results in `unsupported_configuration`.
* A missing or empty `paymentMethodToken` results in `validation_error`.

`cardNetwork` determines the expected CVC length where the vault supports it. When the customer selects a different saved card, pass a new `savedCard` in the field's `options`; the field updates in place.

{% hint style="info" %}
The `savedCard` shape above (`paymentMethodToken`, `paymentMethodData.card.cardNetwork`) matches the web SDK. `@juspay-tech/react-native-hyperswitch-vault`, when used directly, accepts `{ token, brand }` instead.
{% endhint %}

#### Use the token to pay

Tokenization does not move money. Confirm the payment from your server with `POST {BASE}/payments/{payment_id}/confirm`, authenticated with your secret API key, using the saved card's `payment_token` from the saved-card list (section 1). Only the required fields are shown below; see the [API reference](https://api-reference.hyperswitch.io) for optional fields such as `return_url` and `browser_info`.

These examples use a saved credit card. Set `payment_method_type` to the selected card's actual type (`credit` or `debit`).

**Saved card, no CVC required** (`requires_cvv` is `false`)

```json
{
  "payment_method": "card",
  "payment_method_type": "credit",
  "payment_token": "token_..."
}
```

**Saved card with re-collected CVC** (`requires_cvv` is `true`)

Pass the CVC token from `result.data.tokens` (section 2.5) in `payment_method_data`:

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

See [Vault-Then-Pay](../../../../vault-then-pay/) for the server-side payment flow.

#### 3. Handle results and errors

`tokenize()` never throws for a declined or invalid card; it resolves with a result object. Branch on `status`.

```ts
type TokenizeResult =
  | {
      status: 'success';
      vaultType?: VaultType;
      data?: { tokens?: Record<string, unknown>; raw?: unknown; savedCard?: SavedCard };
      card?: { bin?: string; last4?: string; brand?: string; expiryMonth?: string; expiryYear?: string };
    }
  | { status: 'validation_error' | 'error'; vaultType?: VaultType; error: { code; message; type } };
```

`card` is present only when the vault reports it. The Hyperswitch vault returns the card summary; VGS does not return card details.

| `error.code`                | `error.type`       | Meaning                                                                                                      |
| --------------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------ |
| `validation_error`          | `validation_error` | A field is empty or invalid, or `savedCard` has no `paymentMethodToken`.                                     |
| `incomplete_field_set`      | `validation_error` | No `CardForm` with the given `id` is mounted, or a required field is missing or duplicated.                  |
| `unsupported_configuration` | `api_error`        | No vault configuration is available, the vault lookup failed, or `savedCard` was combined with other fields. |
| `sdk_not_ready`             | `api_error`        | The vault SDK is still initializing or the vault lookup is in progress.                                      |
| `session_expired`           | `api_error`        | Hyperswitch vault only. The session's `expires_at` has passed.                                               |
| `session_consumed`          | `api_error`        | Hyperswitch vault only. The session has already tokenized a card.                                            |
| `invalid_session`           | `api_error`        | Hyperswitch vault only. The session is missing or cannot be read.                                            |
| `unknown_outcome`           | `api_error`        | The request failed, timed out or was aborted. Reconcile before retrying.                                     |
| `tokenization_failed`       | `api_error`        | The vault rejected the request, returned an unreadable response or failed to initialize.                     |

`error.type` is `validation_error`, `api_error` or `card_error`. Concurrent `tokenize()` calls share a single request and resolve with the same result.

#### API reference

**Components**

| Component                                                   | Props                                                                                                          |
| ----------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `HyperPaymentMethodSession`                                 | `hyper`, `options`, `onError`, `children`                                                                      |
| `CardForm`                                                  | `id`, `vaultDetails`, `appearance`, `unstyled`, `readyTimeoutMs`, `onReady`, `onChange`, `onError`, `children` |
| `CardNumberField`, `CardExpiryField`, `CardholderNameField` | `options`, `styles`, `placeholder`, `unstyled`, `form`, `onReady`, `onFocus`, `onBlur`, `onChange`             |
| `CardCVCField`                                              | The field props above, plus `cvcIcon`                                                                          |

**Field `options`** — the same option names as the web SDK:

| Option          | Type                                                    | Description                                        |
| --------------- | ------------------------------------------------------- | -------------------------------------------------- |
| `placeholder`   | `string`                                                | Placeholder text.                                  |
| `label`         | `string`                                                | Field label.                                       |
| `labelBehavior` | `'above' \| 'floating' \| 'never'`                      | How the label is displayed.                        |
| `errorDisplay`  | `'none' \| 'colorOnly' \| 'inline'`                     | How validation errors are shown.                   |
| `cvcIcon`       | `'hidden' \| 'default'`                                 | CVC icon display.                                  |
| `cardBrandIcon` | `'standard' \| 'hidden' \| 'animated' \| 'hideGeneric'` | Card brand icon display.                           |
| `savedCard`     | `SavedCard`                                             | Saved card for CVC re-collection. See section 2.5. |

**Handles and hooks**

```ts
interface CardFormHandle {
  tokenize(providerData?: unknown): Promise<TokenizeResult>;
  readonly status: 'initializing' | 'ready' | 'tokenizing' | 'error';
}

interface FieldHandle {
  focus(): void;
  blur(): void;
  clear(): void;
}
```

`useCardForm()` provides the same `tokenize` and `status` to components rendered inside `CardForm`, and `usePaymentMethodSession()` exposes the resolved session:

```tsx
function PayButton() {
  const { tokenize, status } = useCardForm();
  return <Button title="Save card" disabled={status !== 'ready'} onPress={() => tokenize()} />;
}
```

To tokenize from outside the component tree, give the form an `id` and call `HyperswitchPaymentMethods.tokenize(id)`:

```tsx
<CardForm id="checkout">...</CardForm>

import { HyperswitchPaymentMethods } from '@juspay-tech/react-native-hyperswitch-payment-methods';
await HyperswitchPaymentMethods.tokenize('checkout');
```

#### Events

Field events (`onReady`, `onFocus`, `onBlur` and `onChange`) and the aggregated `cardDetailsChange` event are described in [Customization](customization.md).

#### Appearance

The `appearance` object mirrors the web SDK's `variables` and `labels`, with two React Native style slots in place of the web's CSS `rules`.

| Key         | Type                                        | Description                                                                              |
| ----------- | ------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `variables` | `AppearanceVariables`                       | Theme values shared by every field.                                                      |
| `labels`    | `'above' \| 'floating' \| 'never'`          | Default label behaviour.                                                                 |
| `container` | `StyleProp<ViewStyle>`                      | The field's outer view.                                                                  |
| `input`     | `StyleProp<TextStyle>`                      | The text style of the secure input.                                                      |
| `fields`    | `Partial<Record<ElementType, FieldStyles>>` | Per-field overrides, keyed by `cardNumber`, `cardExpiry`, `cardCvc` or `cardholderName`. |

`variables` accepts `colorPrimary`, `colorText`, `colorDanger`, `colorTextPlaceholder`, `colorBackground`, `borderColor`, `borderRadius`, `fontFamily` and `inputFieldHeight`. `borderRadius` and `inputFieldHeight` are numbers, as React Native expects.

```tsx
<HyperPaymentMethodSession
  hyper={hyper}
  options={{
    vaultDetails,
    appearance: {
      variables: {
        colorPrimary: '#006DF9',
        colorText: '#111111',
        borderRadius: 8,
        inputFieldHeight: 44,
      },
      labels: 'floating',
      fields: { cardCvc: { container: { width: 88 } } },
    },
  }}
>
```

Individual fields accept `styles` (`container` and `input`) and `placeholder` directly:

```tsx
<CardNumberField
  styles={{
    container: { borderWidth: 1, borderColor: '#ccc', borderRadius: 8, height: 44 },
    input: { color: '#111', fontSize: 16 },
  }}
  placeholder="1234 5678 9012 3456"
/>
```

Precedence, from lowest to highest: session `appearance` → `CardForm` `appearance` → `appearance.fields[elementType]` → the field's own `styles`. Set `unstyled` on `CardForm` or a field to opt out of the default styling entirely.

#### Vault providers

Map the `vault_details` in the session response to `vaultDetails` (the `toVaultDetails` helper in section 2.4 does this):

| `vault_details` in the session response                            | `vaultDetails` to pass in `options`                                                |
| ------------------------------------------------------------------ | ---------------------------------------------------------------------------------- |
| `{ vault_type: "hyperswitch", vault_data: { sdk_authorization } }` | `{ vaultType: 'hyperswitch', vaultData: { sdkAuthorization: sdk_authorization } }` |
| `{ vault_type: "vgs", vault_data: { vault_id, environment } }`     | `{ vaultType: 'vgs', vaultData: { vaultId: vault_id, environment } }`              |

`vaultData` also accepts these optional fields:

| `vaultType`   | `vaultData`                                   |
| ------------- | --------------------------------------------- |
| `hyperswitch` | `{ sdkAuthorization, environment? }`          |
| `vgs`         | `{ vaultId, environment?, routeId?, cname? }` |

If you pass `sdkAuthorization` instead of `vaultDetails`, the session looks up the vault by calling `GET {baseUrl}/v1/payment-method-sessions/{payment_method_session_id}` (the session id is derived from `sdkAuthorization`) and maps the `vault_details` in the response the same way. While the lookup is in progress, the fields render and `tokenize()` returns `sdk_not_ready`. If the lookup fails, `onError` fires on `HyperPaymentMethodSession` and `tokenize()` returns `unsupported_configuration`.

Session expiry is enforced by Hyperswitch; create a new session when the current one expires.

#### Troubleshooting

| Symptom                                                        | Cause and resolution                                                                                                                                                                                              |
| -------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sdk_not_ready` on the first submit                            | The vault SDK, or the vault lookup when only `sdkAuthorization` is passed, had not finished initializing. Enable the submit button only when `status === 'ready'` (from `useCardForm()` or the `CardFormHandle`). |
| `onError` reports a missing package                            | The profile resolved to a vault whose peer SDK is not installed. Install the peer dependency listed in [Choosing a package](react-native-with-rest-api-integration.md#choosing-a-package).                        |
| `unsupported_configuration` with no request sent               | No vault configuration was available. Pass `vaultDetails` built from the session's `vault_details`.                                                                                                               |
| `incomplete_field_set`                                         | No `CardForm` with the given `id` is mounted, or a required field is missing or mounted twice.                                                                                                                    |
| CVC re-collection always fails validation                      | `savedCard` was set on a field other than `CardCVCField`, or another field is mounted alongside it.                                                                                                               |
| `Cannot read properties of null (reading 'useMemo')` at render | Two copies of React or React Native are bundled. Resolve `react` and `react-native` to a single path.                                                                                                             |
| VGS fields do not render                                       | The `@vgs/collect-react-native` package is not installed or not linked in the app.                                                                                                                                |

#### Resources

* [Customization](customization.md) — field and card details events
* [Example app and mock server](https://github.com/juspay/react-native-hyperswitch/tree/main/example) — `juspay/react-native-hyperswitch`
* [`@juspay-tech/react-native-hyperswitch-payment-methods` README](https://github.com/juspay/react-native-hyperswitch/tree/main/packages/%40juspay-tech/react-native-hyperswitch-payment-methods)
* [`@juspay-tech/react-native-hyperswitch-vault` on npm](https://www.npmjs.com/package/@juspay-tech/react-native-hyperswitch-vault)
* Web equivalents: [JS](../../../web/card-form-sdk-js-with-rest-api-integration.md) · [React](../../../web/card-form-sdk-react-with-rest-api-integration.md)
* [Hyperswitch Dashboard](https://app.hyperswitch.io)
* [Hyperswitch API reference](https://api-reference.hyperswitch.io)
