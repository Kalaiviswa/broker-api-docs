# Contracts & Expiries

> Source: https://api-docs.indstocks.com/contracts/

*New page (added upstream 21 August 2026).* These endpoints discover individual derivative
contracts and their expiry dates — both currently trading and long expired — by querying on an
underlying instead of downloading and filtering the whole Instruments Master CSV. The expired
side is what makes historical options work: it tells you which strikes existed for an expiry
that has already passed.

| Request Type | Path | Description |
|--------------|------|-------------|
| `GET` | `/market/instruments/search` | Search currently trading contracts for an underlying |
| `GET` | `/market/instruments/expiries` | List upcoming expiry dates for an underlying |
| `GET` | `/market/instruments/expired/search` | Search contracts whose expiry has passed |
| `GET` | `/market/instruments/expired/expiries` | List past expiry dates within a window |
| `GET` | `/market/instruments/expired/contracts` | Full contract chain for one past expiry |

## Shared Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `underlying` | string | Underlying symbol, e.g. `NIFTY`, `RELIANCE`. Required on every endpoint |
| `segment` | string | Market segment. Required on every endpoint. **Only `DERIVATIVE` is supported** |
| `instrument_type` | string | One contract type. Enum: `OPTIDX`, `OPTSTK`, `FUTIDX`, `FUTSTK` |
| `option_type` | string | Calls or puts. Enum: `CE`, `PE` |
| `expiry` | date | A single expiry, `YYYY-MM-DD` |

All dates, in requests and responses, are `YYYY-MM-DD`.

> `segment=EQUITY` support is on the roadmap; for cash-market instruments use the
> [Instruments Master](05-instruments.md) CSV with `source=equity`. There is no MCX/commodity
> instrument type on these endpoints.

---

## Search Contracts

Returns the contracts currently trading on an underlying — options, futures, or both.

**Endpoint:** `GET /market/instruments/search`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `underlying` | string | ✅ | Underlying symbol, e.g. `NIFTY` |
| `segment` | string | ✅ | `DERIVATIVE` |
| `instrument_type` | string | | `OPTIDX`, `OPTSTK`, `FUTIDX` or `FUTSTK`. Omit for every type |
| `expiry` | date | | Restrict to one expiry |
| `strike_from` | number | | Lower strike bound (options only) |
| `strike_to` | number | | Upper strike bound (options only) |
| `option_type` | string | | `CE` or `PE` (options only) |
| `page` | integer | | Page number. Default `1` |
| `page_size` | integer | | Results per page. Default `50`, max `100` |

```bash
curl --location 'https://api.indstocks.com/market/instruments/search?underlying=NIFTY&segment=DERIVATIVE&instrument_type=FUTIDX' \
--header 'Authorization: YOUR_ACCESS_TOKEN'
```

