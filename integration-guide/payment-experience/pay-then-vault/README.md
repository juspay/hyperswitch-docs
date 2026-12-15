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

![](https://sites.gitbook.com/preview/site_gbSsq/~gitbook/image?url=https%3A%2F%2F1943537505-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252Fkf7BGdsPkCw9nalhAIlE%252Fuploads%252Fgit-blob-5488973c66c60d28c0d7cde47c7a479455933c64%252Fimage%2520%28167%29.png%3Falt%3Dmedia\&width=768\&dpr=3\&quality=100\&sign=913fa83b\&sv=2)

#### One-Time Payment Patterns <a href="#one-time-payment-patterns" id="one-time-payment-patterns"></a>

**1. Instant Payment (Automatic Capture)**

**Use Case:** Simple, immediate payment processing

**Endpoint:** `POST /payments`

To retrieve a payment by your own ID, set `payment_id` when you create it. Use 1 to 64 ASCII letters, digits, `_` or `-`. For example, send `"payment_id": "order_1234"`, then call `GET /payments/order_1234`. The separate `merchant_order_reference_id` field does not set the payment ID.

![](https://sites.gitbook.com/preview/site_gbSsq/~gitbook/image?url=https%3A%2F%2F1943537505-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252Fkf7BGdsPkCw9nalhAIlE%252Fuploads%252Fgit-blob-e61ebf7b2846582278b74f9f2ab31ce1f21d3195%252Fimage%2520%28168%29.png%3Falt%3Dmedia\&width=768\&dpr=3\&quality=100\&sign=269ebedf\&sv=2)

**Required Fields:**

* `confirm: true`
* `capture_method: "automatic"`
* `payment_method`

For a card, send `payment_method_type` (`credit` or `debit`) when you create or confirm the payment. If the payment succeeds with `payment_method_type: null`, a refund can fail with `400` `IR_04`. You cannot add this field to the refund request.

**Final Status:** `succeeded`

**2. Two-Step Manual Capture**

**Use Case:** Deferred capture (e.g., ship before charging)

![](https://sites.gitbook.com/preview/site_gbSsq/~gitbook/image?url=https%3A%2F%2F1943537505-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252Fkf7BGdsPkCw9nalhAIlE%252Fuploads%252Fgit-blob-67e537f14bfd445467c8f272b90655f5dd9698fb%252Fimage%2520%28170%29.png%3Falt%3Dmedia\&width=768\&dpr=3\&quality=100\&sign=8f9f7e07\&sv=2)

**Flow:**

1. **Authorize:** `POST /payments` with `capture_method: "manual"`
2. **Status:** `requires_capture`
3. **Capture:** `POST /payments/{payment_id}/capture`
4. **Final Status:** `succeeded`

With `manual`, you can capture only once, even if you capture just part of the amount. For multiple captures, create the payment with `"capture_method": "manual_multiple"` and send `amount_to_capture` in each capture request. See [Manual Capture](../../payment-suite/payments/manual-capture/README.md).

**3. Fully Decoupled Flow**

**Use Case:** Complex checkout journeys with multiple modification steps. Useful in headless checkout or B2B portals where data is filled progressively.

![](https://sites.gitbook.com/preview/site_gbSsq/~gitbook/image?url=https%3A%2F%2F1943537505-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252Fkf7BGdsPkCw9nalhAIlE%252Fuploads%252Fgit-blob-a6c4453837660d02246bd75a346253e5c312c546%252Fimage%2520%28171%29.png%3Falt%3Dmedia\&width=768\&dpr=3\&quality=100\&sign=c1396971\&sv=2)

**Endpoints:**

* **Create:** `POST /payments`
* **Update:** `POST /payments/{payment_id}`
* **Confirm:** `POST /payments/{payment_id}/confirm`
* **Capture:** `POST /payments/{payment_id}/capture` (if manual)

**4. 3D Secure Authentication Flow**

**Use Case:** Enhanced security with customer authentication

![](https://sites.gitbook.com/preview/site_gbSsq/~gitbook/image?url=https%3A%2F%2F1943537505-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252Fkf7BGdsPkCw9nalhAIlE%252Fuploads%252Fgit-blob-c7fa93ddd123c9c4b969bb39f439f14df454a190%252Fimage%2520%28172%29.png%3Falt%3Dmedia\&width=768\&dpr=3\&quality=100\&sign=8b16bef6\&sv=2)

**Additional Fields:**

* `authentication_type: "three_ds"`

**Status Progression:** `processing` → `requires_customer_action` → `succeeded`

Read more - [link](https://docs.hyperswitch.io/~/revisions/9QlGypixZFcbkq8oGjaF/explore-hyperswitch/workflows/3ds-decision-manager)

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

![](https://sites.gitbook.com/preview/site_gbSsq/~gitbook/image?url=https%3A%2F%2F1943537505-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252Fkf7BGdsPkCw9nalhAIlE%252Fuploads%252Fgit-blob-d82f0cc65ff2e569bb82711ec5ce86123a78542d%252Fimage%2520%28173%29.png%3Falt%3Dmedia\&width=768\&dpr=3\&quality=100\&sign=6698b515\&sv=2)

**Steps:**

1. Create a payment with `POST /payments` using the merchant secret key in `api-key`. Include `amount`, `currency` and the same `customer_id` used to save the card. Keep the returned `payment_id` and `client_secret`.
2. Call `GET /customers/payment_methods?client_secret={client_secret}` with your **publishable key** in `api-key`. Select the card's `customer_payment_methods[].payment_token`.
3. Use the merchant secret key in `api-key` for `POST /payments/{payment_id}/confirm`. Send `payment_method: "card"`, the card's `payment_method_type`, the `payment_token` from step 2 and the CVC in `payment_method_data.card_token.card_cvc`.

Use the token at confirmation. Sending a token from `GET /customers/{customer_id}/payment_methods` directly in Create can return `404` `HE_02`. For a [charge without the customer present](../../payment-suite/payments/recurring-payments.md), use `recurring_details` instead.

**PCI Compliance and `payment_method_id`**

Hyperswitch stores the card details. The `payment_method_id` identifies the saved card. The separate `payment_token` is a temporary reference for checkout. While you still need to ensure your systems handle `payment_method_id` and related customer data securely, you avoid the complexities of storing raw card numbers. Always consult with a PCI QSA to understand your specific compliance obligations.

#### Recurring Payment Flows <a href="#recurring-payment-flows" id="recurring-payment-flows"></a>

**3. Customer-Initiated Transaction (CIT) Setup**

For later merchant-initiated charges, send `customer_id`, `customer_acceptance` and `setup_future_usage: off_session` with the card details and `payment_method_type`. Use `payment_type: setup_mandate` only with `amount: 0`.

![](https://sites.gitbook.com/preview/site_gbSsq/~gitbook/image?url=https%3A%2F%2F1943537505-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252Fkf7BGdsPkCw9nalhAIlE%252Fuploads%252Fgit-blob-abd9b3e7c0c1d24d61e4a99cd7586670841e1f3c%252Fimage%2520%28174%29.png%3Falt%3Dmedia\&width=768\&dpr=3\&quality=100\&sign=b6b295b\&sv=2)

Read more - [link](../../payment-suite/payments/recurring-payments.md)

**4. Merchant-Initiated Transaction (MIT) Execution**

![](https://sites.gitbook.com/preview/site_gbSsq/~gitbook/image?url=https%3A%2F%2F1943537505-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252Fkf7BGdsPkCw9nalhAIlE%252Fuploads%252Fgit-blob-cc0a650c7ce3f037c769bf94776a7c9dac0a08c9%252Fimage%2520%28175%29.png%3Falt%3Dmedia\&width=768\&dpr=3\&quality=100\&sign=844c48d4\&sv=2)

Read more - [link](../../payment-suite/payments/recurring-payments.md)

#### Status Flow Summary <a href="#status-flow-summary" id="status-flow-summary"></a>

![](https://sites.gitbook.com/preview/site_gbSsq/~gitbook/image?url=https%3A%2F%2F1943537505-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252Fkf7BGdsPkCw9nalhAIlE%252Fuploads%252Fgit-blob-d5398451bd689564978c796db3690c4dd3aae69a%252Fimage%2520%28179%29.png%3Falt%3Dmedia\&width=768\&dpr=3\&quality=100\&sign=e3226751\&sv=2)

#### Notes <a href="#notes" id="notes"></a>

* **Terminal States:** `succeeded`, `failed`, `cancelled`, `partially_captured` are terminal states requiring no further action
* **Capture Methods:** Use `automatic` for immediate capture, `manual` for one capture or `manual_multiple` for several captures. The v1 API does not implement `scheduled`.
* **Authentication:** 3DS authentication automatically resumes payment processing after customer completion
* **MIT Compliance:** Off-session recurring payments follow industry standards for merchant-initiated transactions

<br>
