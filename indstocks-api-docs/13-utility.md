# Options Toolkit (Utility APIs)

> Source: https://api-docs.indstocks.com/utility/

The page formerly titled "Utility APIs" is now **Options Toolkit**. It documents one **live**
endpoint: the option chain, which returns the full strike ladder for an underlying with Greeks
and implied volatility in the same response.

| Method | Path | Purpose | Status |
|--------|------|---------|--------|
| GET | `/market/option-chain` | Option chain for an underlying, including Greeks and IV | **Live** |

> The previously listed "Coming Soon" endpoints (`GET /option-chain`,
> `GET /option-chain-symbols`, `POST /greeks`) are **no longer documented**. Greeks are now part
> of the option-chain response; expiries are served by the
> [Contracts & Expiries](18-contracts.md) endpoints.

---

## Option Chain

Retrieves the option chain for one underlying and one expiry. Each strike returns both the call
(`ce`) and put (`pe`) leg with live price, open interest, volume, top-of-book bid/ask, implied
volatility and Greeks.

**Endpoint:** `GET /market/option-chain`

### Query Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `exchange` | ✅ | Exchange of the option contracts. Enum: `NSE`, `BSE` |
| `segment` | ✅ | Segment of the **underlying**. Enum: `INDEX`, `EQUITY` |
| `underlying-scrip` | ✅ | `SECURITY_ID` of the underlying — not of an option contract (see below) |
| `expiry` | ✅ | Contract expiry, `YYYY-MM-DD` (e.g. `2026-08-18`) |
| `strike_count` | ❌ | Strikes on each side of the ATM strike. Default `10` |

> MCX is not an accepted `exchange` — the option chain covers NSE/BSE only.

### Request

```bash
curl --location 'https://api.indstocks.com/market/option-chain?exchange=NSE&segment=INDEX&underlying-scrip=40000001&expiry=2026-08-18&strike_count=10' \
--header 'Authorization: YOUR_ACCESS_TOKEN'
```

### Response

```json
{
  "status": "success",
  "data": {
    "underlying_ltp": 24471.7,
    "expiry": "2026-08-18",
    "strikes": {
      "24450": {
        "ce": {
          "security_id": "45108",
          "trading_symbol": "NIFTY-Aug2026-24450-CE",
          "last_price": 167.9,
          "previous_close_price": 274.95,
          "oi": 1608490,
          "previous_oi": 1606988,
          "volume": 9079330,
          "top_bid_price": 166.05,
          "top_bid_quantity": 195,
          "top_ask_price": 167.5,
          "top_ask_quantity": 130,
          "iv": 10.5,
          "greeks": {
            "delta": 0.56,
            "gamma": 0.0011,
            "theta": -10.04,
            "vega": 13.39
          }
        },
        "pe": {
          "security_id": "45109",
          "trading_symbol": "NIFTY-Aug2026-24450-PE",
          "last_price": 117.65,
          "previous_close_price": 88.9,
          "oi": 1579370,
          "previous_oi": 1579129,
          "volume": 11974495,
          "top_bid_price": 117.65,
          "top_bid_quantity": 195,
          "top_ask_price": 119.4,
          "top_ask_quantity": 195,
          "iv": 10.4,
          "greeks": {
            "delta": -0.44,
            "gamma": 0.0011,
            "theta": -9.95,
            "vega": 13.39
          }
        }
      },
      "24500": { "ce": { }, "pe": { } }
    }
  }
}
```

| Field | Description |
|-------|-------------|
| `underlying_ltp` | Last traded price of the underlying |
| `expiry` | Expiry of the returned chain, `YYYY-MM-DD` |
| `strikes` | Object keyed by strike price, each holding a `ce` and a `pe` leg |

Each `ce` / `pe` leg:

| Field | Description |
|-------|-------------|
| `security_id` | Contract `SECURITY_ID` — pass straight to Place Order as `security_id` |
| `trading_symbol` | Exchange trading symbol, matching `TRADING_SYMBOL` in the Instruments file |
| `last_price` | Last traded price |
| `previous_close_price` | Previous close |
| `oi` | Current open interest |
| `previous_oi` | Previous day's OI — subtract to get OI change |
| `volume` | Day's traded volume |
| `top_bid_price` / `top_bid_quantity` | Best bid and quantity |
| `top_ask_price` / `top_ask_quantity` | Best ask and quantity |
| `iv` | Implied volatility as a **percentage** (`10.5` = 10.5%) |
| `greeks` | Object with `delta`, `gamma`, `theta`, `vega` |

> **Response notes**
> - `strikes` is an **object keyed by strike**, not an array; key order is not guaranteed — sort
>   numerically.
> - The response contains `(2 × strike_count) + 1` strikes (`strike_count=3` → 7; default → 21).
> - `iv` is a sibling of `greeks`, not a member. `greeks` has exactly `delta`, `gamma`, `theta`,
>   `vega` — no `rho`.
> - No OI-change field, put-call ratio, list of other expiries, or `lot_size`/`tick_size`. Take
>   lot and tick size from the Instruments file.
> - Depth is top-of-book only; use [Market Depth](06-market-quotes.md#market-depth) for 5 levels.

### Finding `underlying-scrip`

| `segment` | Instruments source | Example |
|-----------|--------------------|---------|
| `INDEX` | `/market/instruments?source=index` | `40000001` — NIFTY 50 |
| `EQUITY` | `/market/instruments?source=equity` | `2885` — RELIANCE on NSE |

> ⚠️ Passing a contract `SECURITY_ID` from `source=fno` is a common mistake and is rejected. For a
> stock underlying use its cash-market row.

```bash
curl --location 'https://api.indstocks.com/market/option-chain?exchange=NSE&segment=EQUITY&underlying-scrip=2885&expiry=2026-08-25&strike_count=5' \
--header 'Authorization: YOUR_ACCESS_TOKEN'
```

### Errors

| Condition | HTTP | Response |
|-----------|------|----------|
| Any of `exchange`, `segment`, `underlying-scrip`, `expiry` missing or invalid | `400` | `{"message": "Bad Request", "debug_info": "Invalid exchange, segment, underlying-scrip or expiry passed"}` |
| `Authorization` header not sent | `400` | `{"message": "authorization not sent in request. Please try again.", "success": false}` |
| Rate limit exceeded | `429` | `{"error": "Rate limit exceeded", "success": false}` |

> ⚠️ **Non-standard error shapes.** This endpoint does not use the
> `{"status": "error", "error_type": "..."}` envelope. Check the HTTP status first, then read
> whichever of `debug_info`, `message` or `error` is present. An invalid `expiry` format (e.g.
> `20260818`) produces the same `400` as an unknown underlying — validate the format yourself.

Per [API Conventions](03-conventions.md#rate-limits), the Option Chain falls under the **Data
APIs** rate-limit category.
