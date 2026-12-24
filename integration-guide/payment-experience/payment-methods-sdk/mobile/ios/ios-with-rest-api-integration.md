---
description: >-
  Integrate the Hyperswitch Card Form SDK in your iOS app to collect and vault
  card details, then execute payments through the REST API.
icon: swift
---

# iOS with REST API Integration

Secure card collection using Hyperswitch's PCI compliant Card Form SDK for iOS, provided by the `HyperswitchPaymentMethods` product of the `hyperswitch-sdk-ios-spm` Swift package.

The SDK renders the card fields (card number, expiry, CVC and cardholder name) as `UIView`s that you place in your own layout. The values entered are held only inside the SDK; your application code receives events and a tokenization result, never the card number or CVC. Your server creates the payment method session with its secret API key and passes only a short-lived credential to the app.

This guide covers two flows:

1. **Save a card** — collect the full card form and tokenize it into the vault without charging it.
2. **Re-collect CVC for a saved card** — collect only the CVC for a card the customer has already saved.

{% hint style="info" %}
The iOS SDK tokenizes cards; it does not confirm payments. After tokenization, execute the payment from your server, as described in [Use the token to pay](ios-with-rest-api-integration.md#use-the-token-to-pay).
{% endhint %}

A reference implementation is available in the [`juspay/hyperswitch-sdk-ios`](https://github.com/juspay/hyperswitch-sdk-ios) repository: [`PaymentMethodsViewController.swift`](https://github.com/juspay/hyperswitch-sdk-ios/blob/main/hyperswitch/PaymentMethodsViewController.swift) in the demo app, which talks to the `/create-payment-method-session` endpoint of [`mockServer.js`](https://github.com/juspay/hyperswitch-client-core/blob/main/mockServer.js), a minimal Express server.

#### Integration flow

```mermaid
sequenceDiagram
    participant App as iOS app
    participant Server as Merchant server
    participant SDK as Card Form SDK
    participant HS as Hyperswitch API
    participant Vault as Vault (Hyperswitch or VGS)

    App->>Server: Request a payment method session
    Server->>HS: POST /v1/payment-method-sessions (api-key, X-Profile-Id, customer_id)
    HS-->>Server: id, sdk_authorization, expires_at, vault_details
    Server-->>App: vault_details
    App->>SDK: initPaymentMethodSession with vaultDetails, createCardForm()
    SDK-->>App: Card fields ready
    App->>SDK: Customer enters card details, app calls tokenize()
    SDK->>Vault: Tokenize card data
    Vault-->>SDK: Tokens, card summary
    SDK-->>App: tokenize() result
    App->>Server: Tokens
    Server->>HS: POST /payments/{payment_id}/confirm with payment_token
    HS-->>Server: Payment response
```

#### Requirements

* iOS 15.1 or later.
* The `hyperswitch-sdk-ios-spm` Swift package, version `1.0.0` or later.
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
  res.json({ vault_details: session.vault_details });
});
```

To list a customer's saved cards, call `GET {BASE}/v1/payment-method-sessions/{session_id}/list-payment-methods` from your server, using the session's `sdk_authorization` as the `Authorization` header. Each entry includes `requires_cvv`: when `true`, collect the CVC with the CVC field before charging the card (section 2.5); when `false`, the card can be charged from your server without collecting anything in the app.

#### 2. Client-side integration

**2.1 Install the SDK**

Add the package with Swift Package Manager. In Xcode, choose File → Add Package Dependencies, enter `https://github.com/juspay/hyperswitch-sdk-ios-spm`, and add the `HyperswitchPaymentMethods` product to your app target. In a `Package.swift`, add the package to `dependencies` and the product to your target:

```swift
dependencies: [
    .package(url: "https://github.com/juspay/hyperswitch-sdk-ios-spm", from: "1.0.0")
],
targets: [
    .target(
        name: "YourApp",
        dependencies: [
            .product(name: "HyperswitchPaymentMethods", package: "hyperswitch-sdk-ios-spm")
        ]
    )
]
```

**2.2 Initialize the SDK**

