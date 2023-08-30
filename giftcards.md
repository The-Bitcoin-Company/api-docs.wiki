# Gift Cards

**WARNING:** Parts of this documentation is out of date. We are working on updating it.

APIs for listing, quote, purchase and manage gift cards.

## List Products

Request: `GET <server-url>/giftcards`

needsToken: optional - if it is set, it will show the user's referral bonus in the `satsBackPercentage`

### Query String Params

- size: Number - Optional, number of items to return
- offset: Number - Optional, offset in the list of the items to return

### Parameters

None

### Response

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
- cardType: String

**Example**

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

### Potential Errors

- None (unless we or all our card providers are down or something)

## List Offers for User

Request: `GET <server-url>/svs/offers-for-user`

needsToken: true

### Parameters

None

### Response

Object containing arrays of products. Right now we only have products in the SVS category.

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
- cardType: String

**Example**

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

### Potential Errors

- None

## Quote Gift Card

Used for getting the cost of a gift card

Request: `POST <server-url>/svs/quote-card`

needsToken: true

### Parameters

- productId: String
- cardValue: Number
- quantity: Number
- purchaseType: String - [Lightning, CreditCard] - currently must be Lightning
- shippingMethodId: String - Optional, from List Shipping methods

### Response

- usdCost: Number
- satsCost: Number
- satsBackPercentage: Number
- satsBack: Number
- bitcoinPrice: Number

**Example**

```json
{
  "usdCost": 10,
  "satsCost": 22412,
  "satsBackPercentage": 7.5,
  "satsBack": 1680,
  "bitcoinPrice": 44618.71
}
```

### Potential Errors

- Could not parse json to a QuoteSVSGiftCardRequest
- Invalid auth token
- Missing auth token
- No SVS product with id $id
- Invalid cardValue for product
- No user found with userId
- Invalid shipping method id in request

## Create Invoice

Used for purchasing a gift card with Lightning

Request: `POST <server-url>/svs/create-invoice`

needsToken: true

### Parameters

- productId: String
- cardValue: Number
- quantity: Number

### Response

- orderId: Number
- invoice: String
- satsBack: Number

**Example**

```json
{
  "orderId": 1,
  "invoice": "lnbc23410n1pserperpp59qeu5p2d6stcsfkt3w4sl4hj5d3f798vd2d8k2p0nx2xpfaxhwlqdq6fag975j92324yn3qgfhhgw3qvccqzpgxqzfvsp54eqs65gdgxmzx779l5kd4dq2tlhwwcna69382tl80f5fsz7hzu3q9qyyssqjhxudpjlu6amzc3vayhfulpty4dt0scl6js8ur7ftcn3nvhdv32r2y890tm5dedfjmu70njluhk6gscjs4kmnngps2rzgt34tuvzhzcq886f9e",
  "satsBack": 100
}
```

### Potential Errors

- Could not parse json to a SVSCreateInvoiceRequest
- No SVS product with id $id
- Invalid cardValue for product
- No user found with userId
- An order of $purchaseAmount will bring you to $combinedMonthlyAmount which is over the monthly limit $MONTHLY_LIMIT
- An order of $purchaseAmount will bring you to $combinedWeeklyAmount which is over the weekly limit $WEEKLY_LIMIT
- An order of $purchaseAmount will bring you to $combinedDailyAmount which is over the daily limit $DAILY_LIMIT
- $purchaseAmount is larger than the individual order limit $singleLimit

## Create Invoice for Gift

Used for purchasing a gift card with Lightning as a gift sent by email to the recipient.

Request: `POST <server-url>/svs/create-gift-invoice`

needsToken: true

### Parameters

- productId: String
- cardValue: Number
- quantity: Number
- email: String
- to: String
- from: String
- message: String - Optional

### Response

- orderId: Number
- invoice: String
- satsBack: Number

**Example**

```json
{
  "orderId": 1,
  "invoice": "lnbc23410n1pserperpp59qeu5p2d6stcsfkt3w4sl4hj5d3f798vd2d8k2p0nx2xpfaxhwlqdq6fag975j92324yn3qgfhhgw3qvccqzpgxqzfvsp54eqs65gdgxmzx779l5kd4dq2tlhwwcna69382tl80f5fsz7hzu3q9qyyssqjhxudpjlu6amzc3vayhfulpty4dt0scl6js8ur7ftcn3nvhdv32r2y890tm5dedfjmu70njluhk6gscjs4kmnngps2rzgt34tuvzhzcq886f9e",
  "satsBack": 100
}
```

### Potential Errors

- Could not parse json to a SVSCreateGiftInvoiceRequest
- Invalid email
- No SVS product with id $id
- Invalid cardValue for product
- No user found with userId
- An order of $purchaseAmount will bring you to $combinedMonthlyAmount which is over the monthly limit $MONTHLY_LIMIT
- An order of $purchaseAmount will bring you to $combinedWeeklyAmount which is over the weekly limit $WEEKLY_LIMIT
- An order of $purchaseAmount will bring you to $combinedDailyAmount which is over the daily limit $DAILY_LIMIT
- $purchaseAmount is larger than the individual order limit $singleLimit

## Create Invoice for Physical Delivery

Used for purchasing a gift card with Lightning for physical delivery

Request: `POST <server-url>/svs/create-physical-invoice`

needsToken: true

### Parameters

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

### Response

- orderId: Number
- invoice: String
- satsBack: Number

**Example**

```json
{
  "orderId": 1,
  "invoice": "lnbc23410n1pserperpp59qeu5p2d6stcsfkt3w4sl4hj5d3f798vd2d8k2p0nx2xpfaxhwlqdq6fag975j92324yn3qgfhhgw3qvccqzpgxqzfvsp54eqs65gdgxmzx779l5kd4dq2tlhwwcna69382tl80f5fsz7hzu3q9qyyssqjhxudpjlu6amzc3vayhfulpty4dt0scl6js8ur7ftcn3nvhdv32r2y890tm5dedfjmu70njluhk6gscjs4kmnngps2rzgt34tuvzhzcq886f9e",
  "satsBack": 100
}
```

### Potential Errors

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

## Invoice Status

Checking the status if an invoice has been paid.

If paid, returns the claim data, otherwise, returns an error.

Request: `POST <server-url>/svs/invoice-status`

needsToken: true

### Parameters

- invoice: String

### Response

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

**Example**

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

### Potential Errors

- Could not parse json to a SVSInvoiceStatusRequest
- Invoice does not originate from TBC
- Invoice has not been paid
- Invoice is not associated with a svs gift card order

## List Shipping methods

Returns all available shipping methods for SVS cards

Request: `GET <server-url>/svs/shipping-methods`

needsToken: false

### Parameters

None

### Response

- result: Array[SVSShippingMethod]

SVSShippingMethod:

- id: String
- carrier: String - Optional
- description: String - Optional
- cost: Number - Optional
- shippingType: String - [DirectDelivery, Bulk]

**Example**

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

### Potential Errors

- Missing token
- Invalid token
- No user associated with token
