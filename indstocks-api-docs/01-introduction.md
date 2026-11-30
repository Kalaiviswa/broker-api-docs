# Introduction

> Source: https://api-docs.indstocks.com/introduction/

The INDstocks API (v1) is a RESTful platform for building trading and investment services. It
provides deep integration into the INDstocks trading platform, allowing you to execute orders
in real time, manage your portfolio, access live market data, and much more.

The docs site is now branded **"INDmoney API Suite"** and has two sections: **Indian Markets**
(this mirror) and **Global Markets** (US stocks/ETFs and LSE-listed UCITS ETFs via
`https://api.indmoneyglobal.com` — not mirrored here).

## API Design

- **Resource-based URLs** — predictable, resource-oriented endpoint paths.
- **JSON everywhere** — request bodies and responses are JSON-encoded.
- **Standard HTTP status codes** — `2xx` for success, `4xx` for client errors, `5xx` for
  server errors (with some non-standard exceptions — see [Error Codes](14-errors.md)).

## What You Can Do

| Category | Capabilities |
|----------|--------------|
| **Market Data** | Instruments master (incl. MCX), contract & expiry search, real-time quotes (full / LTP / depth, incl. MCX), historical OHLCV candles (live and expired F&O), WebSocket streaming |
| **Trading & Orders** | Place / modify / cancel orders on NSE, BSE and MCX; order book, trade book; Smart Orders (GTT) with OCO, trigger orders and order slicing |
| **Portfolio & Risk** | Holdings, positions (incl. commodity), funds, margin calculation (incl. commodity) |
| **Options Toolkit** | Option chain with Greeks and IV |

## Base URL

```
https://api.indstocks.com
```

Token generation uses `https://api.indmoney.com/generate/token` (see
[API Conventions](03-conventions.md)).

## Suggested Reading Path

1. **[API Conventions](03-conventions.md)** — standards for requests, responses, errors and
   rate limits
2. **[Authentication & Users](04-authentication-users.md)** — how to authenticate
3. **[Order Management](09-order-management.md)** / **[Market Quotes](06-market-quotes.md)** —
   explore the endpoints

The live page's "See Also" points to the [Quick Start Tutorial](02-getting-started.md),
[API Overview](15-api-overview.md), [API Conventions](03-conventions.md) and
[User Authentication](04-authentication-users.md). Keep
**[Glossary & Constants](16-glossary.md)** open for enum, prefix, and identifier lookups.
