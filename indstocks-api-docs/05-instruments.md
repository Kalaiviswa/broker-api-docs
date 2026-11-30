# Instruments Master

> Source: https://api-docs.indstocks.com/instruments/

The Instruments Master is the reference list of all tradable instruments. Every other
endpoint identifies an instrument by the `SECURITY_ID` (token) found in this file. It is
returned as a **CSV file**, not JSON.

| Request Type | Path | Description |
|--------------|------|-------------|
| `GET` | `/market/instruments` | Fetches the CSV file for a specific market segment |

## Get Instruments

**Endpoint:** `GET /market/instruments`

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `source` | string | ✅ | Market segment. Enum: `equity`, `fno`, `index`, `mcx` |

### `source` Values

| `source` | Returns | Columns |
|----------|---------|---------|
| `equity` | Cash-market instruments | 26 |
| `fno` | Equity and index derivatives | 23 |
| `mcx` | MCX commodity futures and options | 23 |
| `index` | Index underlyings | 3 |

### Authentication

Requires the `Authorization` header with your access token.

### Request

```bash
curl --location 'https://api.indstocks.com/market/instruments?source=fno' \
--header 'Authorization: YOUR_ACCESS_TOKEN' \
--output instruments.csv
```

MCX file: `https://api.indstocks.com/market/instruments?source=mcx`.

> The response is a raw CSV stream, not JSON — use `--output` (or your HTTP client's
> file-download equivalent) to save it to disk.

### CSV Columns (`equity`, `fno`, `mcx`)

| Column | Description |
|--------|-------------|
| `EXCH` | Exchange identifier (e.g. `NSE`, `BSE`) |
| `SEGMENT` | Market segment (e.g. `E` = Equity, `FNO`) |
| `SECURITY_ID` | Unique instrument identifier (the token used across the API) |
| `INSTRUMENT_NAME` | Instrument type (e.g. `EQUITY`, `FUTCUR`) |
| `EXPIRY_CODE` | Numeric expiry code; `0` for non-derivatives |
| `TRADING_SYMBOL` | Exchange trading symbol |
| `LOT_UNITS` | F&O contract lot size |
| `CUSTOM_SYMBOL` | More descriptive symbol for the instrument |
| `EXPIRY_DATE` | Derivative expiry date |
| `STRIKE_PRICE` | Options strike price |
| `OPTION_TYPE` | `CE` (Call) or `PE` (Put) |
| `TICK_SIZE` | Minimum price movement |
| `EXPIRY_FLAG` | Expiry type indicator (e.g. `M` = monthly) |
| `SEM_EXCH_INSTRUMENT_TYPE` | Exchange-defined instrument type |
| `SERIES` | Series code (e.g. `EQ`) |
| `SYMBOL_NAME` | Base symbol name (e.g. `HDFCBANK`) |
| `UNDERLYING_SCRIP_NAME` | The underlying's full name for a derivative (e.g. `ADANI PORT & SEZ LTD`); empty for cash-market rows |
| `FREEZE_QTY` | Largest quantity the exchange accepts on a single order — use it to size a sliced order (see [Smart Orders](10-smart-orders.md#slicing-large-orders)) |
| `UPPER_LIMIT` | Day's upper price band. **Absolute price** for `equity` and `fno`; **percentage** for `mcx` |
| `LOWER_LIMIT` | Day's lower price band. Same units as `UPPER_LIMIT` |
| `ISIN` | ISIN; populated for cash-market rows, empty for derivatives |
| `GENERAL_FACTOR` | Converts the quoted price into the contract's rupee value. Meaningful on `mcx` (e.g. `1` for silver, `0.125` for gold guinea); `0` elsewhere |
| `DELIVERY_UNIT` | Unit the contract settles in (`KGS`, `GRMS`). `mcx` only; empty elsewhere |

> **`source=equity` carries three extra columns** after the 23 above, for 26 in all:
> `INTRADAY_LEVERAGE` (intraday multiplier), `HAIRCUT_PERCENTAGE` (pledge haircut) and
> `PLEDGE_ELIGIBLE` (`true`/`false`). `fno` and `mcx` share the 23 columns exactly.

> ⚠️ **`UPPER_LIMIT` / `LOWER_LIMIT` are not in the same units on MCX.** On `equity` and `fno`
> they are absolute prices. On `mcx` they are **percentages applied to the contract's
> `prev_close`** — a silver future carrying `4`/`4` means ±4% around the previous close, not a
> price of 4. [Full Market Quotes](06-market-quotes.md) returns the band already resolved in
> `upper_circuit` / `lower_circuit`; prefer those. A limit outside the band is rejected with
> the resolved range:
> `Limit Price is outside circuit limits or execution band range. Allowed range: 212384.00 - 230082.00`

### `source=index` — a different, three-column file

The index file has only `EXCH`, `SEGMENT`, `SECURITY_ID`:

```
EXCH,SEGMENT,SECURITY_ID
NSE,NIFTY 50,40000001
NSE,NIFTY IT,40000004
BSE,BSE Focused IT,40000129
```

> ⚠️ In this file the second column is labelled `SEGMENT` but contains the **index name** —
> parsing by header name is misleading. Read it positionally.

### Underlying `SECURITY_ID` for the option chain

The [Option Chain](13-utility.md) `underlying-scrip` parameter takes the underlying's
`SECURITY_ID`:

- Index underlying → `source=index` (e.g. `40000001` for NIFTY 50)
- Stock underlying → `source=equity`, cash-market row (e.g. `2885` for RELIANCE on NSE)

Do **not** use a `SECURITY_ID` from `source=fno` — those identify individual contracts, not
the underlying.

> **Tip:** Download the relevant files periodically (contracts change on expiry) and build a
> local lookup from `TRADING_SYMBOL` / `CUSTOM_SYMBOL` → `SECURITY_ID`.
