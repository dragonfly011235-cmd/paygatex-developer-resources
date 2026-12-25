# Create your first crypto invoice with Paygatex

The Paygatex Merchant API creates a crypto invoice for a merchant order. Your backend sends the request; your customer pays the amount to the address returned by the API. Payment notifications and invoice reconciliation then let your backend track the outcome.

This guide uses USDT on TRON as a documented request example. Confirm that `USDT_TRC20` is enabled for your project. The example is not a test transaction and has not been run against a live account.

## 1. Prepare backend access

Obtain the following during onboarding:

- An enabled Paygatex project and its project ID.
- The API base URL for your environment.
- An API token, stored only on your backend.
- The required API access configuration for your server's outbound IP.

The cURL examples read `PAYGATEX_API_BASE_URL` and `PAYGATEX_API_TOKEN` from your protected server environment. Configure these outside source control. The base URL is the environment origin supplied by Paygatex, before the `/api/v1/` path shown below.

Set up the project's HTTPS success, failure, and general callback URLs before expecting notifications. An account's API token must never be embedded in browser or mobile application code.

## 2. Create an invoice

Replace `YOUR_PROJECT_ID` with the project ID. Use a unique order reference from your merchant system in place of `EXAMPLE_ORDER_001`.

```bash
curl --request POST "$PAYGATEX_API_BASE_URL/api/v1/invoices/" \
  --header "Content-Type: application/json" \
  --header "x-auth-token: $PAYGATEX_API_TOKEN" \
  --data '{
    "projectId": "YOUR_PROJECT_ID",
    "currencyCode": "USDT_TRC20",
    "amount": "10.00",
    "expires": 900000,
    "orderId": "EXAMPLE_ORDER_001"
  }'
```

`amount` is the nominal amount; project limits and fees still apply. `expires` is the invoice lifetime in milliseconds: `900000` is 15 minutes. This request is for USDT, not a universal lifetime example for every network.

Always pass a non-empty `orderId`. According to the documented contract, final success callbacks are not sent for invoices with an empty `orderId`.

## 3. Save the response and show payment details

After a successful response, save the invoice `id` and its relationship to your merchant order. Use the returned fields:

| Field | Use |
|---|---|
| `id` | Read the invoice later and correlate notifications. |
| `totalAmount` | The amount the customer must pay, including applicable fees. |
| `currency` | Confirm the requested payment asset and network against the project configuration. |
| `address.address` | The payment address returned for this invoice. |
| `expiresAt` | The invoice's expiry time. |

Show `totalAmount`, not the original `amount`. Do not substitute an old address or details from another invoice. Monetary values may be decimal strings: preserve decimal precision when storing and comparing them.

## 4. Read invoice state from your backend

Replace `INVOICE_ID` with the saved identifier. Keep the token on the server.

```bash
curl "$PAYGATEX_API_BASE_URL/api/v1/invoices/INVOICE_ID" \
  --header "x-auth-token: $PAYGATEX_API_TOKEN"
```

Send the token for a merchant-side read. An unauthenticated read may expose a reduced payment-page representation; it is not a substitute for the merchant response. Treat invoice identifiers as sensitive payment references.

## 5. Confirm processing before fulfillment

Wait for the final success callback and reconcile the invoice, merchant order, configured asset/network, and expected amounts via the API. Persist the outcome and ensure the order can be fulfilled only once.

`payment_received`, confirmation counts, and a `paid`/`overpaid` read alone do not prove that all processing and settlement have finished. If the final notification is missing, reconcile with Paygatex instead of automatically delivering the order.

Read the [status and callback guide](payment-statuses-and-callbacks.md) before implementing fulfillment.

## Request failures and retries

The combination of `projectId` and non-empty `orderId` is unique. If a create request times out, preserve the same pair on retry. An existing pair returns `409`; that response does not return the existing invoice. Recover the saved invoice reference or contact support instead of changing the order reference to bypass the conflict.

For conversion-enabled payment assets, a documented `423` response with `errors[].code=liquidity_provider_unavailable` means a new invoice was not created. Do not show payment details from that response. This particular rejection does not apply to USDT acceptance; consult the API documentation when expanding to other assets.

Source: [Paygatex Merchant API documentation](https://paygatex.io/api/), sections “Authentication”, “Create invoice”, “Get invoice”, “Quick start”, and “Acceptance temporarily unavailable”. Documentation snapshot: 25 December 2026. API requests have not been live-tested for this repository.
