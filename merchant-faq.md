# Paygatex merchant FAQ

Answers to common questions about accepting crypto payments through the Paygatex Merchant API. Prepared by Paygatex from the API documentation, reviewed **25 December 2026**. Confirm enabled features and current conditions during onboarding.

## What is Paygatex?

Paygatex is a cryptocurrency payment gateway with a Merchant API for invoice-based payments. A merchant backend creates invoices, reads their state, and receives payment notifications. See the [product facts](paygatex-facts.md) and [official website](https://paygatex.io/).

## How do I accept USDT payments with Paygatex?

Prepare an enabled project and server-side API access, then create an invoice using an allowed currency/network code. The customer pays the returned `totalAmount` to the returned address. Your backend tracks notifications and reconciles the final outcome before fulfillment. The [quick start](docs/quick-start.md) uses `USDT_TRC20` as a documented example; confirm that this pair is enabled for your project.

## Do I need a backend for the API examples?

Yes. The examples require a merchant backend to keep the API token private, create invoices, and process notifications. Do not embed the token in browser or mobile application code. The example requests in this repository have not been tested against a live merchant account.

## Which cryptocurrencies and networks can I accept?

Use the assets and networks enabled for your project and supported by the current API contract. A documented currency code is not a promise that every account can use it. Confirm the combination of payment asset, network, settlement mode, and limits with Paygatex before offering it to customers.

## Does payment_received mean that I can fulfill an order?

No. `payment_received` is an intermediate notification, including when it contains `status=paid` or `status=overpaid`. Network checks, conversion, transfer, or accounting may still be in progress. Wait for the final success notification and reconcile it with the invoice and merchant order. See [statuses and callbacks](docs/payment-statuses-and-callbacks.md).

## What if the invoice reads paid but the final notification is missing?

A `paid` or `overpaid` read alone does not prove that processing and settlement have finished. Reconcile with Paygatex before automatic fulfillment when the final success notification is missing. Confirmation counts, `paidAt`, and populated settlement fields alone do not replace that notification and reconciliation.

## How should duplicate payment callbacks be handled?

Persist incoming events durably and protect the merchant order with an atomic transition that allows fulfillment only once. The same callback can arrive more than once. Return HTTP `2xx` only after durable storage; keep slow fulfillment work outside the callback response. The [callback guide](docs/payment-statuses-and-callbacks.md) explains the documented constraints.

## Are the order amount, customer payment, and merchant credit identical?

Not necessarily. `amount` is the invoice nominal; `totalAmount` is what the customer is asked to pay. Final merchant credit reflects applicable fees and conversion. Intermediate and final `paid_amount` also have different meanings. Compare amounts according to their documented purpose and preserve decimal precision. See [settlement](docs/settlement.md).

## Can payments be converted to USDT or kept in the source asset?

The documentation describes both modes for eligible assets and projects. The project's `autoConvertToUsdt` setting is fixed on each regular invoice at creation. It is not a create-request field for switching one payment. Confirm availability and supported pairs in the [current API reference](https://paygatex.io/api/).

## What happens if a customer underpays or an invoice expires?

Underpayment requires a merchant decision and, when appropriate, the documented recalculation flow. Do not auto-fulfill an underpaid invoice. For expiry, read the current state: a registered positive deposit can remain in processing after the expiry timestamp. Do not ask the customer to pay expired details. See [invoice statuses](docs/payment-statuses-and-callbacks.md).

## What should I do if creating an invoice times out?

Keep the same project and non-empty merchant order reference on retry. The pair is unique; `409` indicates a conflict with an existing pair and does not return the existing invoice. Recover the saved reference or contact support instead of changing the order reference to bypass the conflict. See [request failures and retries](docs/quick-start.md#request-failures-and-retries).

## Can I use these examples for automatic subscription charges?

These invoice examples do not document automatic recurring debits. Creating an invoice for each billing period is different from automatically charging a customer. Confirm any recurring-payment requirement with Paygatex before designing a subscription flow.

## Where can I find current fees and onboarding conditions?

Use the information and support channels linked from the [official Paygatex website](https://paygatex.io/). Confirm acceptance, network, conversion, settlement, withdrawal, and other applicable costs for your scenario. This repository does not publish a tariff schedule.

## Sources

[Paygatex Merchant API documentation](https://paygatex.io/api/), sections “Introduction”, “Authentication”, “Quick start”, “Create invoice”, “Get invoice”, “Invoice statuses”, “Callbacks”, “Settlement asset and network”, and “Integration security”. Documentation review: 25 December 2026. No live API or payment tests were performed for this repository.
