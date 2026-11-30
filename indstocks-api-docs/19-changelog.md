# Changelog

> Source: https://api-docs.indstocks.com/changelog/

*New page.* The official changelog of new features, changes and fixes to INDmoney APIs, newest
first. Tags: **New** (a feature or endpoint), **Changed** (existing behaviour), **Docs**
(documentation only). Scope is **Indian** (Indian Markets API, mirrored here), **Global**
(Global Stocks API, not mirrored) or **All**.

## 26 November 2026

| Tag | Scope | Change | Mirror page |
|-----|-------|--------|-------------|
| New | Global | Global Stocks APIs: trade US stocks and ETFs, and UCITS ETFs listed on the LSE | — (not mirrored) |
| Changed | All | Token generation moves to `https://api.indmoney.com/generate/token`. The old host still works for now | [04](04-authentication-users.md) |
| Changed | All | One access token now works for Indian and Global stocks; a new token replaces the previous one for both | [04](04-authentication-users.md#token-lifecycle) |

## 11 October 2026

| Tag | Scope | Change | Mirror page |
|-----|-------|--------|-------------|
| New | Indian | Commodity (MCX) trading on orders, smart orders, positions and margin | [16](16-glossary.md#commodity-mcx-trading) |
| New | Indian | MCX quotes: LTP, full quote and depth accept `MCX_` scrip codes | [06](06-market-quotes.md) |
| New | Indian | Order slicing: `slice_order: true` on smart orders splits a large F&O or MCX order, up to 10 slices | [10](10-smart-orders.md#slicing-large-orders) |
| New | Indian | `child_order_id` and `parent_order_id` on order reads link an order to its stop-loss/target leg | [09](09-order-management.md#get-order-details) |

## 23 September 2026

| Tag | Scope | Change | Mirror page |
|-----|-------|--------|-------------|
| New | Indian | Expired contract candles: OHLCV history for expired NSE and BSE F&O contracts | [07](07-historical-data.md#get-expired-contract-candles) |

## 8 September 2026

| Tag | Scope | Change | Mirror page |
|-----|-------|--------|-------------|
| Docs | Indian | Candle timestamps: `ts` is the candle's open time | [07](07-historical-data.md#candle-timestamps) |
| Docs | Indian | Maximum range per call and how to page past it | [07](07-historical-data.md#paging-by-date-range) |

## 21 August 2026

| Tag | Scope | Change | Mirror page |
|-----|-------|--------|-------------|
| New | Indian | Contracts & Expiries: five endpoints to search live and expired derivative contracts | [18](18-contracts.md) |

## 17 August 2026

| Tag | Scope | Change | Mirror page |
|-----|-------|--------|-------------|
| Changed | Indian | Stop-loss and target legs on `TRIGGER` smart orders are validated against the entry price | [10](10-smart-orders.md) |

## 13 August 2026

| Tag | Scope | Change | Mirror page |
|-----|-------|--------|-------------|
| New | Indian | Option chain with Greeks: full strike ladder with OI, IV, delta, gamma, theta and vega | [13](13-utility.md) |
| New | Indian | Order remarks: tag an order with your own `remarks`, returned on order and trade reads | [09](09-order-management.md#order-remarks) |

> The changelog does not list several other changes visible on the live pages since the
> 2026-08-06 sync — e.g. token expiry changed from "24 hours" to "07:00 IST the next day",
> `IOC` validity removed, `algo_id` made optional, the order-updates WebSocket frame documented,
> `/portfolio/positions` filters made optional, and brokerage stated as ₹10 (was ₹5).
