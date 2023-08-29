# API Docs

All responses return a json object containing a `result` or an `error`, these can both be json objects.

----

## Token format:

### Access token

Authorization: Bearer JWT_ACCESS_TOKEN

### Refresh token

Authorization: Token JWT_REFRESH_TOKEN

----

## User Management

APIs that have to do with managing TBC users.

### Verify Username Availability

Path: POST `/auth/username/verify`

needsToken: false

#### Parameters

- username: String

#### Response

- result: Boolean

##### Example

```json
true
```

#### Potential Errors

None

### Sign Up User

Path: POST `/auth/sign-up`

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

##### Example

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

Path: GET `/auth/sign-up-anon`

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

##### Example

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

Path: POST `/users/upgrade-anon`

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

##### Example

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

### Login User

Path: POST `/auth/login`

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

##### Example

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

##### Example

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

### Set Username

Path: POST `/users/set-username`

needsToken: true

#### Parameters

- username: String

#### Response

- result: Number - The user's TBC id

##### Example

```json
1
```

#### Potential Errors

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

### Set Profile Picture

Path: POST `/users/set-profile-pic`

needsToken: true

#### Parameters

- link: String - URL to profile picture

#### Response

null

##### Example

```json
null
```

#### Potential Errors

- Could not parse json to a SetProfilePicRequest
- No user found with id $userId
- User must have email confirmed to set profile pic

### Change Password

Path: POST `/auth/change-password`

needsToken: true

#### Parameters

- oldPassword: String
- newPassword: String

#### Response

- result: Boolean - Should always be true

##### Example

```json
true
```

#### Potential Errors

- Could not parse json to a ChangePasswordRequest
- Old password and new password cannot be the same
- No user found with id $userId
- Password must be at least 8 characters
- Current user password did not match

### Request Change Email

Sends email, if the user clicks the link their email will be changed and confirmed.

Path: POST `/users/request-change-email`

needsToken: true

#### Parameters

- email: String

#### Response

None

##### Example

```json
null
```

#### Potential Errors

- Could not parse json to a RequestEmailCodeRequest

### Request reset Password

Path: POST `/auth/request-reset-password`

needsToken: false

#### Parameters

- email: String

#### Response

None

##### Example

```json
null
```

#### Potential Errors

- Could not parse json to a RequestEmailCodeRequest

### Reset Password

Path: POST `/auth/reset-password`

needsToken: false

#### Parameters

- resetToken: String - from user's email
- password: String - user's new password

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

##### Example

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

#### Potential Errors

- Could not parse json to a ResetPasswordRequest

### Lookup User

Path: GET `/users/find`

needsToken: true

#### Parameters

None

#### Response

- id: Number - user's id
- email: String
- username: String - Not set until user sets it
- emailConfirmed: Boolean
- completedOnboarding: Boolean
- balance: Number - In satoshis
- pendingBalance: Number - In satoshis

##### Example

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

#### Potential Errors

- Invalid auth token
- Missing auth token
- Could not find user - this shouldn't be possible if you have a valid token

### Request Email Code

Path: POST `/users/request-email-code`

needsToken: true

#### Parameters

- email: String

#### Response

Null

##### Example

```json
null
```

#### Potential Errors

- Could not parse json to a DeliveryAddress
- Email already confirmed
- Email does not match user's email

### Refresh Token

Path: GET `/auth/refresh-token`

needsToken: true

#### Parameters

None

#### Response

- accessToken: String
- refreshToken: String

##### Example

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

### Check Withdrawal Address

Path: POST `/withdraw/check-username`

needsToken: false

#### Parameters

- address: String - Bitcoin address to check

#### Response

- result: Boolean - If the address has been used before

##### Example

```json
true
```

#### Potential Errors

- Could not parse json to a CheckWithdrawalAddressReuseRequest

### Queue Withdrawal

Path: POST `/withdraw/queue`

needsToken: true

#### Parameters

- amount: Number - Number of satoshis to withdraw - should be the user's current sats balance
- address: String - Bitcoin address to check

#### Response

- result: Boolean - true if successful, false if successful but reduced to $2999 for compliance

##### Example

```json
true
```

#### Potential Errors

- Could not parse json to a QueueWithdrawalRequest
- Invalid bitcoin address
- User has $balance sats, cannot withdraw more than that
- User has $balance sats, must withdraw exactly that
- Request to withdraw $amount sats, is below the minimum $MIN_WITHDRAWAL sats
- Address must be a mainnet address, got $network

### Withdrawal History

Path: GET `/users/withdrawal-history`

needsToken: true

#### Parameters

None

#### Response

- result: Array[UserWithdrawal]

UserWithdrawal:

- id: Number
- date: Number
- address: String
- amount: Number - in satoshis
- txId: String - empty if queued
- confirmations: Number - Optional
- activityType: String - always Withdrawal

##### Example

```json
[
  {
    "id": 1,
    "date": 1643748712,
    "address": "bc1q48t2wq27gturlm5syjy8ah2qqv0yflrm3hwmms",
    "amount": 100000,
    "txId": "84db03d5b4640ee253035861a6334d97672555c42cd0164b5ba5ac1e50320097",
    "confirmations": 42,
    "activityType": "Withdrawal"
  }
]
```

### Referral Activity

Path: GET `/users/referral-activity`

needsToken: true

#### Parameters

None

#### Response

- result: Array[ReferralBonus]


ReferralBonus:

- id: Number
- date: Number
- amount: Number - in satoshis
- bonusType: String - [NewUser, SignUpBonus, PurchasedGiftCardBonus]

##### Example

```json
[
  {
    "id": 2,
    "date": 1643748792,
    "amount": 1000,
    "activityType": "SignUpBonus"
  },
  {
    "id": 1,
    "date": 1643700000,
    "amount": 0,
    "activityType": "NewUser"
  }
]
```

### User Activity

Path: GET `/users/activity`

needsToken: true

#### Parameters

None

#### Response

- result: Array[UserWithdrawal | ReferralBonus | SVSCard]

UserWithdrawal:

- id: Number
- date: Number
- address: String
- amount: Number - in satoshis
- txId: String - Optional
- confirmations: Number - Optional
- activityType: String - always Withdrawal

ReferralBonus:

- id: Number
- date: Number
- amount: Number - in satoshis
- bonusType: String - [NewUser, SignUpBonus, PurchasedGiftCardBonus]

SVSCard:

- cardType: String - Always "SVS" for
- id: Number - TBC's id for this order
- name: String - Name of company
- date: Number - Epoch second of when order was created
- isOpenLoop: Boolean
- amountUsd: Number - USD value of the purchased card
- amountSats: Number - Amount of sats charged for the card
- btcPrice: Number - The bitcoin price at the time of the purchase
- archived: Boolean - if the user has archived this card
- status: String - [Unpaid, Pending, Completed, Cancelled, Sent, Claimed, SentToFulfillment, Shipped]
- paymentType: String - [Lightning, CreditCard]
- claimData: SVSGiftCardClaimData
- activityType: String - always PurchasedGiftCard

SVSGiftCardClaimData:

- claimLink: String - Optional, link to claim gift card
- barcodePath: String - Optional, link to image of barcode
- barcodeChars: String - Optional, characters that represent the barcode
- barcodeType: String - type of barcode [None, Code128, QR, PDF417, Aztec, ITF, _2D, Code39, Code93]
- codes: Array[Code]

Code:

- label: String - Optional
- value: String

##### Example

```json
[
  {
    "id": 1,
    "date": 1643748712,
    "address": "bc1q48t2wq27gturlm5syjy8ah2qqv0yflrm3hwmms",
    "amount": 100000,
    "txId": "84db03d5b4640ee253035861a6334d97672555c42cd0164b5ba5ac1e50320097",
    "confirmations": 42,
    "activityType": "Withdrawal"
  },
  {
    "id": 1,
    "date": 1643748792,
    "amount": 1000,
    "activityType": "SignUpBonus"
  },
  {
    "cardType": "SVS",
    "id": 1,
    "productId": "SVR1020504",
    "name": "GameStop",
    "date": 1638761037,
    "amountUsd": 50.00,
    "amountSats": 131504,
    "satsBack": 250,
    "btcPrice": 50000,
    "archived": false,
    "status": "Completed",
    "paymentType": "Lightning",
    "activityType": "PurchasedGiftCard",
    "claimData": {
      "barcodePath": "https://stage-bc.egifter.com/?q=252210036108000008114052189129184108005199060058201028173022082133063207176138149027110181052026123053038068146123131045113238048057084034011195237049114160115245013203102167161084119161029014164070129180247076171039079019044224070132036109",
      "barcodeType": "Code128",
      "codes": [
        {
          "label": "Code",
          "value": "8611795736152316"
        }
      ]
    }
  }
]
```

### Get Delivery Addresses

Path: GET /users/delivery-address

needsToken: true

#### Parameters

None

#### Response

- result: Array[DeliveryAddress]

DeliveryAddress:

- id: Number
- recipient: String
- addressLine1: String
- addressLine2: String - Optional
- addressLine3: String - Optional
- city: String
- country: String - Two-letter code
- state: String - Two-letter code
- zip: String
- addressType: String - [Home, Work, Friend, Other]

##### Example

```json
[
  {
    "id": 1,
    "recipient": "Ben Carman",
    "addressLine1": "12345 Example Street",
    "addressLine2": "Unit 103",
    "city": "Austin",
    "country": "US",
    "state": "TX",
    "zip": "78746",
    "addressType": "Home"
  },
  {
    "id": 1,
    "recipient": "Satoshi Nakamoto",
    "addressLine1": "789 Fake Road",
    "city": "New York",
    "country": "US",
    "state": "NY",
    "zip": "06390",
    "addressType": "Friend"
  }
]
```

#### Potential Errors

- No exists with id userId

### Add Delivery Address

Path: POST `/users/delivery-addresses/add`

needsToken: true

#### Parameters

- recipient: String
- addressLine1: String
- addressLine2: String - Optional
- addressLine3: String - Optional
- city: String
- country: String - Two-letter code ex: `US`
- state: String - Two-letter code or spelled out
- zip: String
- addressType: String - [Home, Work, Friend, Other]

#### Response

- id: Number
- recipient: String
- addressLine1: String
- addressLine2: String - Optional
- addressLine3: String - Optional
- city: String
- country: String - Two-letter code
- state: String - Two-letter code
- zip: String
- addressType: String - [Home, Work, Friend, Other]

##### Example

```json
{
  "id": 1,
  "recipient": "Ben Carman",
  "addressLine1": "12345 Example Street",
  "addressLine2": "Unit 103",
  "city": "Austin",
  "country": "US",
  "state": "TX",
  "zip": "78746",
  "addressType": "Home"
}
```

#### Potential Errors

- Could not parse json to a DeliveryAddress
- No exists with id userId

### Update Delivery Address

Path: POST `/users/delivery-addresses/update`

needsToken: true

#### Parameters

- id: Number
- recipient: String
- addressLine1: String
- addressLine2: String - Optional
- addressLine3: String - Optional
- city: String
- country: String - Two-letter code ex: `US`
- state: String - Two-letter code or spelled out
- zip: String
- addressType: String - [Home, Work, Friend, Other]

