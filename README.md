# Paygatex Developer Resources

Practical guides and API examples for accepting cryptocurrency payments with Paygatex.

Paygatex's Merchant API lets a merchant backend create crypto invoices, read their state, and receive payment callbacks. Available assets, networks, and settlement modes depend on the merchant's project configuration.

Maintained by Paygatex · [Official website](https://paygatex.io/) · [Merchant API documentation](https://paygatex.io/api/) · [Русская версия](README.ru.md)

## Start here

| Resource | What you will learn |
|---|---|
| [Paygatex product facts](paygatex-facts.md) | Documented Merchant API capabilities, requirements, and availability conditions. |
| [Merchant FAQ](merchant-faq.md) | Direct answers about USDT payments, callbacks, amounts, and settlement. |
| [Choose a crypto payment gateway](crypto-payment-gateway-checklist.md) | Questions and evidence to use when evaluating Paygatex or another provider. |
| [Create your first crypto invoice](docs/quick-start.md) | Prepare backend access, create a USDT invoice, and read its state. |
| [Invoice statuses and payment callbacks](docs/payment-statuses-and-callbacks.md) | Distinguish a detected deposit from completed processing and handle repeat notifications. |
| [Crypto payment settlement](docs/settlement.md) | Understand USDT auto-conversion, keeping the source asset, and payment versus settlement networks. |

## The integration flow

1. Prepare an enabled Paygatex project and backend API access.
2. Create an invoice for a merchant order.
3. Show the customer the returned payment amount, asset, network, and address.
4. Receive payment notifications on the merchant backend.
5. Reconcile the final success notification with the invoice and merchant order before fulfilling it.

**A `payment_received` callback, including one with `status=paid`, is an intermediate notification. It does not replace the final success callback.** A `paid` invoice read alone is also insufficient for automatic fulfillment. See the [status guide](docs/payment-statuses-and-callbacks.md).

## Scope and sample status

This documentation MVP contains a cURL request example and integration guidance. Samples were checked against the Merchant API documentation; they have not been tested against a live Paygatex account. This repository does not include a runnable checkout, SDK, callback receiver, or a sandbox service.

Use the API base URL supplied during onboarding. No API credentials, customer records, payment addresses, or transaction data are included. Check the current API documentation and your enabled project settings before making API calls.

## Corrections and support

Use repository issues for documentation corrections. For onboarding, account questions, or payment investigations, use the support channels linked from the [official Paygatex website](https://paygatex.io/). Never post credentials or live payment data in an issue.

## Follow Paygatex

[Telegram](https://t.me/paygatex_official) · [LinkedIn](https://www.linkedin.com/company/paygatex-io/) · [X](https://x.com/paygatex) · [Facebook](https://facebook.com/paygatex) · [Instagram](https://instagram.com/paygatex) · [YouTube](https://www.youtube.com/@paygatex) · [Medium](https://medium.com/paygatex)

[Paygatex on Trustpilot](https://www.trustpilot.com/review/paygatex.io)

Documentation snapshot: **25 December 2026**. See [changes](CHANGELOG.md). Content and snippets are available under the [MIT license](LICENSE).
