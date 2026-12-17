---
description: Listen to Card Form SDK events in your React Native integration
icon: square-sliders-vertical
---

# Customization (Payment Methods SDK, React Native)

The React Native Card Form SDK emits events for each card field and for the card form as a whole. Use them to enable your submit button, show field-level feedback, or react to the card being entered. No event carries card data.

This page applies to the [React Native with REST API Integration](react-native-with-rest-api-integration.md) guide.

#### Events

**Field events**

Every field accepts `onReady`, `onFocus`, `onBlur` and `onChange`. Unlike the web SDK, there is no `subscriptionEvents` option; an event is delivered whenever its prop is set.

```tsx
<CardNumberField
  onReady={(e) => {/* e.elementType === 'cardNumber' */}}
  onFocus={(e) => setActiveField(e.elementType)}
  onBlur={() => setActiveField(null)}
  onChange={(s) => setValid(s.valid)}
  // s: { elementType, empty, complete, valid, brand?, error?, touched }
/>
```

`brand` uses the same identifiers as the web SDK (`Visa`, `Mastercard`, `AmericanExpress`, …).

**Aggregated card details**

`CardForm` emits an aggregated `cardDetailsChange` event on every change:

```tsx
<CardForm
  onReady={(e) => {/* e.elementType === 'cardForm' */}}
  onChange={(e) => {
    // e.eventName === 'cardDetailsChange'
    setCanSubmit(e.complete && e.valid);
    // e.payload — card details, see below
    // e.fields  — latest change event for each mounted field
  }}
>
```

`e.payload` carries the following fields:

| Field                                                       | Description                                                |
| ----------------------------------------------------------- | ---------------------------------------------------------- |
| `bin`                                                       | First 6 digits of the card number.                         |
| `extendedBin`                                               | Extended BIN: the first 8 digits of the card number.       |
| `last4`                                                     | Last 4 digits of the card number.                          |
| `brand`                                                     | Detected card brand.                                       |
| `expiryMonth`, `expiryYear`, `formattedExpiry`              | Expiry date entered by the customer.                       |
| `isCardNumberComplete`, `isCvcComplete`, `isExpiryComplete` | Whether the card number, CVC and expiry date are complete. |
| `isCardNumberValid`, `isExpiryValid`                        | Whether the card number and expiry date are valid.         |

The card identifiers (`bin`, `extendedBin`, `last4`, `brand` and the expiry fields) are `null` until enough of the card has been entered, and when the vault does not report them. `e.complete` and `e.valid` are always derived from the fields.
