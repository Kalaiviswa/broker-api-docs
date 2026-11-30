# API Overview — Endpoint Catalog

> Source: https://api-docs.indstocks.com/api-overview/

A catalog of INDstocks (Indian Markets) REST endpoints, grouped by category. All paths are
relative to `https://api.indstocks.com` unless noted. The live overview page is incomplete and
partly out of date (see [Discrepancies](#discrepancies-on-the-live-overview-page)); this catalog
follows the endpoint pages.

## Pricing (per the live page)

- API access: **free** — no subscription or API charges
- Brokerage: **₹10 per order**, flat regardless of size

## 1. User Management & Profile

| Endpoint | Method | Purpose | Docs |
|----------|--------|---------|------|
| `https://api.indmoney.com/generate/token` | POST | Generate an access token via TOTP (`x-api-key` auth) | [04](04-authentication-users.md) |
| `/user/profile` | GET | User profile and account details | [04](04-authentication-users.md) |
| `/funds` | GET | Available and utilized funds | [04](04-authentication-users.md) |

## 2. Market Data

| Endpoint | Method | Purpose | Docs |
|----------|--------|---------|------|
| `/market/instruments` | GET | Instrument master CSV (`equity`, `fno`, `index`, `mcx`) | [05](05-instruments.md) |
| `/market/quotes/full` | GET | Full market quotes (NSE/BSE/NFO/MCX) | [06](06-market-quotes.md) |
| `/market/quotes/ltp` | GET | Last traded price only | [06](06-market-quotes.md) |
| `/market/quotes/mkt` | GET | Market depth | [06](06-market-quotes.md) |
| `/market/historical/{interval}` | GET | Historical OHLCV candles | [07](07-historical-data.md) |
| `/market/historical/expired/{interval}` | GET | OHLCV candles for expired F&O contracts | [07](07-historical-data.md) |
| `/market/instruments/search` | GET | Search live derivative contracts | [18](18-contracts.md) |
| `/market/instruments/expiries` | GET | Upcoming expiries for an underlying | [18](18-contracts.md) |
| `/market/instruments/expired/search` | GET | Search expired contracts | [18](18-contracts.md) |
| `/market/instruments/expired/expiries` | GET | Past expiries within a window | [18](18-contracts.md) |
| `/market/instruments/expired/contracts` | GET | Full chain for one past expiry | [18](18-contracts.md) |

## 3. Order Management

| Endpoint | Method | Purpose | Docs |
|----------|--------|---------|------|
| `/order` | POST | Place a new order | [09](09-order-management.md) |
| `/order/modify` | POST | Modify a pending order | [09](09-order-management.md) |
| `/order/cancel` | POST | Cancel an order | [09](09-order-management.md) |
| `/order` | GET | Single order details — GET with JSON body | [09](09-order-management.md) |
| `/order-book` | GET | Daily order history | [09](09-order-management.md) |
| `/order/trades` | GET | Trades (fills) for one order — GET with JSON body | [09](09-order-management.md) |
| `/trade-book` | GET | Trade book for a segment | [09](09-order-management.md) |

## 4. Smart Orders (GTT)

| Endpoint | Method | Purpose | Docs |
|----------|--------|---------|------|
| `/smart/order` | POST | Multi-leg GTT / OCO / TRIGGER order, optional slicing | [10](10-smart-orders.md) |
| `/smart/order/modify` | POST | Modify a smart order (parent or leg) | [10](10-smart-orders.md) |
| `/smart/order/cancel` | POST | Cancel a smart order (parent or leg) | [10](10-smart-orders.md) |

No smart-order list endpoint exists; smart orders appear in `/order-book`.

## 5. Portfolio & Risk

| Endpoint | Method | Purpose | Docs |
|----------|--------|---------|------|
| `/portfolio/holdings` | GET | Equity holdings in Demat account | [12](12-portfolio-funds.md) |
| `/portfolio/positions` | GET | Open positions (equity, F&O, commodity) | [12](12-portfolio-funds.md) |
| `/margin` | GET | Margin calculation for one order — GET with JSON body | [11](11-margin-calculator.md) |

## 6. WebSocket Streaming

| Stream | URL | Docs |
|--------|-----|------|
| Price Feed | `wss://ws-prices.indstocks.com/api/v1/ws/prices` | [08](08-websockets.md) |
| Order Updates | `wss://ws-order-updates.indstocks.com/api/v1/ws/trades` | [08](08-websockets.md) |

## 7. Options Toolkit

| Endpoint | Method | Purpose | Docs |
|----------|--------|---------|------|
| `/market/option-chain` | GET | Option chain with Greeks and IV (live) | [13](13-utility.md) |

## 8. Reference

| Page | Contents | Docs |
|------|----------|------|
| Glossary & Constants | Enums, prefixes, identifier formats, MCX trading rules | [16](16-glossary.md) |
| FAQ | Official FAQ, with corrections | [17](17-faq.md) |
| Error Bucket | Error types, RMS messages, troubleshooting | [14](14-errors.md) |
| Changelog | Dated feature changes | [19](19-changelog.md) |

The live page also links a **Postman collection**, an **OpenAPI spec**, and "LLM Metadata"
(`/llms/`, `/llms-full.txt`) as developer resources.

## Discrepancies on the live overview page

| Live overview says | Endpoint pages say |
|--------------------|--------------------|
| `/trades/{order_id}` (GET) | `GET /order/trades` with a JSON body |
| No `GET /order`, contracts, expired-history or `/generate/token` rows | All are documented endpoints |
| `/portfolio/positions` — "open derivative positions" | Equity, derivative and commodity positions |
| WebSocket "Portfolio Changes" stream | Only price and order-update streams exist |
| WebSocket example `wss://api.indstocks.com/ws` | `wss://ws-prices.indstocks.com/api/v1/ws/prices` |
| "Multi-exchange support (NSE, BSE)"; "All order types supported (Market, Limit, Stop-Loss, GTT)" | MCX is also supported; `/order` takes only LIMIT/MARKET — stop-loss via smart orders |
| "Sub-20ms latency" | The FAQ says sub-100ms |
| "Historical Data: 10+ years" | Not stated on the Historical Data page |
| Official SDKs (Python, JavaScript, Java) | Coming soon — not released |
