# User account management

APIs that have to do with managing TBC users. All response examples are in json and the response container as described 
in [home](home) is not included.

## Verify Username Availability
Username are unique, this API allows you to check if a username is still available.

Request: `POST <server-url>/auth/username/verify`

needsToken: false

### Parameters

- username: String

### Response

- result: Boolean

#### Example

```json
true
```

### Potential Errors

None

## Set Username
Allows a user to set their username. This will result in an error if the username is already taken.

Request: `POST <server-url>/users/set-username`

needsToken: true

### Parameters

- username: String

### Response

- result: Number - The user's TBC id

#### Example

```json
1
```

### Potential Errors

- Could not parse json to a SetUsernameRequest
- Username is already taken
- No user found with id $userId
- User must have email confirmed to set username
- Invalid username: Username too short
- Invalid username: Username too long
- Invalid username: Username contains invalid character
- Invalid username: Username must start with a letter
- Invalid username: Illegal username
- Invalid username: Username contains illegal string

## Set Profile Picture
Allows a user to set their profile picture as a link to an image.

Request: `POST <server-url>/users/set-profile-pic`

needsToken: true

### Parameters

- link: String - URL to profile picture

### Response

null

#### Example

```json
null
```

### Potential Errors

- Could not parse json to a SetProfilePicRequest
- No user found with id $userId
- User must have email confirmed to set profile pic

## Change Password

Request: `POST <server-url>/auth/change-password`

needsToken: true

### Parameters

- oldPassword: String
- newPassword: String

### Response

- result: Boolean - Should always be true

#### Example

```json
true
```

### Potential Errors

- Could not parse json to a ChangePasswordRequest
- Old password and new password cannot be the same
- No user found with id $userId
- Password must be at least 8 characters
- Current user password did not match

## Request Change Email

Sends email with reset link. If the user clicks the link their email will be changed and confirmed.

Request: `POST <server-url>/users/request-change-email`

needsToken: true

### Parameters

- email: String

### Response

None

#### Example

```json
null
```

### Potential Errors

- Could not parse json to a RequestEmailCodeRequest

## Request reset Password
If a user has added an email to their account, they can request a password reset email.

Path: POST `/auth/request-reset-password`

needsToken: false

### Parameters

- email: String

### Response

None

#### Example

```json
null
```

### Potential Errors

- Could not parse json to a RequestEmailCodeRequest

## Reset Password
If a user has received a password reset email, they can use the reset token to set a new password.

Path: POST `/auth/reset-password`

needsToken: false

### Parameters

- resetToken: String - from user's email
- password: String - user's new password

### Response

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

#### Example

```json
{
  "accessToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiI2MWNkMGY3MWU2N2RiNzZlNjU0YTYxMGUiLCJzY29wZSI6IlVTRVJfUkVBRF9XUklURV9BTEwiLCJ1c2VybmFtZSI6IiJ9.rOzkj9GRxEZbLwFR0cRgUa_Cu3rp2b3BqGHYtf5sGbw0rCo7MdC-5hJwZYnAP8ATVrAaiiTbhsHap3127t-16Q",
  "refreshToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiI2MWNkMGY3MWU2N2RiNzZlNjU0YTYxMGUiLCJzY29wZSI6IlVTRVJfUkVBRF9XUklURV9BTEwiLCJ1c2VybmFtZSI6IiJ9.rOzkj9GRxEZbLwFR0cRgUa_Cu3rp2b3BqGHYtf5sGbw0rCo7MdC-5hJwZYnAP8ATVrAaiiTbhsHap3127t-16Q",
  "user": {
    "id": 6,
    "username": "anon_314134",
    "emailConfirmed": false,
    "completedOnboarding": false,
    "balance": 21000,
    "pendingBalance": 0
  }
}
```

### Potential Errors

- Could not parse json to a ResetPasswordRequest

## Lookup User
Retrieves the current user's information.

Request: `GET <server-url>/users/find`

needsToken: true

### Parameters

None

### Response

- id: Number - user's id
- email: String
- username: String - Not set until user sets it
- emailConfirmed: Boolean
- completedOnboarding: Boolean
- balance: Number - In satoshis
- pendingBalance: Number - In satoshis

#### Example

```json
{
  "id": 1,
  "email": "carman@thebitcoincompany.com",
  "emailConfirmed": false,
  "completedOnboarding": false,
  "balance": 0,
  "pendingBalance": 0
}
```

### Potential Errors

- Invalid auth token
- Missing auth token
- Could not find user - this shouldn't be possible if you have a valid token

## Request Email Code
Allows a user to confirm their email address by sending them an email with a confirmation code.

Request: `POST <server-url>/users/request-email-code`

needsToken: true

### Parameters

- email: String

### Response

Null

#### Example

```json
null
```

### Potential Errors

- Could not parse json to a DeliveryAddress
- Email already confirmed
- Email does not match user's email
