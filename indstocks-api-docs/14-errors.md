# Error Codes

> Source: https://api-docs.indstocks.com/errors/

The live page is titled **Error Bucket** — the one place to check when a request fails.

## Error Response Format

Most failed requests return an HTTP 4xx/5xx status with this body:

```json
{
  "status": "error",
  "message": "A human-readable message providing details about the error.",
  "error_type": "TokenException"
}
```

> ⚠️ **Other error shapes also occur — always check the HTTP status first.**
>
> | Shape | Where seen |
> |-------|------------|
> | `{"message": "...", "success": false}` | Instruments and Market Quotes failures; missing `Authorization` on the Option Chain |
> | `{"message": "Bad Request", "debug_info": "..."}` | Option Chain and Contracts & Expiries parameter validation — `message` is the category, `debug_info` the detail |
> | `{"error": "Rate limit exceeded", "success": false}` | Rate limiting on the Option Chain |
>
> Read whichever of `error_type`, `debug_info`, `message` or `error` is present. Do not hard-code
> `status == "error"`, and do not assume `message` carries the detail. (Historical Data also
> returns `{"debug_info": "...", "message": "Bad request"}` — see
> [Historical Data](07-historical-data.md).)

> [API Conventions](03-conventions.md) shows the key as `error_code`; this page and all examples
> use `error_type`.

## HTTP Status Code Conventions

| Range | Meaning |
|-------|---------|
| `2xx` | Request succeeded |
| `4xx` | Client-side error (malformed request, invalid auth, bad parameters) |
| `5xx` | Server-side error |

## General API Errors

