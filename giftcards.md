# Gift Cards

This section primarily includes our API for listing the available gift cards in our catalogue.

APIs for purchasing balance top-ups and gift cards are detailed [here](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https%3A%2F%2Fapi.dev.thebitcoincompany.com%2Fopenapi%2Fapi-docs%2Fswagger.json#/Purchase).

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
