# Remittance

This is a standalone Wiki page about our Remittance APIs. If you are looking for documentation regarding our gift cards and prepaid cards, then please see the separate Wiki pages [here](https://github.com/The-Bitcoin-Company/api-docs/wiki/gift-cards).

<br>

## Remittance API Documentation

### Remittance Endpoints
In terms of **Remittance** endpoints, our API docs are [here](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/remittance). The main endpoints are:
- [getting a list of the payout currencies available to your organization](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/remittance/supportedLud22CurrenciesRoute)
- [getting a list of payout methods available for a specific currency](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/remittance/supportedLud22PayoutOptionsRoute)
- [creating a remittance invoice](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/remittance/createLud22InvoiceRoute)
- [getting the status of an existing remittance invoice](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/remittance/getInvoiceRoute)
- [getting a refund for a failed remittance](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/remittance/refundLud22InvoiceRoute)
- [creating a report for your organization's remittance activity](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/remittance/remittanceReportRoute)

<br>

### Organization Endpoints
We also have some in-development **Organization Management** endpoints documented [here](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/organization). The main endpoints are:
- [creating your organization's API credentials](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/organization/createApiCredentialsRoute)
- [deleting your organization's API credentials](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/organization/deleteApiCredentialsRoute)

Less frequently used Organization endpoints are:
- [creating/updating organization users](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/organization/upsertOrganizationUserRoute)
- [deleting organization users](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/organization/deleteOrganizationUserRoute)
- [creating/updating a spread account](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/organization/upsertOrganizationSpreadAccountRoute) (ie, used if you do not already collect a spread/fee via your own platform)

Note that the Organization endpoints are a work-in-progress and not necessary to get remittances working (ie, [the Remittance docs](api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/remittance) cover sending remittances end-to-end).

<br>

## Sandbox Environment

### Sandbox - Gaining Access and Initial Setup

If you would like access to our remittance sandbox environment, then the steps are:

1. A representative of your organization must sign up a sandbox account via our [account sign-up endpoint](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/Authentication/createUser) or [web app](https://app.dev.thebitcoincompany.com/signup) (you will not need to use the web app moving forward - this is just an easy way to sign up an account).
2. Let us know the email used to sign up to our sandbox and we will then add the account to a remittance organization we create in your entity name.
3. We will share the initial API credentials (ie, API Key + API Secret) and the Webhook PSK for your remittance organization so you can begin using our sandbox endpoints.
4. For good security practice, you should [create new API credentials](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/organization/createApiCredentialsRoute) and [delete the old/initial API credentials](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/organization/deleteApiCredentialsRoute) for your organization. Just be mindful the API Secret will only display once when you first generate it, so be sure to record it!
5. Optionally, you can set a [default callback URL for webhook notifications](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/remittance/subscribeWebhookRoute) for your organization, although you can alternatively submit the callback URL individually at the time of each invoice creation too.

<br>

### Sandbox - Testing Payments (Pay-ins and Pay-outs)

For BRL pay-outs, you can use the following sandbox Pix Key to send to: `1a717532-2ae7-4b11-b1bd-2ff5559f4d52`

For MXN pay-outs, there is no specific sandbox CLABE to send to, although a fictitious CLABE with valid formatting is: `002010222222222225`

In terms of paying the Lightning invoices generated in our sandbox, there are two options:

1. Settle the sandbox invoice using our [invoice settle endpoint](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/remittance/settleLud22InvoiceRoute).
2. Pay the invoice via a Lightning wallet connected to your Mutinynet node. To set up a Mutinyney Lightning wallet and node, follow the instructions below:

- Connect a Lightning wallet (eg, [Zeus](https://zeusln.com/) or [RideTheLightning](https://www.ridethelightning.info/)) to your Mutinynet node. You can set up a free Mutinynet node via [Voltage](https://voltage.cloud) if you do not have one.
- Create a Lightning invoice on your Mutinynet wallet for an amount like 1-2m sats, then pay the invoice using the [Mutinynet Faucet](https://faucet.mutinynet.com) - this will automatically set up a channel between your Mutinynet node and the faucet node.
- Pay our sandbox Lightning invoice.
- Optionally, you can set up channels between your Mutinynet node and ours:
    - **TBC Clearnet node**: `029fd9e50c7c3edfc439b6e4182ca2550c415139a2277be3fa52b6c1942984a15b@3.136.126.142:9735`
    - **TBC Tor node**: `0379742cb3ae9f356acc5617168162d36d237f0c1a55988defbb4444fde603cdb6@xhugcr7c6ijrlxebzjujyibhnbgf4hntjpkeni6ytonro2w7hkb6fcyd.onion:9375`

Note that we currently do not have sandbox infrastructure that allows you to force a transaction failure. We will add this in future though.

<br>

## Production Environment

### Production - Gaining Access and Initial Setup

If you would like access to our remittance production environment, then the steps are:

1. Complete our KYB process and sign our commercial Agreement. Reach out to your main TBC contact or email us at support@thebitcoincompany.com to start that process.
2. A representative of your organization must sign up a production account via our [account sign-up endpoint](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/Authentication/createUser) or [web app](https://app.thebitcoincompany.com/signup) (you will not need to use the web app moving forward - this is just an easy way to sign up an account).
3. Let us know the email used to sign up to our production environment and we will then add the account to a remittance organization we create in your entity name.
4. We will share the initial API credentials (ie, API Key + API Secret) and the Webhook PSK for your remittance organization so you can begin using our production endpoints.
5. For good security practice, you should [create new API credentials](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/organization/createApiCredentialsRoute) and [delete the old/initial API credentials](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/organization/deleteApiCredentialsRoute) for your organization. Just be mindful the API Secret will only display once when you first generate it, so be sure to record it!
6. Optionally, you can set a [default callback URL for webhook notifications](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/remittance/subscribeWebhookRoute) for your organization, although you can alternatively submit the callback URL individually at the time of each invoice creation too.

<br>

### Production - KYB/KYC Requirements and Transaction Limits

You can find more detail about our KYB/KYC requirements and the corresponding per transaction and monthly volume limits in our Brazil VASP AML Policy (starting on page 7). Please contact us if you have not yet received our policy. Additionally, see the tables below for a summary.

<br>

#### Serviceable Countries

Our remittance service operates through our Brazil Virtual Asset Service Provider (VASP) entity.

We can currently only service **recipients** from Brazil and Mexico (ie, respectively, with either a Pix or SPEI receiving address). We will launch additional LatAm recipient currency support soon (eg, Argentine Peso and Colombian Peso).

Similarly, we can only support **senders** from Brazil, Mexico, Argentina, Colombia, and other LatAm countries. Note that we **do not** have MSB/MTL-type licenses in other jurisdictions (eg, US, CA UK, EU) - this means we cannot service senders from those locations. The only exception is if your company has MSB/MTL-type licenses in those other jurisdictions (or you are able to use equivalent third party licenses). In future, we will have the required licenses in places like the US, CA, and EU too, so if you're eventually looking at a sending flow from the US, CA, or EU to Brazil/Mexico, then we can provide that as well (just not currently).

<br>

#### KYB/KYC Requirements and Transaction Limits - Senders

| Level | Limit (USD) | KYC Info Needed |
|---------|------------------|--------------------------|
| 1 | Up to $2,999 per tx and/or $9,999 per month | Sender Name, Physical address, SSN-equivalent |
| 2 | Up to $49,999 per tx and/or $99,999 per month | Sender Name, Physical address, SSN-equivalent, DOB, and Govt-issued ID |
| 3 | Unlimited: >$49,999 per tx and/or >$99,999 per month | Sender Name, Proof of physical address, SSN-equivalent, DOB, Govt-issued ID, Selfie with ID, and Proof of income |

**Regarding your organization and your users (ie, senders):** if you KYB'd your organization to Level 2 (which is the default we collect in our KYB form), then your users (ie, senders) need to be KYC'd by you to at least Level 1. Note that we do not need your user KYC details up front, but do need access to these if laws or regulations necessitate it (eg, if we have an OFAC red flag during transaction screening, we may need to follow up with you to get more detail about the sender or recipient).

**You must monitor your users sending amounts to ensure they conform to the appropriate limit at all times (ie, Level 1 by default)!** We do not know which of your users is sending how much - we can only see your overall organization sending amounts. We will manually enforce your organization sending limit to Level 2 by default, unless you have KYB'd your organization to a higher level.

We can increase the sending limits for your organization and your users if needed (eg, moving your organization to Level 3 and/or your users to Level 2 or 3), but this will require further KYB/KYC in line with the above table. Contact us if you would like to request this.

<br>

#### KYB/KYC Requirements and Transaction Limits - Recipients

| Level | Limit (USD) | KYC Info Needed |
|---------|------------------|--------------------------|
| 1 | Up to $2,999 per tx and/or $9,999 per month | Recipient Name |
| 2 | Up to $49,999 per tx and/or $99,999 per month | Recipient Name & Physical address |
| 3 | Unlimited: >49,999 per tx and/or >$99,999 per month | Recipient Name, Physical address, DOB, SSN-equivalent, and Govt-issued ID |

**Regarding recipients:** we enforce Level 1 limits on recipients by default, specifically on their account number (eg, CLABE or PixKey). This is a hardcoded limit. We may allow certain recipients to be moved to higher limits (eg, to Level 2 or 3), but this will require further KYB/KYC in line with the above table. Contact us if you would like to request this.

<br>

In summary, we will monitor and enforce the aforementioned limits on your organization's per transaction and monthly sent volume, as well as for each recipient's per transaction and monthly received volume. On the other hand, **you must monitor your individual users (and enforce the appropriate limits) in terms of their per transaction and monthly sent volume!**

<br>

## General FAQs

### General - Webhook Status Updates

You can set a [default callback URL for all webhook notifications](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/remittance/subscribeWebhookRoute). Alternatively, you can set a callback URL at the time of [creating a remittance invoice](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/remittance/createLud22InvoiceRoute).

We send up to 3 webhook status updates for a remittance transaction. The event triggers and statuses sent are:

1. After we receive your LN payment: 
    1. paymentStatus: success
    2. payoutStatus: pending

2. After we complete (or fail to complete) the remittance payout:
    1. paymentStatus: success
    2. payoutStatus: success or failed (+ refund URL if failed)

3. If a transaction fails after it succeeds (eg, the receiving bank returns the remittance payout):
    1. paymentStatus: success
    2. payoutStatus: failed (+ refund URL)

We will send each webhook status update up to 12 times (using an exponential backoff, taking up to 72 hours for all 12 attempts) or until we receive a 200 response from your receiving endpoint.

Note that you can also use our [invoice endpoint](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/remittance/getInvoiceRoute) to query an invoice ID to verify the payment and payout statuses.

In regards to the specific webhook payload, this can be found in the Schemas section of our [API docs](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/remittance) under "LUD22WebhookPayload". See the image below.

<img width="738" height="415" alt="image" src="https://github.com/user-attachments/assets/5643d26c-c357-41a8-804b-c1139b730cb8" />

<br><br>

### General - Failed Remittance Payouts

If a remittance payout fails due to an insurmountable issue (eg, the recipient account details are incorrect or the recipient is over their bank account limit), then we immediately mark the transaction as failed and refundable, and we send a failed webhook status update accordingly. Refunds for failed transactions can be claimed via our [refund endpoint](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/remittance/refundLud22InvoiceRoute).

If a remittance payout fails due to a potentially temporary issue (eg, upstream service provider downtime), then we keep the transaction marked as pending and retry the transaction up to 10 times with an exponential backoff (taking up to 24 hours to complete all 10 tries). If we are still unable to complete the payout after all attempts, then we mark the transaction as failed and refundable, and we send a failed webhook status update at that point. Refunds for such transactions can also be claimed via our [refund endpoint](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/remittance/refundLud22InvoiceRoute) once their state moves from pending to failed and refundable.

<br>

### General - Spread Account (Optional)
A spread account is an **optional** and additional account you set up with us to collect a fee on every remittance transaction sent by your organization. This is useful when you do not already collect a fee via your own infrastructure. Note that the fee collected via our spread account is always in sats.

To set up and manage your spread account:
1. Sign up a new sandbox or production account via our [account sign-up endpoint](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/Authentication/createUser) or our [sandbox web app](https://app.dev.thebitcoincompany.com/signup) or [production web app](https://app.thebitcoincompany.com/signup).
2. [Configure your spread account](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/organization/upsertOrganizationSpreadAccountRoute) (please contact us if you do not have the numeric `userId` for your spread account - we can provide it).
3. You can view and withdraw your spread account sats balance by logging in with the email and password credentials for your spread account via our [sandbox web app](https://app.dev.thebitcoincompany.com/signup) or [production web app](https://app.thebitcoincompany.com/signup), or via our endpoints for [account login](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/Authentication/loginUser) and [requesting a withdrawal](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/Withdrawal/queueWithdrawal).
