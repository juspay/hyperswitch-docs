---
description: >-
  Generate and link Apple Pay payment processing certificates and Google Pay
  DIRECT keys from the Hyperswitch Control Center, without handling private keys
icon: key
---

# Managed Apple Pay Certificates and Google Pay Keys

To decrypt Apple Pay and Google Pay tokens itself, Hyperswitch needs a private key. On the decryption pages for [Apple Pay](apple-pay/in-app-and-web-transactions-processed-using-hyperswitch-decryption.md) and [Google Pay](google-pay/in-app-and-web-transactions-processed-using-hyperswitch-decryption.md), you create that key yourself and paste it into a connector.

With **Hierarchical Resources**, Hyperswitch generates the key pair for you. The private key is created inside Hyperswitch, stored encrypted, and never leaves it. You only handle the public part: a certificate signing request (CSR) for Apple Pay, or a public key for Google Pay.

You create a resource once and then link it to your merchant account or to individual business profiles.

## Before you start

* You need access to **Settings → Hierarchical Resources** in the [Hyperswitch Control Center](https://app.hyperswitch.io/). Creating and linking resources needs connector write access; viewing them needs connector read access.
* Select the business profile you want to work with in the profile selector at the top of the page.
* For Apple Pay, you need an [Apple Developer account](https://developer.apple.com/account/resources/certificates/list) with a Merchant ID.
* For Google Pay, you need your Google Merchant ID from the [Google Pay & Wallet Console](https://pay.google.com/business/console).

<figure><img src="../.gitbook/assets/hierarchical-resources-page.png" alt="Hierarchical Resources page with Apple Pay and Google Pay tabs and the Add new resource button"><figcaption><p>Settings → Hierarchical Resources</p></figcaption></figure>

## Apple Pay payment processing certificate

### 1. Download a certificate signing request

1. Click **Add new resource**, select **Apple Pay** and click **Continue**.

<figure><img src="../.gitbook/assets/hierarchical-resources-apple-choose-wallet.png" alt="Add New Resource dialog with Apple Pay selected"><figcaption></figcaption></figure>

2. Click **Download File** to save the CSR as `apple_pay.csr`. Hyperswitch creates the matching private key at the same time.

<figure><img src="../.gitbook/assets/hierarchical-resources-apple-download-csr.png" alt="Step 1 of 2, Download File button for the certificate signing request"><figcaption></figcaption></figure>

3. Click **Continue** to move to the upload step.

### 2. Create the certificate in Apple Developer

1. Log in to your [Apple Developer account](https://developer.apple.com/account/resources/certificates/list), go to **Identifiers** and select your Merchant ID.
2. Under **Apple Pay Payment Processing Certificate**, click **Create Certificate**.
3. Upload the `apple_pay.csr` file from the previous step.
4. Download the certificate (`apple_pay.cer`) and activate it.

{% hint style="info" %}
Use the CSR downloaded from Hyperswitch. A certificate created from a CSR made anywhere else does not match the key Hyperswitch holds and is rejected on upload.
{% endhint %}

### 3. Upload the certificate

1. In the **Step 2 of 2** dialog, click **Choose File** and select `apple_pay.cer`.

<figure><img src="../.gitbook/assets/hierarchical-resources-apple-upload-certificate.png" alt="Step 2 of 2, Choose File button for the signed certificate"><figcaption></figcaption></figure>

2. Click **Submit**.

<figure><img src="../.gitbook/assets/hierarchical-resources-apple-file-selected.png" alt="Certificate file selected and ready to submit"><figcaption></figcaption></figure>

The certificate now appears in the **Apple Pay** tab with its Apple Merchant Identifier.

<figure><img src="../.gitbook/assets/hierarchical-resources-apple-certificate-uploaded.png" alt="Apple Pay tab listing the uploaded certificate"><figcaption></figcaption></figure>

### 4. Link the certificate

1. In the **Apple Pay** tab, click **Link** on the certificate.

<figure><img src="../.gitbook/assets/hierarchical-resources-apple-link.png" alt="Link Apple Pay certificate dialog with Merchant and Profile options"><figcaption></figcaption></figure>

2. Choose **Merchant** to use the certificate for every profile that has no certificate of its own, or **Profile** to use it for one profile only. For a profile, pick it from the list; the dialog shows the certificate currently linked to it.

<figure><img src="../.gitbook/assets/hierarchical-resources-apple-link-profile.png" alt="Profile selected in the link dialog"><figcaption></figcaption></figure>

3. Click **Link**.

<figure><img src="../.gitbook/assets/hierarchical-resources-apple-linked.png" alt="Certificate linked to profile"><figcaption></figcaption></figure>

When Hyperswitch decrypts an Apple Pay token, it uses the certificate linked to the profile, or the merchant's certificate if the profile has none. A linked certificate replaces the payment processing certificate and key you would otherwise enter on the connector.

Apple payment processing certificates expire after about 25 months. Repeat these steps with a new CSR before yours expires, then link the new certificate.

## Google Pay DIRECT key

### 1. Generate a key

1. Click **Add new resource**, select **Google Pay** and click **Continue**.

<figure><img src="../.gitbook/assets/hierarchical-resources-google-choose-wallet.png" alt="Add New Resource dialog with Google Pay selected"><figcaption></figcaption></figure>

2. Enter your **Google Merchant ID** and click **Generate Key**. For testing without a registered Google merchant, use Google's test merchant ID `12345678901234567890`.

<figure><img src="../.gitbook/assets/hierarchical-resources-google-merchant-id.png" alt="Google Merchant ID field and Generate Key button"><figcaption></figcaption></figure>

3. Click **Download Public Key** and keep the file for the next step, then click **Done**.

<figure><img src="../.gitbook/assets/hierarchical-resources-google-key-generated.png" alt="Google Pay key generated with the Download Public Key button"><figcaption></figcaption></figure>

The key appears in the **Google Pay** tab.

<figure><img src="../.gitbook/assets/hierarchical-resources-google-key-list.png" alt="Google Pay tab listing the generated key"><figcaption></figcaption></figure>

### 2. Use the public key in your Google Pay integration

Set DIRECT tokenization with the public key in your Google Pay request:

```js
tokenizationSpecification: {
  type: 'DIRECT',
  parameters: {
    protocolVersion: 'ECv2',
    publicKey: '<public key from Hyperswitch>'
  }
}
```

For production, add the same public key in the Google Pay & Wallet Console under **Google Pay API → Direct integration**. The Google Merchant ID you entered in Hyperswitch must be the one your integration uses; tokens issued for a different merchant are rejected.

### 3. Link the key

1. In the **Google Pay** tab, click **Link** on the key.

<figure><img src="../.gitbook/assets/hierarchical-resources-google-link.png" alt="Link Google Pay key dialog with Merchant and Profile options"><figcaption></figcaption></figure>

2. Choose **Merchant** or **Profile**. For a profile, pick it from the list.

<figure><img src="../.gitbook/assets/hierarchical-resources-google-link-profile.png" alt="Profile selected in the Google Pay link dialog"><figcaption></figcaption></figure>

3. Click **Link**.

<figure><img src="../.gitbook/assets/hierarchical-resources-google-linked.png" alt="Google Pay key linked to profile"><figcaption></figcaption></figure>

A profile uses its own linked key. If it has none, it uses the key linked to the merchant. Google Pay keys can be linked to a merchant or a profile, not to a connector.

## Things to know

* **Resources belong to your organization.** Apple Pay certificates can be linked by any merchant in the organization. Google Pay keys can only be linked by the merchant that generated them.
* **Linking again replaces the previous link** for that merchant or profile.
* **Private keys are never shown.** If you need the same key outside Hyperswitch, use the manual setup on the Apple Pay or Google Pay decryption pages instead.

## Next steps

To decrypt and vault wallet tokens with these keys and then pay with them, see [Vault Apple Pay and Google Pay Tokens](vault-apple-pay-and-google-pay-tokens.md).
