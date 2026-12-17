---
description: Listen to Card Form SDK events in your Android integration
icon: sliders
---

# Customization (Payment Methods SDK, Android)

The Android Card Form SDK emits events for each card field and for the card form as a whole. Use them to enable your save button, show field-level feedback, or react to the card being entered. No event carries card data.

This page applies to the [Android with REST API Integration](android-with-rest-api-integration.md) guide.

#### Events

**Field events**

Every `CardFieldView` has `onReady`, `onFocus`, `onBlur` and `onChange`. Unlike the web SDK, there is no `subscriptionEvents` option; an event is delivered whenever its callback is set.

```kotlin
val number = cardForm.cardNumberField()
number.onReady = { /* number.elementType == CardElementType.CARD_NUMBER */ }
number.onFocus = { setActiveField(number.elementType) }
number.onBlur = { setActiveField(null) }
number.onChange = { state -> setValid(state.isValid) }
// state: CardFieldState(elementType, isEmpty, isComplete, isValid, isTouched, brand, error)
```

`brand` uses the same identifiers as the web SDK (`Visa`, `Mastercard`, `AmericanExpress`, …). The field's latest state is also available as `number.state`.

**Aggregated card details**

`CardForm` calls `onChange` with a `CardFormState` whenever the form's state changes:

```kotlin
cardForm.onReady = { /* the fields accept input and tokenize can run */ }
cardForm.onChange = { state ->
    saveButton.isEnabled = state.isComplete && state.isValid
    // state.card   — card details, see below
    // state.fields — latest CardFieldState for each field on screen, by CardElementType
}
```

`state.card` is a `CardDetails` with the following fields:

| Field                                                       | Description                                                |
| ----------------------------------------------------------- | ---------------------------------------------------------- |
| `bin`                                                       | First 6 digits of the card number.                         |
| `extendedBin`                                               | Extended BIN: the first 8 digits of the card number.       |
| `last4`                                                     | Last 4 digits of the card number.                          |
| `brand`                                                     | Detected card brand.                                       |
| `expiryMonth`, `expiryYear`, `formattedExpiry`              | Expiry date entered by the customer.                       |
| `isCardNumberComplete`, `isCvcComplete`, `isExpiryComplete` | Whether the card number, CVC and expiry date are complete. |
| `isCardNumberValid`, `isExpiryValid`                        | Whether the card number and expiry date are valid.         |

The card identifiers (`bin`, `extendedBin`, `last4`, `brand` and the expiry fields) are `null` until enough of the card has been entered, and when the vault does not report them. `state.isComplete` and `state.isValid` are derived from the fields on screen. The latest state is also available as `cardForm.state`.
