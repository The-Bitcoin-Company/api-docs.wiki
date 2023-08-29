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

Request: `POST <server-url>/auth/request-reset-password`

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

Request: `POST <server-url>/auth/reset-password`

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

## Referral Activity

Request: `GET <server-url>/users/referral-activity`

needsToken: true

### Parameters

None

### Response

- result: Array[ReferralBonus]


ReferralBonus:

- id: Number
- date: Number
- amount: Number - in satoshis
- bonusType: String - [NewUser, SignUpBonus, PurchasedGiftCardBonus]

#### Example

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

## User Activity

Request: `GET <server-url>/users/activity`

needsToken: true

### Parameters

None

### Response

- result: Array[UserWithdrawal | ReferralBonus | SVSCard | RewardActivity]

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

RewardActivity:
- id: Long,
- rewardType: String
- rewardSubtype: String
- amount: Number - Optional reward amount in sats
- amountUsd: Number - Optional reward amount in USD
- date: Number - Epoch second of when reward was issued
- merchant: String - The merchant that issued the reward
- imageUrl: String - Optional logo image url
- transactionAmount: Number - Original transaction amount in USD
- description: String - Description of the reward activity
- surveyUrl: String - Optional survey url

Code:

- label: String - Optional
- value: String

#### Example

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

