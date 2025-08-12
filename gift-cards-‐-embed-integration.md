# Gift Cards - Embed Integration

There are two options for embedding the TBC Gift Card app into your application. 

The first option is more complicated and not our recommended option, but it does support user authentication. This option is available to mobile app integrations only, and it supports email/password, LNURL Auth, and Auth 47 Paynym authentication methods. For this option, you will embed https://app.thebitcoincompany.com/giftcard inside of a WebView in your mobile app.

**NOTE:** As of Dec 2023, it appears that LN Auth authentication on iOS does not work in an embedded WebView due to iOS App Store restrictions.

The second option is our recommended option - it's available for both mobile and web apps, and it's easier overall because it does not require your users to do any authentication. For this option, embed https://embed.thebitcoincompany.com/giftcard in an iFrame or WebView.

<br>

## Load iFrame or WebView

Load https://app.thebitcoincompany.com/giftcard in a WebView or https://embed.thebitcoincompany.com/giftcard in an iFrame or WebView.

If you want users to be attributed with your referral code, use https://app.thebitcoincompany.com/giftcard?ref=code or https://embed.thebitcoincompany.com/giftcard?ref=code (where `code` is your TBC referral code).

<br>

## Authentication

This is only relevant for the first option. We support logging in with email/password (https://app.thebitcoincompany.com/login), LNURL Auth (https://app.thebitcoincompany.com/lnurl/login), or Auth 47/Paynym (https://app.thebitcoincompany.com/auth47/login).

<br>

## Listen for the Order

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

Once the payment is handled, if you used the first integration option then the TBC App will show the order details page - the url will 	look like app.thebitcoincompany.com/cards/{orderId}. If you used the second integration option, then the card will be emailed to the user. Cards will be available immediately if the user paid with lightning, otherwise the user will have to wait for a confirmation if they paid on-chain.