#### Response

- id: Number
- recipient: String
- addressLine1: String
- addressLine2: String - Optional
- addressLine3: String - Optional
- city: String
- country: String - Two-letter code
- state: String - Two-letter code
- zip: String
- addressType: String - [Home, Work, Friend, Other]

##### Example

```json
{
  "id": 1,
  "recipient": "Ben Carman",
  "addressLine1": "12345 Example Street",
  "addressLine2": "Unit 103",
  "city": "Austin",
  "country": "US",
  "state": "TX",
  "zip": "78746",
  "addressType": "Home"
}
```

#### Potential Errors

- Could not parse json to a DeliveryAddress
- No exists with id userId
- Must provide delivery address id

### Delete Delivery Address

Path: POST `/users/delivery-addresses/delete`

needsToken: true

#### Parameters

- id: Number

#### Response

- result: Array[DeliveryAddress]

DeliveryAddress:

- id: Number
- recipient: String
- addressLine1: String
- addressLine2: String - Optional
- addressLine3: String - Optional
- city: String
- country: String - Two-letter code
- state: String - Two-letter code
- zip: String
- addressType: String - [Home, Work, Friend, Other]

##### Example

```json
[
  {
    "id": 1,
    "recipient": "Ben Carman",
    "addressLine1": "12345 Example Street",
    "addressLine2": "Unit 103",
    "city": "Austin",
    "country": "US",
    "state": "TX",
    "zip": "78746",
    "addressType": "Home"
  },
  {
    "id": 1,
    "recipient": "Satoshi Nakamoto",
    "addressLine1": "789 Fake Road",
    "city": "New York",
    "country": "US",
    "state": "NY",
    "zip": "06390",
    "addressType": "Friend"
  }
]
```

#### Potential Errors

- Could not parse json to a DeleteDeliveryAddressRequest
- No exists with id userId
- No delivery address exists with given id
- User does not own delivery address $id

### List Favorite Brands

Path: GET `/users/favorite/brands`

needsToken: true

#### Parameters

None

#### Response

- result: Array[String] - List of Favorite brands

##### Example

```json
[
  "GameStop",
  "Amazon"
]
```

### Favorite Brands

Path: POST `/users/favorite/brands/add`

needsToken: true

#### Parameters

- brandNames: Vector[String]

#### Response

- result: Array[String] - List of Favorite brands

##### Example

```json
[
  "GameStop",
  "Amazon"
]
```

### Unfavorite Brand

Path: POST `/users/favorite/brands/remove`

needsToken: true

#### Parameters

- brandName: String

#### Response

- result: Array[String] - List of Favorite brands

##### Example

```json
[
  "GameStop",
  "Amazon"
]
```

## Figg Card Linking

APIs for managing the user's figg account including linking & deleting cards

their api docs:
https://www.mogl.com/api/docs/v2/
https://www.gofigg.com/partners/figg-publisher-api-guide/

### Get Figg Access Token

This api is needed for when registering a card. The application must get a user token and then make a call to figg
themselves to add the card, then give the result to TBC.

Path: GET `/clo/authToken`

needsToken: true

#### Parameters

None

#### Response

- accessToken: String
- expiresIn: Number - Amount of seconds until this token expires

##### Example

```json
{
  "accessToken": "f4610b5c-7c1c-40c3-a7ec-521fd084b3af",
  "expiresIn": 150
}
```

### Add Figg Card

DO NOT USE UNLESS WE ARE PCI COMPLIANT

Path: POST `/clo/cards/add`

needsToken: true

#### Parameters

- firstName: String
- lastName: String
- postalCode: String
- cardNumber: String
- expirationMonth: Number
- expirationYear: Number

#### Response

- id: Number - Id for the card given from Figg
- last4: String - Last 4 digits of the card
- expirationMonth: Number
- expirationYear: Number
- primary: Boolean
- cardState: String
- cardType: String - Visa, Mastercard, etc

##### Example

```json
{
  "id": 646194,
  "last4": "4996",
  "expirationMonth": 12,
  "expirationYear": 2024,
  "primary": false,
  "cardState": "ACTIVE",
  "cardType": "VISA"
}
```

#### Potential Errors

- Could not parse json to a AddFiggCardRequest
- Could not find user with email $email
- Card number is already registered under a different user

### Register Figg Card

This api should be called from the user's device after getting a figg auth token, then calling signUpWithCard from the
user's device.

Path: POST `/clo/cards/register`

needsToken: true

#### Parameters

- figgUserId: Number

#### Response

Null

##### Example

```json
null
```

#### Potential Errors

- Could not parse json to a RegisterFiggCardRequest

### Delete Figg Card

Path: POST `/clo/cards/delete`

needsToken: true

#### Parameters

- id: Number - Id for the card given from Figg

#### Response

- result: Boolean

##### Example

```json
true
```

#### Potential Errors

- Could not parse json to a DeleteFiggCardRequest
- No card with id $id exists for user $email

### List Figg Cards

Lists all active cards for the given user

Path: GET `/clo/cards/list`

needsToken: true

#### Parameters

None

#### Response

Array of card objects containing:

- id: Number - Id for the card given from Figg
- last4: String - Last 4 digits of the card
- expirationMonth: Number
- expirationYear: Number
- primary: Boolean
- cardState: String
- cardType: String - Visa, Mastercard, etc

##### Example

```json
[
  {
    "id": 646193,
    "last4": "1753",
    "expirationMonth": 12,
    "expirationYear": 2024,
    "primary": true,
    "cardState": "ACTIVE",
    "cardType": "VISA"
  },
  {
    "id": 646194,
    "last4": "4996",
    "expirationMonth": 12,
    "expirationYear": 2024,
    "primary": false,
    "cardState": "ACTIVE",
    "cardType": "VISA"
  }
]
```

#### Potential Errors

None

### List Figg Transactions

Lists transactions done by the given user

Path: POST `/clo/transactions/list`

needsToken: true

#### Parameters

- size: Number - Optional, how many transactions to return
- offset: Number

#### Response

Array of transaction objects containing:

- id: Number - TBC id for the transaction
- figgId: Number - Id given by figg for the transaction
- figgCardId: Number - Id of the card that executed this transaction
- state: String - (AUTHORIZED, CLEARED, REMOVED, REMOVED_DUP)
- figgBusinessId: Number - Id of the business this transaction occurred at
- date: Number - Epoch second this transaction occurred at
- amount: Number - Amount in dollars of the transaction
- cashbackAmountUsd: Number - Amount in dollars at the time of the tx given as cashback
- cashbackAmountSats: Number - Satoshis given as cashback
- surveyLink: String - Optional link to user survey
- duplicationSource: String - Optional, If this is a REMOVED_DUP state, this will be where the duplicate was created
  from

##### Example

```json
{
  "id": 1,
  "figgId": 1024,
  "figgCardId": 434,
  "state": "AUTHORIZED",
  "figgBusinessId": 932,
  "date": 1561670230,
  "amount": 14.47,
  "cashbackAmountUsd": 0.24,
  "cashbackAmountSats": 400,
  "surveyLink": "https://example.com",
  "duplicationSource": "Figg"
}
```

#### Potential Errors

- Could not parse json to an email
- Offset cannot be less than 0

### List Figg Brands

List Figg brands within [distance] miles from the [zipCode]

Path: POST `/clo/offers/list`

needsToken: should call with token if user has a figg card linked

#### Parameters

- zipCode: String
- distance: Number - in miles

#### Response

Array of brands objects containing:

- figgId: Number - id given by figg for this brand
- name: String - name of brand
- latitude: Number - latitude of the location
- longitude: Number - longitude of the location
- distance: Number - Optional, distance from given location
- phone: String - Phone number of the business
- thumbnailUrl: String - url for picture of the brand
- rating: Number - Rating of the brand
- ratingCount: Number - How many ratings the brand has
- yelpId: String - Optional, id for this brand on yelp
- offers: Array[TBCFiggOffer]

TBCFiggOffer:

- figgId: Number - id given by figg for this offer
- rewardType: String - (In testing there is only `PERCENT`)
- rewardValue: Number - The reward the user gets from this offer (if rewardType is `PERCENT` and this is 5, then user
  will get 5% back)
- notActivatedRewardType: String - Optional, same as rewardType but if the user doesn't click to activate
- notActivatedRewardValue: String - Optional, same as rewardValue but if the user doesn't click to activate
- rewardMax: Number - The maximum possible reward value for any given redemption.
- finePrint: String
- requiresActivation: Boolean - if the user needs to click to activate to use this offer
- basic: Boolean - if this is offer can be used without activation
- details: TBCOfferDetails
- excludeBySchedule: Boolean - Optional, if the schedule (if defined) would yield a reward if the customer transacted at
  this moment.

TBCOfferDetails:

- startDate: Number - When this offer started, in unix epoch time
- endDate: Number - Optional, when this offer ends, in unix epoch time
- maxActivations: Number - Optional, how many times the user can activate this offer
- minPurchaseAmount: Number - Optional, minimum purchase amount to get this offer
- hasSchedule: Boolean - if this offer has a schedule
- scheduleType: String - INCLUDE, EXCLUDE, or REWARD
- schedule: VariableRewardModel
- hasDefault: Boolean - Optional, if there is a different reward given outside the schedule
- maxRedemptions: Number - Optional, how many times the user can redeem this offer
- minRedemptionInterval: Number - Optional, The minimum time (in seconds) in which an offer could be redeemed. For
  example, a user can't redeem more than once an hour
- maxUserRedemptionsPerInterval: Number - Optional, The maximum number of times a user can redeem an offer within the
  specified userRedemptionInterval
- maxQualifiedUserSpendPerInterval: Number - Optional, The maximum qualified spend that can be applied to an offer per
  interval (for example $500 of spend will be rewarded)
- userRedemptionRenewalInterval: Number - Optional, The interval period as applied to the interval type. For example, if
  this was 2 and the interval type was DAY then this would mean 2 days
- userRedemptionRenewalIntervalType: String - The interval type in which the redemption window renews. Can be DAY, WEEK,
  MONTH. If WEEK or MONTH then it's applied for a calendar month/week.
- minPurchases: Number - Optional, The minimum number of purchases necessary for the offer to be redeemed.
- purchaseMinInterval: Number - Optional, The minimum amount of time (in seconds) between purchases in a multi-purchase
  offer
- purchaseMaxInterval: Number - Optional, The maximum amount of time (in seconds) between purchases in a multi-purchase
  offer.
- dynamic: Boolean - if the reward/fee can change

VariableRewardModel:

- id: Number - id given by figg for this schedule
- startsAt: Number - when the offer starts, in unix epoch time
- endsAt: Number - when the offer ends, in unix epoch time
- rewardType: String - same as TBCFiggOffer rewardType
- discount: Number - The discount the user gets during this time
- active: Boolean - Whether this offer is currently active
- dayOfTheWeek: String

##### Example

