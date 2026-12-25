# Crypto payment settlement with Paygatex

The asset a customer pays and the asset credited to a merchant are not always the same. Regular Paygatex invoices can use USDT auto-conversion or retain the source asset, subject to the project's supported assets and configuration.

## Two documented settlement modes

| Mode | Meaning |
|---|---|
| USDT auto-conversion enabled | Eligible non-USDT payments are converted before USDT merchant credit. USDT payments do not need that conversion. |
| USDT auto-conversion disabled | Eligible payments remain in the source asset, subject to the supported asset/network pairs. |

The project's `autoConvertToUsdt` setting is fixed on the invoice when it is created. It is not a field to send in an ordinary create-invoice request to change one payment. Changes to the project setting apply to new invoices.

Availability depends on the environment and project. Refer to the current API documentation for the supported asset/network pairs instead of treating this guide as a complete currency list.

## Keep payment and settlement networks separate

| Concept | Where to look |
|---|---|
| Requested payment asset and network | The invoice's requested currency and its network. |
| Settlement asset | `settlementAssetCode`. |
| Settlement network | `settlementNetworkCode`. |

The settlement network may differ from the payment network. The settlement fields can initially be `null`; do not infer them from the incoming payment's network.

Populated settlement fields do not independently prove completion. Wait for the final success notification and reconcile the order and invoice, as described in the [status guide](payment-statuses-and-callbacks.md).

## Interpret amounts according to their purpose

- `amount` is the original invoice nominal.
- `totalAmount` is the amount the customer is asked to pay.
- `paid_amount` in an intermediate notification describes a detected payment in the source asset.
- `paid_amount` in final success describes the merchant result after applicable fees and conversion.

These are not interchangeable accounting values. Preserve decimal precision and use the project's actual fee and settlement configuration when reconciling an order.

## Keep separate product flows separate

The documented `isSwap=true` flow is a separate agreed crypto-to-crypto scenario. It is not equivalent to disabling USDT auto-conversion on a regular invoice.

This guide describes crypto settlement. It does not establish support for bank-card acceptance, fiat settlement, or automated recurring charges.

Source: [Paygatex Merchant API documentation](https://paygatex.io/api/), sections “Settlement asset and network”, “Create invoice”, and “Callbacks”. Documentation snapshot: 25 December 2026. Settlement flows have not been live-tested for this repository.
