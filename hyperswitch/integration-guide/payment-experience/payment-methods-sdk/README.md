---
description: >-
  Collect and vault card details on web and mobile with the Hyperswitch Card
  Form SDK, then execute payments from your server through the REST API.
icon: layer-group
---

# Payment Methods SDK

The Juspay Hyperswitch Payment Methods SDK collects payment method details in your website or app and stores them in the vault before any payment is made. It provides the Card Form SDK: PCI compliant card fields (card number, expiry and CVC) that tokenize the card into the vault configured on your Hyperswitch profile. Your server then executes payments with the returned token through the REST API, following the [Vault-Then-Pay](../vault-then-pay/) pattern.

{% hint style="info" %}
The SDK tokenizes cards; it does not move money. Payments are always executed from your server.
{% endhint %}

#### How it works

1. **Create a session** – Your server creates a payment method session with its secret API key and passes only a short-lived credential to the client.
2. **Collect and tokenize** – The SDK renders the card fields. Card data is held only by the SDK and the vault; it never reaches your application code or your server. Tokenizing returns vault tokens for the card.
3. **Pay from your server** – Your server uses the token with the payments API to execute the payment.

Each guide covers two flows: **saving a card** (collect the full card form and tokenize it without charging it) and **re-collecting the CVC for a saved card**.

#### Start integrating

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>React</strong></td><td>Integrate the Card Form SDK into a React application.</td><td><a href="web/card-form-sdk-react-with-rest-api-integration.md">card-form-sdk-react-with-rest-api-integration.md</a></td></tr><tr><td><strong>JavaScript</strong></td><td>Integrate the Card Form SDK into any web application.</td><td><a href="web/card-form-sdk-js-with-rest-api-integration.md">card-form-sdk-js-with-rest-api-integration.md</a></td></tr><tr><td><strong>Android</strong></td><td>Collect and vault card details in your Android app.</td><td><a href="mobile/android/android-with-rest-api-integration.md">android-with-rest-api-integration.md</a></td></tr><tr><td><strong>iOS</strong></td><td>Collect and vault card details in your iOS app.</td><td><a href="mobile/ios/ios-with-rest-api-integration.md">ios-with-rest-api-integration.md</a></td></tr><tr><td><strong>React Native</strong></td><td>Collect and vault card details from one codebase on iOS and Android.</td><td><a href="mobile/cross-platform/react-native/react-native-with-rest-api-integration.md">react-native-with-rest-api-integration.md</a></td></tr></tbody></table>

#### Key features

* **PCI Scope Reduction** – Card data is held only by the SDK and the vault; it never reaches your application code or your server.
* **Vault Agnostic** – The same integration works with the Hyperswitch vault or an external vault configured on your profile.
* **Consistent Across Platforms** – Field types, events and tokenization results follow the same model on web, Android, iOS and React Native.
* **Customizable UI** – Style each field to match your website or app, and listen to field and card details events. See Customization for [Web](web/customization.md), [Android](mobile/android/customization.md), [iOS](mobile/ios/customization.md) and [React Native](mobile/cross-platform/react-native/customization.md).
