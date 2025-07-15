# Remittances

Note that this standalone Wiki page is about our Remittance APIs. If you are looking for our documentation regarding our gift cards and prepaid cards, then please see the separate Wiki pages [here](https://github.com/The-Bitcoin-Company/api-docs/wiki).

## Remittance API Documentation

### Remittance
In terms of **Remittance**, our API docs are [here](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/remittance). The main endpoints you will use are:
- [getting a list of the payout currencies available to your organization](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/remittance/supportedLud22CurrenciesRoute)
- [getting a list of payout methods available for a specific currency](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/remittance/supportedLud22PayoutOptionsRoute)
- [creating a remittance invoice](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/remittance/createLud22InvoiceRoute)
- [getting the status of an existing remittance invoice](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/remittance/getInvoiceRoute)
- [getting a refund for a failed remittance](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/remittance/refundLud22InvoiceRoute)
- [creating a report for your organization's remittance activity](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/remittance/remittanceReportRoute)

### Organization
We also have some in-development **Organization Management** endpoints documented [here](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/organization). The main Organization endpoints you will use are simply:
- [creating your organization's API credentials](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/organization/createApiCredentialsRoute)
- [deleting your organization's API credentials](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/organization/deleteApiCredentialsRoute)

You will see other Organization endpoints exist regarding:
- [creating/updating organization users](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/organization/upsertOrganizationUserRoute)
- [deleting organization users](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/organization/deleteOrganizationUserRoute)
- [creating a spread account](https://api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/organization/upsertOrganizationSpreadAccountRoute) (ie, used if you do not already collect a spread/fee via your own platform)

Note that the Organization endpoints are a work-in-progress and not necessary to get remittances working (ie, [the Remittance docs linked above](api.dev.thebitcoincompany.com/openapi/ui/?url=https://api.dev.thebitcoincompany.com/openapi/api-docs/swagger.json#/remittance) cover sending remittances end-to-end).