# INDstocks Trading API Documentation

Unofficial Markdown conversion of the official INDstocks Trading API documentation (the
**Indian Markets** section of the "INDmoney API Suite" docs site).

> Source: https://api-docs.indstocks.com/
> Last synced against the live docs: **2026-11-30**

INDstocks is a RESTful trading platform that lets you place and manage orders in real time on
NSE, BSE and MCX, stream live market data, access historical candles (including expired F&O
contracts), track your portfolio, and calculate margins — with flat ₹10 brokerage and no API
subscription fees.

## Contents

| # | Section | Source |
|---|---------|--------|
| 01 | [Introduction](01-introduction.md) | https://api-docs.indstocks.com/introduction/ |
| 02 | [Getting Started](02-getting-started.md) | https://api-docs.indstocks.com/getting-started/ |
| 03 | [API Conventions](03-conventions.md) | https://api-docs.indstocks.com/conventions/ |
| 04 | [Authentication & Users](04-authentication-users.md) | https://api-docs.indstocks.com/Users/ |
| 05 | [Instruments Master](05-instruments.md) | https://api-docs.indstocks.com/instruments/ |
| 06 | [Market Quotes](06-market-quotes.md) | https://api-docs.indstocks.com/MarketQuote/ |
| 07 | [Historical Data](07-historical-data.md) | https://api-docs.indstocks.com/historicalData/ |
| 08 | [WebSocket Streaming](08-websockets.md) | https://api-docs.indstocks.com/Websockets/ |
| 09 | [Order Management](09-order-management.md) | https://api-docs.indstocks.com/normal_orders/ |
| 10 | [Smart Orders (GTT)](10-smart-orders.md) | https://api-docs.indstocks.com/smart_orders/ |
| 11 | [Margin Calculator](11-margin-calculator.md) | https://api-docs.indstocks.com/margin_calculation/ |
| 12 | [Portfolio & Funds](12-portfolio-funds.md) | https://api-docs.indstocks.com/portfolio_funds/ |
| 13 | [Options Toolkit (Utility APIs)](13-utility.md) | https://api-docs.indstocks.com/utility/ |
| 14 | [Error Codes](14-errors.md) | https://api-docs.indstocks.com/errors/ |
| 15 | [API Overview (Endpoint Catalog)](15-api-overview.md) | https://api-docs.indstocks.com/api-overview/ |
| 16 | [Glossary & Constants (incl. MCX trading rules)](16-glossary.md) | https://api-docs.indstocks.com/glossary/ |
| 17 | [FAQ](17-faq.md) | https://api-docs.indstocks.com/faq/ |
| 18 | [Contracts & Expiries](18-contracts.md) *(new)* | https://api-docs.indstocks.com/contracts/ |
| 19 | [Changelog](19-changelog.md) *(new)* | https://api-docs.indstocks.com/changelog/ |

Not mirrored: the **Global Markets** section (`/global/...`, US stocks/ETFs and LSE UCITS ETFs
on `https://api.indmoneyglobal.com`) and the "Export for LLMs" page (`/llms/`).

## Base URLs

| Purpose | URL |
|---------|-----|
| REST API | `https://api.indstocks.com` |
| Token generation (TOTP) | `https://api.indmoney.com/generate/token` (old `api.indstocks.com/generate/token` still works for now, to be retired) |
| Price Feed WebSocket | `wss://ws-prices.indstocks.com/api/v1/ws/prices` |
| Order Updates WebSocket | `wss://ws-order-updates.indstocks.com/api/v1/ws/trades` |
| Documentation | `https://api-docs.indstocks.com` |

## Quick Facts

- **Protocol:** REST with JSON request/response bodies
- **Authentication:** Access token in the `Authorization` header
- **Token generation:** Dashboard, or scriptable via TOTP (`POST https://api.indmoney.com/generate/token`)
- **Exchanges:** NSE, BSE, MCX
- **Segments:** Equity, Derivatives (Futures & Options), Commodity (MCX futures & options)
- **Timestamps:** Unix epoch **milliseconds**, IST timezone (historical candle `ts` is
  **seconds** — see note below)
