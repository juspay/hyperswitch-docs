---
description: Process one-time and recurring payments with multiple flow patterns
icon: vault
---

# Pay-Then-Vault

Juspay Hyperswitch provides flexible payment processing with multiple flow patterns to accommodate different business needs. The system supports one-time payments, saved payment methods, and recurring billing through a comprehensive API design.

{% hint style="info" %}
**Integration Path**

**Client-Side SDK Payments**

Refer to Payments (Cards) section if your flow requires the SDK to initiate payments directly. In this model, the SDK handles the payment trigger and communicates downstream to the Hyperswitch server and your chosen Payment Service Providers (PSPs). This path is ideal for supporting dynamic, frontend-driven payment experiences.
{% endhint %}

![Payment types: one-time payments, payment method storage and recurring payments, each with its own flows](<../../../.gitbook/assets/image (167).png>)

#### One-Time Payment Patterns <a href="#one-time-payment-patterns" id="one-time-payment-patterns"></a>

**1. Instant Payment (Automatic Capture)**

**Use Case:** Simple, immediate payment processing

**Endpoint:** `POST /payments`

To retrieve a payment by your own ID, set `payment_id` when you create it. Use 1 to 64 ASCII letters, digits, `_` or `-`. For example, send `"payment_id": "order_1234"`, then call `GET /payments/order_1234`. The separate `merchant_order_reference_id` field does not set the payment ID.

![Automatic capture: Hyperswitch authorizes and captures the payment in one request and returns succeeded](<../../../.gitbook/assets/image (168).png>)

**Required Fields:**

* `amount` and `currency`
* `confirm: true`
* `payment_method` and `payment_method_data`

The default `capture_method` is `automatic`.

For a card, send `payment_method_type` (`credit` or `debit`) when you create or confirm the payment. If the payment succeeds with `payment_method_type: null`, a refund can fail with `400` `IR_04`. You cannot add this field to the refund request.

**Status after successful capture:** `succeeded`

**2. Two-Step Manual Capture**

**Use Case:** Deferred capture (e.g., ship before charging)

![Manual capture sequence: authorize the payment, ship the goods, then capture the funds](<../../../.gitbook/assets/image (170).png>)

**Flow:**

1. **Authorize:** `POST /payments` with `capture_method: "manual"`
2. **Status:** `requires_capture`
3. **Capture:** `POST /payments/{payment_id}/capture`
4. **Final Status:** `succeeded`

With `manual`, you can capture only once, even if you capture just part of the amount. For multiple captures, create the payment with `"capture_method": "manual_multiple"` and send `amount_to_capture` in each capture request. See [Manual Capture](../../payment-suite/payments/manual-capture/README.md).

**3. Fully Decoupled Flow**

**Use Case:** Complex checkout journeys with multiple modification steps. Useful in headless checkout or B2B portals where data is filled progressively.

![Decoupled flow sequence: create the payment, update it, confirm it and optionally capture it](<../../../.gitbook/assets/image (171).png>)

**Endpoints:**

* **Create:** `POST /payments`
* **Update:** `POST /payments/{payment_id}`
* **Confirm:** `POST /payments/{payment_id}/confirm`
* **Capture:** `POST /payments/{payment_id}/capture` (if manual)

**4. 3D Secure Authentication Flow**

**Use Case:** Enhanced security with customer authentication

![3DS sequence: the customer is redirected to complete a challenge with the bank before the payment succeeds](<../../../.gitbook/assets/image (172).png>)

**Additional Fields:**

* `authentication_type: "three_ds"`

**Status Progression:** `processing` → `requires_customer_action` → `succeeded`

Read more - [link](../../workflows/3ds-decision-manager/README.md)

#### Recurring payments and Payment storage <a href="#recurring-payments-and-payment-storage" id="recurring-payments-and-payment-storage"></a>

**1. Saving Payment Methods**

**During Payment Creation:**

* Add `setup_future_usage: "off_session"` or `"on_session"`
* For cards, include `customer_id` and `payment_method_type` (`credit` or `debit`).
* Send `customer_acceptance` with the customer's consent when you create or confirm the payment. Without it, the payment can succeed without saving the card.
* **Result:** Check for `payment_method_id` in the response or retrieve the payment with `GET /payments/{payment_id}` after confirmation.