```json
[
  {
    "figgId": 12288,
    "name": "Offer Test Venue - c2a",
    "latitude": 34.03666687011719,
    "longitude": -118.26001739501953,
    "distance": 5.64,
    "thumbnailUrl": "https://test.mogl.com:444/images/business/businessDefault.png",
    "rating": 0,
    "ratingCount": 0,
    "offers": [
      {
        "figgId": 30195,
        "rewardType": "PERCENT",
        "rewardValue": 10,
        "notActivatedRewardType": "PERCENT",
        "rewardMax": 250,
        "finePrint": "Not all cards are eligible and not all transactions can be monitored. For debit cards, run transaction as credit, do not use PIN. Offer valid from 08/12/2019. Offer requires user activation prior to each purchase. Offer must remain activated at time of purchase. Offers must be reactivated before the offered can be redeemed again. Confirm before purchase. Maximum individual reward 250 dollars. The business may change or end the Offer at any time up to the point of purchase without notice.",
        "requiresActivation": true,
        "basic": false,
        "details": {
          "startDate": 1565645472,
          "hasSchedule": false,
          "scheduleType": "INCLUDE",
          "schedule": {},
          "hasDefault": false,
          "userRedemptionRenewalIntervalType": "DAY",
          "dynamic": false
        }
      }
    ]
  },
  {
    "figgId": 12283,
    "name": "Offer Test Venue - c2a",
    "latitude": 34.03666687011719,
    "longitude": -118.26001739501953,
    "distance": 5.64,
    "thumbnailUrl": "https://test.mogl.com:444/images/business/businessDefault.png",
    "rating": 0,
    "ratingCount": 0,
    "offers": [
      {
        "figgId": 30190,
        "rewardType": "PERCENT",
        "rewardValue": 10,
        "notActivatedRewardType": "PERCENT",
        "rewardMax": 250,
        "finePrint": "Not all cards are eligible and not all transactions can be monitored. For debit cards, run transaction as credit, do not use PIN. Offer valid from 08/12/2019. Offer requires user activation prior to each purchase. Offer must remain activated at time of purchase. Offers must be reactivated before the offered can be redeemed again. Confirm before purchase. Maximum individual reward 250 dollars. The business may change or end the Offer at any time up to the point of purchase without notice.",
        "requiresActivation": true,
        "basic": false,
        "details": {
          "startDate": 1565645294,
          "hasSchedule": false,
          "scheduleType": "INCLUDE",
          "schedule": {},
          "hasDefault": false,
          "userRedemptionRenewalIntervalType": "DAY",
          "dynamic": false
        }
      }
    ]
  },
  {
    "figgId": 12332,
    "name": "Offer Test Venue - c2a",
    "latitude": 34.03666687011719,
    "longitude": -118.26001739501953,
    "distance": 5.64,
    "thumbnailUrl": "https://test.mogl.com:444/images/business/businessDefault.png",
    "rating": 0,
    "ratingCount": 0,
    "offers": [
      {
        "figgId": 30243,
        "rewardType": "PERCENT",
        "rewardValue": 10,
        "notActivatedRewardType": "PERCENT",
        "rewardMax": 250,
        "finePrint": "Not all cards are eligible and not all transactions can be monitored. For debit cards, run transaction as credit, do not use PIN. Offer valid from 08/13/2019. Offer requires user activation prior to each purchase. Offer must remain activated at time of purchase. Offers must be reactivated before the offered can be redeemed again. Confirm before purchase. Maximum individual reward 250 dollars. The business may change or end the Offer at any time up to the point of purchase without notice.",
        "requiresActivation": true,
        "basic": false,
        "details": {
          "startDate": 1565733456,
          "hasSchedule": false,
          "scheduleType": "INCLUDE",
          "schedule": {},
          "hasDefault": false,
          "userRedemptionRenewalIntervalType": "DAY",
          "dynamic": false
        }
      }
    ]
  },
  {
    "figgId": 12378,
    "name": "Offer Test Venue - c2a",
    "latitude": 34.03666687011719,
    "longitude": -118.26001739501953,
    "distance": 5.64,
    "thumbnailUrl": "https://test.mogl.com:444/images/business/businessDefault.png",
    "rating": 0,
    "ratingCount": 0,
    "offers": [
      {
        "figgId": 30292,
        "rewardType": "PERCENT",
        "rewardValue": 10,
        "notActivatedRewardType": "PERCENT",
        "rewardMax": 250,
        "finePrint": "Not all cards are eligible and not all transactions can be monitored. For debit cards, run transaction as credit, do not use PIN. Offer valid from 09/02/2019. Offer requires user activation prior to each purchase. Offer must remain activated at time of purchase. Offers must be reactivated before the offered can be redeemed again. Confirm before purchase. Maximum individual reward 250 dollars. The business may change or end the Offer at any time up to the point of purchase without notice.",
        "requiresActivation": true,
        "basic": false,
        "details": {
          "startDate": 1567486810,
          "hasSchedule": false,
          "scheduleType": "INCLUDE",
          "schedule": {},
          "hasDefault": false,
          "userRedemptionRenewalIntervalType": "DAY",
          "dynamic": false
        }
      }
    ]
  },
  {
    "figgId": 12404,
    "name": "Offer Test Venue - c2a",
    "latitude": 34.03666687011719,
    "longitude": -118.26001739501953,
    "distance": 5.64,
    "thumbnailUrl": "https://test.mogl.com:444/images/business/businessDefault.png",
    "rating": 0,
    "ratingCount": 0,
    "offers": [
      {
        "figgId": 30320,
        "rewardType": "PERCENT",
        "rewardValue": 10,
        "notActivatedRewardType": "PERCENT",
        "rewardMax": 250,
        "finePrint": "Not all cards are eligible and not all transactions can be monitored. For debit cards, run transaction as credit, do not use PIN. Offer valid from 09/09/2019. Offer requires user activation prior to each purchase. Offer must remain activated at time of purchase. Offers must be reactivated before the offered can be redeemed again. Confirm before purchase. Maximum individual reward 250 dollars. The business may change or end the Offer at any time up to the point of purchase without notice.",
        "requiresActivation": true,
        "basic": false,
        "details": {
          "startDate": 1568048811,
          "hasSchedule": false,
          "scheduleType": "INCLUDE",
          "schedule": {},
          "hasDefault": false,
          "userRedemptionRenewalIntervalType": "DAY",
          "dynamic": false
        }
      }
    ]
  },
  {
    "figgId": 12406,
    "name": "Offer Test Venue - maxUserSpend",
    "latitude": 34.03666687011719,
    "longitude": -118.26001739501953,
    "distance": 5.64,
    "thumbnailUrl": "https://test.mogl.com:444/images/business/businessDefault.png",
    "rating": 0,
    "ratingCount": 0,
    "offers": [
      {
        "figgId": 30322,
        "rewardType": "PERCENT",
        "rewardValue": 10,
        "notActivatedRewardType": "PERCENT",
        "rewardMax": 250,
        "finePrint": "Not all cards are eligible and not all transactions can be monitored. For debit cards, run transaction as credit, do not use PIN. Offer valid from 09/09/2019. A maximum user spend of 30.0 is qualified per redemption period. Maximum individual reward 250 dollars. The business may change or end the Offer at any time up to the point of purchase without notice.",
        "requiresActivation": false,
        "basic": false,
        "details": {
          "startDate": 1568048824,
          "hasSchedule": false,
          "scheduleType": "INCLUDE",
          "schedule": {},
          "hasDefault": false,
          "maxQualifiedUserSpendPerInterval": 30,
          "userRedemptionRenewalIntervalType": "DAY",
          "dynamic": false
        }
      }
    ]
  },
  {
    "figgId": 12416,
    "name": "Offer Test Venue - testRemoveDup",
    "latitude": 34.03666687011719,
    "longitude": -118.26001739501953,
    "distance": 5.64,
    "thumbnailUrl": "https://test.mogl.com:444/images/business/businessDefault.png",
    "rating": 0,
    "ratingCount": 0,
    "offers": [
      {
        "figgId": 30333,
        "rewardType": "PERCENT",
        "rewardValue": 10,
        "notActivatedRewardType": "PERCENT",
        "rewardMax": 250,
        "finePrint": "Not all cards are eligible and not all transactions can be monitored. For debit cards, run transaction as credit, do not use PIN. Offer valid from 09/09/2019. Maximum individual reward 250 dollars. The business may change or end the Offer at any time up to the point of purchase without notice.",
        "requiresActivation": false,
        "basic": true,
        "details": {
          "startDate": 1568048867,
          "hasSchedule": false,
          "scheduleType": "INCLUDE",
          "schedule": {},
          "hasDefault": false,
          "userRedemptionRenewalIntervalType": "DAY",
          "dynamic": false
        }
      }
    ]
  },
  {
    "figgId": 12417,
    "name": "Offer Test Venue - testDynamicOffer",
    "latitude": 34.03666687011719,
    "longitude": -118.26001739501953,
    "distance": 5.64,
    "thumbnailUrl": "https://test.mogl.com:444/images/business/businessDefault.png",
    "rating": 0,
    "ratingCount": 0,
    "offers": [
      {
        "figgId": 30334,
        "rewardType": "PERCENT",
        "rewardValue": 5,
        "notActivatedRewardType": "PERCENT",
        "rewardMax": 250,
        "finePrint": "Not all cards are eligible and not all transactions can be monitored. For debit cards, run transaction as credit, do not use PIN. Offer valid from 09/09/2019. Offer requires user activation prior to each purchase. Offer must remain activated at time of purchase. Offers must be reactivated before the offered can be redeemed again. Confirm before purchase. Maximum individual reward 250 dollars. The business may change or end the Offer at any time up to the point of purchase without notice.",
        "requiresActivation": true,
        "basic": false,
        "details": {
          "startDate": 1568048869,
          "hasSchedule": false,
          "scheduleType": "INCLUDE",
          "schedule": {},
          "hasDefault": false,
          "userRedemptionRenewalIntervalType": "DAY",
          "dynamic": true
        }
      }
    ]
  },
  {
    "figgId": 12695,
    "name": "Offer Test Venue - c2a",
    "latitude": 34.03666687011719,
    "longitude": -118.26001739501953,
    "distance": 5.64,
    "thumbnailUrl": "https://test.mogl.com:444/images/business/businessDefault.png",
    "rating": 0,
    "ratingCount": 0,
    "offers": [
      {
        "figgId": 30515,
        "rewardType": "PERCENT",
        "rewardValue": 10,
        "notActivatedRewardType": "PERCENT",
        "rewardMax": 250,
        "finePrint": "Not all cards are eligible and not all transactions can be monitored. For debit cards, run transaction as credit, do not use PIN. Offer valid from 12/16/2019. Offer requires user activation prior to each purchase. Offer must remain activated at time of purchase. Offers must be reactivated before the offered can be redeemed again. Confirm before purchase. Maximum individual reward 250 dollars. The business may change or end the Offer at any time up to the point of purchase without notice.",
        "requiresActivation": true,
        "basic": false,
        "details": {
          "startDate": 1576530051,
          "hasSchedule": false,
          "scheduleType": "INCLUDE",
          "schedule": {},
          "hasDefault": false,
          "userRedemptionRenewalIntervalType": "DAY",
          "dynamic": false
        }
      }
    ]
  },
  {
    "figgId": 44617,
    "name": "Offer Test Venue - testPending",
    "latitude": 34.03662109375,
    "longitude": -118.25993347167969,
    "distance": 5.64,
    "thumbnailUrl": "https://test.mogl.com:444/images/business/businessDefault.png",
    "rating": 0,
    "ratingCount": 0,
    "offers": [
      {
        "figgId": 65477,
        "rewardType": "PERCENT",
        "rewardValue": 10,
        "notActivatedRewardType": "PERCENT",
        "rewardMax": 250,
        "finePrint": "Not all cards are eligible and not all transactions can be monitored. For debit cards, run transaction as credit, do not use PIN. Offer valid from 10/29/2021. Maximum individual reward 250 dollars. The business may change or end the Offer at any time up to the point of purchase without notice.",
        "requiresActivation": false,
        "basic": true,
        "details": {
          "startDate": 1635538521,
          "hasSchedule": false,
          "scheduleType": "INCLUDE",
          "schedule": {},
          "hasDefault": false,
          "userRedemptionRenewalIntervalType": "DAY",
          "dynamic": false
        }
      }
    ]
  },
  {
    "figgId": 44619,
    "name": "Offer Test Venue - testMultiAuthSingleSettle",
    "latitude": 34.03662109375,
    "longitude": -118.25993347167969,
    "distance": 5.64,
    "thumbnailUrl": "https://test.mogl.com:444/images/business/businessDefault.png",
    "rating": 0,
    "ratingCount": 0,
    "offers": [
      {
        "figgId": 65479,
        "rewardType": "PERCENT",
        "rewardValue": 10,
        "notActivatedRewardType": "PERCENT",
        "rewardMax": 250,
        "finePrint": "Not all cards are eligible and not all transactions can be monitored. For debit cards, run transaction as credit, do not use PIN. Offer valid from 10/29/2021. Maximum individual reward 250 dollars. The business may change or end the Offer at any time up to the point of purchase without notice.",
        "requiresActivation": false,
        "basic": true,
        "details": {
          "startDate": 1635538575,
          "hasSchedule": false,
          "scheduleType": "INCLUDE",
          "schedule": {},
          "hasDefault": false,
          "userRedemptionRenewalIntervalType": "DAY",
          "dynamic": false
        }
      }
    ]
  },
  {
    "figgId": 44620,
    "name": "Offer Test Venue - testBudgetedOffer",
    "latitude": 34.03662109375,
    "longitude": -118.25993347167969,
    "distance": 5.64,
    "thumbnailUrl": "https://test.mogl.com:444/images/business/businessDefault.png",
    "rating": 0,
    "ratingCount": 0,
    "offers": [
      {
        "figgId": 65480,
        "rewardType": "PERCENT",
        "rewardValue": 10,
        "notActivatedRewardType": "PERCENT",
        "rewardMax": 250,
        "finePrint": "Not all cards are eligible and not all transactions can be monitored. For debit cards, run transaction as credit, do not use PIN. Offer valid from 10/29/2021. Maximum individual reward 250 dollars. The business may change or end the Offer at any time up to the point of purchase without notice.",
        "requiresActivation": false,
        "basic": true,
        "details": {
          "startDate": 1635538599,
          "hasSchedule": false,
          "scheduleType": "INCLUDE",
          "schedule": {},
          "hasDefault": false,
          "userRedemptionRenewalIntervalType": "DAY",
          "dynamic": false
        }
      }
    ]
  },
  {
    "figgId": 44622,
    "name": "Offer Test Venue - testRemoveDup",
    "latitude": 34.03662109375,
    "longitude": -118.25993347167969,
    "distance": 5.64,
    "thumbnailUrl": "https://test.mogl.com:444/images/business/businessDefault.png",
    "rating": 0,
    "ratingCount": 0,
    "offers": [
      {
        "figgId": 65483,
        "rewardType": "PERCENT",
        "rewardValue": 10,
        "notActivatedRewardType": "PERCENT",
        "rewardMax": 250,
        "finePrint": "Not all cards are eligible and not all transactions can be monitored. For debit cards, run transaction as credit, do not use PIN. Offer valid from 10/29/2021. Maximum individual reward 250 dollars. The business may change or end the Offer at any time up to the point of purchase without notice.",
        "requiresActivation": false,
        "basic": true,
        "details": {
          "startDate": 1635538646,
          "hasSchedule": false,
          "scheduleType": "INCLUDE",
          "schedule": {},
          "hasDefault": false,
          "userRedemptionRenewalIntervalType": "DAY",
          "dynamic": false
        }
      }
    ]
  },
  {
    "figgId": 44623,
    "name": "Offer Test Venue - testDynamicOffer",
    "latitude": 34.03662109375,
    "longitude": -118.25993347167969,
    "distance": 5.64,
    "thumbnailUrl": "https://test.mogl.com:444/images/business/businessDefault.png",
    "rating": 0,
    "ratingCount": 0,
    "offers": [
      {
        "figgId": 65484,
        "rewardType": "PERCENT",
        "rewardValue": 5,
        "notActivatedRewardType": "PERCENT",
        "rewardMax": 250,
        "finePrint": "Not all cards are eligible and not all transactions can be monitored. For debit cards, run transaction as credit, do not use PIN. Offer valid from 10/29/2021. Offer requires user activation prior to each purchase. Offer must remain activated at time of purchase. Offers must be reactivated before the offered can be redeemed again. Confirm before purchase. Maximum individual reward 250 dollars. The business may change or end the Offer at any time up to the point of purchase without notice.",
        "requiresActivation": true,
        "basic": false,
        "details": {
          "startDate": 1635538666,
          "hasSchedule": false,
          "scheduleType": "INCLUDE",
          "schedule": {},
          "hasDefault": false,
          "userRedemptionRenewalIntervalType": "DAY",
          "dynamic": true
        }
      }
    ]
  },
  {
    "figgId": 44628,
    "name": "Offer Test Venue - testOfferOverride",
    "latitude": 34.03662109375,
    "longitude": -118.25993347167969,
    "distance": 5.64,
    "thumbnailUrl": "https://test.mogl.com:444/images/business/businessDefault.png",
    "rating": 0,
    "ratingCount": 0,
    "offers": [
      {
        "figgId": 65490,
        "rewardType": "PERCENT",
        "rewardValue": 10,
        "notActivatedRewardType": "PERCENT",
        "rewardMax": 250,
        "finePrint": "Not all cards are eligible and not all transactions can be monitored. For debit cards, run transaction as credit, do not use PIN. Offer valid from 10/29/2021. Maximum individual reward 250 dollars. The business may change or end the Offer at any time up to the point of purchase without notice.",
        "requiresActivation": false,
        "basic": true,
        "details": {
          "startDate": 1635538841,
          "hasSchedule": false,
          "scheduleType": "INCLUDE",
          "schedule": {},
          "hasDefault": false,
          "userRedemptionRenewalIntervalType": "DAY",
          "dynamic": false
        }
      },
      {
        "figgId": 65489,
        "rewardType": "PERCENT",
        "rewardValue": 50,
        "notActivatedRewardType": "PERCENT",
        "rewardMax": 250,
        "finePrint": "Not all cards are eligible and not all transactions can be monitored. For debit cards, run transaction as credit, do not use PIN. Offer valid from 10/29/2021. Maximum individual reward 250 dollars. The business may change or end the Offer at any time up to the point of purchase without notice.",
        "requiresActivation": false,
        "basic": true,
        "details": {
          "startDate": 1635538838,
          "hasSchedule": false,
          "scheduleType": "INCLUDE",
          "schedule": {},
          "hasDefault": false,
          "userRedemptionRenewalIntervalType": "DAY",
          "dynamic": false
        }
      }
    ]
  },
  {
    "figgId": 44629,
    "name": "Offer Test Venue - testCTAPIWithBINExclusion",
    "latitude": 34.03662109375,
    "longitude": -118.25993347167969,
    "distance": 5.64,
    "thumbnailUrl": "https://test.mogl.com:444/images/business/businessDefault.png",
    "rating": 0,
    "ratingCount": 0,
    "offers": [
      {
        "figgId": 65491,
        "rewardType": "PERCENT",
        "rewardValue": 10,
        "notActivatedRewardType": "PERCENT",
        "notActivatedRewardValue": 1,
        "rewardMax": 250,
        "finePrint": "Not all cards are eligible and not all transactions can be monitored. For debit cards, run transaction as credit, do not use PIN. Offer valid from 10/29/2021. Offer requires user activation prior to each purchase. Offer must remain activated at time of purchase. Offers must be reactivated before the offered can be redeemed again. Confirm before purchase. Not activated but otherwise qualifying offers will receive a reward of 1.0%. Maximum individual reward 250 dollars. The business may change or end the Offer at any time up to the point of purchase without notice.",
        "requiresActivation": true,
        "basic": false,
        "details": {
          "startDate": 1635538863,
          "hasSchedule": false,
          "scheduleType": "INCLUDE",
          "schedule": {},
          "hasDefault": false,
          "userRedemptionRenewalIntervalType": "DAY",
          "dynamic": true
        }
      }
    ]
  },
  {
    "figgId": 44630,
    "name": "Offer Test Venue - c2a",
    "latitude": 34.03662109375,
    "longitude": -118.25993347167969,
    "distance": 5.64,
    "thumbnailUrl": "https://test.mogl.com:444/images/business/businessDefault.png",
    "rating": 0,
    "ratingCount": 0,
    "offers": [
      {
        "figgId": 65492,
        "rewardType": "PERCENT",
        "rewardValue": 10,
        "notActivatedRewardType": "PERCENT",
        "rewardMax": 250,
        "finePrint": "Not all cards are eligible and not all transactions can be monitored. For debit cards, run transaction as credit, do not use PIN. Offer valid from 10/29/2021. Offer requires user activation prior to each purchase. Offer must remain activated at time of purchase. Offers must be reactivated before the offered can be redeemed again. Confirm before purchase. Maximum individual reward 250 dollars. The business may change or end the Offer at any time up to the point of purchase without notice.",
        "requiresActivation": true,
        "basic": false,
        "details": {
          "startDate": 1635539894,
          "hasSchedule": false,
          "scheduleType": "INCLUDE",
          "schedule": {},
          "hasDefault": false,
          "userRedemptionRenewalIntervalType": "DAY",
          "dynamic": false
        }
      }
    ]
  },
  {
    "figgId": 44631,
    "name": "Offer Test Venue - minPurchase",
    "latitude": 34.03662109375,
    "longitude": -118.25993347167969,
    "distance": 5.64,
    "thumbnailUrl": "https://test.mogl.com:444/images/business/businessDefault.png",
    "rating": 0,
    "ratingCount": 0,
    "offers": [
      {
        "figgId": 65493,
        "rewardType": "PERCENT",
        "rewardValue": 10,
        "notActivatedRewardType": "PERCENT",
        "rewardMax": 250,
        "finePrint": "Not all cards are eligible and not all transactions can be monitored. For debit cards, run transaction as credit, do not use PIN. Offer valid from 10/29/2021. Offer only applies to purchases over 100. Maximum individual reward 250 dollars. The business may change or end the Offer at any time up to the point of purchase without notice.",
        "requiresActivation": false,
        "basic": false,
        "details": {
          "startDate": 1635539909,
          "minPurchaseAmount": 100,
          "hasSchedule": false,
          "scheduleType": "INCLUDE",
          "schedule": {},
          "hasDefault": false,
          "userRedemptionRenewalIntervalType": "DAY",
          "dynamic": false
        }
      }
    ]
  },
  {
    "figgId": 44635,
    "name": "Offer Test Venue - c2a",
    "latitude": 34.03662109375,
    "longitude": -118.25993347167969,
    "distance": 5.64,
    "thumbnailUrl": "https://test.mogl.com:444/images/business/businessDefault.png",
    "rating": 0,
    "ratingCount": 0,
    "offers": [
      {
        "figgId": 65497,
        "rewardType": "PERCENT",
        "rewardValue": 10,
        "notActivatedRewardType": "PERCENT",
        "rewardMax": 250,
        "finePrint": "Not all cards are eligible and not all transactions can be monitored. For debit cards, run transaction as credit, do not use PIN. Offer valid from 10/29/2021. Offer requires user activation prior to each purchase. Offer must remain activated at time of purchase. Offers must be reactivated before the offered can be redeemed again. Confirm before purchase. Maximum individual reward 250 dollars. The business may change or end the Offer at any time up to the point of purchase without notice.",
        "requiresActivation": true,
        "basic": false,
        "details": {
          "startDate": 1635547949,
          "hasSchedule": false,
          "scheduleType": "INCLUDE",
          "schedule": {},
          "hasDefault": false,
          "userRedemptionRenewalIntervalType": "DAY",
          "dynamic": false
        }
      }
    ]
  },
  {
    "figgId": 44636,
    "name": "Offer Test Venue - minPurchase",
    "latitude": 34.03662109375,
    "longitude": -118.25993347167969,
    "distance": 5.64,
    "thumbnailUrl": "https://test.mogl.com:444/images/business/businessDefault.png",
    "rating": 0,
    "ratingCount": 0,
    "offers": [
      {
        "figgId": 65498,
        "rewardType": "PERCENT",
        "rewardValue": 10,
        "notActivatedRewardType": "PERCENT",
        "rewardMax": 250,
        "finePrint": "Not all cards are eligible and not all transactions can be monitored. For debit cards, run transaction as credit, do not use PIN. Offer valid from 10/29/2021. Offer only applies to purchases over 100. Maximum individual reward 250 dollars. The business may change or end the Offer at any time up to the point of purchase without notice.",
        "requiresActivation": false,
        "basic": false,
        "details": {
          "startDate": 1635547965,
          "minPurchaseAmount": 100,
          "hasSchedule": false,
          "scheduleType": "INCLUDE",
          "schedule": {},
          "hasDefault": false,
          "userRedemptionRenewalIntervalType": "DAY",
          "dynamic": false
        }
      }
    ]
  },
  {
    "figgId": 44609,
    "name": "Offer Test Venue - c2a",
    "latitude": 34.03662109375,
    "longitude": -118.25993347167969,
    "distance": 5.64,
    "thumbnailUrl": "https://test.mogl.com:444/images/business/businessDefault.png",
    "rating": 0,
    "ratingCount": 0,
    "offers": [
      {
        "figgId": 65470,
        "rewardType": "PERCENT",
        "rewardValue": 10,
        "notActivatedRewardType": "PERCENT",
        "rewardMax": 250,
        "finePrint": "Not all cards are eligible and not all transactions can be monitored. For debit cards, run transaction as credit, do not use PIN. Offer valid from 10/29/2021. Offer requires user activation prior to each purchase. Offer must remain activated at time of purchase. Offers must be reactivated before the offered can be redeemed again. Confirm before purchase. Maximum individual reward 250 dollars. The business may change or end the Offer at any time up to the point of purchase without notice.",
        "requiresActivation": true,
        "basic": false,
        "details": {
          "startDate": 1635538332,
          "hasSchedule": false,
          "scheduleType": "INCLUDE",
          "schedule": {},
          "hasDefault": false,
          "userRedemptionRenewalIntervalType": "DAY",
          "dynamic": false
        }
      }
    ]
  },
  {
    "figgId": 44611,
    "name": "Offer Test Venue - minPurchase",
    "latitude": 34.03662109375,
    "longitude": -118.25993347167969,
    "distance": 5.64,
    "thumbnailUrl": "https://test.mogl.com:444/images/business/businessDefault.png",
    "rating": 0,
    "ratingCount": 0,
    "offers": [
      {
        "figgId": 65471,
        "rewardType": "PERCENT",
        "rewardValue": 10,
        "notActivatedRewardType": "PERCENT",
        "rewardMax": 250,
        "finePrint": "Not all cards are eligible and not all transactions can be monitored. For debit cards, run transaction as credit, do not use PIN. Offer valid from 10/29/2021. Offer only applies to purchases over 100. Maximum individual reward 250 dollars. The business may change or end the Offer at any time up to the point of purchase without notice.",
        "requiresActivation": false,
        "basic": false,
        "details": {
          "startDate": 1635538349,
          "minPurchaseAmount": 100,
          "hasSchedule": false,
          "scheduleType": "INCLUDE",
          "schedule": {},
          "hasDefault": false,
          "userRedemptionRenewalIntervalType": "DAY",
          "dynamic": false
        }
      }
    ]
  },
  {
    "figgId": 12090,
    "name": "Offer Test Venue - maxUserSpend",
    "latitude": 33.99052047729492,
    "longitude": -118.47278594970703,
    "distance": 7.09,
    "thumbnailUrl": "https://test.mogl.com:444/images/business/businessDefault.png",
    "rating": 0,
    "ratingCount": 0,
    "offers": [
      {
        "figgId": 29977,
        "rewardType": "PERCENT",
        "rewardValue": 10,
        "notActivatedRewardType": "PERCENT",
        "rewardMax": 250,
        "finePrint": "Not all cards are eligible and not all transactions can be monitored. For debit cards, run transaction as credit, do not use PIN. Offer valid from 06/27/2019. A maximum user spend of 30.0 is qualified per redemption period. Maximum individual reward 250 dollars. The business may change or end the Offer at any time up to the point of purchase without notice.",
        "requiresActivation": false,
        "basic": false,
        "details": {
          "startDate": 1561670222,
          "hasSchedule": false,
          "scheduleType": "INCLUDE",
          "schedule": {},
          "hasDefault": false,
          "maxQualifiedUserSpendPerInterval": 30,
          "userRedemptionRenewalIntervalType": "DAY",
          "dynamic": false
        }
      }
    ]
  },
  {
    "figgId": 12091,
    "name": "Offer Test Venue - c2a",
    "latitude": 33.99052047729492,
    "longitude": -118.47278594970703,
    "distance": 7.09,
    "thumbnailUrl": "https://test.mogl.com:444/images/business/businessDefault.png",
    "rating": 0,
    "ratingCount": 0,
    "offers": [
      {
        "figgId": 29978,
        "rewardType": "PERCENT",
        "rewardValue": 10,
        "notActivatedRewardType": "PERCENT",
        "rewardMax": 250,
        "finePrint": "Not all cards are eligible and not all transactions can be monitored. For debit cards, run transaction as credit, do not use PIN. Offer valid from 06/27/2019. Offer requires user activation prior to each purchase. Offer must remain activated at time of purchase. Offers must be reactivated before the offered can be redeemed again. Confirm before purchase. Maximum individual reward 250 dollars. The business may change or end the Offer at any time up to the point of purchase without notice.",
        "requiresActivation": true,
        "basic": false,
        "details": {
          "startDate": 1561670230,
          "hasSchedule": false,
          "scheduleType": "INCLUDE",
          "schedule": {},
          "hasDefault": false,
          "userRedemptionRenewalIntervalType": "DAY",
          "dynamic": false
        }
      }
    ]
  },
  {
    "figgId": 12093,
    "name": "Offer Test Venue - authSettle",
    "latitude": 33.99052047729492,
    "longitude": -118.47278594970703,
    "distance": 7.09,
    "thumbnailUrl": "https://test.mogl.com:444/images/business/businessDefault.png",
    "rating": 0,
    "ratingCount": 0,
    "offers": [
      {
        "figgId": 29980,
        "rewardType": "PERCENT",
        "rewardValue": 10,
        "notActivatedRewardType": "PERCENT",
        "rewardMax": 250,
        "finePrint": "Not all cards are eligible and not all transactions can be monitored. For debit cards, run transaction as credit, do not use PIN. Offer valid from 06/27/2019. Maximum individual reward 250 dollars. The business may change or end the Offer at any time up to the point of purchase without notice.",
        "requiresActivation": false,
        "basic": true,
        "details": {
          "startDate": 1561670243,
          "hasSchedule": false,
          "scheduleType": "INCLUDE",
          "schedule": {},
          "hasDefault": false,
          "userRedemptionRenewalIntervalType": "DAY",
          "dynamic": false
        }
      }
    ]
  }
]
```

