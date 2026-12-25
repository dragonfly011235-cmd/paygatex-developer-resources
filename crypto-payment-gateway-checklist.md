# How to choose a crypto payment gateway: merchant checklist

Choose a crypto payment gateway by checking whether its documented payment flow, settlement model, commercial conditions, and operational requirements fit your business. A supported asset name or headline processing rate is not enough to evaluate the complete integration.

Prepared by Paygatex. Apply the same questions to Paygatex and any other provider. This checklist is a selection aid; provider-specific claims need dated sources and verification.

## Define your payment scenario

Write down what the customer buys, the pricing currency, typical payment size, payment asset and network, expected merchant settlement asset, and the condition for delivering the product. Distinguish one-time invoices from subscription billing and automatic recurring charges.

For a SaaS or digital-goods business, specify exactly when access should be granted and what happens if payment processing is delayed. If integrating a Telegram bot or Mini App, confirm the applicable platform rules before selecting the payment flow; API availability alone does not establish platform eligibility.

## Compare providers against the same criteria

| Criterion | Questions to ask | Evidence to collect |
|---|---|---|
| Business and geographic eligibility | Can this provider onboard this legal entity and business model in the required locations? | Current onboarding requirements and confirmation for your scenario. |
| Payment assets and networks | Is the exact asset/network pair available to your project, with suitable limits? | API reference, project settings, minimums and maximums. |
| Integration method | Is there a documented API, hosted checkout, or maintained plugin matching your stack? | Versioned documentation and an example you can verify. |
| Final payment confirmation | Which notification and API state establish completion? What does an intermediate notification mean? | Callback contract and documented state transitions. |
| Callback verification | How can the backend establish that a notification is authentic and belongs to the expected invoice/order? | The provider's current verification procedure and reconciliation requirements. |
| Retries and recovery | What happens after a create timeout, duplicate request, missed callback, or provider outage? | Retry rules, recovery process, and documented error codes. |
| Settlement | What asset and network are credited, at which stage, and under which conversion rules? | Settlement contract, availability conditions, and amount-field definitions. |
| Total cost | What are the acceptance, network, conversion, settlement, withdrawal, and other applicable costs? | A dated fee breakdown for the same payment and settlement scenario. |
| Underpayments and late payments | What happens to partial, excess, expired, wrong-network, or otherwise unmatched payments? | Documented handling and support process; do not assume recovery is always possible. |
| Funds and account controls | Who controls funds, how can the merchant withdraw, and which access controls are available? | The provider's custody model, withdrawal conditions, and security documentation. |
| Operations and support | How are incidents, manual reviews, reconciliation, and payment investigations handled? | Support channels, escalation process, and any documented service commitments. |

## Verify the integration before rollout

In an agreed test environment, check invoice creation, a documented successful outcome, underpayment, expiry without payment, repeated notifications, and recovery after an interrupted request. Use a provider-approved testing procedure; do not assume a sandbox exists.

Record the environment, configuration, API version where available, date, expected result, observed result, and unresolved questions. A sample request that passes syntax checks is not an end-to-end payment test.

Before enabling automatic fulfillment, verify the provider's final-confirmation procedure and demonstrate that repeated notifications cannot fulfill the same merchant order twice.

## Keep a comparison reproducible

Use the same payment size, asset/network pair, settlement asset, and timing assumptions for every provider. Separate documented capabilities, contractual conditions, and results of your own tests. Mark unavailable information as unknown and keep source links with their review dates.

Avoid treating an integration estimate, a theoretical network fee, or a single successful test as a universal performance claim. Update the comparison when the relevant conditions change.

## Evaluate Paygatex with this checklist

Start with the [Paygatex product facts](paygatex-facts.md), [merchant FAQ](merchant-faq.md), and [API documentation](https://paygatex.io/api/). The [status guide](docs/payment-statuses-and-callbacks.md) explains why an intermediate `payment_received` notification or a `paid` read alone is insufficient for automatic fulfillment in the documented flow.

Confirm current availability, commercial terms, callback verification, and your test procedure with Paygatex before using the integration for payments. This repository contains documentation examples, not results from a live provider benchmark.

Methodology note: these are evaluation questions prepared by Paygatex, not a scored provider ranking. The Paygatex-specific references above are based on the Merchant API documentation reviewed on 25 December 2026.