| `error_type` | HTTP | Meaning | Expected client action |
|--------------|------|---------|------------------------|
| `InputException` | 400 | Malformed JSON, missing parameters, or wrong data types | Fix the request. Not retryable as-is |
| `RequestValidationException` | 400 | Well-formed field failed a business rule — quantity, price, segment, product or slicing; rule named in `message` | Read `message` (names the limit and value). Not retryable as-is |
| `TokenException` | 403 (sometimes 401) | `access_token` invalid, expired, or revoked | Generate a new token and retry |
| `UserException` | 403 | User can't perform this action — account status or segment (e.g. F&O) not activated | Not retryable; complete onboarding/activation |
| `NotFoundException` | 404 | Endpoint or resource doesn't exist | Check the path |
| `MethodNotAllowedException` | 405 | Wrong HTTP method | Fix the method |
| `DataException` | 400 | Bad market/historical data parameters — invalid timeframe or instrument token | Check `scrip-codes` / `interval` / time range |
| `NetworkException` | 503 | Temporary issue reaching an upstream service (e.g. an exchange) | Retry with backoff |
| `GeneralException` | 500 | Unexpected server-side error | Retry once; report if it persists |
| `ServiceUnavailableException` | 503 | API down for maintenance or overloaded | Retry with backoff |
| `GatewayTimeoutException` | 504 | Upstream timeout | Retry with backoff |
| `InternalServerException` | **512** | An order lookup could not be completed | Not retryable as-is (see below) |
| `429 Too Many Requests` | 429 | Rate limit exceeded ([API Conventions](03-conventions.md#rate-limits)) | Back off; add a client-side rate limiter |

> ⚠️ **`GET /order` answers `512`, not `404`, for an order it cannot fetch.** Get Order Details
> returns `512` with `error_type: "InternalServerException"` and
> `Unable to fetch order details` whenever it cannot retrieve the order — **including when the
> `order_id` does not exist**. `512` is outside the standard HTTP range; treat it as a terminal
> lookup failure, not a retryable 5xx. (The Margin Calculator also returns `512` with
> `Unable to fetch margin details` — see [Margin](11-margin-calculator.md).)

## Retry Guidance

- **Safe to retry with backoff:** `NetworkException`, `GatewayTimeoutException`, any bare
  `5xx`, and `429` (after backing off).
- **Not retryable as-is:** `InputException`, `TokenException` (fix the token first),
  `UserException`, `NotFoundException`, `MethodNotAllowedException`, `DataException`.

> ⚠️ **Never blindly retry order placement.** On a timeout or error during `/order`, check the
> [Order Book](09-order-management.md#get-order-book) (or the Order Updates WebSocket) to
> confirm the order's actual state before resending.

## Token Generation Errors (TOTP)

Applies to `POST /generate/token` only. That endpoint uses `x-api-key` rather than
`Authorization`, so an auth failure means a bad Client ID, MPIN, or TOTP — not an expired
`access_token`.

| Situation | Meaning | Action |
|-----------|---------|--------|
| Wrong `mpin` | MPIN doesn't match the account | Fix the MPIN; not retryable as-is |
| Wrong / expired `totp` | Mistyped, already used, or outside its window. Counts toward lockout | Wait for the next code — **never retry the same code** |
| Throttled | Called more than once in 60 seconds | Reuse the token you already hold |
| Locked out | 5 wrong codes in 15 min (15-min lockout), or 3 lockouts in 1 hour (1-hour lockout) | Back off for the full window; verify the server clock |
| Every code rejected, app shows a valid code | Server clock drift | Sync the host clock via NTP |
| TOTP disabled from the dashboard | Secret deleted, active token revoked | Re-run setup, then generate a fresh token |

> ⚠️ **Exact status codes and `error_type` values for this endpoint are not yet confirmed** by
> INDstocks. Don't branch on a specific `error_type` — read the HTTP status and `message`, and
> treat any non-2xx as "no new token; back off".

A lockout blocks new token generation only; an already-issued token keeps working until 07:00
IST the next day.

## Order-Specific Errors (RMS)

Order rejections typically return `OrderException` (`400`) with one of these free-text RMS
messages:

| Message | Meaning |
|---------|---------|
| `RMS: Margin exceeds ...` | Insufficient account margin |
| `RMS: Rule: Check ...` | A custom risk rule was triggered |
| `RMS: Blocked for ...` | Account / security blocked by RMS for surveillance |
| `The instrument is not tradable.` | Security unavailable in the requested segment |
| `The quantity is not a multiple of the lot size.` | F&O quantity must be a lot multiple |
| `The price is out of the circuit limit.` | Price outside the daily circuit |
| `Order price must be a multiple of the tick size.` | Invalid price increment |
| `Market orders are blocked for this instrument.` | Use limit orders instead (often low liquidity) |
| `The order quantity exceeds the freeze limit.` | Exceeds max single-order qty. Split it, or on a `DERIVATIVE`/`COMMODITY` smart order set `slice_order: true` |
| `Position could not be found.` | Order doesn't exist or already completed |
| `The order is already pending...` | Order awaiting exchange confirmation; can't modify now |

> Commodity- and slicing-specific `RequestValidationException` messages are listed in
> [Glossary — Commodity (MCX) Trading](16-glossary.md#commodity-mcx-trading) and
> [Smart Orders — Slicing](10-smart-orders.md#slicing-validations).

## Quick Troubleshooting

| Situation | Typical HTTP | What to do |
|-----------|--------------|------------|
| Every request fails immediately | 403 / 401 | Token empty, wrong, or expired — regenerate |
| Token stopped working before 07:00 IST next day | 403 | Replaced or revoked: another process called `/generate/token`, dashboard revoke, or TOTP disabled |
| Indian stocks token stopped working after starting a Global stocks script | 403 | The Global script generated a new token, which replaces the previous one for both. Use one token in both |
| `/generate/token` keeps failing | — | Wrong MPIN/TOTP, 60-second throttle, lockout, or clock drift |
| One specific request fails | 400 | Read `message`; check params and enum casing |
| Failures under load | 429 | Rate limit hit — back off |
| Order rejected | 400 (`OrderException`) | Check the RMS table above |
| Intermittent failures | 5xx | Retry idempotent reads with backoff; for orders, reconcile via Order Book first |
