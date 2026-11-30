# Glossary & Constants

> Source: https://api-docs.indstocks.com/glossary/

A single-page reference for every enum, prefix, and identifier format used across the API. The
live page also hosts the consolidated **Commodity (MCX) Trading** rules (below).

## Order ID Prefixes

| Prefix | Meaning | Used For |
|--------|---------|----------|
| `EQ-` | Equity order | Standard and smart-order parent orders in the `EQUITY` segment |
| `DRV-` | Derivative order | Standard and smart-order parent orders in the `DERIVATIVE` segment |
| `COM-` | Commodity order | Standard and smart-order parent orders in the `COMMODITY` segment |
| `GTT-` | Good Till Triggered | Smart-order child legs (always), `TRIGGER` smart-order parents, and `EQUITY`/`DERIVATIVE` smart-order parents when the limit price falls outside the circuit range |

See [Smart Orders (GTT)](10-smart-orders.md) for the parent/child relationship.

## Core Request Enums

| Field | Values | Used In |
|-------|--------|---------|
| `txn_type` | `BUY`, `SELL` | Orders, Smart Orders, Margin |
| `exchange` | `NSE`, `BSE`, `MCX` | Orders, Smart Orders, Margin |
| `segment` | `EQUITY`, `DERIVATIVE`, `COMMODITY` | Orders, Smart Orders, Margin, Order/Trade lookups, Portfolio Positions |
| `segment` | `INDEX`, `EQUITY` (uppercase) | Option Chain query parameter only |
| `product` | `CNC`, `INTRADAY`, `MARGIN` | Orders, Smart Orders, Margin, Portfolio Positions |
| `order_type` | `LIMIT`, `MARKET` (Orders); `LIMIT`, `MARKET`, `TRIGGER` (Smart Orders) | Orders, Smart Orders |
| `validity` | `DAY` | Orders, Smart Orders |
| `algo_id` | `99999` (NSE, MCX), `9999999999999999` (BSE). Optional | Orders, Smart Orders |
| `source` | `equity`, `fno`, `index` | Instruments CSV download |

> The glossary's `source` row still omits `mcx`; the [Instruments](05-instruments.md) page
> documents `source=mcx`.

- `exchange` and `segment` are not freely combinable: **`COMMODITY` is only valid with `MCX`,
  and `MCX` only with `COMMODITY`**.
- `product` is per segment — `EQUITY` takes `CNC`/`INTRADAY`; `DERIVATIVE` and `COMMODITY` take
  `MARGIN`/`INTRADAY`.
- The `segment` and `product` query parameters on Portfolio Positions are **case-insensitive**
  (`commodity`/`COMMODITY`, `margin`/`MARGIN`).

> ⚠️ **`segment` does not take the same values everywhere.** Orders / Smart Orders / Margin /
> lookups / Portfolio Positions: `EQUITY`, `DERIVATIVE` or `COMMODITY`. Option Chain: uppercase
> `INDEX` or `EQUITY` — the underlying's segment, so `DERIVATIVE` is not valid there.

---

## Commodity (MCX) Trading

Everything specific to MCX commodity trading. The endpoints are documented under
[Order Management](09-order-management.md) and [Smart Orders](10-smart-orders.md); this covers
only what differs for `segment: "COMMODITY"` with `exchange: "MCX"`. Order IDs come back with
the `COM-` prefix.