- **Token validity:** until **07:00 IST the next day** (was "24 hours"); one token is shared
  by the Indian and Global stocks APIs
- **Static IP:** required for placing / modifying / cancelling orders
- **Sandbox:** none — there is no test environment

## Notes & Gotchas

- The BASE URL, endpoint paths, and payload JSON keys are **case-sensitive**.
- The `Authorization` header takes the raw access token **without** a `Bearer ` prefix. The one
  exception is `/generate/token`, which authenticates with an `x-api-key` header (Client ID).
- `/generate/token` returns the field **`token`**, not `access_token`. Each new token
  invalidates the previous one — for **both** Indian and Global stocks.
- **MARKET orders are converted to LIMIT** before reaching the exchange (equity: LTP;
  derivatives: LTP ± protection band; commodity: LTP ± 5/10/20% buffer, capped at circuit).
  Stop-loss is only available via Smart Orders (`TRIGGER` or SL legs). `validity` is `DAY` only
  — `IOC` is no longer accepted. `algo_id` is now optional.
- **MCX commodity:** `segment: "COMMODITY"` + `exchange: "MCX"` only (each requires the
  other); `qty` in units, lot multiple; order IDs `COM-`; orders placed while MCX is shut are
  held in INDstocks' own queue as `O-PENDING` (`is_amo` ignored); ₹3.5 crore per-order value
  cap (`qty × price × GENERAL_FACTOR`). Rules collected in
  [Glossary](16-glossary.md#commodity-mcx-trading).
- **MCX instruments file** (`source=mcx`): `UPPER_LIMIT` / `LOWER_LIMIT` are **percentages** of
  `prev_close`, not prices. REST quotes take `MCX_<token>`. **No MCX prefix is documented for
  the price WebSocket, and the Historical Data page does not mention MCX.**
- **Order-updates WebSocket** frames are **double-encoded JSON strings** with a nested `data`
  object; `order_status` uses short codes `R/P/S/F/C/RJ/PF/PFC`, and `data.order_type` is the
  side (`BUY`/`SELL`). The mode is `order_update` — singular.
- **Historical data breaks the standard envelope**: it returns `"success": true`, keys `data` by
  scrip code, max **5** `scrip-codes` per call, candle `ts` is the candle **open** time in epoch
  **seconds** while `start_time`/`end_time` are epoch **milliseconds**. A window wider than the
  interval's maximum silently returns only the maximum window.
- **Market depth quantities/prices are locale-formatted strings** with Indian-grouping commas
  (`"5,82,909"`) in the official example. Strip commas before parsing.
- **Portfolio Positions** `segment`/`product` filters are now optional and case-insensitive;
  `product` requires `segment`. Order endpoints still use uppercase enums.
- `GET /order`, `GET /order/trades` and `GET /margin` are **GET requests carrying a JSON body**.
- `GET /order` returns HTTP **512** `InternalServerException` (not 404) for an unknown order;
  `/margin` returns 512 when the margin service fails.
- Portfolio holdings and positions return **no live price and no unrealized P&L**; join against
  Market Quotes yourself.
- The option chain (`GET /market/option-chain`) is **live**; the old "Coming Soon" utility
  endpoints (`/option-chain`, `/option-chain-symbols`, `/greeks`) are no longer documented.
- Trailing stop-loss (`is_tsl`, `tsl_step_size`) is documented but **not live** — accepted and
  silently ignored.
- Example tokens, order IDs, and account values in the response samples are illustrative values
  copied from the official docs — they are not live credentials or real data.
- The official [FAQ](17-faq.md) and [API Overview](15-api-overview.md) contradict the endpoint
  reference in several places; the endpoint pages are authoritative. Known contradictions are
  listed at the bottom of 15 and 17.