#### Potential Errors

- Could not parse json to an email
- Could not find user with email $email

### List Activated Figg Offers

Lists activated figg offers, this will not include always-on offers.

This api can return a max of 100 offers. There is an offset param that allows for grabbing offers deeper in the history.

Path: POST `/clo/offers/activated`

needsToken: true

#### Parameters

- offset: Number

#### Response

Array of offer link objects containing:

- figgId: Number - id given by figg for this linked offer
- offerId: Number - id of the activated offer
- status: String - status of the offer [ACTIVE, INACTIVE]
- dateAdded: Number - Date the offer was activated
- lastActivationDate: Number - Optional, The date that the link was last activated

##### Example

```json
[
  {
    "figgId": 103564,
    "offerId": 20968,
    "status": "ACTIVE",
    "dateAdded": 1635538934
  }
]
```

#### Potential Errors

- Could not parse json to an ListActivatedFiggOffersRequest
- Could not find user with email $email
- User does not have a figg account
- Offset cannot be less than 0

### Activate Figg Offer

Activates a click to activate offer for figg

Path: POST `/clo/offers/activate`

needsToken: true

#### Parameters

- offerId: Number - offer's id found when listing figg brands

#### Response

- result: Boolean - if the offer is now active

##### Example

```json
true
```

#### Potential Errors

