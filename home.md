# TBC Integration Documentation

TBC provides 2 main ways to integrate. If you would like to embed our UI in your own application, check out the [Embed docs](embed). If you would like to utilize our API, continue to the API docs below.

## TBC API Documentation

Welcome to The Bitcoin Company API documentation! Here you will find all the information you need to integrate our API 
into your application and leverage our services. Our API provides a comprehensive set of endpoints that allow you to buy 
gift-cards and prepaid-cards or register your fiat bank account for card linked offers use our affiliate partner links 
to earn Sats back on your purchases and travel expenses.

To work with our API you first need to register an account and obtain an access token which can be used to invoke 
protected endpoints via your account. Once you have your API key, you can start exploring our API endpoints and making 
requests. Our documentation provides detailed explanations of each endpoint, including the required parameters, response 
formats, and examples.

We have designed our API to be developer-friendly, providing clear and concise responses in JSON format. Error handling 
is also well-defined, allowing you to handle any issues that may arise during API interactions. Please note that we 
enforce rate limiting on certain endpoints to ensure fair usage of our API. If you have any questions or need assistance 
while integrating our API, our support team is here to help. Feel free to reach out to us with any inquiries or feedback 
you may have.

### General API design

#### Responses

All API responses are returned in a response container that either returns the requested data or a json encoded error in 
case of such. Error responses are return with an appropriate HTTP error status code (eg.: 401) which is also part of the 
json resonse. The response container looks like the following.

**Successful response (200 OK)**
```json
{
  "statusCode": 200,
  "result": {
    "some": "value"
  },
  "error": null
}
```

**Error response (400 Bad Request)**
```json
{
  "statusCode": 400,
  "result": null,
  "error": "Some error message"
}
```

#### Server Urls

We have two environments for our API, a sandbox and a production environment. The sandbox environment can be used for 
testing your integration and exploring the API. Some features might not be fully available in the sandbox but we try to 
keep it as close as possible to the production behaviour. The sandbox environment is available at:

```
https://api.dev.thebitcoincompany.com
```

The production environment is using `real money` and is available at:

```
https://api.thebitcoincompany.com
```

#### Authenticated requests

Some API endpoints require authentication. In order to authenticate a request, you need to provide an access token in 
the `Authorization` header of the request as a Bearer credential.

```
Authorization: Bearer <access_token>
```

In addition to the access token there exists a refresh token which can be used to obtain a new access token. When using
the refresh token, the `Authorization` header should contain the refresh token as a Bearer credential.

```
Authorization: Bearer <refresh_token>
```

### API endpoints by category
- [Authentication](https://github.com/The-Bitcoin-Company/api-docs/wiki/authentication)
- [Account](https://github.com/The-Bitcoin-Company/api-docs/wiki/account)
- [Gift Cards](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https%3A%2F%2Fapi.dev.thebitcoincompany.com%2Fopenapi%2Fapi-docs%2Fswagger.json#/Purchase)
- [Withdrawals](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https%3A%2F%2Fapi.dev.thebitcoincompany.com%2Fopenapi%2Fapi-docs%2Fswagger.json#/Withdrawal)
