# BeansBooks API 

Crowdsource your data entry, remove errors, reduce overhead and create real time analytics by connecting your e-commerce, point of sale and payroll systems to BeansBooks. BeansBooks extensive API enables automatic creation of customers, vendors, sales orders, purchase orders, invoices and more. 

***

## Setting up the API

All instances of BeansBooks are already setup to use the API—you simply need to generate an API key to get started. To do so, click the Setup tab at the top of your BeansBooks company, followed by Users. On that page you will find a button labeled Generate API Key. Once a key is generated, it is revealed only once—make sure you save it. If you lose your key, or you are unsure of the security of your key, you can simply generate a new one from this same page.

Above the API Key, you will find a URL to your API end-point. Make a note of this, as it is the base URL for all API requests to your instance of BeansBooks.

***

## Authenticating a Request

At a minimum, all requests require the following parameters to be attached:

1. auth_uid (required) - The unique ID assigned to your API Key's user account.
1. auth_key (required) - The key itself.
1. auth_expiration (required) - A unique identifier to validate your current API Key.

***

## Requests

All requests should contain a JSON-encoded data object in the POST body. In addition to the above parameters, you should include whatever is required for the specific action. As an example, performing a lookup on a customer invoice would have the following data sent to /api/Customer/Sale/Lookup:

```javascript
{
  auth_uid: 4,
  auth_key: "abcdefghijklmnopqrstuvwxyz0123456789",
  auth_expiration: 98765,
  id: 1005
}
```