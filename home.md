# The Bitcoin Company Integration Wiki

TBC offers two services which you can integrate into your platform - each has its own set of documentation:
1. [Buying gift cards and prepaid debit cards](https://github.com/The-Bitcoin-Company/api-docs/wiki/gift-cards)
2. [Sending international remittances](https://github.com/The-Bitcoin-Company/api-docs/wiki/remittance)

<br>

## General API Design

To work with our APIs, you first need to register a user account and obtain access credentials which can be used to invoke protected endpoints. More specifically, for our [gift card endpoints](https://github.com/The-Bitcoin-Company/api-docs/wiki/gift-cards#api-integration), you will use a JWT access token to send requests via your user account. On the other hand, for our [remittance endpoints](https://github.com/The-Bitcoin-Company/api-docs/wiki/remittance#remittance-api-documentation), you will primarily use an organization-based API Key and API Secret which we provide to you. 

Once you have your access credentials, you can start exploring our API endpoints and making requests. Our documentation provides detailed explanations of each endpoint, including the required parameters, response formats, potential errors, and example responses.

We have designed our API to be developer-friendly, providing clear and concise responses in JSON format. Error handling is also well-defined, allowing you to handle any issues that may arise during API interactions.

Please note that we enforce rate limiting on certain endpoints to ensure fair usage of our API. If you have any questions or need assistance while integrating our API, our support team is here to help - please reach out to us with any inquiries or feedback you may have.

<br>

### API Server URLs

We have two environments for our APIs, a sandbox and a production environment. The sandbox environment can be used for testing your integration and exploring the API. Some features might not be fully available in the sandbox, but we try to keep it as close as possible to the production behavior.

**The sandbox environment (using Mutinynet Signet) is available at:**

```
https://api.dev.thebitcoincompany.com
```

**The production environment (using Mainnet and real money) is available at:**

```
https://api.thebitcoincompany.com
```

<br>

### API Responses

All API responses are returned in a response container that either returns the requested data or a JSON encoded error. Error responses are returned with an appropriate HTTP error status code (eg, 401), which is also part of the JSON response. The response container looks like the following:

**Successful Response (200 OK)**
```json
{
  "statusCode": 200,
  "result": {
    "some": "value"
  },
  "error": null
}
```

**Error Response (400 Bad Request)**
```json
{
  "statusCode": 400,
  "result": null,
  "error": "Some error message"
}
```
