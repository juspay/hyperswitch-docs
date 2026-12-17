---
description: A brief summary of PCI compliance for Hyperswitch Cloud users
icon: credit-card
metaLinks:
  alternates:
    - pci-compliance.md
---

# PCI Compliance

Payment Card Industry Data Security Standard (PCI DSS) compliance ensures that sensitive cardholder data is securely processed, stored, and transmitted.

Juspay Hyperswitch Cloud provides out-of-the-box PCI DSS Level 1 compliance—the highest level of certification—so you can handle payments securely without worrying about card storage or compliance complexities yourself.

## Key Features of PCI Compliance on Hyperswitch Cloud

**PCI DSS Level 1 Certification** Hyperswitch is validated as a **PCI DSS v4.0 Level 1 Service Provider**, the highest level of PCI certification for service providers. This ensures robust security controls for storing, processing, and transmitting cardholder data.

**Annual Audits** Hyperswitch undergoes an annual PCI DSS audit performed by an independent Qualified Security Assessor (QSA). In addition, quarterly vulnerability scans are conducted by a PCI-approved scanning vendor (ASV), as required by PCI DSS.

**Tokenization for Secure Card Handling** Hyperswitch tokenizes and stores customer card details in its cloud vault, reducing the need for merchants to store sensitive data.

## Enabling Raw Card Acceptance with Payment Processors

To process raw card data securely through Hyperswitch:

### Processor Configuration:

Many payment processors disable raw card acceptance by default. To enable it:

* Share Hyperswitch's PCI Attestation of Compliance (AOC) with your processor's support team.
* Request them to enable raw card processing for your merchant account.

### Stripe Integration Update:

* Stripe no longer allows raw card acceptance via its Merchant Dashboard.
* If required, share Hyperswitch's PCI DSS Attestation of Compliance (AOC) with Stripe support.

### Email template for enabling raw cards on Stripe

Contact [Stripe support](https://support.stripe.com/questions/enabling-access-to-raw-card-data-apis) with the text below. Replace the placeholders, attach Hyperswitch's AOC, and copy **support.global@juspay.io**.

```
Subject: Request to enable raw card data APIs

Hi Stripe team,

Please enable raw card data APIs on our Stripe account.

Stripe account ID: <acct_xxxxxxxxxxxx>
Business description: <one sentence about your business and the countries you operate in>

We use Juspay Hyperswitch, a PCI DSS v4.0 Level 1 Service Provider, to manage our payments. Hyperswitch collects and stores our customers' card details and sends them to Stripe on our behalf. Our own servers do not store, process, or transmit card data.

We have attached Hyperswitch's PCI DSS Attestation of Compliance (AOC). Please let us know if you need anything else.

Thanks,
<your name>
<your company>
```

{% hint style="info" %}
This template assumes that Hyperswitch Cloud handles all your card data. If your own servers also handle card data, edit the description to match your setup. Stripe may also ask for your own PCI document, such as an SAQ A that lists Hyperswitch as your third-party service provider in Part 2f.
{% endhint %}

### Accessing the PCI AOC Document:

* A redacted version of Hyperswitch's PCI DSS Attestation of Compliance (AOC) is available to Cloud users under NDA. It can be downloaded from the Compliance section in the Dashboard.
* Alternatively, email **support.global@juspay.io** for assistance.

## Why Choose Hyperswitch for PCI Compliance?

* Simplified compliance management with automatic tokenization and secure storage.
* Global security standards maintained across all integrations.
* Reduced complexity and liability for merchants in handling sensitive card data.