**Understanding `setup_future_usage`:**

* **`on_session`**: Use when the customer is actively present during the transaction. This is typical for scenarios like saving card details for faster checkouts in subsequent sessions where the customer will still be present to initiate the payment (e.g., card vaulting for e-commerce sites).
* **`off_session`**: Use when you intend to charge the customer later without their active involvement at the time of charge. This is suitable for subscriptions, recurring billing, or merchant-initiated transactions (MITs) where the customer has pre-authorized future charges.

**2. Using Saved Payment Methods**

![Saved payment method sequence: create a payment, list the customer's payment tokens and confirm with one](<../../../.gitbook/assets/image (173).png>)

**Steps:**

1. Create a payment with `POST /payments` using the merchant secret key in `api-key`. Include `amount`, `currency` and the same `customer_id` used to save the card. Keep the returned `payment_id` and `client_secret`.
2. Call `GET /customers/payment_methods?client_secret={client_secret}` with your **publishable key** in `api-key`. Select the card's `customer_payment_methods[].payment_token`.
3. Use the merchant secret key in `api-key` for `POST /payments/{payment_id}/confirm`. Send `payment_method: "card"`, the card's `payment_method_type`, and the `payment_token` from step 2. If `requires_cvv` is true, include the CVC in `payment_method_data.card_token.card_cvc`.

Use the token at confirmation. Sending a token from `GET /customers/{customer_id}/payment_methods` directly in Create can return `404` `HE_02`. For a [charge without the customer present](../../payment-suite/payments/recurring-payments.md), use `recurring_details` instead.

**PCI Compliance and `payment_method_id`**

Hyperswitch stores the card details. The `payment_method_id` identifies the saved card. The separate `payment_token` is a temporary reference for checkout. While you still need to ensure your systems handle `payment_method_id` and related customer data securely, you avoid the complexities of storing raw card numbers. Always consult with a PCI QSA to understand your specific compliance obligations.

#### Recurring Payment Flows <a href="#recurring-payment-flows" id="recurring-payment-flows"></a>

**3. Customer-Initiated Transaction (CIT) Setup**

For later merchant-initiated charges, send `customer_id`, `customer_acceptance` and `setup_future_usage: off_session` with the card details and `payment_method_type`. Use `payment_type: setup_mandate` only with `amount: 0`.

![Customer-initiated setup with a first charge or a zero-dollar authorization returns a payment method ID](<../../../.gitbook/assets/image (174).png>)

Read more - [link](../../payment-suite/payments/recurring-payments.md)

**4. Merchant-Initiated Transaction (MIT) Execution**

![MIT sequence: the merchant charges a saved payment_method_id with off_session set to true](<../../../.gitbook/assets/image (175).png>)

Read more - [link](../../payment-suite/payments/recurring-payments.md)

#### Status Flow Summary <a href="#status-flow-summary" id="status-flow-summary"></a>

![Payment state diagram from RequiresConfirmation through Processing to Succeeded, PartiallyCaptured or Failed](<../../../.gitbook/assets/image (179).png>)

#### Notes <a href="#notes" id="notes"></a>

* **Payment status after capture:** With `partially_captured_and_capturable`, you can still capture more or release the remaining authorization. With `partially_captured`, you can refund the captured amount but cannot capture more. Do not cancel a partially captured `manual` payment. Changing its status to `cancelled` prevents refunds through the Refunds API.
* **Capture methods:** Use `automatic` for immediate capture or `sequential_automatic` to authorize and capture in separate steps automatically. For later capture, use `manual` for one capture or `manual_multiple` for several. In v1, creating, updating or confirming a payment with `scheduled` returns `501 Not Implemented`. See [Manual Capture](../../payment-suite/payments/manual-capture/README.md).
* **Authentication:** 3DS authentication automatically resumes payment processing after customer completion
* **MIT Compliance:** Off-session recurring payments follow industry standards for merchant-initiated transactions

<br>
