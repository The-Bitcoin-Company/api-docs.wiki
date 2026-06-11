# Gift Cards

## Integration Options
We provide two main ways to integrate our gift cards service (each with a different profit model for you):

1. **Reseller Model:** You purchase our cards via your TBC account and then resell these to your users (ie, all card orders funnel through your single account, which lets us set a higher than usual discount/reward rate on your account and you therefore always get a cut of the sale). For example, depending on your volume, we could set a discount/reward rate of 1% for our Visa cards, which means that would be your portion of every Visa sale. It's up to you if you pass any of that on to your users. This reseller model which can only be done via an [API integration](https://github.com/The-Bitcoin-Company/api-docs/wiki/gift-cards/#api-integration). This model also requires you to KYB with us prior to your launch.
2. **Referral Model:** Your users set up their own accounts (while using your referral code) and all gift card purchases are managed through their individual user accounts. You get referral rewards for any purchases your referred users make. More specifically, by default, you get 1% of whatever rewards your referred users earn, although we can increase your referral reward rate to a higher level (eg, 10%). This referral model can be done either via an [API integration](https://github.com/The-Bitcoin-Company/api-docs/wiki/gift-cards/#api-integration) or [embedding our app via iFrame or WebView](https://github.com/The-Bitcoin-Company/api-docs/wiki/gift-cards#embed-integration). This model does not require you to KYB with us.

Please keep in mind the nuance in the Referral Model - that is, you get a cut of the **rewards** your referred users earn. Each user's rewards can vary depending on the gift card brands they purchase, the promotions we run, and how many referrals that user has (ie, because user rewards increase if they have more referrals). For this reason, most of our partners go with the Reseller Model instead, due to the improved profit model (ie, you get a predictable % of each sale, based on the discount/rewards we agree to set for you); it's also a cleaner model as you're simply setting up and using a single account.

If you would like to utilize our APIs, then continue to the [API Integration section below](https://github.com/The-Bitcoin-Company/api-docs/wiki/gift-cards/#api-integration). Alternatively, if you would like to embed our UI in your own application, then check out the [Embed Integration section below](https://github.com/The-Bitcoin-Company/api-docs/wiki/gift-cards/#embed-integration).

<br>

## KYB/KYC Requirements and Purchase Limits

Without KYB/KYC, we automatically enforce:
1. Gift card limits (ie, up to 2,000 USD for closed loop [eg, Walmart, Amazon] and 1,000 USD for open loop [eg, Visa & Mastercard]). 
2. Daily account limits (up to 10,000 USD per user per day).

These per-card and per-day limits are set in alignment with [FinCEN's Prepaid Access / Stored Value Exemption](https://www.fincen.gov/news/news-releases/fincen-issues-prepaid-access-final-rule).

If you KYB, then your daily account limit becomes unlimited. Additionally, by KYB'ing, you get access to higher value open loop cards (specifically our US-Only Visa product) - these are accessible for your KYB'd business or for any of your users who have also KYC'd. These $1,001-$10,000 US-Only Visa cards aren't accessible via our API yet - we currently deal with those orders out-of-band. They can be handy if you're paying bills or making large purchases with our cards.

**If you're reselling our cards, then you must KYB with us prior to your launch.** Your users do not need to KYC, as long as no individual user is buying more than $10,000 USD in cards per day from you. If an individual user ends up buying more than that, then you need to KYC them (and we need access to this information). In practice, most users do not need to KYC, given they can stack multiple cards up to the $10,000 daily limit (eg, an individual user buying 10x $1,000 cards per day is allowed and requires no KYC for them).

Contact us if you need to KYB your business or KYC any of your users - we will provide our standard KYB/KYC form.

<br>

### Serviceable Countries

Our gift card service is not available in the following countries: Cuba, Iran, North Korea, Russia, Syria, or Ukraine. 

If you are using our Referral Model integration, then we automatically block these countries for you. If you are using our Reseller Model, then you must implement your own geo-restrictions (eg, IP-based) so these countries cannot purchase any of our gift cards.

Regarding specifically our International Visa and Mastercards, these are not available in the following countries: Afghanistan, Albania, Algeria, Andorra, Angola, Antarctica, Armenia, Ascension Island, Azerbaijan, Bahrain, Bangladesh, Belarus, Benin, Bhutan, Bouvet Island, Brunei, Cambodia, Cameroon, Canary Islands, Tristan da Cunha, Chad, Christmas Island, Cocos Islands, Clipperton Island, Ceuta and Melilla, Cuba, Curaçao, Cyprus, Czechia, Democratic Republic of the Congo, Diego Garcia, Djibouti, Egypt, Eritrea, Estonia, Eswatini, Ethiopia, French Guiana, French Polynesia, French Southern Territories, Ghana, Guernsey, Heard Island and McDonald Islands, Holy See, Hong Kong, Indonesia, Iran, Iraq, Isle of Man, Italy, Ivory Coast, Jordan, Kazakhstan, Kenya, Kuwait, Kyrgyzstan, Laos, Lebanon, Lesotho, Liberia, Libya, Macao, Madagascar, Malaysia, Mali, Mauritius, Mayotte, Mongolia, Montenegro, Montserrat, Morocco, Mozambique, Myanmar, Namibia, Nauru, Nepal, New Caledonia, Nicaragua, Niger, Nigeria, Niue, North Korea, Norway, Pakistan, Palau, Palestine, Qatar, North Macedonia, Republic of the Congo, Romania, Rwanda, Saudi Arabia, Serbia, Somalia, South Sudan, Sri Lanka, Sudan, Suriname, Svalbard and Jan Mayen, Sweden, Syria, Taiwan, Tajikistan, Tanzania, Timor-Leste, Togo, Tokelau, Tonga, Trinidad and Tobago, Tunisia, Turkey, Turkmenistan, Turks and Caicos Islands, Tuvalu, Uganda, Ukraine, United Arab Emirates, Uzbekistan, Venezuela, Vietnam, Western Sahara, Yemen, Zambia, Zimbabwe, Åland Islands, or Kosovo. 

Note that some of these countries are not allowed to access our International Visa and Mastercards because they are prohibited by the card issuer (and you can find this prohibited list in the checkout terms for our Visa and Mastercard products), while others should not access our International Visa and Mastercards due to user reports of difficulty redeeming and spending the cards in those locations. If you are using our Referral Model integration, then we automatically block these countries for you. If you are using our Reseller Model, then you must implement your own geo-restrictions (eg, IP-based) so these countries cannot purchase our International Visa or Mastercards.

<br>

## Payment Methods

Payment for each gift card order is handled automatically via our infrastructure (ie, at the end of the checkout process we will present an invoice to be paid to complete the order).

In regards to payments in the Reseller Model, there are currently two options:

1. You pay by bitcoin (on-chain or LN) for each order.
2. You pre-fund your account with TBC credit (denominated in USD), which you then use to pay for each order. You can [top-up your TBC credit balance by generating and paying a top-up invoice with bitcoin](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/Purchase/balanceTopUpRoute). Alternatively, you can top-up your TBC credit balance manually by sending us a fiat bank transfer (eg, USD via Wire or ACH).

In terms of payments in the Referral Model, these are completed automatically and directly by each individual user (ie, not you). Users can pay with bitcoin directly, or they can top-up their TBC credit balance using bitcoin and then spend from their TBC credit balance. 

<br>

## Sandbox - Testing Payments and Withdrawals

To pay gift card invoices generated in our sandbox, you can use an on-chain or Lightning wallet connected to your Mutinynet node. To set up a Mutinyney wallet and node, follow the instructions below:

- Connect a Lightning-enabled wallet (eg, [Zeus](https://zeusln.com/) or [RideTheLightning](https://www.ridethelightning.info/)) to your Mutinynet node. You can set up a free Mutinynet node via [Voltage](https://voltage.cloud) if you do not have one.
- Create a Lightning invoice on your Mutinynet wallet for an amount like 1-2m sats, then pay the invoice using the [Mutinynet Faucet](https://faucet.mutinynet.com) - this will automatically set up a channel between your Mutinynet node and the faucet node.
- Generate an on-chain receiving address on your Mutinynet wallet, then pay to this address using the [Mutinynet Faucet](https://faucet.mutinynet.com).
- Pay our sandbox on-chain or Lightning invoice.
- Optionally, you can set up channels between your Mutinynet node and ours:
    - **TBC Clearnet node**: `029fd9e50c7c3edfc439b6e4182ca2550c415139a2277be3fa52b6c1942984a15b@3.136.126.142:9735`
    - **TBC Tor node**: `0379742cb3ae9f356acc5617168162d36d237f0c1a55988defbb4444fde603cdb6@xhugcr7c6ijrlxebzjujyibhnbgf4hntjpkeni6ytonro2w7hkb6fcyd.onion:9375`

In terms of sandbox withdrawals, you can only withdraw your sats reward balance via Lightning (Mutinynet). On-chain withdrawals will not work in our sandbox, as we have some static on-chain validations that prevent withdrawals outside of Mainnet. Additionally, our on-chain withdrawal queue is currently not active in our sandbox environment.

<br>

## API Integration

### Authentication Endpoints

To create an account, log in, reset your password, and manage your access tokens, please see our [**Authentication** docs](https://github.com/The-Bitcoin-Company/api-docs/wiki/gift-cards-%E2%80%90-authentication).

<br>

### Account Management Endpoints

To manage an existing user account (eg, update username, change email, check purchase history, etc), please see our [**Account Management** docs](https://github.com/The-Bitcoin-Company/api-docs/wiki/gift-cards-%E2%80%90-account-management).

<br>

### Gift Card Purchasing Endpoints

In terms of **Gift Card Purchasing** endpoints, our API docs are [here](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https%3A%2F%2Fapi.dev.thebitcoincompany.com%2Fopenapi%2Fapi-docs%2Fswagger.json#/Purchase). The main endpoints are:
- [get a list of available gift cards](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/Purchase/listGiftCards)
- [create a TBC credit balance top-up order](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/Purchase/balanceTopUpRoute)
- [create a gift card order with TBC credit balance and/or sats reward balance as the payment method](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/Purchase/giftCardPurchaseBalanceRoute)
- [create a gift card order with bitcoin as the payment method](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/Purchase/giftCardPurchaseBitcoinRoute) (you can also apply your TBC credit balance and/or sats reward balance towards this order - a bitcoin invoice will be presented for whatever amount is left owing after your balance is applied to the order)
- [check the status of an order paid via bitcoin on-chain](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/Purchase/getAddressStatus)
- [check the status of an order paid via bitcoin Lightning](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/Purchase/getInvoiceStatus)

<br>

### Rewards Withdrawal Endpoints

In regards to our **Withdrawal** endpoints, our API docs are [here](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https%3A%2F%2Fapi.dev.thebitcoincompany.com%2Fopenapi%2Fapi-docs%2Fswagger.json#/Withdrawal). The main endpoints are:
- [request sats reward balance withdrawal](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https%3A%2F%2Fapi.dev.thebitcoincompany.com%2Fopenapi%2Fapi-docs%2Fswagger.json#/Withdrawal/queueWithdrawal)
- [get withdrawal history](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https%3A%2F%2Fapi.dev.thebitcoincompany.com%2Fopenapi%2Fapi-docs%2Fswagger.json#/Withdrawal/getWithdrawalHistory)

<br>

## Embed Integration

There are two options for embedding the TBC Gift Card app into your application. 

The first option is more complicated and not our recommended option, but it does support user authentication. This option is available to mobile app integrations only, and it supports email/password, LNURL Auth, and Auth 47 Paynym authentication methods. For this option, you will embed https://app.thebitcoincompany.com/giftcard inside of a WebView in your mobile app.

**NOTE:** As of Dec 2023, it appears that LN Auth authentication on iOS does not work in an embedded WebView due to iOS App Store restrictions.

The second option is our recommended option - it's available for both mobile and web apps, and it's easier overall because it does not require your users to do any authentication. For this option, embed https://embed.thebitcoincompany.com/giftcard in an iFrame or WebView.

<br>

### Load iFrame or WebView

Load https://app.thebitcoincompany.com/giftcard in a WebView or https://embed.thebitcoincompany.com/giftcard in an iFrame or WebView.

If you want users to be attributed with your referral code, use https://app.thebitcoincompany.com/giftcard?ref=code or https://embed.thebitcoincompany.com/giftcard?ref=code (where `code` is your TBC referral code).

<br>

### Authentication

This is only relevant for the first embed integration option. We support logging in with email/password (https://app.thebitcoincompany.com/login), LNURL Auth (https://app.thebitcoincompany.com/lnurl/login), or Auth 47/Paynym (https://app.thebitcoincompany.com/auth47/login).

<br>

### Listen for the Order

When the user goes to checkout, we send the order invoice details using window.parent.postMessage. The invoice details object holds the lightning invoice and on-chain address:

```javascript
{
  invoice: lnbc258755...,
  address: bitcoin:bc1qyh...dzu?amount=0.00258755
}
```

Catch the invoice using an event listener and handle the payment in your app:

```javascript
window.addEventListener('message', function (event) {
  const invoiceData = event.data
  /* Handle payment of invoice */
}
```

Once the payment is handled, if you used the first embed integration option then the TBC App will show the order details page - the url will look like `https://app.thebitcoincompany.com/cards/{orderId}`. If you used the second integration option, then the card will be emailed to the user. Cards will be available immediately if the user paid with lightning, otherwise the user will have to wait for a confirmation if they paid on-chain.
