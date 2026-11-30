# API Conventions

> Source: https://api-docs.indstocks.com/conventions/

## Base URLs

| Purpose | URL |
|---------|-----|
| All API requests | `https://api.indstocks.com` |
| Token generation | `https://api.indmoney.com/generate/token` |
| Global stocks (separate API, not mirrored) | `https://api.indmoneyglobal.com` |

## Data Format

- All request and response bodies are **JSON**.
- **Timestamps** are in **IST**, represented as Unix epoch **milliseconds**, unless specified
  otherwise (e.g. historical candle `ts` is epoch seconds; some responses return ISO-8601
  strings with a `+05:30` offset).

## HTTP Methods

| Method | Usage |
|--------|-------|
| `GET`  | Retrieve resources (quotes, orders, holdings, etc.) |
| `POST` | Create new resources (place / modify / cancel orders) |

## Authentication

Protected endpoints require your access token in the `Authorization` header. The token is sent
**raw**, without a `Bearer ` prefix:

```
Authorization: <your_access_token>
```

For `POST` requests, also send `Content-Type: application/json`. See
[Authentication & Users](04-authentication-users.md) for obtaining a token.

## Error Handling

Standard HTTP status codes: `2xx` success, `4xx` client-side error (invalid parameters,
authentication failure), `5xx` server-side error. Error responses include a JSON body:

```json
{
  "status": "error",
  "message": "A human-readable error message.",
  "error_code": "INVALID_INPUT"
}
```

> ⚠️ This page shows the key as `error_code`, but the [Error Codes](14-errors.md) page and every
> other example use **`error_type`** (e.g. `"error_type": "TokenException"`), and several
> endpoints use entirely different shapes. Successful responses generally use
> `{"status": "success", "data": ...}`, except Historical Data (`"success": true`).

## Rate Limits

Limits are applied by endpoint category. Exceeding them returns **`429 Too Many Requests`**.

| Category | Per Second | Per Minute | Per Hour | Per Day | Notes |
|----------|-----------|------------|----------|---------|-------|
| Order APIs | 10 | — | — | — | Max 25 modifications per order |
| Data APIs | 5 | — | — | 100,000 | Includes Instruments, Historical Data and the Option Chain |
| Quote APIs | 5 | — | — | 100,000 | |
| Non-Trading APIs | 15 | — | — | 100,000 | Includes Profile, Funds, Order History, etc. |
| Token Generation | — | **1** | — | — | `/generate/token` (TOTP). Repeated failures also trigger a lockout |
| WebSocket Connections | — | — | — | — | Up to **3** active connections per user |
| WebSocket Subscriptions | — | — | — | — | Up to **3,000** instruments per connection |

> A sliced smart order counts once against the request limit but each slice counts against the
> per-second order placement cap — see [Smart Orders](10-smart-orders.md#slicing-and-rate-limits).
> `/generate/token` lockout rules are in
> [Authentication & Users](04-authentication-users.md#totp-limits--lockouts).

## Instrument Identifiers

| Context | Format | Example |
|---------|--------|---------|
| REST `scrip-codes` | `SEGMENT_TOKEN` | `NSE_3045`, `NFO_51011`, `MCX_495214` |
| WebSocket `instruments` | `SEGMENT:TOKEN` | `NSE:2885`, `NFO:51011`, `NIDX:26000` |
| `security_id` / `underlying-scrip` | bare token | `2885`, `40000001` |

The numeric token is the `SECURITY_ID` from the [Instruments Master](05-instruments.md). See
[Glossary & Constants](16-glossary.md#instrument-code-formats).
