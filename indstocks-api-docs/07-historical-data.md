# Historical Data

> Source: https://api-docs.indstocks.com/historicalData/

Fetches time-series **OHLCV** (Open, High, Low, Close, Volume) candle data. Two endpoints share
the same candle contract, the same intervals and the same per-call limits: one for instruments
that are still trading, and one for **F&O contracts that have expired**. They differ only in how
an instrument is identified.

| Request Type | Path | Description |
|--------------|------|-------------|
| `GET` | `/market/historical/{interval}` | Historical OHLCV data for live instruments |
| `GET` | `/market/historical/expired/{interval}` | Historical OHLCV data for expired F&O contracts |

> ⚠️ The historical-data page does **not mention MCX** at all. It names only the `NSE_` (cash)
> and `NFO_` (F&O) prefixes for `scrip-codes`, and the expired endpoint accepts only `NFO` /
> `BFO`. MCX history is neither documented nor excluded.

---

## Get Historical Candles

**Endpoint:** `GET /market/historical/{interval}`

### Path Parameters

| Parameter | Description |
|-----------|-------------|
| `interval` | Candle timeframe (see [Supported Intervals](#supported-intervals--maximum-time-range)) |

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `scrip-codes` | string | ✅ | Comma-separated list of **at most 5** instrument identifiers (e.g. `NSE_3045,NFO_51011`) |
| `start_time` | int64 | ✅ | Start timestamp, Unix epoch **milliseconds** (inclusive) |
| `end_time` | int64 | ✅ | End timestamp, Unix epoch **milliseconds** (exclusive) |

> ⚠️ **Up to 5 instruments per request.** More returns
> `400 {"debug_info": "Invalid scrip codes", "message": "Bad Request"}`. Repeated codes are
> de-duplicated and count once. Batch larger universes five at a time.
>
> The segment travels in each code's prefix — `NSE_` for cash, `NFO_` for F&O — so there is no
> separate `segment` parameter.

### Request

```bash
curl --location 'https://api.indstocks.com/market/historical/1minute?scrip-codes=NSE_3045&start_time=1750055540000&end_time=1750141940000' \
  --header 'Authorization: YOUR_ACCESS_TOKEN'
```

### Response

```json
{
  "success": true,
  "data": {
    "NSE_1594": {
      "candles": [
        { "ts": 1782877500, "o": 1007, "h": 1013.9, "l": 999.3, "c": 1000.4, "v": 2847163 },
        { "ts": 1782881100, "o": 1000.4, "h": 1002, "l": 996.7, "c": 999.6, "v": 1389042 }
      ]
    }
  }
}
```

| Field | Description |
|-------|-------------|
| `ts` | Candle **open** time, Unix epoch **seconds** (IST). See [Candle timestamps](#candle-timestamps) |
| `o` | Open price |
| `h` | High price |
| `l` | Low price |
| `c` | Close price |
| `v` | Volume |

> ⚠️ **This endpoint does not use the standard response envelope.** It returns
> `"success": true` rather than `"status": "success"` — check `success`, not `status`. Errors
> use the shape `{"debug_info": "...", "message": "Bad request"}` (see the error strings below).

- `data` is keyed by **scrip code** — each requested code gets its own `candles` array; they
  are not merged.
- Codes with **no data in the window are omitted** from `data` — read the keys returned rather
  than assuming one per code requested.
- Candles carry only `ts`, `o`, `h`, `l`, `c`, `v` across every interval and segment. For
  **open interest**, use the [Option Chain](13-utility.md), which returns OI and previous OI
  per leg.

> ⚠️ **Unit mismatch:** `start_time` / `end_time` are epoch **milliseconds**, but candle `ts`
> is epoch **seconds**. Multiply `ts` by 1000 when using it to build the next request.

### Candle timestamps

`ts` is the time the candle **opens**. Each candle covers the half-open interval
`[ts, ts + interval)`.

| Candle `ts` (`5minute`) | Covers the minutes | Next candle opens |
|-------------------------|--------------------|-------------------|
| `09:15` | 09:15 – 09:19 | `09:20` |
| `09:20` | 09:20 – 09:24 | `09:25` |
| `09:25` | 09:25 – 09:29 | `09:30` |

The `09:20` candle opens on the first trade at or after 09:20:00 and closes on the last trade
before 09:25:00. Same rule on every interval and on both endpoints. If your engine indexes bars
by closing time, add the interval to `ts`.

> **Intraday candles are anchored to the session open.** Buckets align to **09:15 IST**, not to
> wall-clock `:00`/`:05`: `5minute` at 09:15, 09:20, 09:25 …; `15minute` at 09:15, 09:30,
> 09:45 …; `60minute` at 09:15, 10:15, 11:15 …

---

## Get Expired Contract Candles

The same OHLCV candles for **F&O contracts whose expiry has already passed**. Contracts are
identified by `trading_symbol` (returned by Search Expired Contracts and Contracts for an
Expired Expiry — see [Contracts & Expiries](18-contracts.md)). Exchanges reuse numeric
instrument tokens once a contract expires, so `trading_symbol` is the stable identifier.

**Endpoint:** `GET /market/historical/expired/{interval}`

### Trading symbol composition

```
<UNDERLYING><YYMMMDD><STRIKE><CE|PE>     options
<UNDERLYING><YYMMMDD>FUT                 futures
```

The expiry is `YYMMMDD`: two-digit **year**, three-letter uppercase month, two-digit **day**.

| Trading symbol | Underlying | Expiry (`YYMMMDD`) | Expiry date | Strike | Side |
|----------------|------------|--------------------|-------------|--------|------|
| `NIFTY26AUG2523950CE` | `NIFTY` | `26AUG25` | 2026-08-25 | `23950` | `CE` |
| `NIFTY26JUL2825950PE` | `NIFTY` | `26JUL28` | 2026-07-28 | `25950` | `PE` |
| `NIFTY26AUG25FUT` | `NIFTY` | `26AUG25` | 2026-08-25 | — | — |

> ⚠️ `26AUG25` is **25 August 2026**, not 26 August 2025. Take symbols from Contracts &
> Expiries rather than building them by hand.

### Path Parameters

| Parameter | Description |
|-----------|-------------|
| `interval` | Same values and per-call maximums as the live endpoint |

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `trading-symbols` | string | ✅ | Comma-separated list of **1 to 50** `trading_symbol`s (e.g. `NIFTY26AUG2523950CE`) |
| `start_time` | int64 | ✅ | Start timestamp, epoch milliseconds (inclusive) |
| `end_time` | int64 | ✅ | End timestamp, epoch milliseconds (exclusive) |
| `segment` | string | | Exchange derivatives segment. Enum: `NFO`, `BFO`. Default: `NFO` |

These four are the complete query contract; the account is resolved from the access token.

> ⚠️ **Up to 50 symbols per request.** More returns
> `400 {"debug_info": "trading-symbols must contain 1-50 symbols.", "message": "Bad request"}`.
> Size batching per endpoint (5 live vs 50 expired).

> ⚠️ **Set `segment=BFO` for BSE derivatives.** `NFO` = NSE Derivatives (F&O), `BFO` = BSE
> Derivatives (F&O). A BSE `trading_symbol` sent without `segment=BFO` is looked up against NSE,
> finds no match, and is **absent from `data`**. These are the exchange-segment codes used in
> scrip-code / WebSocket prefixes, not the `segment=DERIVATIVE` value used by Contracts &
> Expiries.

### Request

NSE derivatives (default segment):

```bash
curl --location 'https://api.indstocks.com/market/historical/expired/1minute?trading-symbols=NIFTY26AUG2523950CE&start_time=1787542200000&end_time=1787652000000' \
--header 'Authorization: YOUR_ACCESS_TOKEN'
```

BSE derivatives:

```bash
curl --location 'https://api.indstocks.com/market/historical/expired/1minute?trading-symbols=SENSEX26AUG2581000CE&segment=BFO&start_time=1787542200000&end_time=1787652000000' \
--header 'Authorization: YOUR_ACCESS_TOKEN'
```

### Response

Identical in shape to the live endpoint, keyed by `trading_symbol` instead of scrip code:

```json
{
  "success": true,
  "data": {
    "NIFTY26AUG2523950CE": {
      "candles": [
        { "ts": 1787543100, "o": 374.1, "h": 395.15, "l": 374.1, "c": 390, "v": 19955 },
        { "ts": 1787543160, "o": 390, "h": 402.5, "l": 388.2, "c": 399.7, "v": 14320 }
      ]
    }
  }
}
```

The candle contract (open-time `ts` in seconds, `[ts, ts + interval)`, 09:15 anchoring,
per-interval maximums) is identical to the live endpoint.

- A symbol with no data in the window, or one the endpoint does not recognise (a numeric
  `security_id` sent instead of a trading symbol, or a BSE contract without `segment=BFO`), is
  **absent** from `data` rather than returned empty.
- A zero-width window (`start_time == end_time`) returns `"candles": null`.

---

## Supported Intervals & Maximum Time Range

| Interval | `{interval}` value | Max Range per Call |
|----------|--------------------|--------------------|
| 1 Minute | `1minute` | 7 Days |
| 2 Minutes | `2minute` | 7 Days |
| 3 Minutes | `3minute` | 7 Days |
| 4 Minutes | `4minute` | 7 Days |
| 5 Minutes | `5minute` | 7 Days |
| 10 Minutes | `10minute` | 7 Days |
| 15 Minutes | `15minute` | 7 Days |
| 30 Minutes | `30minute` | 7 Days |
| 1 Hour | `60minute` | **15 Days** |
| 2 Hours | `120minute` | **15 Days** |
| 3 Hours | `180minute` | **15 Days** |
| 4 Hours | `240minute` | **15 Days** |
| 1 Day | `1day` | 1 Year |
| 1 Week | `1week` | 1 Year |
| 1 Month | `1month` | 1 Year |

These apply to both endpoints. The maximum is a **per-call ceiling, not the depth of history**
— reach further back by making more calls, one window at a time, walking backwards. On `1week`
and `1month` the candles land on week/month boundaries, so a full one-year request comes back
spanning slightly less than a year.

> ⚠️ Use the exact values above (the complete set; there is no `1second`). Hour intervals are in
> minutes and day/week/month take the `1` prefix. Other values return
> `400 {"debug_info": "invalid interval.", "message": "Bad request"}`.

### Paging by date range

> ⚠️ **A wider request returns the maximum window, not an error.** A window wider than the
> interval's maximum returns `200` with `"success": true` and only the maximum window's data.
> Neither endpoint returns a continuation token — page by date range: size each request to the
> maximum, check the candles received against what the window should contain, and walk
> backwards stitching results.

## Notes

- `start_time` / `end_time` are IST, epoch milliseconds; candle `ts` is epoch seconds.
- `start_time` must not be later than `end_time`:
  `400 {"debug_info": "start_time must not be after end_time.", "message": "Bad request"}`.
- Live endpoint: `scrip-codes`, max **5**. Expired endpoint: `trading-symbols`, max **50**.
- Both return only `ts`, `o`, `h`, `l`, `c`, `v`. For open interest, use the Option Chain.
