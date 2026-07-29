# PayFS Webhook Protocol

Source reference:

- [Basic authentication](https://docs.payfs.vn/vi/integration/webhook/basic-auth.html)
- [Advanced authentication](https://docs.payfs.vn/vi/integration/webhook/advanced-auth.html)

## Deliveries

PayFS sends JSON transaction notifications for these event types:

- `transaction.credit` — incoming money
- `transaction.debit` — outgoing money

Expected headers:

| Header | Requirement | Meaning |
| --- | --- | --- |
| `Content-Type: application/json` | required | JSON request body |
| `X-Client-API-Key` | required | Endpoint-specific API key, commonly prefixed `pk_` |
| `X-PayFS-Webhook-ID` | required | Webhook endpoint identifier |
| `X-PayFS-Attempt` | required | Delivery attempt, documented as 1–5 |
| `X-PayFS-Timestamp` | required | UNIX timestamp in seconds |
| `X-PayFS-Signature` | advanced mode | Lowercase hexadecimal HMAC-SHA256 digest |

HTTP header names are case-insensitive. Use the framework's normalized header API.

## Transaction envelope

```json
{
  "account_id": "1418079746853494784",
  "amount": 14000,
  "bank": "MBBank",
  "bank_account_number": "0933723830",
  "content": "NGUYEN VAN A chuyen tien  Ma giao dich  Trace773231 Trace 773231",
  "transaction_date": "2025-09-15 22:02:00",
  "transaction_id": "1418108930751619072",
  "transfer_type": "credit"
}
```

| Field | Contract |
| --- | --- |
| `transaction_id` | unique string; durable idempotency key |
| `account_id` | bank-account identifier string |
| `amount` | VND integer |
| `transfer_type` | `credit` or `debit` |
| `content` | transaction memo string |
| `transaction_date` | transaction timestamp string |
| `bank_account_number` | bank account number string |
| `bank` | bank code/name string |

The published example uses `YYYY-MM-DD HH:mm:ss` even though the field description says ISO 8601. Treat it as a string unless the application's business rule has a PayFS-confirmed parser; strict ISO-only validation would reject the published example.

## Basic authentication

Read `X-Client-API-Key` and compare it exactly with the configured `PAYFS_WEBHOOK_API_KEY`. Reject a missing or unequal value with `401` before parsing business fields or producing side effects.

## Advanced authentication

Advanced mode applies API-key validation first, then signature verification. It requires all three values:

- `X-PayFS-Signature`
- `X-PayFS-Timestamp`
- `PAYFS_WEBHOOK_SECRET`

Reject a missing value. Advanced mode never falls back to API-key-only acceptance.

### Canonical payload

Recursively canonicalize the parsed JSON value:

1. For an object, sort keys lexicographically, then canonicalize each value.
2. For an array, preserve element order and canonicalize each element.
3. Preserve scalar values.
4. Serialize the result as compact JSON using the runtime behavior equivalent to JavaScript `JSON.stringify`.

Capture the raw request body so framework parsing cannot silently alter the value before canonicalization.

### Signature

Given the integer UNIX timestamp from `X-PayFS-Timestamp`:

```text
signature_input = timestamp + "." + canonical_json_payload
expected = lowercase_hex(HMAC_SHA256(PAYFS_WEBHOOK_SECRET, signature_input))
```

Require a well-formed 64-character hexadecimal signature and compare decoded digests in constant time.

Reject a missing or non-integer timestamp. PayFS's published check rejects timestamps more than 300 seconds old. Also reject timestamps more than 300 seconds in the future as explicit replay and clock-skew hardening; this is stricter than the published sample. Server clocks therefore need NTP or an equivalent synchronization source.

### Published fixture

Use this fixture to pin canonicalization separately from timestamp-age validation:

```text
secret: whsec_OOqiOeNETvZH9_eIeEpTTQSo0HVd0TXU5vRIsGsINaI
timestamp: 1758173916
payload: {"account_id":"1418079746853494784","amount":14000,"bank":"MBBank","bank_account_number":"0933723830","content":"NGUYEN VAN A chuyen tien  Ma giao dich  Trace773231 Trace 773231","transaction_date":"2025-09-15 22:02:00","transaction_id":"1418108930751619072","transfer_type":"credit"}
expected: d590664df73f457061649987143aee16e7a37ca5da4f452f3d3dd059bd3e3d10
```

## Delivery behavior

PayFS may retry a delivery. Use `transaction_id` as a durable unique key and make duplicate delivery a successful no-op. Responses communicate whether PayFS should retry:

| Status | Use |
| --- | --- |
| `200` | processed or already processed |
| `400` | invalid client payload |
| `401` | missing or invalid authentication |
| `500` | transient server/processing failure |

The endpoint must be publicly reachable over HTTPS. Credential values belong in environment variables or the application's secret manager and must not be logged. Logs may include the transaction ID, attempt number, webhook ID, result, and authentication stage; they exclude signatures and full financial payloads.

## Verification contract

Verification is exhaustive when:

- every applicable requirement in Transaction envelope, Basic authentication, Advanced authentication, and Delivery behavior is exercised through the application's real HTTP seam;
- every rejected request is observed to produce no domain effect;
- each subscribed event produces its intended domain effect;
- duplicate delivery produces one domain effect while both deliveries succeed;
- a transient processing failure is retried successfully after returning `500`; and
- advanced mode pins canonicalization to the published fixture separately from timestamp-age validation.
