# Gift Cards - Authentication

To work with most of our APIs you first need to register an account and obtain a JWT access token which is required to invoke protected endpoints via your account. 

When using a protected endpoint, in order to authenticate your request, you must provide the access token in the `Authorization` header of the request as a Bearer credential. For example:

```
Authorization: Bearer <access_token>
```
<br> 

We support account registration and login via email/password, LNAuth, and Auth47.

When registering an account (and logging in each time) you will be provided with both an access token and refresh token. Access tokens last for 1 hour, whereas refresh tokens last for 21 days. You can use your refresh token to generate both a new access token and refresh token.

APIs for signing up, logging in, logging out, generating new access and refresh tokens, and resetting your password are detailed [here](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/v2/docs/swagger.json#/Auth).

In addition to the standard user access and refresh tokens, you can also create long-lived static access tokens for server-to-server or automated access to our API (most commonly used for MCP integrations). These static access tokens are managed via the following endpoints:
- [list access tokens](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/v2/docs/swagger.json#/Users/list_access_tokens)
- [create an access token](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/v2/docs/swagger.json#/Users/create_access_token)
- [delete an access token](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/v2/docs/swagger.json#/Users/revoke_access_token)

Alternatively, you can perform all of these functions via our [sandbox web app](https://app.dev.thebitcoincompany.com) or [production web app](https://app.thebitcoincompany.com).

<br>

## Anonymous Accounts (ie, accounts without email/password authentication)

### Anonymous Account Purchasing (with Automatic Account Creation)

If you want to purchase via an anonymous account without initially setting up the account, then this can be done on the fly using our [anon purchase endpoint](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/Purchase/anonPurchaseRoutes). Using this endpoint will automatically set up an anonymous account on first use (and will reuse existing anonymous accounts set up via this endpoint on future uses). This endpoint ignores token headers and simply uses the delivery email as the key account identifier (this means no access token is required). 

When using this anon purchase endpoint, a referral code can be optionally set on first use (by including it as a URL parameter - eg, `/giftcards/purchase/anon/bitcoin?referralCode=code`). Note that the referral code will never update in subsequent uses of the same delivery email (ie, you can only set one referral code per delivery email and this cannot be reset).

Anonymous accounts set up via this anon purchase endpoint are distinctly separate from accounts set up via other account creation methods (eg, via the [/auth/sign-up-anon](https://github.com/The-Bitcoin-Company/api-docs/wiki/gift-cards-%E2%80%90-authentication/#sign-up-anonymous-user) or [/auth/sign-up](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/Authentication/createUser) or [/auth/register](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/v2/docs/swagger.json#/Auth/register_giftcard_user) endpoints).

Please be mindful that when using this anon purchase endpoint, the product (eg, claim code or claim link) will be delivered by email.

**Note that there is an [alternative method to creating an anonymous account](https://github.com/The-Bitcoin-Company/api-docs/wiki/gift-cards-%E2%80%90-authentication/#sign-up-anonymous-user) detailed below.**

<br>

You call this anon purchase endpoint as follows:

```
POST {{host}}/giftcards/purchase/anon/bitcoin?referralCode=code
Content-Type: application/json
Accept: application/json

{
  "productId":"GiftCard_49d2dc07acd9",
  "cardValue":10,
  "quantity":1,
  "giftPersonalization": {
    "email": "test@mogl.com",
    "to": "Alice",
    "from": "Bob"
  }
}
```

<br>

### Sign Up Anonymous User
An anonymous user can also be created by calling the `/auth/sign-up-anon` endpoint. This endpoint does not require an access token nor any data to be provided in the request body. However, when first calling this endpoint, you can optionally include a referralCode as a URL parameter (eg, `/auth/sign-up-anon?referralCode=code`).

The server response will contain a recovery token, in addition to access and refresh tokens. The recovery token can be used to [sign in to the account](https://github.com/The-Bitcoin-Company/api-docs/wiki/gift-cards-%E2%80%90-authentication/#login-anonymous-user). The access token can be used to access our range of account-based gift card endpoints, eg, [purchasing gift cards](https://github.com/The-Bitcoin-Company/api-docs/wiki/gift-cards#gift-card-purchasing-endpoints), [withdrawing rewards](https://github.com/The-Bitcoin-Company/api-docs/wiki/gift-cards#rewards-withdrawal-endpoints), and [account management](https://github.com/The-Bitcoin-Company/api-docs/wiki/gift-cards-%E2%80%90-account-management). Additionally, you can optionally [upgrade an anonymous user account](https://github.com/The-Bitcoin-Company/api-docs/wiki/gift-cards-%E2%80%90-authentication/#upgrade-anonymous-user) to have an email/password authentication method.

**Note that there is an [alternative method to creating an anonymous account](https://github.com/The-Bitcoin-Company/api-docs/wiki/gift-cards-%E2%80%90-authentication/#anonymous-account-purchasing-with-automatic-account-creation) detailed above.**

<br>

Request: `GET <server-url>/auth/sign-up-anon` or `GET <server-url>/auth/sign-up-anon?referralCode=code`

needsToken: false

#### Parameters
None

#### Response

- accessToken: String
- refreshToken: String
- recoveryToken: String
- user: User

User:

- id: Number - user's id
- username: String
- emailConfirmed: Boolean
- completedOnboarding: Boolean
- balance: Number - In satoshis
- pendingBalance: Number - In satoshis

**Example**

```json
{
  "accessToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiI2MWNkMGY3MWU2N2RiNzZlNjU0YTYxMGUiLCJzY29wZSI6IlVTRVJfUkVBRF9XUklURV9BTEwiLCJ1c2VybmFtZSI6IiJ9.rOzkj9GRxEZbLwFR0cRgUa_Cu3rp2b3BqGHYtf5sGbw0rCo7MdC-5hJwZYnAP8ATVrAaiiTbhsHap3127t-16Q",
  "refreshToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiI2MWNkMGY3MWU2N2RiNzZlNjU0YTYxMGUiLCJzY29wZSI6IlVTRVJfUkVBRF9XUklURV9BTEwiLCJ1c2VybmFtZSI6IiJ9.rOzkj9GRxEZbLwFR0cRgUa_Cu3rp2b3BqGHYtf5sGbw0rCo7MdC-5hJwZYnAP8ATVrAaiiTbhsHap3127t-16Q",
  "recoveryToken": "TBCunufna824IIU83BFppok",
  "user": {
    "id": 1,
    "username": "anon_314134",
    "emailConfirmed": false,
    "completedOnboarding": false,
    "balance": 0,
    "pendingBalance": 0
  }
}
```

#### Potential Errors
None

<br>

### Login Anonymous User

Request: `POST <server-url>/auth/login-anon`

needsToken: false

#### Parameters

- recoveryToken: String

#### Response

- accessToken: String
- refreshToken: String
- user: User

User:

- id: Number - user's id
- username: String
- emailConfirmed: Boolean
- completedOnboarding: Boolean
- balance: Number - In satoshis
- pendingBalance: Number - In satoshis

**Example**

```json
{
  "accessToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiI2MWNkMGY3MWU2N2RiNzZlNjU0YTYxMGUiLCJzY29wZSI6IlVTRVJfUkVBRF9XUklURV9BTEwiLCJ1c2VybmFtZSI6IiJ9.rOzkj9GRxEZbLwFR0cRgUa_Cu3rp2b3BqGHYtf5sGbw0rCo7MdC-5hJwZYnAP8ATVrAaiiTbhsHap3127t-16Q",
  "refreshToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiI2MWNkMGY3MWU2N2RiNzZlNjU0YTYxMGUiLCJzY29wZSI6IlVTRVJfUkVBRF9XUklURV9BTEwiLCJ1c2VybmFtZSI6IiJ9.rOzkj9GRxEZbLwFR0cRgUa_Cu3rp2b3BqGHYtf5sGbw0rCo7MdC-5hJwZYnAP8ATVrAaiiTbhsHap3127t-16Q",
  "user": {
    "id": 1,
    "username": "anon_314134",
    "emailConfirmed": false,
    "completedOnboarding": false,
    "balance": 21000,
    "pendingBalance": 0
  }
}
```

#### Potential Errors

- Could not parse json to a LoginAnonUserRequest
- No user found with given recovery token

<br>

### Upgrade Anonymous User
An existing anonymous user can be upgraded to a full user by providing some additional information. This is done by calling the `/users/upgrade-anon` endpoint. This endpoint requires an email and password to be provided in the request and the anonymous user token to be provided in the `Authorization` header.

Request: `POST <server-url>/users/upgrade-anon`

needsToken: true

#### Parameters

- email: String
- password: String

#### Response

- id: Number - user's id
- username: String
- emailConfirmed: Boolean
- completedOnboarding: Boolean
- referralCode: String
- balance: Number - In satoshis
- pendingBalance: Number - In satoshis

**Example**

```json
{
  "id": 1,
  "username": "anon_314134",
  "emailConfirmed": false,
  "completedOnboarding": false,
  "referralCode": "AX4282",
  "balance": 0,
  "pendingBalance": 0
}
```

#### Potential Errors

- Could not parse json to a UpgradeAnonUserRequest
- User is not an anon user
- Invalid auth token
- Missing auth token