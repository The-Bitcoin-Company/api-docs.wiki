# Authentication

## Register a new account and obtain an access token

### Request

To work with our API you first need to register an account and obtain an access token which is required to invoke protected endpoints via your account. 

_**Note:** When registering an account (and logging in each time) you will be provided with both an access token and refresh token. Access tokens last for 1 hour, whereas refresh tokens last for 21 days. You can use your refresh token to generate a new access token ([detailed here](https://github.com/The-Bitcoin-Company/api-docs/wiki/authentication#refresh-access-token))._

There are different means to create an account available which we'll cover in 
later in this document. The following example shows how to register a new account using the `/auth/sign-up` endpoint.
To register a new account, you need to send a `POST` request to the `/auth/sign-up` endpoint with the following 
parameters.

POST `<server-url>/auth/sign-up`
```json
{
  "email": "test@example.com",
  "password": "password"
}
```

### Response

```json
{
  "statusCode": 200,
  "result": {
    "accessToken": "<access-token>",
    "refreshToken": "<refresh-token>",
    "user": {
      "id": 1,
      "email": "test@example.com",
      "emailConfirmed": false,
      "completedOnboarding": false,
      "referralCode": "AXIH32",
      "balance": 0,
      "pendingBalance": 0
    }
  },
  "error": null
}
```

## Example code

```typescript
const requestBody = {
  email: 'test@example.com',
  password: 'password'
};

const response = await fetch('https://api.dev.thebitcoincompany.com/auth/sign-up', {
  method: 'POST',
  body: JSON.stringify(requestBody),
  headers: {
      'Content-Type': 'application/json'
  }
});

const accessToken = response.result.accessToken;
```

---

## Different means to create an account
All response examples are in json and the response container as described in [home](home) is not included.

### Sign up with email/username and password

To create an account, you can use the `/auth/sign-up` endpoint. This endpoint requires an email and password to be 
provided in the request body. The email address must be unique and not already registered with another account. The 
password must be at least 8 characters long.

Request: `POST <server-url>/auth/sign-up`

needsToken: false

For testing purposes, if the email
is `264xJot77g3URj6i4bGmpdU5kvDDCA6DDneQUwyLbCek4ykE1Aq9Tdx6bsnsAzMfeLktYSaTMDMhgeXVbLABd4hS+<alias-here>@thebitcoincompany.com`
, where `<alias-here>` can be any string, then the email confirmation flow will be skipped.

#### Parameters

- email: String
- password: String
- referralCode: String - Not required

#### Response

- accessToken: String
- refreshToken: String
- user: User

User:

- id: Number - user's id
- email: String
- username: String - Not set until user sets it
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
  "user": {
    "id": 1,
    "email": "carman@thebitcoincompany.com",
    "emailConfirmed": false,
    "completedOnboarding": false,
    "referralCode": "AXIH32",
    "balance": 0,
    "pendingBalance": 0
  }
}
```

#### Potential Errors

- Could not parse json to a CreateUserRequest
- Password must be at least 8 characters
- User already exists with email $email


### Sign Up Anonymous User
An anonymous user can be created by calling the `/auth/sign-up-anon` endpoint. This endpoint does not require any data 
to be provided in the request body. The response will contain a recovery token in addition to the access and refresh 
tokens. The recovery token can be used to sing in to the account later on.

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
An existing anonymous user can be upgraded to a full user by providing some additional information. This is done by 
calling the `/users/upgrade-anon` endpoint. This endpoint requires an email and password to be provided in the request
and the anon user token to be provided in the `Authorization` header.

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

### Login standard User

Request: `POST <server-url>/auth/login`

needsToken: false

#### Parameters

- email: String
- password: String

#### Response

- accessToken: String
- refreshToken: String
- user: User

User:

- id: Number - user's id
- email: String
- username: String - Not set until user sets it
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
    "email": "carman@thebitcoincompany.com",
    "username": "benthecarman",
    "emailConfirmed": false,
    "completedOnboarding": false,
    "balance": 21000,
    "pendingBalance": 0
  }
}
```

#### Potential Errors

- Could not parse json to a LoginUserRequest
- No user found with email $email
- Incorrect password
- 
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

## Refresh access token
Can be used to obtain a new access token using a refresh token. The refresh token is provided in the `Authorization` 
header as a Bearer credential. Do not confuse this with the access token which is provided in the response of this.
The refresh token is obtained when creating an account or logging in.

### Refresh Token

Path: GET `/auth/refresh-token`

needsToken: true

#### Parameters

None

#### Response

- accessToken: String
- refreshToken: String

**Example**

```json
{
  "accessToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiI2MWNkMGY3MWU2N2RiNzZlNjU0YTYxMGUiLCJzY29wZSI6IlVTRVJfUkVBRF9XUklURV9BTEwiLCJ1c2VybmFtZSI6IiJ9.rOzkj9GRxEZbLwFR0cRgUa_Cu3rp2b3BqGHYtf5sGbw0rCo7MdC-5hJwZYnAP8ATVrAaiiTbhsHap3127t-16Q",
  "refreshToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiI2MWNkMGY3MWU2N2RiNzZlNjU0YTYxMGUiLCJzY29wZSI6IlVTRVJfUkVBRF9XUklURV9BTEwiLCJ1c2VybmFtZSI6IiJ9.rOzkj9GRxEZbLwFR0cRgUa_Cu3rp2b3BqGHYtf5sGbw0rCo7MdC-5hJwZYnAP8ATVrAaiiTbhsHap3127t-16Q"
}
```

#### Potential Errors

- Missing token
- Invalid token
- No user associated with token