| Field | Commodity value |
|-------|-----------------|
| `exchange` | `"MCX"` only |
| `segment` | `"COMMODITY"` |
| `product` | `"MARGIN"` (carry-forward) or `"INTRADAY"` |
| `order_type` | `"LIMIT"` or `"MARKET"`. Do not send `limit_price` with `MARKET` |
| `validity` | `"DAY"` only |
| `security_id` | The MCX contract's scrip code |
| `qty` | In **units, not lots**, a whole multiple of the lot size. Lot size 100 → `qty: 100` is one lot |
| `algo_id` | Optional. Defaults to `"99999"` |
| `is_amo` | Ignored (see [Orders placed while MCX is shut](#orders-placed-while-mcx-is-shut)) |

```bash
curl --location 'https://api.indstocks.com/order' \
--header 'Authorization: YOUR_ACCESS_TOKEN' \
--header 'Content-Type: application/json' \
--data '{
  "txn_type": "BUY",
  "exchange": "MCX",
  "segment": "COMMODITY",
  "product": "MARGIN",
  "order_type": "LIMIT",
  "limit_price": 8632,
  "validity": "DAY",
  "security_id": "565899",
  "qty": 100,
  "algo_id": "99999",
  "remarks": "crude-breakout/sig-118"
}'
```

Here `565899` is a CRUDEOIL future with lot size 100 and tick size ₹1, so `qty: 100` is one
lot.

```json
{
  "status": "success",
  "data": {
    "order_id": "COM-2013",
    "order_status": "INITIATED"
  }
}
```

`order_status` is the state when the response is built — e.g. `INITIATED`, `PENDING`, or
`O-PENDING` for an order queued while MCX is shut.

> ⚠️ An order rejected by the exchange or RMS during placement **still returns HTTP `200`** with
> `"status": "success"`, `order_status: "FAILED"` and a `reason`:

```json
{
  "status": "success",
  "data": {
    "order_id": "COM-2016",
    "order_status": "FAILED",
    "reason": "Your order value exceeds the maximum limit set by the exchange. Please reduce the order quantity and try again."
  }
}
```

### Account and Contract Checks

Run before placement. A failure returns `400` with `error_type: RequestValidationException`:

| Check | Message |
|-------|---------|
| `segment`/`exchange` must be a valid pair (runs first) | `Exchange is missing or invalid; allowed values: MCX` |
| Account must have the commodity (MCX) segment activated | `user is not onboarded on the requested segment and exchange` |
| Contract must be active and have a live price | `security 565899 is not tradeable on MCX` or `market data unavailable for security 565899` |
| Commodity kill switch must be off | `order placement is paused because your kill switch is active` |

### MCX Trading Sessions

| Session | Hours (IST) |
|---------|-------------|
| Morning | 09:00–17:00 |
| Evening | 17:00–23:55 (**23:30** while US daylight saving is in effect) |

Either session can be absent on a given day.

- While a session is open, `INTRADAY` orders are refused after the **intraday cutoff**: 23:45
  IST (23:20 under US DST), or 16:50 IST on a day with no evening session. Message:
  `intraday order not allowed after cut-off time`. The same cutoff applies to modifying an
  `INTRADAY` order.
- After the session closes, `INTRADAY` orders are accepted again and queued for the next
  session.

### Orders Placed While MCX Is Shut

An order placed while MCX is shut — including the **15-minute pre-open window** — is accepted
and saved in INDstocks' own queue with status **`O-PENDING`**, then released to the exchange
after the next session opens. It is never sent as a broker AMO.

- At release the order goes through normal margin and order-rate checks and can still end as
  `FAILED` (e.g. margin shortfall). Check Get Order Details / Order Book.
- A `MARKET` order is **priced when you place it** (LTP at that moment ± the protection buffer)
  and released at that limit, even if the market opens away from it. A `LIMIT` order is advised
  instead.

### Order Size and Value

`/order` places exactly one exchange order for the whole `qty`:

- `qty` must be a whole multiple of the lot size — `Qty should be multiple of 100`.
- `qty` must not exceed the freeze quantity — `Qty should be less than freeze qty 10000`.
- Order value must not exceed **₹3.5 crore** (exchange per-order cap). Value =
  `qty × price × general factor` (the `GENERAL_FACTOR` column of the
  [instruments file](05-instruments.md)). Price is the limit price, or the converted limit price
  for `MARKET`. Over the cap:
  `Order value 36000000.00 exceeds maximum allowed commodity order value of 35000000.00`.

The value is checked again at the final price after `MARKET` conversion; for an option that
check adds the strike price to the premium. A request that would need more than one exchange
order is refused with
`Qty requires slicing; use the smart order endpoint with slice_order=true` — send it to
`/smart/order` with `slice_order: true`.

### Price Rules

- `limit_price` must be a multiple of the tick size — `Limit Price should be multiple of 1.00`.
- `limit_price` must be inside the day's circuit limits —
  `Limit price must be within range 8102.00 - 9338.00`.
- Circuit limits unavailable → `commodity live circuit bounds are unavailable`.
- Options: price must not exceed 1,00,000 — `Max Value of option allowed is 100000`.

### Modifying and Cancelling

- Modify/Cancel with `segment: "COMMODITY"` accept only `COM-` order ids; others are rejected
  with `invalid order_id <id>`.
- Only a `PENDING` or `O-PENDING` order can be modified. New `qty`/`limit_price` must pass the
  size, value and price rules. The response carries the status after the change.
- A `PENDING`, `O-PENDING` or `PARTIALLY FILLED` order can be cancelled. A `PARTIALLY FILLED`
  order with a linked SL/target leg is **refused** (cancelling could remove protection for the
  filled part).
- Cancelling an order with a linked smart-order leg also cancels the leg, reported in
  `child_order_details`.
- The cancel response carries the status read after the request; if the exchange has not yet
  confirmed, it adds `reason: "Cancellation requested; completion is not confirmed"`.

```json
{
  "status": "success",
  "data": {
    "order_id": "COM-2014",
    "order_status": "CANCELLED",
    "child_order_details": {
      "order_id": "GTT-91822",
      "order_status": "CANCELLED"
    }
  }
}
```

### Reading Commodity Orders

Commodity orders appear in Get Order Book alongside equity and derivative orders; Get Order
Details, Get Trades and Get Trade Book take `segment: "COMMODITY"`. Open commodity positions
come from Get Positions with `segment=commodity`
([Portfolio](12-portfolio-funds.md)); margin from the Margin Calculator with
`segment: "COMMODITY"` ([Margin](11-margin-calculator.md)).

### Commodity Smart Orders

Send `segment: "COMMODITY"` with `exchange: "MCX"` to `/smart/order`. Fields, account checks,
sessions, off-market queue, and size/value/price rules are as above.

```bash
curl --location 'https://api.indstocks.com/smart/order' \
--header 'Authorization: YOUR_ACCESS_TOKEN' \
--header 'Content-Type: application/json' \
--data '{
  "txn_type": "BUY",
  "exchange": "MCX",
  "segment": "COMMODITY",
  "product": "MARGIN",
  "order_type": "LIMIT",
  "validity": "DAY",
  "security_id": "565899",
  "qty": 100,
  "limit_price": 8632,
  "sl_trigger_price": 8550,
  "sl_limit_price": 8545,
  "tgt_trigger_price": 8750,
  "tgt_limit_price": 8755,
  "algo_id": "99999"
}'
```

```json
{
  "status": "success",
  "data": {
    "order_data": [
      {
        "order_id": "COM-2017",
        "order_status": "CREATED",
        "child_order_details": {
          "order_id": "GTT-91822",
          "order_status": "CREATED"
        }
      }
    ]
  }
}
```

#### Commodity rules

| Field or leg | Rule |
|--------------|------|
| `validity` | `"DAY"` only |
| `limit_price` | Required for `LIMIT`; rejected with `MARKET` and with `TRIGGER`. Multiple of the tick size, inside circuit limits and execution band |
| `trigger_price` | Required for `TRIGGER`. Multiple of tick size, **above** live price for BUY, **below** for SELL. May sit outside the day's circuit limits — the order waits for it |
| `trigger_limit_price` | Optional. Multiple of tick size. Defaults to `trigger_price` |
| `trigger_price` / `trigger_limit_price` on `LIMIT`/`MARKET` | Rejected — `Trigger prices are only allowed for TRIGGER order type` |
| Stop-loss and target legs | Each leg requires both its trigger and limit price, on the correct side of the entry price. All four prices multiples of tick size and inside circuit limits and execution band — `SL Trigger Price is outside circuit limits or execution band range. Allowed range: 8102.00 - 9338.00` |
| Order value | `qty × entry price × general factor` ≤ ₹3.5 crore. Entry price = `limit_price`, live price for `MARKET`, or `trigger_limit_price` (else `trigger_price`) for `TRIGGER` |

#### Order IDs in the response

| `order_type` | What `order_data` contains |
|--------------|----------------------------|
| `LIMIT`/`MARKET` without legs | One `COM-` order |
| `LIMIT`/`MARKET` with SL and/or target leg | The `COM-` parent, with the `GTT-` leg in `child_order_details`. The leg becomes active when the parent fills |
| `TRIGGER` | A `GTT-` parent. The `COM-` order is created when the trigger fires |

| `order_status` | Meaning |
|----------------|---------|
| `CREATED` | The order or leg has been saved. Read live state via Get Order Details / Order Book |
| `FAILED` on the parent | Parent could not be placed; a `reason` is returned and no leg |
| `FAILED` on the leg | `reason: "Trigger creation failed; protection is not active"` — the parent carries no protection |

#### Slicing large commodity orders

`slice_order: true` works the same as elsewhere ([Slicing](10-smart-orders.md#slicing-large-orders)).
Commodity specifics:

- A slice must fit the freeze quantity **and** ₹3.5 crore of order value — the value cap usually
  binds first.
- `order_data` holds one entry per slice — `INITIATED` for a `COM-` slice, `CREATED` for the
  `GTT-` slices of a `TRIGGER` order. A `COM-` slice receives its SL/target leg *after* the
  response (read `child_order_id` via Get Order Details); `GTT-` slices of a `TRIGGER` order
  carry their leg in the response.

#### Modifying and cancelling commodity smart orders

Use `segment: "COMMODITY"` with a `COM-` or `GTT-` id. Any other id, or a `GTT-` id not
belonging to a commodity order, is rejected with `Order ID is missing or invalid`.

| Order id | Rules |
|----------|-------|
| `GTT-` | Modifiable only before it triggers — `GTT order triggered, cannot be modified`. Send the same kind of prices the order already holds; for an SL+target pair, both `sl_trigger_price` and `tgt_trigger_price`. A trigger price without its limit keeps the saved limit. New prices must pass tick, circuit, execution-band and value rules; value is checked at the largest price in the request |
| `COM-` | Modified as described under Modify Order |

- `qty` is optional on both and keeps the current quantity when omitted.
- `INTRADAY` orders cannot be modified after the intraday cutoff.
- Cancelling a `COM-` parent also cancels its linked `GTT-` leg (in `child_order_details`). A
  `PARTIALLY FILLED` order cannot be cancelled through this endpoint.
- If cancellation is not yet confirmed, the response adds
  `reason: "Cancellation requested; completion is not confirmed"`.

---

## Instrument Code Formats

| Context | Format | Separator | Example |
|---------|--------|-----------|---------|
| REST (`scrip-codes` query param) | `SEGMENT_TOKEN` | underscore `_` | `NSE_3045`, `NFO_51011` (`MCX_495214` for MCX) |
| WebSocket (`instruments` array) | `SEGMENT:TOKEN` | colon `:` | `NSE:2885`, `NFO:51011` |
| REST (`security_id`, `underlying-scrip`) | bare token, no prefix | — | `2885`, `40000001` |

The bare form is used where the segment is given by another parameter (`security_id` on order
endpoints; `underlying-scrip` on the Option Chain, where `segment` carries it).

> ⚠️ **Index tokens: take them from the instruments file for the endpoint you are calling.** For
> `underlying-scrip`, NIFTY 50 is `40000001` (from `/market/instruments?source=index`), while the
> WebSocket docs use `NIDX:26000` as the NSE index example — the two surfaces may not share the
> same index token. Look it up per surface.

### WebSocket Prefixes

| Prefix | Meaning |
|--------|---------|
| `NSE:` | NSE Equity |
| `BSE:` | BSE Equity |
| `NFO:` | NSE Derivatives (F&O) |
| `BFO:` | BSE Derivatives (F&O) |
| `NIDX:` | NSE Index |
| `BIDX:` | BSE Index |

No MCX WebSocket prefix is listed. The `SECURITY_ID` is the same number in both formats — only
the prefix and separator differ.

## Order Status Values

Maintained in [Order Management — Order Status Types](09-order-management.md#order-status-types).
The order-updates WebSocket uses short codes (`R`, `P`, `S`, `F`, `C`, `RJ`, `PF`, `PFC`) — see
[WebSocket Streaming](08-websockets.md#order_status-codes).

## WebSocket Message Fields

| Field | Values | Feed |
|-------|--------|------|
| `action` | `subscribe`, `unsubscribe` | Price Feed |
| `action` | `subscribe` | Order Updates Feed |
| `mode` | `ltp`, `quote` | Price Feed |
| `mode` | `order_update` | Order Updates Feed |

## TOTP Authentication

| Field | Description |
|-------|-------------|
| `mpin` | Account MPIN |
| `totp` | Current 6-digit code from the authenticator app |
| `x-api-key` | Client ID — static per-account identifier shown after TOTP setup; a **header**, distinct from the access token. Token generation is at `https://api.indmoney.com/generate/token` |

| Rule | Value |
|------|-------|
| Minimum gap between token generations | 1 per 60 seconds |
| Wrong TOTP codes before lockout | 5 in a rolling 15 minutes → 15-minute lockout |
| Repeated lockouts | 3 within 1 hour → 1-hour lockout + email alert |
| Time to complete TOTP setup | 5 minutes |
| Concurrent TOTP tokens | 1 — a new token invalidates the previous one |
| Access token validity | Until **07:00 IST the next day** |

See [Authentication & Users](04-authentication-users.md).