- Could not parse json to a ActivateFiggOfferRequest
- Could not find user with email $email

### Activate All Figg Offers

Activates all offers for figg

Path: POST `/clo/offers/activateAll`

needsToken: true

#### Parameters

- zipCode: String
- distance: Number - in miles

#### Response

- result: Boolean - if any offers were activated

##### Example

```json
true
```

#### Potential Errors

- Could not parse json to a ActivateFiggOfferRequest
- Could not find user with email $email

## SVS Gift Cards

APIs for purchasing gift cards

their api docs:
https://stage-solutionsb2b-api.storedvalue.com/index.html

### List Products

Path: GET `/giftcards`

needsToken: optional - if it is set, it will show the user's referral bonus in the `satsBackPercentage`

#### Query String Params

- size: Number - Optional, number of items to return
- offset: Number - Optional, offset in the list of the items to return

#### Parameters

None

#### Response

Object containing arrays of products. Each array is named by the provider, since we only support SVS at the time, this
will be the only array.

The SVS array will be of card objects containing:

- id: String
- denominations: Array[Number] - if denominationType is Fixed, these are the only available denominations, if Variable,
  these are the upper and lower bounds
- name: String
- description: String
- terms: String - Not required
- disclaimer: String - Not required
- denominationType: String - [Fixed, Variable, VariableNoCents]
- deliveryTypes: Array[String] - [DigitalDelivery, Codes, PhysicalShipment, Links]
- media: Array[String]
- logo: String - URL to Brand's logo
- cost: Number
- satsBackPercentage: Number
- defaultSatsBackPercentage: Number
- isOpenLoop: Boolean
- categories: Array[String]
- cardType: String - this will always be `SVSCard`

