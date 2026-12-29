---
description: >-
  Integrate the Hyperswitch Card Form SDK in your Android app to collect and
  vault card details, then execute payments through the REST API.
---

# Android with REST API Integration

Secure card collection using Hyperswitch's PCI compliant Card Form SDK for Android, provided by the `io.hyperswitch:hyperswitch-sdk-android-payment-methods` library.

The SDK renders the card fields (card number, expiry, CVC and cardholder name) as Android views that you place in your own layout. The values entered are held only inside the SDK; your application code receives events and a tokenization result, never the card number or CVC. Your server creates the payment method session with its secret API key and passes only a short-lived credential to the app.

This guide covers two flows:

1. **Save a card** — collect the full card form and tokenize it into the vault without charging it.
2. **Re-collect CVC for a saved card** — collect only the CVC for a card the customer has already saved.

{% hint style="info" %}
The Android SDK tokenizes cards; it does not confirm payments. After tokenization, execute the payment from your server, as described in [Use the token to pay](android-with-rest-api-integration.md#use-the-token-to-pay).
{% endhint %}

A reference implementation is available in the [`juspay/hyperswitch-sdk-android`](https://github.com/juspay/hyperswitch-sdk-android) repository: [`CardFormActivity.kt`](https://github.com/juspay/hyperswitch-sdk-android/blob/main/demo-app/src/main/kotlin/io/hyperswitch/demoapp/flows/paymentmethods/CardFormActivity.kt) in the demo app, which talks to the `/create-payment-method-session` endpoint of [`mockServer.js`](https://github.com/juspay/hyperswitch-client-core/blob/main/mockServer.js), a minimal Express server.

#### Integration flow

```mermaid
sequenceDiagram
    participant App as Android app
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

* `io.hyperswitch:hyperswitch-sdk-android-payment-methods` version `1.0.0` or later.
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

Add the SDK to your app module's `build.gradle.kts`:

```kotlin
dependencies {
    implementation("io.hyperswitch:hyperswitch-sdk-android-payment-methods:1.0.0")
}
```

**2.2 Initialize the SDK**

Create the `Hyperswitch` instance in the Activity that shows the card form.

```kotlin
import io.hyperswitch.model.HyperswitchConfiguration
import io.hyperswitch.model.HyperswitchEnvironment
import io.hyperswitch.sdk.Hyperswitch
import io.hyperswitch.sdk.HyperswitchInstance

class SaveCardActivity : AppCompatActivity() {

    private lateinit var hyperswitch: HyperswitchInstance

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val config = HyperswitchConfiguration(
            publishableKey = "YOUR_PUBLISHABLE_KEY",
            profileId = "YOUR_PROFILE_ID",                 // optional; defaults to the profile in sdkAuthorization
            environment = HyperswitchEnvironment.SANDBOX, // PROD (default) | SANDBOX | INTEG
        )
        hyperswitch = Hyperswitch.init(this, config)
    }
}
```

`environment` selects the Hyperswitch API host:

| `environment`    | Host                                                                                            |
| ---------------- | ----------------------------------------------------------------------------------------------- |
| `PROD` (default) | `https://live.hyperswitch.io/api`                                                               |
| `SANDBOX`        | `https://app.hyperswitch.io/api`                                                                |
| `INTEG`          | No default. Provide the host through `customConfig`; also use this for self-hosted deployments. |

**2.3 Session options**

`initPaymentMethodSession` takes a `PaymentMethodSessionConfiguration`. Pass `vaultDetails`, built from the session's `vault_details`. The rest are optional.

| Option         | Type           | Description                                                                                                                                                                 |
| -------------- | -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `vaultDetails` | `VaultDetails` | Required. The vault provider and its configuration, mapped from the session's `vault_details`. See [Vault providers](android-with-rest-api-integration.md#vault-providers). |
| `appearance`   | `Appearance?`  | Styling for every field in the session. See [Appearance](android-with-rest-api-integration.md#appearance).                                                                  |
| `locale`       | `String?`      | Locale for field labels and error messages.                                                                                                                                 |

`createCardForm` takes an optional `CardForm.Configuration` with `appearance`, `unstyled` and `readyTimeoutMs`; see [API reference](android-with-rest-api-integration.md#api-reference).

**2.4 Save a card**

Create the card form from the session, add its fields to your layout, and call `tokenize` when the customer saves the card. All fields created by one `CardForm` act as one form.

```kotlin
import android.view.ViewGroup.LayoutParams.MATCH_PARENT
import android.view.ViewGroup.LayoutParams.WRAP_CONTENT
import io.hyperswitch.paymentmethods.CardForm
import io.hyperswitch.paymentmethods.PaymentMethodSessionConfiguration
import io.hyperswitch.paymentmethods.TokenizeResult
import io.hyperswitch.paymentmethods.VaultDetails
import io.hyperswitch.paymentmethods.initPaymentMethodSession
import org.json.JSONObject

// Maps the session's vault_details to the SDK's VaultDetails (see "Vault providers")
fun toVaultDetails(vault: JSONObject): VaultDetails {
    val data = vault.getJSONObject("vault_data")
    return if (vault.getString("vault_type") == "vgs") {
        VaultDetails.Vgs(vaultId = data.getString("vault_id"), environment = data.optString("environment", null))
    } else {
        VaultDetails.Hyperswitch(sdkAuthorization = data.getString("sdk_authorization"))
    }
}

// Inside SaveCardActivity from section 2.2
private lateinit var cardForm: CardForm

// vaultDetails = toVaultDetails(vault_details from your server)
private fun showCardForm(vaultDetails: VaultDetails) {
    val sessionConfig = PaymentMethodSessionConfiguration(vaultDetails)
    val session = hyperswitch.initPaymentMethodSession(sessionConfig)

    cardForm = session.createCardForm()

    // Each field is a View: place it anywhere in your own layout.
    val fields = listOf(
        cardForm.cardNumberField(),
        cardForm.cardExpiryField(),
        cardForm.cardCvcField(),
        cardForm.cardholderNameField(),
    )
    for (field in fields) container.addView(field, MATCH_PARENT, WRAP_CONTENT)

    cardForm.onChange = { state ->
        saveButton.isEnabled = state.isComplete && state.isValid
    }
    cardForm.onError = { error -> showError(error.message) }
}

private fun onSaveClicked() {
    cardForm.tokenize { result ->
        when (result) {
            is TokenizeResult.Success -> {
                // result.card.tokens: the vault's tokens; send to your server
                // result.card.card: bin, last4, brand, expiry when reported by the vault
            }
            is TokenizeResult.Failure -> {
                // result.error: kind, code, message
            }
        }
    }
}
```

`container`, `saveButton` and `showError` are your app's own. `tokenize` is also available as a `suspend` function.

The form closes itself when its Activity is destroyed. Call `cardForm.close()` to clear the card earlier; its fields go blank. Use the form from the main thread.

**2.5 Re-collect CVC for a saved card**

Create a card form with only the CVC field, passing the saved card's token and network from the saved-card list.

```kotlin
import io.hyperswitch.paymentmethods.CardFieldOptions
import io.hyperswitch.paymentmethods.SavedCard

// session: a PaymentMethodSession, created as in section 2.4
// entry: a saved card from your server's saved-card list (section 1)
val cvcForm = session.createCardForm()
val cvcField = cvcForm.cardCvcField(
    CardFieldOptions(
        savedCard = SavedCard(
            paymentMethodToken = entry.paymentMethodToken, // payment_method_token
            cardNetwork = entry.cardNetwork,               // payment_method_data.card.card_network
        ),
    ),
)
container.addView(cvcField, MATCH_PARENT, WRAP_CONTENT)

cvcForm.tokenize { result ->
    if (result is TokenizeResult.Success) {
        // result.card.tokens    — the vault's tokens for the CVC
        // result.card.savedCard — the saved card passed in options
    }
}
```

Validation rules, applied before any request is sent:

* A CVC field with `savedCard` must be the only field in the form. Any other field results in `unsupported_configuration`.
* `savedCard` on a field other than the CVC field results in `unsupported_configuration`.
* A missing or empty `paymentMethodToken` results in `validation_error`.

`cardNetwork` determines the expected CVC length where the vault supports it. When the customer selects a different saved card, call `cvcField.update(CardFieldOptions(savedCard = ...))`; the field updates in place.

**2.6 Declare the fields in an XML layout**

Instead of creating the fields in code, declare them in a layout and bind them to the form. Both ways produce the same `CardFieldView`, and one form can mix them. The layout's root declares `xmlns:app="http://schemas.android.com/apk/res-auto"`.

```xml
<io.hyperswitch.paymentmethods.CardFieldView
    android:id="@+id/cardNumber"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    app:elementType="cardNumber"
    app:placeholder="Card number" />

<io.hyperswitch.paymentmethods.CardFieldView
    android:id="@+id/cardExpiry"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    app:elementType="cardExpiry" />

<io.hyperswitch.paymentmethods.CardFieldView
    android:id="@+id/cardCvc"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    app:elementType="cardCvc" />
```

```kotlin
cardForm = session.createCardForm()
cardForm.bind(
    findViewById(R.id.cardNumber),
    findViewById(R.id.cardExpiry),
    findViewById(R.id.cardCvc),
)
```

| Attribute                    | Values                                                  | Same as in code                  |
| ---------------------------- | ------------------------------------------------------- | -------------------------------- |
| `app:elementType` (required) | `cardNumber`, `cardExpiry`, `cardCvc`, `cardholderName` | Which field method you call      |
| `app:placeholder`            | Text                                                    | `CardFieldOptions.placeholder`   |
| `app:label`                  | Text                                                    | `CardFieldOptions.label`         |
| `app:labelBehavior`          | `above`, `floating`, `never`                            | `CardFieldOptions.labelBehavior` |
| `app:errorDisplay`           | `none`, `colorOnly`, `inline`                           | `CardFieldOptions.errorDisplay`  |
| `app:unstyled`               | `true`, `false`                                         | `CardFieldOptions.unstyled`      |
| `app:cvcIcon`                | `default`, `hidden` (CVC field only)                    | `CardFieldOptions.cvcIcon`       |
| `app:cardBrandIcon`          | `standard`, `hidden`, `animated`, `hideGeneric`         | `CardFieldOptions.cardBrandIcon` |

A field declared in XML shows nothing until it is bound. A form takes one field of each type, whichever way it was made. A field without `app:elementType` fails when the layout is inflated.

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

Pass the CVC token from `result.card.tokens` (section 2.5) in `payment_method_data`:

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

`tokenize` never throws for a declined or invalid card; it returns a `TokenizeResult`. Branch on its type.

```kotlin
sealed interface TokenizeResult {
    data class Success(val card: TokenizedCard) : TokenizeResult
    data class Failure(val error: TokenizeError) : TokenizeResult
}

data class TokenizedCard(
    val vaultType: String?,
    val tokens: Map<String, String>, // the Hyperswitch vault returns payment_method_token
    val raw: Any?,                   // the vault's raw response
    val savedCard: SavedCard?,       // the saved card passed in options (section 2.5)
    val card: CardDetails?,          // bin, extendedBin, last4, brand, expiryMonth, expiryYear
) {
    val paymentMethodToken: String? get() = tokens["payment_method_token"]
}

data class TokenizeError(val kind: Kind, val code: String, val message: String) {
    enum class Kind { VALIDATION, API, CARD }
}
```

`card` is present only when the vault reports it. The Hyperswitch vault returns the card summary; VGS does not return card details.

| `error.code`                | `error.kind` | Meaning                                                                                  |
| --------------------------- | ------------ | ---------------------------------------------------------------------------------------- |
| `validation_error`          | `VALIDATION` | A field is empty or invalid, or `savedCard` has no `paymentMethodToken`.                 |
| `incomplete_field_set`      | `VALIDATION` | A required field is missing, or a field type was added twice.                            |
| `form_unavailable`          | `VALIDATION` | The form could not start (see `onError`) or was closed.                                  |
| `unsupported_configuration` | `API`        | No vault configuration is available, or `savedCard` was combined with other fields.      |
| `sdk_not_ready`             | `API`        | The vault SDK is still initializing.                                                     |
| `session_expired`           | `API`        | Hyperswitch vault only. The session's `expires_at` has passed.                           |
| `session_consumed`          | `API`        | Hyperswitch vault only. The session has already tokenized a card.                        |
| `invalid_session`           | `API`        | Hyperswitch vault only. The session is missing or cannot be read.                        |
| `unknown_outcome`           | `API`        | The request failed, timed out or was aborted. Reconcile before retrying.                 |
| `tokenization_failed`       | `API`        | The vault rejected the request, returned an unreadable response or failed to initialize. |

`error.kind` is `VALIDATION`, `API` or `CARD`. Concurrent `tokenize` calls share a single request and return the same result. A `tokenize` call made before the form is ready waits for it, for up to `readyTimeoutMs`, and then returns `sdk_not_ready`.

#### API reference

**Classes**

| Class                  | Members                                                                                                                                                                                                                              |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `HyperswitchInstance`  | `initPaymentMethodSession(configuration)`                                                                                                                                                                                            |
| `PaymentMethodSession` | `createCardForm(configuration)`                                                                                                                                                                                                      |
| `CardForm`             | `cardNumberField(options)`, `cardExpiryField(options)`, `cardCvcField(options)`, `cardholderNameField(options)`, `bind(fields)`, `tokenize(providerData)`, `close()`, `status`, `onReady`, `onChange`, `onError`, `state`, `isReady` |
| `CardFieldView`        | `elementType`, `update(options)`, `onReady`, `onFocus`, `onBlur`, `onChange`, `state`, `focus()`, `blur()`, `clear()`                                                                                                                |
| `VaultDetails`         | `Hyperswitch(sdkAuthorization, environment)`, `Vgs(vaultId, environment, routeId, cname)`. See [Vault providers](android-with-rest-api-integration.md#vault-providers).                                                              |

**Configuration**

| Class                               | Options                                                      |
| ----------------------------------- | ------------------------------------------------------------ |
| `HyperswitchConfiguration`          | `publishableKey`, `profileId`, `environment`, `customConfig` |
| `PaymentMethodSessionConfiguration` | `vaultDetails`, `appearance`, `locale`                       |
| `CardForm.Configuration`            | `appearance`, `unstyled`, `readyTimeoutMs`                   |

`cardForm.status` is `INITIALIZING`, `READY`, `TOKENIZING` or `ERROR`. `readyTimeoutMs` is how long a `tokenize` call made before the form is ready waits for it; the default is 10 seconds.

**Field options** (`CardFieldOptions`), the same option names as the web SDK:

| Option          | Type                                             | Description                                                                                                        |
| --------------- | ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| `placeholder`   | `String?`                                        | Placeholder text.                                                                                                  |
| `label`         | `String?`                                        | Field label.                                                                                                       |
| `labelBehavior` | `ABOVE`, `FLOATING`, `NEVER`                     | How the label is displayed.                                                                                        |
| `errorDisplay`  | `NONE`, `COLOR_ONLY`, `INLINE`                   | How validation errors are shown.                                                                                   |
| `unstyled`      | `Boolean?`                                       | Opt out of the default styling.                                                                                    |
| `cvcIcon`       | `STANDARD`, `HIDDEN`                             | CVC icon display (CVC field only).                                                                                 |
| `cardBrandIcon` | `STANDARD`, `HIDDEN`, `ANIMATED`, `HIDE_GENERIC` | Card brand icon display.                                                                                           |
| `savedCard`     | `SavedCard?`                                     | Saved card for CVC re-collection (CVC field only). See section 2.5.                                                |
| `styles`        | `FieldStyles?`                                   | The field's own `container` and `input` styles. See [Appearance](android-with-rest-api-integration.md#appearance). |

#### Events

Field events (`onReady`, `onFocus`, `onBlur` and `onChange`) and the form's card details are described in [Customization](customization.md).

#### Appearance

The `appearance` object mirrors the web SDK's `variables` and `labels`, with two style slots in place of the web's CSS `rules`.

| Key         | Type                                | Description                                                                                  |
| ----------- | ----------------------------------- | -------------------------------------------------------------------------------------------- |
| `variables` | `Appearance.Variables`              | Theme values shared by every field.                                                          |
| `labels`    | `CardFieldOptions.LabelBehavior`    | Default label behaviour.                                                                     |
| `container` | `ContainerStyle`                    | The field's outer view.                                                                      |
| `input`     | `InputStyle`                        | The text style of the secure input.                                                          |
| `fields`    | `Map<CardElementType, FieldStyles>` | Per-field overrides, keyed by `CARD_NUMBER`, `CARD_EXPIRY`, `CARD_CVC` or `CARDHOLDER_NAME`. |

`variables` accepts `colorPrimary`, `colorText`, `colorDanger`, `colorTextPlaceholder`, `colorBackground`, `borderColor`, `borderRadius`, `fontFamily` and `inputFieldHeight`. Colors are color ints, `borderRadius` and `inputFieldHeight` are in dp, and `fontFamily` is a `Typeface`. `ContainerStyle` takes `backgroundColor`, `borderColor`, `borderWidth` and `borderRadius`; `InputStyle` takes `textColor`, `textSize` (in sp) and `typeface`.

```kotlin
val appearance = Appearance(
    variables = Appearance.Variables(
        colorPrimary = Color.parseColor("#006DF9"),
        colorText = Color.parseColor("#111111"),
        borderRadius = 8f,
        inputFieldHeight = 44f,
    ),
    labels = CardFieldOptions.LabelBehavior.FLOATING,
    fields = mapOf(
        CardElementType.CARD_CVC to FieldStyles(
            container = ContainerStyle(borderColor = Color.parseColor("#CCCCCC")),
        ),
    ),
)
val sessionConfig = PaymentMethodSessionConfiguration(vaultDetails, appearance = appearance)
```

Individual fields accept `styles` (`container` and `input`) and `placeholder` in their options:

```kotlin
val number = cardForm.cardNumberField(
    CardFieldOptions(
        placeholder = "1234 5678 9012 3456",
        styles = FieldStyles(
            container = ContainerStyle(borderWidth = 1f, borderColor = Color.parseColor("#CCCCCC"), borderRadius = 8f),
            input = InputStyle(textColor = Color.parseColor("#111111"), textSize = 16f),
        ),
    ),
)
```

Precedence, from lowest to highest: session `appearance` → `CardForm.Configuration` `appearance` → `appearance.fields[elementType]` → the field's own `styles`. Set `unstyled` on `CardForm.Configuration` or a field to opt out of the default styling entirely.

#### Vault providers

Map the `vault_details` in the session response to `VaultDetails` (the `toVaultDetails` helper in section 2.4 does this):

| `vault_details` in the session response                            | `VaultDetails` to pass                                            |
| ------------------------------------------------------------------ | ----------------------------------------------------------------- |
| `{ vault_type: "hyperswitch", vault_data: { sdk_authorization } }` | `VaultDetails.Hyperswitch(sdkAuthorization = sdk_authorization)`  |
| `{ vault_type: "vgs", vault_data: { vault_id, environment } }`     | `VaultDetails.Vgs(vaultId = vault_id, environment = environment)` |

The vault types also accept these optional values:

| Vault type    | Values                                          |
| ------------- | ----------------------------------------------- |
| `Hyperswitch` | `sdkAuthorization`, `environment?`              |
| `Vgs`         | `vaultId`, `environment?`, `routeId?`, `cname?` |

Session expiry is enforced by Hyperswitch; create a new session when the current one expires.

#### Troubleshooting

| Symptom                                                   | Cause and resolution                                                                                                           |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `sdk_not_ready` on the first save                         | The vault SDK had not finished initializing. Enable the save button only when `cardForm.status` is `READY`.                    |
| `unsupported_configuration` with no request sent          | No vault configuration was available. Pass `vaultDetails` built from the session's `vault_details`.                            |
| `incomplete_field_set`                                    | A required field is missing or was added twice. Add the card number, expiry and CVC fields once each.                          |
| CVC re-collection always fails validation                 | `savedCard` was set on a field other than the CVC field, or another field was added alongside it.                              |
| `onError` fires and `tokenize` returns `form_unavailable` | The session was refused or its vault could not be set up. Check that `vaultDetails` comes from a session that has not expired. |
| `session_expired` or `session_consumed`                   | Create a new payment method session on your server, then a new card form.                                                      |
| The fields go blank                                       | The form was closed: `close()` was called or its Activity was destroyed. Create a new card form.                               |

#### Resources

* [Customization](customization.md): field and card details events
* [Demo app](https://github.com/juspay/hyperswitch-sdk-android/blob/main/demo-app/src/main/kotlin/io/hyperswitch/demoapp/flows/paymentmethods/CardFormActivity.kt): `juspay/hyperswitch-sdk-android`
* React Native equivalent: [React Native with REST API Integration](../cross-platform/react-native/react-native-with-rest-api-integration.md)
* Web equivalents: [JS](../../web/card-form-sdk-js-with-rest-api-integration.md) · [React](../../web/card-form-sdk-react-with-rest-api-integration.md)
* [Hyperswitch Dashboard](https://app.hyperswitch.io)
* [Hyperswitch API reference](https://api-reference.hyperswitch.io)
