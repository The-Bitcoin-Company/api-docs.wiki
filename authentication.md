# Authentication

To work with our API you first need to register an account and obtain an access token which is required to invoke protected endpoints via your account. 

_**Note:** When registering an account (and logging in each time) you will be provided with both an access token and refresh token. Access tokens last for 1 hour, whereas refresh tokens last for 21 days. You can use your refresh token to generate both a new access token and refresh token._

APIs for signing up (with email/password authentication), logging in, resetting password, and generating new access and refresh tokens are detailed [here](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https%3A%2F%2Fapi.dev.thebitcoincompany.com%2Fopenapi%2Fapi-docs%2Fswagger.json#/Authentication).

## Different means to create an account (ie, not using email/password authentication)

### Sign Up Anonymous User
An anonymous user can be created by calling the `/auth/sign-up-anon` endpoint. This endpoint does not require any data to be provided in the request body. The response will contain a recovery token in addition to the access and refresh tokens. The recovery token can be used to sign in to the account later on.

Request: `GET <server-url>/auth/sign-up-anon`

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
- referralCode: String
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
    "referralCode": "AX4282",
    "balance": 0,
    "pendingBalance": 0
  }
}
```

#### Potential Errors
None

### Upgrade Anonymous User
An existing anonymous user can be upgraded to a full user by providing some additional information. This is done by calling the `/users upgrade-anon` endpoint. This endpoint requires an email and password to be provided in the request and the anon user token to be provided in the `Authorization` header.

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

---

## Login to different account types

### Login Anon User

Path: POST `/auth/login-anon`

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