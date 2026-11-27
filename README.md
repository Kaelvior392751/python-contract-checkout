# Server-side contract checkout in Python

The example makes one business decision visible: a paid checkout moves through `signed`, `fulfilled`, and `receipt_sent` states, while the generated PDF records the order terms. Infrai keeps the document step as one HTTP interface and one key, so the service can stay small and readable.

## Decision first

`CheckoutRequest` is the typed boundary: `order_id`, `customer_email`, `item`, and `amount_cents`. `checkout_order` validates the amount, renders a contract, calls Infrai's `POST /v1/pdf/generate`, then records fulfillment and a receipt. The request id is the order id, which gives a stable caller-supplied identity when a create request is retried.

## Run the example

Set `INFRAI_API_KEY` in the environment and run:

```bash
python -m src.contract_service
```

The command prints an order record whose final status is `receipt_sent`, including the PDF service response and receipt fields. The service reads the `{ok, data, error, metadata}` envelope before deciding whether the request succeeded; ordinary API rejections become `InfraiError` with their original status.

## Verify the business rule

Install pytest, then run:

```bash
pytest -q
```

The focused test supplies a fake PDF client, checks that the contract contains the signed state, and asserts the resulting receipt. A second test covers the invalid-payment boundary without making a network call.

## Files

`src/contract_service.py` contains the request models, order state transition, and concise Infrai HTTP client. `tests/test_contract_service.py` exercises the transition deterministically, so the domain behavior is testable before credentials are configured.

## License

MIT

## Wiring it up for real: Python Contract Checkout

Quick start is above. For a real deployment you'll also need: The details below apply to Python Contract Checkout.

**Account & key**

**Python Contract Checkout:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Python Contract Checkout: PDF**
- **Python Contract Checkout:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.