##### Example

```json
{
  "svs": [
    {
      "id": "SVI1023235",
      "denominations": [
        0.01,
        10000
      ],
      "name": "Visa",
      "description": "<p>The Visa eReward Card is a convenient and flexible way to recognize employees and encourage customer loyalty. </p>",
      "disclaimer": "<p>Visa eReward Card is issued by MetaBank®, N.A., member FDIC, pursuant to a license from Visa U.S.A. Inc. Terms and conditions apply to eReward Cards. See Cardholder Agreement for details. NO CASH OR ATM ACCESS. Visa eReward Card is distributed and serviced by InComm Financial Services, Inc., which is licensed as a Money Transmitter by the New York State Department of Financial Services.&nbsp;</p>",
      "denominationType": "Variable",
      "deliveryTypes": [
        "DigitalDelivery",
        "Links",
        "Codes"
      ],
      "media": [
        {
          "Name": "fp01",
          "Path": "https://d13080yemosbe2.cloudfront.net/Images/GiftCardFaceplates/External/SVI1023235_fp01.png"
        }
      ],
      "cost": 0,
      "satsBackPercentage": 3,
      "defaultSatsBackPercentage": 3,
      "categories": [
        "Popular",
        "Others",
        "Automotive",
        "Children",
        "Clothing",
        "Dining",
        "Electronics and Gaming",
        "Entertainment",
        "Food and Drink",
        "Gifts",
        "Groceries",
        "Health & Beauty",
        "Home & Office",
        "Pets",
        "Sports & Outdoors",
        "Travel",
        "Utilities"
      ],
      "cardType": "SVSCard",
      "isOpenLoop": true,
      "logo": "https://static.independent.co.uk/s3fs-public/thumbnails/image/2018/01/30/08/flat-earth-stock.jpg"
    },
    {
      "id": "SVR1020492",
      "denominations": [
        5,
        500
      ],
      "name": "The Container Store",
      "description": "",
      "terms": "This eGift Card is issued by TCS Gift Card Services, LLC and is redeemable for merchandise at any of The Container store locations, at containerstore.com or by calling 800-733-3532.  Use of this eGift Card constitutes acceptance of the following terms and condition.  This eGift Card is not redeemable for cash (except where required by law).  This eGift Card may not be re-sold or bartered.  Protect this eGift Card like cash.  We will not replace the remaining value on a lost, stolen or damaged eGift Card.  For balance information inquire at any store location, containerstore.com or call 877-877-0032.  This eGift Card will be honored until fully redeemed.  Please treat this eGift Card like cash and safeguard it accordingly.",
      "denominationType": "Variable",
      "deliveryTypes": [
        "DigitalDelivery",
        "Links",
        "Codes"
      ],
      "media": [
        {
          "Name": "fp01",
          "Path": "https://d13080yemosbe2.cloudfront.net/Images/GiftCardFaceplates/External/Managed/CONTAINER_1020493.png"
        }
      ],
      "cost": 0,
      "satsBackPercentage": 10,
      "defaultSatsBackPercentage": 10,
      "categories": [
        "Others",
        "Home & Office"
      ],
      "cardType": "SVSCard",
      "isOpenLoop": false,
      "logo": "https://static.independent.co.uk/s3fs-public/thumbnails/image/2018/01/30/08/flat-earth-stock.jpg"
    },
    {
      "id": "SVR1020504",
      "denominations": [
        5,
        500
      ],
      "name": "GameStop",
      "description": "",
      "terms": "This gift card is redeemable only for the purchase of merchandise only in the U.S. at GameStop, ThinkGeek, EB Games, Babbage’s, and Planet X stores and online at GameStop.com.  Card does not expire or impose any fees.  Except where required by law, it may not be returned, redeemed for cash, or applied as payment on any account, and will not be replaced if lost or stolen.  Not responsible for unauthorized use.  This card is not a credit card or a debit card and carries no warranties, express or implied.  This card is issued by and represents solely the obligation of Marketing Control Services, Inc. (a Virginia corporation), which reserves the right to change these terms and conditions at any time.  Use or acceptance of this card constitutes acceptance of these terms and conditions.  To obtain your card balance, visit www.gamestop.com or call 1-888-818-2915.\r\nPurchases of gift cards never count towards promotional totals (e.g. $10 off of $30).  In order to take advantage of those promotions, customers must buy merchandise.  Purchases of gift cards do not accrue PowerUp Rewards Points.\r\n\r\nGameStop is a family of preferred destinations for gaming, collectibles and consumer electronics.  \r\n\t\t\r\nTo find a store near you visit GameStop.com \r\n",
      "denominationType": "Variable",
      "deliveryTypes": [
        "DigitalDelivery",
        "Links",
        "Codes"
      ],
      "media": [
        {
          "Name": "fp01",
          "Path": "https://d13080yemosbe2.cloudfront.net/Images/GiftCardFaceplates/External/Managed/GameStop_1020505.png"
        }
      ],
      "cost": 0,
      "satsBackPercentage": 7.5,
      "defaultSatsBackPercentage": 7.5,
      "categories": [
        "Gifts",
        "Electronics and Gaming",
        "Entertainment"
      ],
      "cardType": "SVSCard",
      "isOpenLoop": false,
      "logo": "https://static.independent.co.uk/s3fs-public/thumbnails/image/2018/01/30/08/flat-earth-stock.jpg"
    }
  ]
}
```

#### Potential Errors

- None (unless we or SVS are down or something)

### List Offers for User

Path: GET `/svs/offers-for-user`

needsToken: true

#### Parameters

None

#### Response

Object containing arrays of products. Each array is named by the provider, since we only support SVS at the time, this
will be the only array.

The SVS array will be of card objects containing:

- id: String
- denominations: Array[Number]
- name: String
- description: String
- terms: String - Not required
- disclaimer: String - Not required
- denominationType: String
- deliveryTypes: Array[String] - [DigitalDelivery, Codes, PhysicalShipment, Links]
- media: Array[String]
- logo: String - URL to Brand's logo
- cost: Number
- satsBackPercentage: Number
- defaultSatsBackPercentage: Number
- isOpenLoop: Boolean
- categories: Array[String]
- cardType: String - this will always be `SVSCard`

##### Example

```json
{
  "svs": [
    {
      "id": "SVI1023235",
      "denominations": [
        0.01,
        10000
      ],
      "name": "Visa",
      "description": "<p>The Visa eReward Card is a convenient and flexible way to recognize employees and encourage customer loyalty. </p>",
      "disclaimer": "<p>Visa eReward Card is issued by MetaBank®, N.A., member FDIC, pursuant to a license from Visa U.S.A. Inc. Terms and conditions apply to eReward Cards. See Cardholder Agreement for details. NO CASH OR ATM ACCESS. Visa eReward Card is distributed and serviced by InComm Financial Services, Inc., which is licensed as a Money Transmitter by the New York State Department of Financial Services.&nbsp;</p>",
      "denominationType": "Variable",
      "deliveryTypes": [
        "DigitalDelivery",
        "Links",
        "Codes"
      ],
      "media": [
        {
          "Name": "fp01",
          "Path": "https://d13080yemosbe2.cloudfront.net/Images/GiftCardFaceplates/External/SVI1023235_fp01.png"
        }
      ],
      "cost": 0,
      "satsBackPercentage": 3,
      "defaultSatsBackPercentage": 3,
      "categories": [
        "Popular",
        "Others",
        "Automotive",
        "Children",
        "Clothing",
        "Dining",
        "Electronics and Gaming",
        "Entertainment",
        "Food and Drink",
        "Gifts",
        "Groceries",
        "Health & Beauty",
        "Home & Office",
        "Pets",
        "Sports & Outdoors",
        "Travel",
        "Utilities"
      ],
      "cardType": "SVSCard",
      "isOpenLoop": true,
      "logo": "https://static.independent.co.uk/s3fs-public/thumbnails/image/2018/01/30/08/flat-earth-stock.jpg"
    },
    {
      "id": "SVR1020492",
      "denominations": [
        5,
        500
      ],
      "name": "The Container Store",
      "description": "",
      "terms": "This eGift Card is issued by TCS Gift Card Services, LLC and is redeemable for merchandise at any of The Container store locations, at containerstore.com or by calling 800-733-3532.  Use of this eGift Card constitutes acceptance of the following terms and condition.  This eGift Card is not redeemable for cash (except where required by law).  This eGift Card may not be re-sold or bartered.  Protect this eGift Card like cash.  We will not replace the remaining value on a lost, stolen or damaged eGift Card.  For balance information inquire at any store location, containerstore.com or call 877-877-0032.  This eGift Card will be honored until fully redeemed.  Please treat this eGift Card like cash and safeguard it accordingly.",
      "denominationType": "Variable",
      "deliveryTypes": [
        "DigitalDelivery",
        "Links",
        "Codes"
      ],
      "media": [
        {
          "Name": "fp01",
          "Path": "https://d13080yemosbe2.cloudfront.net/Images/GiftCardFaceplates/External/Managed/CONTAINER_1020493.png"
        }
      ],
      "cost": 0,
      "satsBackPercentage": 10,
      "defaultSatsBackPercentage": 10,
      "categories": [
        "Others",
        "Home & Office"
      ],
      "cardType": "SVSCard",
      "isOpenLoop": false,
      "logo": "https://static.independent.co.uk/s3fs-public/thumbnails/image/2018/01/30/08/flat-earth-stock.jpg"
    },
    {
      "id": "SVR1020504",
      "denominations": [
        5,
        500
      ],
      "name": "GameStop",
      "description": "",
      "terms": "This gift card is redeemable only for the purchase of merchandise only in the U.S. at GameStop, ThinkGeek, EB Games, Babbage’s, and Planet X stores and online at GameStop.com.  Card does not expire or impose any fees.  Except where required by law, it may not be returned, redeemed for cash, or applied as payment on any account, and will not be replaced if lost or stolen.  Not responsible for unauthorized use.  This card is not a credit card or a debit card and carries no warranties, express or implied.  This card is issued by and represents solely the obligation of Marketing Control Services, Inc. (a Virginia corporation), which reserves the right to change these terms and conditions at any time.  Use or acceptance of this card constitutes acceptance of these terms and conditions.  To obtain your card balance, visit www.gamestop.com or call 1-888-818-2915.\r\nPurchases of gift cards never count towards promotional totals (e.g. $10 off of $30).  In order to take advantage of those promotions, customers must buy merchandise.  Purchases of gift cards do not accrue PowerUp Rewards Points.\r\n\r\nGameStop is a family of preferred destinations for gaming, collectibles and consumer electronics.  \r\n\t\t\r\nTo find a store near you visit GameStop.com \r\n",
      "denominationType": "Variable",
      "deliveryTypes": [
        "DigitalDelivery",
        "Links",
        "Codes"
      ],
      "media": [
        {
          "Name": "fp01",
          "Path": "https://d13080yemosbe2.cloudfront.net/Images/GiftCardFaceplates/External/Managed/GameStop_1020505.png"
        }
      ],
      "cost": 0,
      "satsBackPercentage": 7.5,
      "defaultSatsBackPercentage": 7.5,
      "categories": [
        "Gifts",
        "Electronics and Gaming",
        "Entertainment"
      ],
      "cardType": "SVSCard",
      "isOpenLoop": false,
      "logo": "https://static.independent.co.uk/s3fs-public/thumbnails/image/2018/01/30/08/flat-earth-stock.jpg"
    }
  ]
}
```