Create the `Hyperswitch` instance once, for example as a property of the view controller that shows the card form.

```swift
import HyperswitchPaymentMethods

let config = HyperswitchConfiguration(
    publishableKey: "YOUR_PUBLISHABLE_KEY",
    profileId: "YOUR_PROFILE_ID", // optional; defaults to the profile in sdkAuthorization
    environment: .sandbox         // .production (default) | .sandbox | .integ
)
let hyperswitch = Hyperswitch(configuration: config)
```

`environment` selects the Hyperswitch API host:

| `environment`           | Host                                                                                               |
| ----------------------- | -------------------------------------------------------------------------------------------------- |
| `.production` (default) | `https://live.hyperswitch.io/api`                                                                  |
| `.sandbox`              | `https://app.hyperswitch.io/api`                                                                   |
| `.integ`                | No default. Provide the host through `customEndpoints`; also use this for self-hosted deployments. |

**2.3 Session options**

`initPaymentMethodSession(configuration:)` takes a `PaymentMethodSessionConfiguration`. Pass `vaultDetails`, built from the session's `vault_details`. The rest are optional.

| Option         | Type           | Description                                                                                                                                                             |
| -------------- | -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `vaultDetails` | `VaultDetails` | Required. The vault provider and its configuration, mapped from the session's `vault_details`. See [Vault providers](ios-with-rest-api-integration.md#vault-providers). |
| `appearance`   | `Appearance?`  | Styling for every field in the session. See [Appearance](ios-with-rest-api-integration.md#appearance).                                                                  |
| `locale`       | `String?`      | Locale for field labels and error messages.                                                                                                                             |

`createCardForm(configuration:)` takes an optional `CardForm.Configuration` with `appearance`, `unstyled` and `readyTimeout`; see [API reference](ios-with-rest-api-integration.md#api-reference).

**2.4 Save a card**

Create the card form from the session, add its fields to your layout, and call `tokenize()` when the customer saves the card. All fields created by one `CardForm` act as one form.

```swift
import HyperswitchPaymentMethods
import UIKit

// The session's vault_details, decoded from your server's response
struct SessionVaultDetails: Decodable {
    let vaultType: String
    let vaultData: [String: String]

    enum CodingKeys: String, CodingKey {
        case vaultType = "vault_type"
        case vaultData = "vault_data"
    }
}

// Maps the session's vault_details to the SDK's VaultDetails (see "Vault providers")
func toVaultDetails(_ vault: SessionVaultDetails) -> VaultDetails {
    let data = vault.vaultData
    return vault.vaultType == "vgs"
        ? .vgs(vaultId: data["vault_id"] ?? "", environment: data["environment"])
        : .hyperswitch(sdkAuthorization: data["sdk_authorization"] ?? "")
}

final class SaveCardViewController: UIViewController {

    // Keep a strong reference: releasing the form clears the card.
    private var cardForm: CardForm?

    // vaultDetails = toVaultDetails(vault_details from your server)
    func showCardForm(vaultDetails: VaultDetails) {
        let sessionConfig = PaymentMethodSessionConfiguration(
            vaultDetails: vaultDetails
        )
        let session = hyperswitch.initPaymentMethodSession(configuration: sessionConfig)

        let form = session.createCardForm()
        cardForm = form

        // Each field is a UIView: place it anywhere in your own layout.
        stackView.addArrangedSubview(form.cardNumberField())
        stackView.addArrangedSubview(form.cardExpiryField())
        stackView.addArrangedSubview(form.cardCvcField())
        stackView.addArrangedSubview(form.cardholderNameField())

        form.onChange = { [weak self] state in
            self?.saveButton.isEnabled = state.isComplete && state.isValid
        }
        form.onError = { [weak self] error in
            self?.showError(error.message)
        }
    }

    @objc func saveTapped() {
        guard let form = cardForm else { return }
        Task {
            switch await form.tokenize() {
            case .success(let card):
                // card.tokens: the vault's tokens; send to your server
                // card.card: bin, last4, brand, expiry when reported by the vault
                sendTokenToServer(card.paymentMethodToken)
            case .failure(let error):
                // error.kind, error.code, error.message
                showError(error.message)
            }
        }
    }
}
```

`hyperswitch` is the instance from section 2.2. `stackView`, `saveButton`, `showError` and `sendTokenToServer` are your app's own. `tokenize` is also available with a completion handler.

The card lives as long as you hold the `CardForm`; releasing it clears the card. Use the form from the main thread.

**2.5 Re-collect CVC for a saved card**

Create a card form with only the CVC field, passing the saved card's token and network from the saved-card list. Keep a strong reference to the form, as in section 2.4.

```swift
// session: a PaymentMethodSession, created as in section 2.4
// entry: a saved card from your server's saved-card list (section 1)
let cvcForm = session.createCardForm()
let cvcField = cvcForm.cardCvcField(
    CardFieldOptions(
        savedCard: SavedCard(
            paymentMethodToken: entry.paymentMethodToken, // payment_method_token
            cardNetwork: entry.cardNetwork                // payment_method_data.card.card_network
        )
    )
)
stackView.addArrangedSubview(cvcField)
```

```swift
if case .success(let card) = await cvcForm.tokenize() {
    // card.tokens    — the vault's tokens for the CVC
    // card.savedCard — the saved card passed in options
}
```

Validation rules, applied before any request is sent:

* A CVC field with `savedCard` must be the only field in the form. Any other field results in `unsupported_configuration`.
* `savedCard` on a field other than the CVC field results in `unsupported_configuration`.
* A missing or empty `paymentMethodToken` results in `validation_error`.

`cardNetwork` determines the expected CVC length where the vault supports it. When the customer selects a different saved card, call `cvcField.update(CardFieldOptions(savedCard: ...))`; the field updates in place.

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

Pass the CVC token from `card.tokens` (section 2.5) in `payment_method_data`:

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

See [Vault-Then-Pay](../../../vault-then-pay/) for the server-side payment flow.

#### 3. Handle results and errors

`tokenize()` never throws for a declined or invalid card; it returns a `TokenizeResult`. Switch on it.

```swift
enum TokenizeResult {
    case success(TokenizedCard)
    case failure(TokenizeError)
}

struct TokenizedCard {
    let vaultType: String?
    let tokens: [String: String] // the Hyperswitch vault returns payment_method_token
    let raw: Any?                // the vault's raw response
    let savedCard: SavedCard?    // the saved card passed in options (section 2.5)
    let card: CardDetails?       // bin, extendedBin, last4, brand, expiryMonth, expiryYear
    var paymentMethodToken: String? { tokens["payment_method_token"] }
}

struct TokenizeError: Error {
    enum Kind { case validation, api, card }
    let kind: Kind
    let code: String
    let message: String
}
```

`card` is present only when the vault reports it. The Hyperswitch vault returns the card summary; VGS does not return card details.

| `error.code`                | `error.kind`  | Meaning                                                                                  |
| --------------------------- | ------------- | ---------------------------------------------------------------------------------------- |
| `validation_error`          | `.validation` | A field is empty or invalid, or `savedCard` has no `paymentMethodToken`.                 |
| `incomplete_field_set`      | `.validation` | A required field is missing, or a field type was added twice.                            |
| `form_unavailable`          | `.validation` | The form could not start (see `onError`).                                                |
| `unsupported_configuration` | `.api`        | No vault configuration is available, or `savedCard` was combined with other fields.      |
| `sdk_not_ready`             | `.api`        | The vault SDK is still initializing.                                                     |
| `session_expired`           | `.api`        | Hyperswitch vault only. The session's `expires_at` has passed.                           |
| `session_consumed`          | `.api`        | Hyperswitch vault only. The session has already tokenized a card.                        |
| `invalid_session`           | `.api`        | Hyperswitch vault only. The session is missing or cannot be read.                        |
| `unknown_outcome`           | `.api`        | The request failed, timed out or was aborted. Reconcile before retrying.                 |
| `tokenization_failed`       | `.api`        | The vault rejected the request, returned an unreadable response or failed to initialize. |

`error.kind` is `.validation`, `.api` or `.card`. Concurrent `tokenize()` calls share a single request and return the same result. A `tokenize()` call made before the form is ready waits for it, for up to `readyTimeout`, and then returns `sdk_not_ready`.

#### API reference

**Classes**

| Class                  | Members                                                                                                                                                                                |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Hyperswitch`          | `initPaymentMethodSession(configuration:)`                                                                                                                                             |
| `PaymentMethodSession` | `createCardForm(configuration:)`                                                                                                                                                       |
| `CardForm`             | `cardNumberField(_:)`, `cardExpiryField(_:)`, `cardCvcField(_:)`, `cardholderNameField(_:)`, `tokenize(providerData:)`, `status`, `onReady`, `onChange`, `onError`, `state`, `isReady` |
| `CardFieldView`        | `elementType`, `update(_:)`, `onReady`, `onFocus`, `onBlur`, `onChange`, `state`, `focus()`, `blur()`, `clear()`                                                                       |
| `VaultDetails`         | `.hyperswitch(sdkAuthorization:environment:)`, `.vgs(vaultId:environment:routeId:cname:)`. See [Vault providers](ios-with-rest-api-integration.md#vault-providers).                    |

**Configuration**

| Type                                | Options                                                         |
| ----------------------------------- | --------------------------------------------------------------- |
| `HyperswitchConfiguration`          | `publishableKey`, `profileId`, `customEndpoints`, `environment` |
| `PaymentMethodSessionConfiguration` | `vaultDetails`, `appearance`, `locale`                          |
| `CardForm.Configuration`            | `appearance`, `unstyled`, `readyTimeout`                        |

`form.status` is `.initializing`, `.ready`, `.tokenizing` or `.error`. `readyTimeout` is how long a `tokenize()` call made before the form is ready waits for it, in seconds; the default is 10.

**Field options** (`CardFieldOptions`), the same option names as the web SDK:

| Option          | Type                                                | Description                                                                                                    |
| --------------- | --------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `placeholder`   | `String?`                                           | Placeholder text.                                                                                              |
| `label`         | `String?`                                           | Field label.                                                                                                   |
| `labelBehavior` | `.above`, `.floating`, `.never`                     | How the label is displayed.                                                                                    |
| `errorDisplay`  | `.none`, `.colorOnly`, `.inline`                    | How validation errors are shown.                                                                               |
| `unstyled`      | `Bool?`                                             | Opt out of the default styling.                                                                                |
| `cvcIcon`       | `.standard`, `.hidden`                              | CVC icon display (CVC field only).                                                                             |
| `cardBrandIcon` | `.standard`, `.hidden`, `.animated`, `.hideGeneric` | Card brand icon display.                                                                                       |
| `savedCard`     | `SavedCard?`                                        | Saved card for CVC re-collection (CVC field only). See section 2.5.                                            |
| `styles`        | `FieldStyles?`                                      | The field's own `container` and `input` styles. See [Appearance](ios-with-rest-api-integration.md#appearance). |

#### Events

Field events (`onReady`, `onFocus`, `onBlur` and `onChange`) and the form's card details are described in [Customization](customization.md).

#### Appearance

The `appearance` object mirrors the web SDK's `variables` and `labels`, with two style slots in place of the web's CSS `rules`.

| Key         | Type                             | Description                                                                                  |
| ----------- | -------------------------------- | -------------------------------------------------------------------------------------------- |
| `variables` | `Appearance.Variables`           | Theme values shared by every field.                                                          |
| `labels`    | `CardFieldOptions.LabelBehavior` | Default label behaviour.                                                                     |
| `container` | `ContainerStyle`                 | The field's outer view.                                                                      |
| `input`     | `InputStyle`                     | The text style of the secure input.                                                          |
| `fields`    | `[CardElementType: FieldStyles]` | Per-field overrides, keyed by `.cardNumber`, `.cardExpiry`, `.cardCvc` or `.cardholderName`. |

`variables` accepts `colorPrimary`, `colorText`, `colorDanger`, `colorTextPlaceholder`, `colorBackground`, `borderColor`, `borderRadius`, `fontFamily` and `inputFieldHeight`. Colors are `UIColor`, `borderRadius` and `inputFieldHeight` are in points, and `fontFamily` is a font family name. `ContainerStyle` takes `backgroundColor`, `borderColor`, `borderWidth` and `borderRadius`; `InputStyle` takes `textColor` and `font` (a `UIFont`).

```swift
let appearance = Appearance(
    variables: Appearance.Variables(
        colorPrimary: .systemBlue,
        colorText: .label,
        borderRadius: 8,
        inputFieldHeight: 44
    ),
    labels: .floating,
    fields: [.cardCvc: FieldStyles(container: ContainerStyle(borderColor: .systemGray4))]
)
let sessionConfig = PaymentMethodSessionConfiguration(vaultDetails: vaultDetails, appearance: appearance)
```

Individual fields accept `styles` (`container` and `input`) and `placeholder` in their options:

```swift
let number = form.cardNumberField(
    CardFieldOptions(
        placeholder: "1234 5678 9012 3456",
        styles: FieldStyles(
            container: ContainerStyle(borderColor: .systemGray4, borderWidth: 1, borderRadius: 8),
            input: InputStyle(textColor: .label, font: .systemFont(ofSize: 16))
        )
    )
)
```

Precedence, from lowest to highest: session `appearance` → `CardForm.Configuration` `appearance` → `appearance.fields[elementType]` → the field's own `styles`. Set `unstyled` on `CardForm.Configuration` or a field to opt out of the default styling entirely.

#### Vault providers

Map the `vault_details` in the session response to `VaultDetails` (the `toVaultDetails` helper in section 2.4 does this):

| `vault_details` in the session response                            | `VaultDetails` to pass                              |
| ------------------------------------------------------------------ | --------------------------------------------------- |
| `{ vault_type: "hyperswitch", vault_data: { sdk_authorization } }` | `.hyperswitch(sdkAuthorization: sdk_authorization)` |
| `{ vault_type: "vgs", vault_data: { vault_id, environment } }`     | `.vgs(vaultId: vault_id, environment: environment)` |

The vault types also accept these optional values:

| Vault type     | Values                                          |
| -------------- | ----------------------------------------------- |
| `.hyperswitch` | `sdkAuthorization`, `environment?`              |
| `.vgs`         | `vaultId`, `environment?`, `routeId?`, `cname?` |

Session expiry is enforced by Hyperswitch; create a new session when the current one expires.

#### Troubleshooting

| Symptom                                                     | Cause and resolution                                                                                                           |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `sdk_not_ready` on the first save                           | The vault SDK had not finished initializing. Enable the save button only when `form.status` is `.ready`.                       |
| `unsupported_configuration` with no request sent            | No vault configuration was available. Pass `vaultDetails` built from the session's `vault_details`.                            |
| `incomplete_field_set`                                      | A required field is missing or was added twice. Add the card number, expiry and CVC fields once each.                          |
| CVC re-collection always fails validation                   | `savedCard` was set on a field other than the CVC field, or another field was added alongside it.                              |
| `onError` fires and `tokenize()` returns `form_unavailable` | The session was refused or its vault could not be set up. Check that `vaultDetails` comes from a session that has not expired. |
| `session_expired` or `session_consumed`                     | Create a new payment method session on your server, then a new card form.                                                      |
| The fields go blank                                         | The `CardForm` was released. Keep a strong reference to it while the fields are on screen.                                     |

#### Resources

* [Customization](customization.md): field and card details events
* [Demo app](https://github.com/juspay/hyperswitch-sdk-ios/blob/main/hyperswitch/PaymentMethodsViewController.swift): `juspay/hyperswitch-sdk-ios`
* React Native equivalent: [React Native with REST API Integration](../cross-platform/react-native/react-native-with-rest-api-integration.md)
* Web equivalents: [JS](../../web/card-form-sdk-js-with-rest-api-integration.md) · [React](../../web/card-form-sdk-react-with-rest-api-integration.md)
* [Hyperswitch Dashboard](https://app.hyperswitch.io)
* [Hyperswitch API reference](https://api-reference.hyperswitch.io)
