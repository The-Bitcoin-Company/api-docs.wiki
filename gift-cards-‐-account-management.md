# Gift Cards - Account Management

These API endpoints relate to managing an existing user account. All response examples are in JSON and the response container as described in [home](https://github.com/The-Bitcoin-Company/api-docs/wiki/home) is not included.

<br> 

## Profile

- [get user profile](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/v2/docs/swagger.json#/Users/get_giftcard_user) (returns user account info, including balances, email, username, referral stats, and notification settings)
- [update user profile](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/v2/docs/swagger.json#/Users/update_giftcard_profile) (update one or more user profile fields, such as username, email, name, preferred country/language, lightning address, and notification settings)

<br>

## Gift Card Orders

- [get all gift card orders](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/v2/docs/swagger.json#/Giftcards/list_user_giftcards) (returns summary detail of completed gift card orders)
- [get specific gift card order](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/v2/docs/swagger.json#/Giftcards/get_giftcard_order) (returns full order details, including the claim codes once the order is complete)
- [archive or unarchive gift card order](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/v2/docs/swagger.json#/Giftcards/archive_giftcard)

<br>

## Account Activity

## Get User Withdrawal History

- [get user withdrawal history](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/Withdrawal/getWithdrawalHistory)

## Get User Referral History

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

**Example**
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

<br>

**Note:** Summary referral data (eg, number of referrals and lifetime referral rewards) is also returned by the above-mentioned [get user profile](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/v2/docs/swagger.json#/Users/get_giftcard_user) endpoint.

<br>

## Get User Limits

To see how much of the user's limit they've spent.

Request: `POST <server-url>/svs/limits`

needsToken: true

### Parameters

- productId: String

### Response

- isOpenLoop: Boolean
- monthlySpent: Number
- weeklySpent: Number
- dailySpent: Number
- monthlyLimit: Number
- weeklyLimit: Number
- dailyLimit: Number
- singleLimit: Number

**Example**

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

### Potential Errors

- Could not parse json to a GetUserLimitsRequest

<br>

## Request Email Confirmation Code
Allows a user to confirm their email address by sending them an email with a confirmation code.

Request: `POST <server-url>/users/request-email-code`

needsToken: true

### Parameters

- email: String

### Response

Null

**Example**
```json
null
```

### Potential Errors

- Could not parse json to a DeliveryAddress
- Email already confirmed
- Email does not match user's email

<br> 

## Request Email Reset Link

Sends email with reset link. If the user clicks the link their email will be changed and confirmed.

Request: `POST <server-url>/users/request-change-email`

needsToken: true

### Parameters

- email: String

### Response

None

**Example**
```json
null
```

### Potential Errors

- Could not parse json to a RequestEmailCodeRequest

<br> 

## List Favorite Brands

Request: `GET <server-url>/users/favorite/brands`

needsToken: true

### Parameters

None

### Response

- result: Array[String] - List of Favorite brands

**Example**

```json
[
  "GameStop",
  "Amazon"
]
```

## Add Favorite Brands

Request: `POST <server-url>/users/favorite/brands/add`

needsToken: true

### Parameters

- brandNames: Vector[String]

### Response

- result: Array[String] - List of Favorite brands

**Example**

```json
[
  "GameStop",
  "Amazon"
]
```

<br> 

## Remove Favorite Brands

Request: `POST <server-url>/users/favorite/brands/remove`

needsToken: true

### Parameters

- brandName: String

### Response

- result: Array[String] - List of Favorite brands

**Example**

```json
[
  "GameStop",
  "Amazon"
]
```