#### Potential Errors

- None (unless we or SVS are down or something)

### Get User Limits

To see how much of the user's limit they've spent on this product

Path: POST `/svs/limits`

needsToken: true

#### Parameters

- productId: String

#### Response

- isOpenLoop: Boolean
- monthlySpent: Number
- weeklySpent: Number
- dailySpent: Number
- monthlyLimit: Number
- weeklyLimit: Number
- dailyLimit: Number
- singleLimit: Number

##### Example

```json
{
  "isOpenLoop": false,
  "monthlySpent": 400,
  "weeklySpent": 300,
  "dailySpent": 100,
  "monthlyLimit": 150000,
  "weeklyLimit": 50000,
  "dailyLimit": 20000,
  "singleLimit": 2000
}
```

#### Potential Errors

- Could not parse json to a GetUserLimitsRequest

### Quote Gift Card

Used for getting the cost of a gift card

Path: POST `/svs/quote-card`

needsToken: true

#### Parameters

- productId: String
- cardValue: Number
- quantity: Number
- purchaseType: String - [Lightning, CreditCard] - currently must be Lightning
- shippingMethodId: String - Optional, from List Shipping methods

#### Response

- usdCost: Number
- satsCost: Number
- satsBackPercentage: Number
- satsBack: Number
- bitcoinPrice: Number

##### Example

```json
{
  "usdCost": 10,
  "satsCost": 22412,
  "satsBackPercentage": 7.5,
  "satsBack": 1680,
  "bitcoinPrice": 44618.71
}
```

#### Potential Errors

- Could not parse json to a QuoteSVSGiftCardRequest
- Invalid auth token
- Missing auth token
- No SVS product with id $id
- Invalid cardValue for product
- No user found with userId
- Invalid shipping method id in request

### Create Invoice

Used for purchasing a gift card with Lightning

Path: POST `/svs/create-invoice`

needsToken: true

#### Parameters

- productId: String
- cardValue: Number
- quantity: Number

#### Response

- orderId: Number
- invoice: String
- satsBack: Number

##### Example

```json
{
  "orderId": 1,
  "invoice": "lnbc23410n1pserperpp59qeu5p2d6stcsfkt3w4sl4hj5d3f798vd2d8k2p0nx2xpfaxhwlqdq6fag975j92324yn3qgfhhgw3qvccqzpgxqzfvsp54eqs65gdgxmzx779l5kd4dq2tlhwwcna69382tl80f5fsz7hzu3q9qyyssqjhxudpjlu6amzc3vayhfulpty4dt0scl6js8ur7ftcn3nvhdv32r2y890tm5dedfjmu70njluhk6gscjs4kmnngps2rzgt34tuvzhzcq886f9e",
  "satsBack": 100
}
```

#### Potential Errors

- Could not parse json to a SVSCreateInvoiceRequest
- No SVS product with id $id
- Invalid cardValue for product
- No user found with userId
- An order of $purchaseAmount will bring you to $combinedMonthlyAmount which is over the monthly limit $MONTHLY_LIMIT
- An order of $purchaseAmount will bring you to $combinedWeeklyAmount which is over the weekly limit $WEEKLY_LIMIT
- An order of $purchaseAmount will bring you to $combinedDailyAmount which is over the daily limit $DAILY_LIMIT
- $purchaseAmount is larger than the individual order limit $singleLimit

### Create Invoice for Gift

Used for purchasing a gift card with Lightning for a gift

Path: POST `/svs/create-gift-invoice`

needsToken: true

#### Parameters

- productId: String
- cardValue: Number
- quantity: Number
- email: String
- to: String
- from: String
- message: String - Optional

#### Response

- orderId: Number
- invoice: String
- satsBack: Number

##### Example

```json
{
  "orderId": 1,
  "invoice": "lnbc23410n1pserperpp59qeu5p2d6stcsfkt3w4sl4hj5d3f798vd2d8k2p0nx2xpfaxhwlqdq6fag975j92324yn3qgfhhgw3qvccqzpgxqzfvsp54eqs65gdgxmzx779l5kd4dq2tlhwwcna69382tl80f5fsz7hzu3q9qyyssqjhxudpjlu6amzc3vayhfulpty4dt0scl6js8ur7ftcn3nvhdv32r2y890tm5dedfjmu70njluhk6gscjs4kmnngps2rzgt34tuvzhzcq886f9e",
  "satsBack": 100
}
```

#### Potential Errors

- Could not parse json to a SVSCreateGiftInvoiceRequest
- Invalid email
- No SVS product with id $id
- Invalid cardValue for product
- No user found with userId
- An order of $purchaseAmount will bring you to $combinedMonthlyAmount which is over the monthly limit $MONTHLY_LIMIT
- An order of $purchaseAmount will bring you to $combinedWeeklyAmount which is over the weekly limit $WEEKLY_LIMIT
- An order of $purchaseAmount will bring you to $combinedDailyAmount which is over the daily limit $DAILY_LIMIT
- $purchaseAmount is larger than the individual order limit $singleLimit

### Create Invoice for Physical Delivery

Used for purchasing a gift card with Lightning for physical delivery

Path: POST `/svs/create-physical-invoice`

needsToken: true

#### Parameters

- productId: String
- cardValue: Number
- quantity: Number
- shippingMethodId: String
- recipient: String
- addressLine1: String
- addressLine2: String - Optional
- addressLine3: String - Optional
- city: String
- country: String - Two-letter code
- state: String - Two-letter code
- zip: String

#### Response

- orderId: Number
- invoice: String
- satsBack: Number

##### Example

```json
{
  "orderId": 1,
  "invoice": "lnbc23410n1pserperpp59qeu5p2d6stcsfkt3w4sl4hj5d3f798vd2d8k2p0nx2xpfaxhwlqdq6fag975j92324yn3qgfhhgw3qvccqzpgxqzfvsp54eqs65gdgxmzx779l5kd4dq2tlhwwcna69382tl80f5fsz7hzu3q9qyyssqjhxudpjlu6amzc3vayhfulpty4dt0scl6js8ur7ftcn3nvhdv32r2y890tm5dedfjmu70njluhk6gscjs4kmnngps2rzgt34tuvzhzcq886f9e",
  "satsBack": 100
}
```

#### Potential Errors

- Could not parse json to a SVSCreatePhysicalInvoiceRequest
- Invalid shipping method id in request
- Invalid zip code in request
- No SVS product with id $id
- Invalid cardValue for product
- No user found with userId
- An order of $purchaseAmount will bring you to $combinedMonthlyAmount which is over the monthly limit $MONTHLY_LIMIT
- An order of $purchaseAmount will bring you to $combinedWeeklyAmount which is over the weekly limit $WEEKLY_LIMIT
- An order of $purchaseAmount will bring you to $combinedDailyAmount which is over the daily limit $DAILY_LIMIT
- $purchaseAmount is larger than the individual order limit $singleLimit

### Invoice Status

Checking the status if an invoice has been paid.

If paid, returns the claim data, otherwise, returns an error.

Path: POST `/svs/invoice-status`

needsToken: true

#### Parameters

- invoice: String

#### Response

- cardType: String - Always "SVS"
- id: Number - TBC's id for this order
- name: String - Name of company
- date: Number - Epoch second of when order was created
- isOpenLoop: Boolean
- amountUsd: Number - USD value of the purchased card
- amountSats: Number - Amount of sats charged for the card
- btcPrice: Number - The bitcoin price at the time of the purchase
- archived: Boolean - if the user has archived this card
- status: String - [Unpaid, Pending, Completed, Cancelled, Sent, Claimed, SentToFulfillment, Shipped]
- paymentType: String - [Lightning, CreditCard]
- activityType: String - always PurchasedGiftCard
- claimData: SVSGiftCardClaimData - Optional

SVSGiftCardClaimData:

- claimLink: String - Optional, link to claim gift card
- barcodePath: String - Optional, link to image of barcode
- barcodeChars: String - Optional, characters that represent the barcode
- barcodeType: String - type of barcode [None, Code128, QR, PDF417, Aztec, ITF, _2D, Code39, Code93]
- codes: Array[Code]

Code:

- label: String - Optional
- value: String

##### Example

```json
{
  "cardType": "SVS",
  "id": 1,
  "productId": "SVR1020504",
  "name": "GameStop",
  "date": 1638761037,
  "amountUsd": 50.00,
  "amountSats": 131504,
  "satsBack": 250,
  "btcPrice": 50000,
  "archived": false,
  "status": "Completed",
  "paymentType": "Lightning",
  "activityType": "PurchasedGiftCard",
  "claimData": {
    "barcodePath": "https://stage-bc.egifter.com/?q=252210036108000008114052189129184108005199060058201028173022082133063207176138149027110181052026123053038068146123131045113238048057084034011195237049114160115245013203102167161084119161029014164070129180247076171039079019044224070132036109",
    "barcodeType": "Code128",
    "codes": [
      {
        "label": "Code",
        "value": "8611795736152316"
      }
    ]
  }
}
```

#### Potential Errors

- Could not parse json to a SVSInvoiceStatusRequest
- Invoice does not originate from TBC
- Invoice has not been paid
- Invoice is not associated with a svs gift card order

### List Purchased Cards

Returns all the gift cards the user has purchased, sorted by the date descending

Path: GET `/user/gitftcards`

needsToken: true

#### Query String Params

- size: Number - Optional, number of items to return
- offset: Number - Optional, offset in the list of the items to return

#### Parameters

None

#### Response

Object containing arrays of products. Each array is named by the provider, since we only support SVS at the time, this
will be the only array.

The SVS array will be of card objects containing:

- cardType: String - Always "SVS" for
- id: Number - TBC's id for this order
- name: String - Name of company
- date: Number - Epoch second of when order was created
- isOpenLoop: Boolean
- amountUsd: Number - USD value of the purchased card
- amountSats: Number - Amount of sats charged for the card
- btcPrice: Number - The bitcoin price at the time of the purchase
- archived: Boolean - if the user has archived this card
- status: String - [Unpaid, Pending, Completed, Cancelled, Sent, Claimed, SentToFulfillment, Shipped]
- paymentType: String - [Lightning, CreditCard]
- activityType: String - always PurchasedGiftCard
- claimData: SVSGiftCardClaimData

