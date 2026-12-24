---
description: Listen to Card Form SDK events in your iOS integration
icon: sliders
---

# Customization (Payment Methods SDK, iOS)

The iOS Card Form SDK emits events for each card field and for the card form as a whole. Use them to enable your save button, show field-level feedback, or react to the card being entered. No event carries card data.

This page applies to the [iOS with REST API Integration](ios-with-rest-api-integration.md) guide.

#### Events

**Field events**

Every `CardFieldView` has `onReady`, `onFocus`, `onBlur` and `onChange`. Unlike the web SDK, there is no `subscriptionEvents` option; an event is delivered whenever its callback is set.

```swift
let number = form.cardNumberField()
number.onReady = { /* number.elementType == .cardNumber */ }
number.onFocus = { [weak self] in self?.setActiveField(number.elementType) }
number.onBlur = { [weak self] in self?.setActiveField(nil) }
number.onChange = { [weak self] state in self?.setValid(state.isValid) }
// state: CardFieldState(elementType, isEmpty, isComplete, isValid, isTouched, brand, error)
```

`brand` uses the same identifiers as the web SDK (`Visa`, `Mastercard`, `AmericanExpress`, …). The field's latest state is also available as `number.state`.

**Aggregated card details**

`CardForm` calls `onChange` with a `CardFormState` whenever the form's state changes:

```swift
form.onReady = { /* the fields accept input and tokenize() can run */ }
form.onChange = { [weak self] state in
    self?.saveButton.isEnabled = state.isComplete && state.isValid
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

The card identifiers (`bin`, `extendedBin`, `last4`, `brand` and the expiry fields) are `nil` until enough of the card has been entered, and when the vault does not report them. `state.isComplete` and `state.isValid` are derived from the fields on screen. The latest state is also available as `form.state`.
