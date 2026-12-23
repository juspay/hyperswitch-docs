---
description: Allow customers to retry failed payments under the same Payment Intent
icon: person-walking-arrow-loop-left
metaLinks:
  alternates:
    - manual-user-triggered-retries.md
---

# Manual/User triggered Retries

### Overview

The Manual or User triggered Retries feature in Juspay Hyperswitch allows customers to retry a failed payment attempt under the same Payment Intent, without needing to restart the entire checkout flow.

This capability helps merchants recover from transient payment failures — such as card declines or temporary PSP issues — and significantly improves authorization success rates and customer experience.

Once enabled, Hyperswitch automatically determines if a failed payment is eligible for retry through a new response field: `manual_retry_allowed`.

### Configuring Manual Retries

1. Log in to your Hyperswitch Dashboard.
2. Navigate to Developers → Payment Settings → Manual Retries.
3. Toggle the setting ON to enable Manual Retries for your profile.

After a failed attempt, retrieve the payment with `GET /payments/{payment_id}` to check `manual_retry_allowed`. A failed `POST /payments` with `confirm: true` can return `null` even when manual retry is enabled.

### Integration Behavior

#### Case 1: Frictionless Flows (No Redirection)

For payments without redirection (e.g., standard card transactions, wallet flows):

* The Hyperswitch SDK automatically handles retries when `manual_retry_allowed` is true.
* Merchants need not make any code changes.
* The SDK automatically invokes the retry flow under the same payment\_id.
* Customers can update their card or payment details directly in the checkout UI and reattempt payment — all within the same session.

**Example Flow:**

1. Customer enters card details → clicks Pay Now.
2. SDK triggers `POST /payments/{payment_id}/confirm` internally.
3. Payment fails.
4. SDK detects `manual_retry_allowed : true` and displays retry UI.
5. Customer re-enters updated payment details → retry succeeds.

#### Case 2: Redirect Flows (e.g., 3DS / SCA)

For payment flows that involve redirection (like 3-D Secure authentication):

* After the customer completes redirection and returns to your site, your frontend regains control.
* If the payment fails and `manual_retry_allowed : true`, you should remount the Hyperswitch SDK using the same client\_secret corresponding to that Payment Intent.
* This allows the customer to retry within the same checkout context.

#### SDK Integration sample logic:

```javascript
// Manual Retry: determine whether to reuse the existing client secret
if (manualRetryAllowed && existingClientSecret) {
  // Reuse the existing client secret for retry
  // No need to create a new payment intent
  paymentIntentData = { clientSecret: existingClientSecret };
} else {
  // Fallback: request a new payment intent from the backend
  paymentIntentData = await fetchNewPaymentIntent();
}

```

**Behavior**:

* The SDK is re-initialized on the same Payment Intent.
* The customer can retry payment by entering updated details.
* The SDK then performs `POST /payments/{payment_id}/confirm` again under the same payment\_id.

### API Workflow

#### Create a Payment Intent

Create a Payment Intent before initiating checkout.

```json
{
  "amount": 1000,
  "currency": "EUR",
  "confirm": false,
  "capture_method": "automatic",
  "customer_id": "{{customer_id}}",
  "email": "guest@example.com",
  "name": "John Doe",
  "authentication_type": "three_ds",
  "return_url": "https://hyperswitch.io",
  "billing": {
    "address": {
      "city": "Vienna",
      "country": "AT",
      "line1": "123 Test Street",
      "zip": "560095"
    }
  }
}

```

#### Confirm the Payment (Triggered by Checkout SDK)

The example uses a credit card. For a debit card, set `payment_method_type` to `debit`.

When the customer enters card details and clicks Pay Now, the Hyperswitch SDK automatically makes a `POST /payments/{payment_id}/confirm` call.

```json
{
  "payment_method": "card",
  "payment_method_type": "credit",
  "payment_method_data": {
    "card": {
      "card_number": "4242424242424242",
      "card_exp_month": "02",
      "card_exp_year": "2030",
      "card_holder_name": "John Doe",
      "card_cvc": "999"
    }
  },
  "client_secret": "{{client_secret}}"
}

```

If confirmation fails, check `manual_retry_allowed` in the response.

#### Retry the Payment (If Allowed)

If `manual_retry_allowed` is `true`, retry promptly on the same payment. The server checks the time limit at confirmation and can return `400` `IR_16` if the retry window has expired.

* For redirect flows, this can be done by remounting the SDK as described earlier.
* For SDK-managed (non-redirect) flows, Hyperswitch automatically handles this internally.

**Example Retry Request (for redirect flows):**

The SDK sends this request with your publishable key, so it includes `client_secret`.

```json
{
  "payment_method": "card",
  "payment_method_type": "credit",
  "payment_method_data": {
    "card": {
      "card_number": "4242424242424242",
      "card_exp_month": "10",
      "card_exp_year": "2030",
      "card_holder_name": "Jane Doe",
      "card_cvc": "123"
    }
  },
  "client_secret": "{{client_secret}}"
}

```

#### Retry From Your Server (Without The SDK)

To retry from your server, confirm the same payment again with your secret key in the `api-key` header. Use a new card or payment method in the body.

Do not send `client_secret` in a request that uses your secret key. The server refuses it with `422` `IR_06` and the message `client_secret is not a valid parameter`. `client_secret` belongs only in requests the SDK makes with your publishable key.

```bash
curl --request POST \
  --url https://sandbox.hyperswitch.io/payments/{payment_id}/confirm \
  --header 'Content-Type: application/json' \
  --header 'api-key: <your_secret_key>' \
  --data '{
    "payment_method": "card",
    "payment_method_type": "credit",
    "payment_method_data": {
      "card": {
        "card_number": "4242424242424242",
        "card_exp_month": "10",
        "card_exp_year": "2030",
        "card_holder_name": "Jane Doe",
        "card_cvc": "123"
      }
    }
  }'
```

To check that the retry worked, look at the response or retrieve the payment with `GET /payments/{payment_id}`.

* `payment_id` is the same as in the failed attempt.
* `attempt_count` is `2`.
* `status` is `succeeded`, or `requires_capture` if the payment uses `"capture_method": "manual"`.

Creating a new payment with `POST /payments` also takes the money, but it is a different payment with a new `payment_id` and `attempt_count` `1`. Use it only when the retry window has expired.

### Response Field Reference

**Field:** `manual_retry_allowed` **Type:** Boolean / null

Specifies whether manual retry is supported for a failed payment.

| Value   | Description                                            |
| ------- | ------------------------------------------------------ |
| `true`  | The payment is eligible to retry within the retry window. |
| `false` | Manual retry is not allowed.                           |
| `null`  | No eligibility decision in this response. Retrieve the payment before retrying. |

### Customer Journey Example

**Frictionless Flow**

1. Customer fills card details → clicks Pay Now
2. `POST /payments/{payment_id}/confirm` triggered by SDK
3. Payment fails → SDK detects manual\_retry\_allowed = true
4. Retry prompt shown → customer retries within same checkout
5. Payment succeeds

**Redirect Flow (e.g., 3DS)**

1. Customer completes 3DS authentication → redirected back to merchant
2. Payment fails → manual\_retry\_allowed = true in response
3. Merchant frontend remounts Hyperswitch SDK with the same client\_secret
4. Customer retries payment → payment succeeds
