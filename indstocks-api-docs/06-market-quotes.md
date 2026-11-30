# Market Quotes

> Source: https://api-docs.indstocks.com/MarketQuote/

Real-time market quotes come in three flavors — a full snapshot, a lightweight LTP, and a
5-level market depth. All three accept the same `scrip-codes` parameter and require the
`Authorization` header. **Equity, derivative and MCX commodity instruments are all supported,
and may be mixed in a single request.**

| Request Type | Path | Description |
|--------------|------|-------------|
| `GET` | `/market/quotes/full` | Full market quotes for one or more instruments |
| `GET` | `/market/quotes/ltp` | Only the LTP for one or more instruments |
| `GET` | `/market/quotes/mkt` | Market depth for one or more instruments |

## Instrument Format (`scrip-codes`)

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `scrip-codes` | string | ✅ | Comma-separated identifiers, each `SEGMENT_INSTRUMENTTOKEN` (segment prefix + `SECURITY_ID` from the Instruments file). Example: `NSE_3045,NFO_51011,MCX_495214` |

| Prefix | Instruments | `source` in the instruments master |
|--------|-------------|------------------------------------|
| `NSE_` | NSE cash-market scrips | `equity` |
| `BSE_` | BSE cash-market scrips | `equity` |
| `NFO_` | NSE equity and index derivatives | `fno` |
| `MCX_` | MCX commodity futures and options | `mcx` |

- Segments may be mixed freely in one request.
- `/market/quotes/full` and `/market/quotes/ltp`: up to **1,000 instruments** per request.
- `/market/quotes/mkt`: one or more instruments (no documented cap).

> ⚠️ Every identifier must resolve — a **single unknown code fails the whole request** with
> `400` and `Invalid scrip codes or mode`, rather than returning the rest.

---

## Full Market Quote

Returns a comprehensive snapshot including OHLC, day change, volume, circuit limits, 52-week
range, and market depth.

**Endpoint:** `GET /market/quotes/full`

### Request

```bash
curl --location 'https://api.indstocks.com/market/quotes/full?scrip-codes=NSE_3045' \
--header 'Authorization: YOUR_ACCESS_TOKEN'
```

### Response

```json
{
  "status": "success",
  "data": {
    "NSE_3045": {
      "live_price": 788.8,
      "day_change": -3.5,
      "day_change_percentage": -0.44,
      "day_low": 788.35,
      "day_high": 795.5,
      "day_open": 792.5,
      "prev_close": 792.3,
      "52week_high": 899,
      "52week_low": 680,
      "upper_circuit": 871.5,
      "lower_circuit": 713.1,
      "market_depth": { "aggregate": { }, "depth": [ ] },
      "volume": 3546732
    }
  }
}
```

The full quote embeds the same `market_depth` object documented under
[Market Depth](#market-depth) below.

### MCX commodity contract

```bash
curl --location 'https://api.indstocks.com/market/quotes/full?scrip-codes=MCX_495214' \
--header 'Authorization: YOUR_ACCESS_TOKEN'
```

A commodity contract returns the same fields as any other instrument, with `open_interest`
and `open_interest_change` as on a derivative. `upper_circuit` and `lower_circuit` come back
as **resolved prices**, not the percentages the instruments master carries for MCX
(excerpt):

```json
{
  "status": "success",
  "data": {
    "MCX_495214": {
      "live_price": 225820,
      "prev_close": 221233,
      "upper_circuit": 230082,
      "lower_circuit": 212384
    }
  }
}
```

> Derivative quotes include `open_interest` and `open_interest_change`; these fields are not
> shown in the equity example above.

---

## LTP Quote

A lightweight alternative to the full quote that returns only the last traded price.

**Endpoint:** `GET /market/quotes/ltp`

```bash
curl --location 'https://api.indstocks.com/market/quotes/ltp?scrip-codes=NSE_3045,MCX_495214' \
--header 'Authorization: YOUR_ACCESS_TOKEN'
```

### Response

```json
{
  "status": "success",
  "data": {
    "NSE_3045": {
      "live_price": 792.5
    }
  }
}
```

---

## Market Depth

Retrieves 5-level market depth (bid/ask book) for one or more instruments.

**Endpoint:** `GET /market/quotes/mkt`

```bash
curl --location 'https://api.indstocks.com/market/quotes/mkt?scrip-codes=NSE_3045' \
--header 'Authorization: YOUR_ACCESS_TOKEN'
```

### Response

```json
{
  "status": "success",
  "data": {
    "NSE_3045": {
      "market_depth": {
        "aggregate": {
          "total_buy": "5,82,909",
          "total_sell": "11,01,938",
          "buy_percentage": 34.6,
          "sell_percentage": 65.4
        },
        "depth": [
          { "buy": { "quantity": "6.00", "price": "788.95" }, "sell": { "quantity": "21.00", "price": "789.00" } },
          { "buy": { "quantity": "756.00", "price": "788.70" }, "sell": { "quantity": "255.00", "price": "789.05" } },
          { "buy": { "quantity": "456.00", "price": "788.65" }, "sell": { "quantity": "264.00", "price": "789.10" } },
          { "buy": { "quantity": "2,318", "price": "788.60" }, "sell": { "quantity": "1,792", "price": "789.15" } },
          { "buy": { "quantity": "1,644", "price": "788.55" }, "sell": { "quantity": "1,328", "price": "789.20" } }
        ]
      }
    }
  }
}
```

| Field | Description |
|-------|-------------|
| `aggregate.total_buy` / `total_sell` | Total bid / ask quantity across the book |
| `aggregate.buy_percentage` / `sell_percentage` | Buy vs sell distribution |
| `depth[]` | Top 5 levels; each entry has a `buy` and a `sell` side with `quantity` and `price` |

> ⚠️ In the official example, **depth quantities and prices are strings, not numbers**, and are
> **locale-formatted with Indian-grouping commas** (`"5,82,909"`, `"2,318"`). Some values also
> carry decimals (`"6.00"`). Strip commas before parsing. There is **no order-count field** per
> level.
