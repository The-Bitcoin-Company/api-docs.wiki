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
