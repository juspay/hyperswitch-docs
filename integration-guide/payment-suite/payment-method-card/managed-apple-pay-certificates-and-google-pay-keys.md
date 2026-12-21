---
description: >-
  Generate and link Apple Pay payment processing certificates and Google Pay
  DIRECT keys from the Hyperswitch Control Center, without handling private keys
icon: key
---

# Managed Apple Pay Certificates and Google Pay Keys

In this flow Hyperswitch creates and keeps the private key used to decrypt Apple Pay and Google Pay tokens. You never generate or upload a private key yourself; you only handle the public part, a certificate signing request (CSR) for Apple Pay or a public key for Google Pay.

#### **Mechanism:**

1. Hyperswitch generates a key pair for you from **Settings → Hierarchical Resources** in the Hyperswitch dashboard.
2. The private key stays inside Hyperswitch, stored encrypted. You download only the CSR (Apple Pay) or the public key (Google Pay).
3. You link the certificate or key to your merchant account or to a business profile, and Hyperswitch uses it to decrypt the wallet tokens.

### **Configuration :**

#### **Prerequisites**

Before beginning, below prerequisites need to be fulfilled. _Please feel free to reach out to Hyperswitch support if you are stuck at any stage._

1. Access to **Settings → Hierarchical Resources** in the [Hyperswitch dashboard](https://app.hyperswitch.io/). Creating and linking resources needs connector write access; viewing them needs connector read access.
2. For Apple Pay, an [Apple Developer account](https://developer.apple.com/account/resources/certificates/list) with a Merchant ID. See [Creating an Apple MerchantID](https://docs.hyperswitch.io/integrations/wallets/apple-pay/in-app-and-web-transactions-processed-using-hyperswitch-decryption) if you don't have one yet.
3. For Google Pay, your Google Merchant ID from the [Google Pay & Wallet Console](https://pay.google.com/business/console).

<figure><img src="../../../.gitbook/assets/hierarchical-resources-page.png" alt="Hierarchical Resources page with Apple Pay and Google Pay tabs and the Add new resource button"><figcaption><p>Settings → Hierarchical Resources</p></figcaption></figure>

**Note:** Select the business profile you want to work with in the profile selector at the top of the page before you start.

### **Apple Pay**

#### **Downloading the Certificate Signing Request**

You can download the CSR from Hyperswitch by following the steps mentioned below -

* Login to [Hyperswitch dashboard](https://app.hyperswitch.io/) and go to **Settings → Hierarchical Resources**
* Click on **Add new resource**, select **Apple Pay** and click on Continue

<figure><img src="../../../.gitbook/assets/hierarchical-resources-apple-choose-wallet.png" alt="Add New Resource dialog with Apple Pay selected"><figcaption></figcaption></figure>

* Click on **Download File**. A **.csr** file will be downloaded _(it will be named **apple\_pay.csr**)_. Hyperswitch creates the matching private key at the same time

<figure><img src="../../../.gitbook/assets/hierarchical-resources-apple-download-csr.png" alt="Step 1 of 2, Download File button for the certificate signing request"><figcaption></figcaption></figure>

* Click on Continue to move to the upload step. Keep this window open

#### **Creating Apple Pay Payment Processing Certificate**

You can create the Apple Pay Payment Processing Certificate by following the steps mentioned below -

* Log in to your [Apple Developer account](https://developer.apple.com/account/resources/certificates/list), go to Identifiers and select the Merchant ID you created previously
* Under the **Apple Pay Payment Processing Certificate** section _(make sure you are not in the Apple Pay Merchant Identity Certificate section)_, click on Create Certificate
* Upload the **apple\_pay.csr** file you downloaded from Hyperswitch and click on Continue
* You will get a **.cer** file on clicking on Download _(it will probably be named **apple\_pay.cer**)_. Activate the certificate

{% hint style="info" %}
Use the CSR downloaded from Hyperswitch. A certificate created from a CSR made anywhere else does not match the key Hyperswitch holds and is rejected on upload.
{% endhint %}

#### **Uploading the Certificate on Hyperswitch**

You can upload the certificate by following the steps mentioned below -

* In the **Step 2 of 2** window, click on **Choose File** and select the **apple\_pay.cer** file

<figure><img src="../../../.gitbook/assets/hierarchical-resources-apple-upload-certificate.png" alt="Step 2 of 2, Choose File button for the signed certificate"><figcaption></figcaption></figure>

* Click on Submit

<figure><img src="../../../.gitbook/assets/hierarchical-resources-apple-file-selected.png" alt="Certificate file selected and ready to submit"><figcaption></figcaption></figure>

* The certificate now appears in the **Apple Pay** tab along with your Apple Merchant Identifier

<figure><img src="../../../.gitbook/assets/hierarchical-resources-apple-certificate-uploaded.png" alt="Apple Pay tab listing the uploaded certificate"><figcaption></figcaption></figure>

#### **Linking the Certificate**

You can link the certificate to your merchant account or a profile by following the steps mentioned below -

* In the **Apple Pay** tab, click on **Link** next to the certificate

<figure><img src="../../../.gitbook/assets/hierarchical-resources-apple-link.png" alt="Link Apple Pay certificate dialog with Merchant and Profile options"><figcaption></figcaption></figure>

* Select **Merchant** to use the certificate for every profile that has no certificate of its own, or **Profile** to use it for one profile only. For a profile, pick it from the list; the window shows the certificate currently linked to it

<figure><img src="../../../.gitbook/assets/hierarchical-resources-apple-link-profile.png" alt="Profile selected in the link dialog"><figcaption></figcaption></figure>

* Click on Link

<figure><img src="../../../.gitbook/assets/hierarchical-resources-apple-linked.png" alt="Certificate linked to profile"><figcaption></figcaption></figure>

**Note:** Hyperswitch uses the certificate linked to the profile. If the profile has none, it uses the certificate linked to the merchant.

**Note:** Apple Pay Payment Processing Certificates expire after about 25 months. Repeat these steps with a new CSR before yours expires and link the new certificate.

### **Google Pay**

#### **Generating a Google Pay Key**

You can generate a Google Pay DIRECT key by following the steps mentioned below -

* Login to [Hyperswitch dashboard](https://app.hyperswitch.io/) and go to **Settings → Hierarchical Resources**
* Click on **Add new resource**, select **Google Pay** and click on Continue

<figure><img src="../../../.gitbook/assets/hierarchical-resources-google-choose-wallet.png" alt="Add New Resource dialog with Google Pay selected"><figcaption></figcaption></figure>

* Enter your **Google Merchant ID** and click on **Generate Key**. For testing without a registered Google merchant, use Google's test merchant ID `12345678901234567890`

<figure><img src="../../../.gitbook/assets/hierarchical-resources-google-merchant-id.png" alt="Google Merchant ID field and Generate Key button"><figcaption></figcaption></figure>

* Click on **Download Public Key** and keep the file for the next step, then click on Done

<figure><img src="../../../.gitbook/assets/hierarchical-resources-google-key-generated.png" alt="Google Pay key generated with the Download Public Key button"><figcaption></figcaption></figure>

* The key now appears in the **Google Pay** tab

<figure><img src="../../../.gitbook/assets/hierarchical-resources-google-key-list.png" alt="Google Pay tab listing the generated key"><figcaption></figcaption></figure>

#### **Using the Public Key in your Google Pay Integration**

You can use the public key in your Google Pay integration by following the steps mentioned below -

* In your Google Pay request, set the tokenization type to `DIRECT` and pass the public key you downloaded from Hyperswitch

```js
tokenizationSpecification: {
  type: 'DIRECT',
  parameters: {
    protocolVersion: 'ECv2',
    publicKey: '<public key from Hyperswitch>'
  }
}
```

* For production, log in to the [Google Pay & Wallet Console](https://pay.google.com/business/console), go to **Google Pay API → Direct integration** and add the same public key

**Note:** The Google Merchant ID you entered in Hyperswitch must be the one your Google Pay integration uses. Tokens issued for a different merchant are rejected.

#### **Linking the Key**

You can link the key to your merchant account or a profile by following the steps mentioned below -

* In the **Google Pay** tab, click on **Link** next to the key

<figure><img src="../../../.gitbook/assets/hierarchical-resources-google-link.png" alt="Link Google Pay key dialog with Merchant and Profile options"><figcaption></figcaption></figure>

* Select **Merchant** or **Profile**. For a profile, pick it from the list

<figure><img src="../../../.gitbook/assets/hierarchical-resources-google-link-profile.png" alt="Profile selected in the Google Pay link dialog"><figcaption></figcaption></figure>

* Click on Link

<figure><img src="../../../.gitbook/assets/hierarchical-resources-google-linked.png" alt="Google Pay key linked to profile"><figcaption></figcaption></figure>

**Note:** Hyperswitch uses the key linked to the profile. If the profile has none, it uses the key linked to the merchant.

### **Things to Know**

* Certificates and keys belong to your organization. Apple Pay certificates can be linked by any merchant in the organization; Google Pay keys can only be linked by the merchant that generated them.
* Linking again replaces the previous link for that merchant or profile.
* Private keys are never shown. If you need the same key outside Hyperswitch, use the manual setup on the [Apple Pay](https://docs.hyperswitch.io/integrations/wallets/apple-pay/in-app-and-web-transactions-processed-using-hyperswitch-decryption) or [Google Pay](https://docs.hyperswitch.io/integrations/wallets/google-pay/in-app-and-web-transactions-processed-using-hyperswitch-decryption) decryption pages instead.

### **Next Steps**

To decrypt and vault Apple Pay and Google Pay tokens with these keys and then pay with them, see [Vault Apple Pay and Google Pay Tokens](vault-apple-pay-and-google-pay-tokens.md).