```json
{
  "status": "success",
  "data": {
    "count": 804,
    "page": 1,
    "page_size": 50,
    "instruments": [
      {
        "security_id": "58072",
        "trading_symbol": "NIFTY26AUG25FUT",
        "expiry": "2026-08-25",
        "strike_price": null,
        "option_type": null,
        "lot_size": 75
      }
    ]
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `count` | integer | Total matching contracts across all pages |
| `page` / `page_size` | integer | Echo of the requested pagination |
| `instruments[].security_id` | string | Numeric ID, for `scrip-codes` and order placement |
| `instruments[].trading_symbol` | string | Exchange trading symbol |
| `instruments[].expiry` | date | Contract expiry |
| `instruments[].strike_price` | number | Strike for options; `null` for futures |
| `instruments[].option_type` | string | `CE`/`PE` for options; `null` for futures |
| `instruments[].lot_size` | integer | Contract lot size |

- Omitting `instrument_type` mixes options and futures (futures have `null` strike and option
  type).
- Index futures follow the monthly expiry cycle — a weekly expiry has options but no index
  futures.

> The `trading_symbol` format here (`NIFTY26AUG25FUT`) differs from the option chain's
> `NIFTY-Aug2026-24450-CE` style.

---

## List Expiries

Returns upcoming expiry dates for an underlying.

**Endpoint:** `GET /market/instruments/expiries`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `underlying` | string | ✅ | Underlying symbol |
| `segment` | string | ✅ | `DERIVATIVE` |

```bash
curl --location 'https://api.indstocks.com/market/instruments/expiries?underlying=NIFTY&segment=DERIVATIVE' \
--header 'Authorization: YOUR_ACCESS_TOKEN'
```

`data` is a flat array of dates in **ascending** order, upcoming expiries only:

```json
{
  "status": "success",
  "data": ["2026-08-25", "2026-09-01", "2026-09-08"]
}
```

---

## Search Expired Contracts

The same search over contracts whose expiry has passed.

**Endpoint:** `GET /market/instruments/expired/search`

Every Search Contracts parameter, plus a mandatory window:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `expiry_from` | date | ✅ | Start of the expiry window |
| `expiry_to` | date | ✅ | End of the window. **Max span 5 years** |

```bash
curl --location 'https://api.indstocks.com/market/instruments/expired/search?underlying=NIFTY&segment=DERIVATIVE&instrument_type=OPTIDX&expiry_from=2024-08-19&expiry_to=2026-07-20&page=1&page_size=50' \
--header 'Authorization: YOUR_ACCESS_TOKEN'
```

Same shape as Search Contracts, **without `security_id`**:

```json
{
  "status": "success",
  "data": {
    "count": 804,
    "page": 1,
    "page_size": 50,
    "instruments": [
      {
        "trading_symbol": "NIFTY26JUL2825950CE",
        "expiry": "2026-07-28",
        "strike_price": 25950,
        "option_type": "CE",
        "lot_size": 75
      }
    ]
  }
}
```

> Exchanges reuse numeric tokens after expiry, so expired contracts are identified by
> `trading_symbol`. Pass it as `trading-symbols` to
> [Get Expired Contract Candles](07-historical-data.md#get-expired-contract-candles).

Both window bounds are mandatory, the span may not exceed 5 years, and an inverted window is
rejected.

---

## List Expired Expiries

Returns past expiry dates for an underlying within a window.

**Endpoint:** `GET /market/instruments/expired/expiries`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `underlying` | string | ✅ | Underlying symbol |
| `segment` | string | ✅ | `DERIVATIVE` |
| `expiry_from` | date | ✅ | Start of the window |
| `expiry_to` | date | ✅ | End of the window. **Max span 1 year** |

```bash
curl --location 'https://api.indstocks.com/market/instruments/expired/expiries?underlying=NIFTY&segment=DERIVATIVE&expiry_from=2025-10-23&expiry_to=2026-08-09' \
--header 'Authorization: YOUR_ACCESS_TOKEN'
```

`data` is a flat array in **descending** order (newest first — opposite of List Expiries):

```json
{
  "status": "success",
  "data": ["2026-08-04", "2026-07-28", "2026-07-21"]
}
```

---

## Get Contracts for an Expired Expiry

Returns the full contract chain for one past expiry.

**Endpoint:** `GET /market/instruments/expired/contracts`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `underlying` | string | ✅ | Underlying symbol |
| `segment` | string | ✅ | `DERIVATIVE` |
| `expiry` | date | ✅ | Must be a date returned by List Expired Expiries |
| `instrument_type` | string | | `OPTIDX`, `OPTSTK`, `FUTIDX` or `FUTSTK`. Omit for every type |

```bash
curl --location 'https://api.indstocks.com/market/instruments/expired/contracts?underlying=NIFTY&segment=DERIVATIVE&expiry=2026-07-28' \
--header 'Authorization: YOUR_ACCESS_TOKEN'
```

`data` is a **flat array** (not the paginated object of the search endpoints):

```json
{
  "status": "success",
  "data": [
    {
      "trading_symbol": "NIFTY26JUL2825950CE",
      "instrument_type": "OPTIDX",
      "strike_price": 25950,
      "option_type": "CE",
      "lot_size": 75,
      "expiry": "2026-07-28"
    }
  ]
}
```

- The complete chain arrives in one response — a NIFTY expiry is typically 460–480 rows (CE and
  PE at each strike, plus the future on monthly expiries). Pass `instrument_type` to narrow.
- Other dates return
  `400 {"debug_info": "Invalid or unknown underlying/segment/expiry passed", "message": "Bad Request"}`.

---

## Errors

Validation errors carry `message` (category) and `debug_info` (specific detail):

```json
{
  "debug_info": "segment=EQUITY is not yet supported on this endpoint; use segment=DERIVATIVE",
  "message": "Not Supported"
}
```

Log `debug_info` — it identifies which parameter needs attention. See
[Error Codes](14-errors.md).