SVSGiftCardClaimData:

- claimLink: String - Optional, link to claim gift card
- barcodePath: String - Optional, link to image of barcode
- barcodeChars: String - Optional, characters that represent the barcode
- barcodeType: String - type of barcode [None, Code128, QR, PDF417, Aztec, ITF, _2D, Code39, Code93]
- codes: Array[Code]

Code:

- label: String - Optional
- value: String

##### Example

```json
{
  "svs": [
    {
      "cardType": "SVS",
      "id": 1,
      "productId": "SVR1020504",
      "name": "GameStop",
      "date": 1638761037,
      "amountUsd": 50.00,
      "amountSats": 131504,
      "satsBack": 250,
      "btcPrice": 50000,
      "archived": false,
      "status": "Completed",
      "paymentType": "Lightning",
      "activityType": "PurchasedGiftCard",
      "claimData": {
        "barcodePath": "https://stage-bc.egifter.com/?q=252210036108000008114052189129184108005199060058201028173022082133063207176138149027110181052026123053038068146123131045113238048057084034011195237049114160115245013203102167161084119161029014164070129180247076171039079019044224070132036109",
        "barcodeType": "Code128",
        "codes": [
          {
            "label": "Code",
            "value": "8611795736152316"
          }
        ]
      }
    }
  ]
}
```

#### Potential Errors

- Missing token
- Invalid token
- No user associated with token

### List Shipping methods

Returns all available shipping methods for SVS cards

Path: GET `/svs/shipping-methods`

needsToken: false

#### Parameters

None

#### Response

- result: Array[SVSShippingMethod]

SVSShippingMethod:

- id: String
- carrier: String - Optional
- description: String - Optional
- cost: Number - Optional
- shippingType: String - [DirectDelivery, Bulk]

##### Example

```json
[
  {
    "id": "F2DA",
    "carrier": "",
    "description": "Two Day Delivery",
    "cost": 28.00,
    "shippingType": "Bulk"
  }
]
```

#### Potential Errors

- Missing token
- Invalid token
- No user associated with token

### Archive Gift card

Archives a gift card if it currently unarchived. Unarchives a gift card if it currently archived.

Path: POST `/svs/archive-gift-card`

needsToken: true

#### Parameters

- cardId: Number - Same id returned in List Purchased Cards

#### Response

- cardType: String - Always "SVS"
- id: Number - TBC's id for this order
- name: String - Name of company
- date: Number - Epoch second of when order was created
- isOpenLoop: Boolean
- amountUsd: Number - USD value of the purchased card
- amountSats: Number - Amount of sats charged for the card
- btcPrice: Number - The bitcoin price at the time of the purchase
- archived: Boolean - if the user has archived this card
- status: String - [Unpaid, Pending, Completed, Cancelled, Sent, Claimed, SentToFulfillment, Shipped]
- paymentType: String - [Lightning, CreditCard]
- activityType: String - always PurchasedGiftCard
- claimData: SVSGiftCardClaimData

SVSGiftCardClaimData:

- claimLink: String - Optional, link to claim gift card
- barcodePath: String - Optional, link to image of barcode
- barcodeChars: String - Optional, characters that represent the barcode
- barcodeType: String - type of barcode [None, Code128, QR, PDF417, Aztec, ITF, _2D, Code39, Code93]
- codes: Array[Code]

Code:

- label: String - Optional
- value: String

##### Example

```json
{
  "cardType": "SVS",
  "id": 1,
  "productId": "SVR1020504",
  "name": "GameStop",
  "date": 1638761037,
  "amountUsd": 50.00,
  "amountSats": 131504,
  "satsBack": 250,
  "btcPrice": 50000,
  "archived": false,
  "status": "Completed",
  "paymentType": "Lightning",
  "activityType": "PurchasedGiftCard",
  "claimData": {
    "barcodePath": "https://stage-bc.egifter.com/?q=252210036108000008114052189129184108005199060058201028173022082133063207176138149027110181052026123053038068146123131045113238048057084034011195237049114160115245013203102167161084119161029014164070129180247076171039079019044224070132036109",
    "barcodeType": "Code128",
    "codes": [
      {
        "label": "Code",
        "value": "8611795736152316"
      }
    ]
  }
}
```

#### Potential Errors

- Could not parse json to a ArchiveGiftCardRequest
- Could not find order with given orderId
- Order does not belong to current user
- Order has not been completed

## Test Utility Apis

These are apis that should not be used in production but are useful for testing.

### Mark Invoice as Paid

Marks a Lightning invoice as paid. This will be useful for testing purchasing gift cards with lightning.

Path: POST `/util/invoice/markAsPaid`

needsToken: false

#### Parameters

- invoice: String

#### Response

- result: Boolean - Should always be true

##### Example

```json
true
```

#### Potential Errors

- Invoice does not originate from TBC

### Drop Database

Drops the entire database

Path: POST `/util/drop-db`

needsToken: false

#### Parameters

- password: String

#### Response

- result: Boolean - Should always be true

##### Example

```json
true
```

#### Potential Errors

- Incorrect password

### Get Email Json

If using the email `cgeobkmd@mailparser.io` (aliases can be used ie `cgeobkmd+my-alias@mailparser.io`)
emails will be sent to mailparser.io and sent back to a webhook and stored.

You can use this api to get the data of those emails for testing.

Path: POST `/util/get-email-json`

needsToken: false

#### Parameters

- email: String

#### Response

- result: Array[EmailJson] - Array of email data, sorted by `received_at_timestamp` descending

EmailJson:

- id: String - HexString
- subject: String
- body: String
- from_name: String
- from_address: String
- to_name: String
- to_address: String
- received_at_timestamp: Number - Epoch second email was received

##### Example

```json
[
  {
    "id": "f271cb126bc0924b60518a3623b5358f",
    "subject": "The Bitcoin Company: Confirm Email",
    "body": "Hello,\n\nHere's your unique link to confirm your email:\n\nhttps://wvpad8ocv2.execute-api.us-east-2.amazonaws.com/dev/email-confirmation?email=cgeobkmd%2Btest%40mailparser.io&id=300&code=1R58TU\n\nYou received this email from Two Twenty Two, Inc.. If you would like to unsubscribe, [click here](https://manage.kmail-lists.com/subscriptions/unsubscribe?a=Viqw8t&c=01FV0RW6RF4DF7SDW63MHB0YZD&k=82b01ecedf7bafda60353b6d5607c25b&m=Tepncx&r=5SmAYrE).",
    "from_name": "The Bitcoin Company",
    "from_address": "noreply@thebitcoincompany.com",
    "to_name": "cgeobkmd+test@mailparser.io",
    "to_address": "cgeobkmd+test@mailparser.io",
    "received_at_timestamp": 1643924854
  }
]
```

#### Potential Errors

- Incorrect password

### Get Bitcoin Price

Path: GET `/util/btc-price`

needsToken: false

#### Parameters

None

#### Response

- result: Number - Current BTC/USD price

##### Example

```json
44573.10
```

#### Potential Errors

None

### Get Bitcoin Price Change

Path: GET `/util/btc-price-change`

needsToken: false

#### Parameters

None

#### Response

- result: Number - % change in bitcoin price in last 24 hours

##### Example

```json
3.24
```

#### Potential Errors

None

### Get Info

Path: GET `/util/get-info`

needsToken: false

#### Parameters

None

#### Response

- appVariation: String
- countryCode: String
- openLoopAvailable: Boolean
- faqLink: String
- supportLink: String
- feedbackLink: String
- termsLink: String
- privacyLink: String
- minWithdrawal: Number
- referralBonus: Number
- signUpBonus: SignUpBonuses
- categories: Array[String] - possible brand categories
- nodeUri: String - URI to the TBC Lightning Node

SignUpBonuses:

- anon: Number - number of sats the user receives for anon signup
- email: Number - number of sats the user receives for email signup

##### Example

```json
{
  "appVariation": "0.1",
  "countryCode": "US",
  "openLoopAvailable": false,
  "faqLink": "https://thebitcoincompany.com/faq",
  "supportLink": "https://thebitcoincompany.com/support",
  "feedbackLink": "https://www.thebitcoincompany.com/feedback",
  "termsLink": "https://thebitcoincompany.com/terms",
  "privacyLink": "https://thebitcoincompany.com/privacy",
  "nodeUri": "026ec3e3438308519a75ca4496822a6c1e229174fbcaadeeb174704c377112c331@44.238.235.124:9735",
  "minWithdrawal": 50000,
  "referralBonus": 1000,
  "signUpBonus": {
    "anon": 100,
    "email": 5000
  },
  "categories": [
    {
      "name": "Popular",
      "logoLink": "???"
    },
    {
      "name": "Others",
      "logoLink": "???"
    },
    {
      "name": "Automotive",
      "logoLink": "???"
    },
    {
      "name": "Children",
      "logoLink": "???"
    },
    {
      "name": "Clothing",
      "logoLink": "???"
    },
    {
      "name": "Dining",
      "logoLink": "???"
    },
    {
      "name": "Electronics and Gaming",
      "logoLink": "???"
    },
    {
      "name": "Entertainment",
      "logoLink": "???"
    },
    {
      "name": "Food and Drink",
      "logoLink": "???"
    },
    {
      "name": "Gifts",
      "logoLink": "???"
    },
    {
      "name": "Groceries",
      "logoLink": "???"
    },
    {
      "name": "Health & Beauty",
      "logoLink": "???"
    },
    {
      "name": "Home & Office",
      "logoLink": "???"
    },
    {
      "name": "Pets",
      "logoLink": "???"
    },
    {
      "name": "Sports & Outdoors",
      "logoLink": "???"
    },
    {
      "name": "Travel",
      "logoLink": "???"
    },
    {
      "name": "Utilities",
      "logoLink": "???"
    },
    {
      "name": "Bitcoin",
      "logoLink": "???"
    }
  ]
}
```


## Admin

Functions to do with admin stuff

### Admin Auth

Password on test env is: password

Path: POST `/admin/login`

needsToken: false

#### Parameters

- password: String
- userId: Number, Optional - used for logging in as a user

#### Response

- result: String - the admin token

##### Example

```json
"eyJ0eXAiOiJKV1QiLCJeGciOiJIUzUxMiJ9.gIqC7SSb1OxvzeEAlq-F-gOPEuz5O2O_3smBM5c5mv7obeg5z7gqjosA0astIkAjvzW2CUkqCPyD6Oucyv5XTw"
```

#### Potential Errors

Incorrect password

### Look up user

Looks up user by email or username

Path: POST `/admin/find-user`

needsToken: true

#### Parameters

- username: String, Optional
- email: String, Optional

#### Response

- result: String - the admin token

##### Example

```json
{
  "id": 1,
  "email": "carman@thebitcoincompany.com",
  "username": "benthecarman",
  "emailConfirmed": false,
  "completedOnboarding": false,
  "balance": 21000,
  "pendingBalance": 0
}
```

#### Potential Errors

- Cannot find user
