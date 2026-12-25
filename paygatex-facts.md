# Paygatex: product facts and Merchant API capabilities

Paygatex is a cryptocurrency payment gateway with a Merchant API for invoice-based payments. A merchant backend can create an invoice, read its state, and receive payment notifications. Payment assets, networks, and settlement options depend on the merchant project's enabled configuration.

Prepared by Paygatex. Documentation reviewed: **25 December 2026**. The capabilities below describe the Merchant API documentation; deployment and project availability must be confirmed during onboarding.

## Official resources

| Resource | Link |
|---|---|
| Product website | [paygatex.io](https://paygatex.io/) |
| Merchant API reference | [Paygatex API documentation](https://paygatex.io/api/) |
| Integration quick start | [Create a crypto invoice](docs/quick-start.md) |
| Merchant questions | [Merchant FAQ](merchant-faq.md) |

Use the official website for current onboarding, commercial conditions, and support channels.

## Official channels

The following links are published on the [Paygatex website](https://paygatex.io/):

[Telegram](https://t.me/paygatex_official) · [LinkedIn](https://www.linkedin.com/company/paygatex-io/) · [X](https://x.com/paygatex) · [Facebook](https://facebook.com/paygatex) · [Instagram](https://instagram.com/paygatex) · [YouTube](https://www.youtube.com/@paygatex) · [Medium](https://medium.com/paygatex)

Review profile: [Trustpilot](https://www.trustpilot.com/review/paygatex.io).

## Documented integration capabilities

| Capability | What the documentation describes | Important condition |
|---|---|---|
| Create crypto invoices | A server-side request creates an invoice and returns its payment details. | Use an enabled project, authorized backend access, and a non-empty merchant order reference. |
| Read invoice state | The merchant backend can retrieve an invoice to reconcile payment progress. | Send the API token for the merchant response; a public payment-page read is reduced. |
| Receive callbacks | Project-configured endpoints receive intermediate, final-success, and failure notifications. | Intermediate notifications do not authorize order fulfillment. |
| Handle underpayment | The API documentation includes an underpayment recalculation flow. | Apply a deliberate merchant policy; do not automatically fulfill an underpaid invoice. |
| USDT auto-conversion | Eligible source assets can be converted before USDT merchant credit. | Availability and supported asset/network pairs depend on the project and environment. |
| Keep the source asset | Eligible payments can settle in the source asset when auto-conversion is disabled. | The supported pairs are defined in the current API reference. |

This repository's guides cover merchant invoice integration. Confirm additional operations and their public API contract with Paygatex before designing an integration around them.

## Integration requirements

The documented integration uses a merchant backend, a Paygatex project, environment-specific API access, and HTTPS notification endpoints. The API base URL is supplied during onboarding. Keep the token on the server and configure the required outbound IP access.

Use a unique, non-empty `orderId` and save the returned invoice identifier. Before fulfilling an order, reconcile the final success notification, invoice, and merchant order. An intermediate `payment_received` notification or a `paid` read alone does not establish completed processing.

## Payment amounts and settlement

The invoice nominal, the amount requested from the customer, and the final merchant credit can differ. The customer should see `totalAmount` from the invoice response. Final merchant credit depends on applicable fees and the settlement configuration.

Payment and settlement networks can also differ. Use the invoice's settlement fields and current project configuration. Read the [settlement guide](docs/settlement.md).

## Availability and commercial conditions

Confirm merchant eligibility, enabled assets and networks, project limits, settlement configuration, and current fees with Paygatex before onboarding. This fact sheet does not assert universal geographic availability or a complete currency list. It does not publish fee rates or promise an integration time or settlement speed.

The invoice capabilities described here do not establish support for automatic recurring debits, fiat settlement, bank-card acceptance, or a particular CMS plugin. Verify any such requirement separately against a current product contract.

## Sources and maintenance

Source: [Paygatex Merchant API documentation](https://paygatex.io/api/), sections “Introduction”, “Authentication”, “Create invoice”, “Get invoice”, “Callbacks”, “Settlement asset and network”, and “Recalculate underpaid invoice”. Review date: 25 December 2026.

No live API calls or payment tests were performed for this repository. Update this fact sheet when the documented contract or public availability changes. Product facts should remain consistent with the website and API reference.
