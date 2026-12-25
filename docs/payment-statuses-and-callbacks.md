# Paygatex invoice statuses and payment callbacks

Paygatex distinguishes a detected payment from completed processing. A `payment_received` callback is intermediate, even when it contains `status=paid` or `status=overpaid`. Fulfillment requires the final success notification and reconciliation with the invoice and merchant order.

## Understand each notification destination

| Project setting | Purpose |
|---|---|
| Success URL | Final success after payment processing. A non-empty `orderId` is required. |
| Failure URL | Expiry, AML block, or applicable processing failures. |
| General callback URL | Intermediate notifications, including `payment_received` and `underpaid`. |

The destination and payload contract matter. Do not invent a `type=success` field: the documented final success example does not require that field. Use the current API reference for exact payloads.

## Read invoice statuses in context

| API status | Meaning | Merchant action |
|---|---|---|
| `pending` | Waiting for a payment or processing a detected deposit. | Continue tracking. |
| `underpaid` | A detected payment is below the required amount under the applicable tolerance. | Apply your underpayment process; do not auto-fulfill. |
| `paid` | The payment matches the required amount under the applicable tolerance. | Wait for final success and reconcile the order. |
| `overpaid` | The payment exceeds the required amount beyond the applicable tolerance. | Wait for final success; do not assume all incoming funds become merchant credit. |
| `expired` | Expired without a registered positive inbound deposit. | Verify the order before offering new payment details. |
| `error` | Processing error, AML block, or manual intervention. | Stop automatic fulfillment and investigate with support. |

`unconfirmed` can occur in an intermediate payment notification. It is not an additional invoice API status in this table. Payment-page labels also need not match API statuses one-to-one.

## Payment and settlement are different stages

A detected deposit may still require network confirmations, applicable checks, conversion, transfer, and accounting. The invoice may already read `paid` or `overpaid` while some of those stages continue.

Confirmation counts, `paidAt`, and populated settlement fields alone are not proof that processing has finished. When a final success callback is missing, a `paid` read is not sufficient for automatic order fulfillment. Reconcile with Paygatex.

An expired timestamp also needs context: a registered positive deposit can keep an invoice in processing after `expiresAt`. Read the current state before telling a customer that a payment failed or creating another payment attempt. Do not direct a customer to send funds to expired invoice details.

## Handle repeated delivery

The same callback can arrive more than once. A merchant order must transition to fulfilled at most once, even if notifications repeat or workers retry.

Persist incoming events durably before returning HTTP `2xx`. Use a unique merchant order reference and an atomic business-state update to prevent duplicate fulfillment; an in-memory flag is not sufficient. Queue slow business operations instead of performing fulfillment inside the HTTP callback handler.

The documented callback contract does not provide a stable `event_id`. Exact-payload deduplication can help reduce repeated work, but the final protection is the merchant order's durable fulfillment state.

## Verify the outcome

The documented v1 callbacks do not include a cryptographic signature. Do not accept inbound JSON as sole payment proof. Before any fulfillment decision, reconcile the expected invoice/order relationship, payment asset and network, expected amount, and API state. Compare fields according to their documented meaning.

Intermediate `paid_amount` describes the detected payment in the source asset. In a final success notification, `paid_amount` describes the merchant result after applicable fees and conversion. Do not require these values to match each other or the nominal order amount blindly. See [settlement](settlement.md).

Never expose a demo receiver as a production payment authorization system. This repository provides documentation, not a callback verification implementation. Confirm the current verification procedure with Paygatex when implementing a receiver.

Source: [Paygatex Merchant API documentation](https://paygatex.io/api/), sections “Callbacks”, “Invoice statuses”, and “Integration security”. Documentation snapshot: 25 December 2026. Callback delivery and fulfillment behavior have not been live-tested for this repository.
