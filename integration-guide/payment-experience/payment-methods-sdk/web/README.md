---
description: Integrate card vaulting with your web application
icon: globe-pointer
---

# Web

The Juspay Hyperswitch Card Form SDK collects card details in your web application and tokenizes them into the vault configured on your Hyperswitch profile. Each field is rendered inside a Hyperswitch-hosted iframe, so card data never reaches your application or your server. Your server uses the returned payment method token to execute payments through the REST API.

* [Card Form SDK - React with REST API Integration](card-form-sdk-react-with-rest-api-integration.md): server setup, card collection with the React bindings, results and error handling.
* [Card Form SDK - JS with REST API Integration](card-form-sdk-js-with-rest-api-integration.md): the same integration for any web application, without React.
* [Customization](customization.md): field and card details events.
