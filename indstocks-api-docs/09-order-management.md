# Order Management

> Source: https://api-docs.indstocks.com/normal_orders/

Endpoints for placing, modifying, cancelling, and tracking regular orders and trades. The same
endpoints serve every segment — `segment` in the request body selects between `EQUITY`,
`DERIVATIVE` and `COMMODITY`.

## Endpoints Overview

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/order` | Place a new order |
| POST | `/order/modify` | Modify a pending order |
| POST | `/order/cancel` | Cancel a pending order |
| GET | `/order-book` | Retrieve the day's orders |
| GET | `/order` | Get a single order's details |
| GET | `/order/trades` | Get trades (fills) for a specific order |
| GET | `/trade-book` | Get all executed trades for a segment |

---

## Order Status Types

These long-form statuses are returned by the REST order endpoints. (The order-updates
WebSocket uses short codes — see [WebSocket Streaming](08-websockets.md#order_status-codes).)

| Status | Description |
|--------|-------------|
| `QUEUED` | Order has been queued for processing |
| `O-PENDING` | After Market Order (AMO) is pending execution (also: commodity order queued while MCX is shut — see [Glossary](16-glossary.md#commodity-mcx-trading)) |
| `SL-PENDING` | Stop Loss order is pending trigger |
| `PROCESSING` | Order is currently being processed |
| `ABORTED` | Order was aborted due to system or validation issues |
| `INITIATED` | Order has been initiated and sent to the exchange |
| `SUCCESS` | Order has been successfully executed |
| `CANCELLED` | Order has been cancelled by user or system |
| `MODIFIED` | Order has been successfully modified |
| `PENDING` | Order is pending execution at the exchange |
| `EXPIRED` | Order has expired without execution |
| `FAILED` | Order execution failed due to technical or other issues |
| `PARTIALLY FILLED` | Order has been partially executed |
| `PARTIALLY FILLED - CANCELLED` | Partially executed, remaining quantity cancelled |
| `PARTIALLY FILLED - EXPIRED` | Partially executed, remaining quantity expired |

---

## Place Order

**Endpoint:** `POST /order`

### Request Parameters

| Parameter | Type | Required | Details |
|-----------|------|----------|---------|
| `txn_type` | string | ✅ | `"BUY"` or `"SELL"` |
| `exchange` | string | ✅ | `"NSE"`, `"BSE"` or `"MCX"` |
| `segment` | string | ✅ | `"DERIVATIVE"`, `"EQUITY"` or `"COMMODITY"` |
| `product` | string | ✅ | `"MARGIN"`, `"INTRADAY"`, `"CNC"`. Valid per segment: `EQUITY` → `CNC`, `INTRADAY`; `DERIVATIVE` → `MARGIN`, `INTRADAY`; `COMMODITY` → `MARGIN`, `INTRADAY` |
| `order_type` | string | ✅ | `"LIMIT"` or `"MARKET"` (MARKET is converted to LIMIT — see below) |
| `validity` | string | ✅ | `"DAY"` only. **`IOC` is not accepted** |
| `security_id` | string | ✅ | Instrument identifier (from Instruments Master) |
| `qty` | integer | ✅ | Order quantity. For `DERIVATIVE` and `COMMODITY` this is in **units, not lots**, and must be a whole multiple of the contract lot size |
| `algo_id` | string | ❌ | Optional. Defaults to `"99999"` for NSE and MCX, `"9999999999999999"` for BSE |
| `limit_price` | number | ❌ | Required for `LIMIT` orders. Leave it out for `MARKET` orders. **A `COMMODITY` `MARKET` order that carries `limit_price` is rejected** |
| `is_amo` | boolean | ❌ | After-Market Order flag, default `false`. **Ignored for `COMMODITY`** — an order placed while MCX is shut is queued automatically |
| `remarks` | string | ❌ | Your own free-text tag (strategy name, signal id, …). Echoed back by Get Order Details, Order Book and Trade Book. See [Order Remarks](#order-remarks) |

### Request

```bash
curl --location 'https://api.indstocks.com/order' \
--header 'Authorization: YOUR_ACCESS_TOKEN' \
--header 'Content-Type: application/json' \
--data '{
  "txn_type": "BUY",
  "exchange": "BSE",
  "segment": "EQUITY",
  "product": "CNC",
  "order_type": "LIMIT",
  "limit_price": 850,
  "validity": "DAY",
  "security_id": "500112",
  "qty": 1,
  "is_amo": false,
  "algo_id": "99999",
  "remarks": "momentum-v2/sig-4471"
}'
```

### Response

```json
{
  "status": "success",
  "data": {
    "order_id": "EQ-93586788",
    "order_status": "INITIATED"
  }
}
```

### Validations

| Validation | Meaning |
|------------|---------|
| `DayValidityAllowed` | Order must use `DAY` validity |
| `QtyMustBeAboveZero` | Qty must be specified and > 0 |
| `LimitPriceMustBeAboveZero` | Limit price must be specified and > 0 |
| `QtyWithinFreezeQty` | Qty must be below freeze qty. A derivative order above it can be placed as a **sliced smart order** ([Smart Orders](10-smart-orders.md#slicing-large-orders)) |
| `AmoMustBeTrue` | For after-market orders, the AMO flag must be true |
| `PriceWithinRange` | Limit price must be within the allowed range |
| `MaxValueOfOption` | Max option value is enforced |
| `QtyMultipleOfLotSize` | Qty must be a multiple of lot size |
| `ReservedRemarks` | `remarks` must not use a value reserved for INDstocks' internal channel tags |

### MARKET orders are converted to LIMIT

> ⚠️ API trading does not send pure `MARKET` orders to the exchange. `order_type: "MARKET"` is
> converted to a `LIMIT` order before it is sent. The limit price depends on the segment:

| `segment` | Limit price of the converted order |
|-----------|-------------------------------------|
| `EQUITY` | The live market price |
| `DERIVATIVE` | The live price plus (BUY) or minus (SELL) a price-protection band |
| `COMMODITY` | The live price plus (BUY) or minus (SELL) a protection buffer: **5%** when the live price is ≥ 50, **10%** when 10 to < 50, **20%** below 10. Rounded to the tick size and capped at the upper circuit (BUY) / lower circuit (SELL) |

A converted BUY can fill at any price up to that limit, and a converted SELL at any price down
to it.

---

## Commodity (MCX) Orders

`segment: "COMMODITY"` with `exchange: "MCX"` is accepted on Place Order, Modify Order and
Cancel Order, and commodity rows appear in the order and trade books. The fields are the same
as any other order.

The rules that differ — account and contract checks, trading sessions, the off-market queue,
and the size, value and price limits — are collected under **Commodity (MCX) Trading** in
[Glossary & Constants](16-glossary.md#commodity-mcx-trading).

---

## Order Remarks

`remarks` is an optional free-text tag attached at placement, for your own bookkeeping.
INDstocks stores it against the order and returns it on every read. `POST /order` and
`POST /smart/order` both accept it; on a sliced smart order the same remark is carried onto
every slice.

| Endpoint | Field |
|----------|-------|
| `GET /order` | `remarks` |
| `GET /order-book` | `remarks` |
| `GET /trade-book` | `remarks` |

The field is **omitted** from the response when the order carried no remark.

| Rule | Behaviour |
|------|-----------|
| Maximum length | **100 characters**. Longer values are **silently truncated** and the order is still placed |
| Set at placement only | Neither `/order/modify` nor `/smart/order/modify` accepts `remarks`; modifying keeps the original remark |
| Reserved values | Reserved for INDstocks' internal channel tags; rejected with a `RequestValidationException` naming the reserved values. Current reserved value: **`TV-TERMINAL`**. Matching runs on the stored (post-truncation) value, ignoring case and surrounding whitespace — `tv-terminal`, `" TV-TERMINAL "` and a value padded so only the tag survives truncation are all rejected. A value that keeps other characters (e.g. `my-TV-TERMINAL-clone`) is accepted |
| Smart orders | Carried onto every leg; a triggered SL/target leg's live order inherits it |
| Not sent to the exchange | Never forwarded to the exchange or contract notes |

> 💡 Use `remarks` as a correlation key — it appears on the order book and on every trade-book
> fill. It is **not an idempotency key**: two orders with the same tag are two orders.

---

## Modify Order

**Endpoint:** `POST /order/modify`

| Parameter | Type | Required | Details |
|-----------|------|----------|---------|
| `order_id` | string | ✅ | Order to modify |
| `segment` | string | ✅ | `"DERIVATIVE"`, `"EQUITY"` or `"COMMODITY"` |
| `qty` | integer | ✅ | New quantity |
| `limit_price` | number | ✅ | New limit price |

`remarks` is not accepted — the order keeps the remark it was placed with.

```bash
curl --location 'https://api.indstocks.com/order/modify' \
--header 'Authorization: YOUR_ACCESS_TOKEN' \
--data '{
  "segment": "DERIVATIVE",
  "limit_price": 73,
  "qty": 75,
  "order_id": "DRV-2049"
}'
```

```json
{
  "status": "success",
  "data": {
    "order_id": "DRV-2049",
    "order_status": "MODIFIED"
  }
}
```

> Up to **25 modifications** are allowed per order (see [API Conventions](03-conventions.md)).

### Validations

`OrderIdMissing`, `QtyMustBeAboveZero`, `LimitPriceMustBeAboveZero`, `QtyWithinFreezeQty`,
`AmoMustBeTrue`, `PriceWithinRange`, `MaxValueOfOption` (derivatives), `QtyMultipleOfLotSize`
(derivatives), `OrderCannotBeModified`. For `COMMODITY` orders see "Modifying and Cancelling"
under [Commodity (MCX) Trading](16-glossary.md#commodity-mcx-trading).

---

## Cancel Order

**Endpoint:** `POST /order/cancel`

| Parameter | Type | Required | Details |
|-----------|------|----------|---------|
| `order_id` | string | ✅ | Order to cancel |
| `segment` | string | ✅ | `"DERIVATIVE"`, `"EQUITY"` or `"COMMODITY"` |

```bash
curl --location 'https://api.indstocks.com/order/cancel' \
--header 'Authorization: YOUR_ACCESS_TOKEN' \
--data '{
  "segment": "DERIVATIVE",
  "order_id": "DRV-2049"
}'
```

```json
{
  "status": "success",
  "data": {
    "order_id": "DRV-2049",
    "order_status": "CANCELLED"
  }
}
```

### Validations

`OrderIdMissing`, `OrderCannotBeCancelled`. For `COMMODITY` orders see "Modifying and
Cancelling" under [Commodity (MCX) Trading](16-glossary.md#commodity-mcx-trading).

---

## Get Order Book

Retrieves all orders placed during the current trading day.

**Endpoint:** `GET /order-book`

```bash
curl --location 'https://api.indstocks.com/order-book' \
--header 'Authorization: YOUR_ACCESS_TOKEN'
```

### Response

```json
{
  "status": "success",
  "data": [
    {
      "created_at": "2025-07-02T15:47:07.079035+05:30",
      "updated_at": "2025-07-02T17:43:02.635379+05:30",
      "user_id": "710354",
      "security_id": "58757",
      "isin": "",
      "name": "NIFTY 3 JUL 27400 CE",
      "id": "GTT-2914581",
      "exch_order_id": "",
      "txn_type": "SELL",
      "exchange": "NSE",
      "segment": "DERIVATIVE",
      "product": "MARGIN",
      "order_type": "OCO",
      "validity": "",
      "mkt_type": "NL",
      "off_mkt_flag": "",
      "traded_qty": 0,
      "requested_qty": 75,
      "requested_price": "",
      "traded_price": "",
      "sl_trigger_price": "0.3",
      "sl_limit_price": "0.2",
      "tgt_trigger_price": "0.75",
      "tgt_limit_price": "",
      "status": "CANCELLED",
      "extra_info": "",
      "remarks": "momentum-v2/sig-4471"
    },
    {
      "created_at": "2025-07-02T09:18:40.446948+05:30",
      "updated_at": "2025-07-02T09:18:40.498595+05:30",
      "user_id": "710354",
      "security_id": "56998",
      "isin": "",
      "name": "NIFTY 3 JUL 25700 CE",
      "id": "DRV-28131451",
      "exch_order_id": "1300000002340881",
      "txn_type": "BUY",
      "exchange": "NSE",
      "segment": "DERIVATIVE",
      "product": "MARGIN",
      "order_type": "MARKET",
      "validity": "DAY",
      "mkt_type": "NL",
      "off_mkt_flag": "false",
      "traded_qty": 75,
      "requested_qty": 75,
      "requested_price": "43.55",
      "traded_price": "43.55",
      "sl_trigger_price": "",
      "sl_limit_price": "",
      "tgt_trigger_price": "",
      "tgt_limit_price": "",
      "status": "SUCCESS",
      "extra_info": ""
    },
    {
      "created_at": "2025-07-02T17:59:57.799576+05:30",
      "updated_at": "2025-07-02T18:05:03.660538+05:30",
      "user_id": "710354",
      "security_id": "56888",
      "isin": "",
      "name": "NIFTY 03 Jul ₹25550 Call",
      "id": "DRV-28209665",
      "exch_order_id": "",
      "txn_type": "BUY",
      "exchange": "NSE",
      "segment": "DERIVATIVE",
      "product": "MARGIN",
      "order_type": "LIMIT",
      "validity": "DAY",
      "mkt_type": "NL",
      "off_mkt_flag": "true",
      "traded_qty": 0,
      "requested_qty": 225,
      "requested_price": "32.1",
      "traded_price": "",
      "sl_trigger_price": "",
      "sl_limit_price": "",
      "tgt_trigger_price": "",
      "tgt_limit_price": "",
      "status": "O-PENDING",
      "extra_info": ""
    }
  ]
}
```

### Response Field Notes

- For derivative orders, `isin` may be empty.
- Smart orders (GTT) populate `sl_trigger_price`, `sl_limit_price`, `tgt_trigger_price`,
  `tgt_limit_price`; regular orders have them as empty strings.
- Orders with a trailing stop loss additionally carry `is_tsl: true` and `tsl_step_size`; for
  these `sl_trigger_price` is the live trailed trigger. **(TSL is not yet live — no order
  currently returns these fields.)**
- ID prefixes: `GTT-` = smart orders; `EQ-`, `DRV-`, `COM-` = equity, derivative, commodity.
- `order_type` may be `OCO` for smart orders.
- Field names use underscore notation (`requested_price`, `traded_price`), not the older
  "per_share" suffix.
- `extra_info` carries rejection reasons / exchange messages when an order fails; empty for
  successful or pending orders.
- `remarks` echoes the placement tag; absent when none was sent.
- **`child_order_id`** — ID of the stop-loss/target leg linked to a parent order (e.g.
  `GTT-16326824`); absent when the order has no leg. For a sliced smart order the leg is created
  a moment after placement, so poll until it appears.
- **`parent_order_id`** — ID of the order a stop-loss/target leg protects (e.g.
  `DRV-94729043`); absent on orders that are not legs.
- Numeric price fields (`requested_price`, `traded_price`, `sl_*`, `tgt_*`) are **strings** in
  the examples, and `off_mkt_flag` is the string `"true"`/`"false"` (or empty).

---

## Get Order Details

Retrieves the complete details of a single order.

**Endpoint:** `GET /order`

> ⚠️ This is a **`GET` request that carries a JSON body**.

| Parameter | Type | Required | Details |
|-----------|------|----------|---------|
| `order_id` | string | ✅ | Order identifier |
| `segment` | string | ✅ | `"DERIVATIVE"`, `"EQUITY"` or `"COMMODITY"` |

```bash
curl --location --request GET 'https://api.indstocks.com/order' \
--header 'Authorization: YOUR_ACCESS_TOKEN' \
--data '{
  "order_id": "DRV-27373858",
  "segment": "DERIVATIVE"
}'
```

### Response

```json
{
  "status": "success",
  "data": {
    "created_at": "2025-07-02T09:18:40.446948+05:30",
    "updated_at": "2025-07-02T09:18:40.498595+05:30",
    "user_id": "710354",
    "security_id": "56998",
    "isin": "",
    "name": "NIFTY 3 JUL 25700 CE",
    "id": "DRV-28131451",
    "exch_order_id": "1300000002340881",
    "txn_type": "BUY",
    "exchange": "NSE",
    "segment": "DERIVATIVE",
    "product": "MARGIN",
    "order_type": "MARKET",
    "validity": "DAY",
    "mkt_type": "NL",
    "off_mkt_flag": "false",
    "traded_qty": 75,
    "requested_qty": 75,
    "requested_price": "43.55",
    "traded_price": "43.55",
    "sl_trigger_price": "",
    "sl_limit_price": "",
    "tgt_trigger_price": "",
    "tgt_limit_price": "",
    "status": "SUCCESS",
    "extra_info": "",
    "remarks": "momentum-v2/sig-4471"
  }
}
```

- `remarks` is present only when the order was placed with one.
- A parent order with a linked SL/target leg carries `child_order_id`; the leg carries
  `parent_order_id`. Both absent otherwise. For sliced smart orders, poll until
  `child_order_id` appears.

---

## Get Trades for an Order

Retrieves executed trades (fills) for a specific order.

**Endpoint:** `GET /order/trades`

> ⚠️ Like Get Order Details, this is a **`GET` request that carries a JSON body** — `order_id`
> and `segment` are not path or query parameters. Some HTTP clients strip bodies from GET
> requests; verify yours does not.

| Parameter | Type | Required | Details |
|-----------|------|----------|---------|
| `order_id` | string | ✅ | Order to fetch trades for |
| `segment` | string | ✅ | `"DERIVATIVE"`, `"EQUITY"` or `"COMMODITY"` |

```bash
curl --location --request GET 'https://api.indstocks.com/order/trades' \
--header 'Authorization: YOUR_ACCESS_TOKEN' \
--header 'Content-Type: application/json' \
--data '{
  "order_id": "DRV-85322703",
  "segment": "DERIVATIVE"
}'
```

```json
{
  "status": "success",
  "data": [
    {
      "fill_id": 1279916,
      "exch_order_id": "1100000017281712",
      "quantity": 65,
      "price": 77.8,
      "trade_date": "2026-07-20T09:31:20+05:30"
    }
  ]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `fill_id` | integer | Trade fill identifier |
| `exch_order_id` | string | Exchange-generated order ID |
| `quantity` | integer | Quantity filled in this trade |
| `price` | number | Trade execution price |
| `trade_date` | string | Trade timestamp (ISO 8601, IST) |

This per-order view does **not** carry `remarks` — use Get Trade Book for the tag per fill.

---

## Get Trade Book

Returns all executed trades for a segment during the current trading day.

**Endpoint:** `GET /trade-book`

| Parameter | Type | Required | Details |
|-----------|------|----------|---------|
| `segment` | string | ✅ | `"EQUITY"`, `"DERIVATIVE"` or `"COMMODITY"` |

```bash
curl --location 'https://api.indstocks.com/trade-book?segment=DERIVATIVE' \
--header 'Authorization: YOUR_ACCESS_TOKEN'

curl --location 'https://api.indstocks.com/trade-book?segment=EQUITY' \
--header 'Authorization: YOUR_ACCESS_TOKEN'
```

```json
{
  "status": "success",
  "data": [
    {
      "fill_id": 1020280,
      "exch_order_id": "2400000124991381",
      "quantity": 2425,
      "price": 1.55,
      "trade_date": "2025-11-11T17:48:23+05:30",
      "trade_serial_no": "17628437030186581215",
      "scrip_code": "99133",
      "remarks": "momentum-v2/sig-4471"
    },
    {
      "fill_id": 1022519,
      "exch_order_id": "2400000124697541",
      "quantity": 2425,
      "price": 0.55,
      "trade_date": "2025-11-11T17:49:17+05:30",
      "trade_serial_no": "17628437564178181815",
      "scrip_code": "80958"
    }
  ]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `fill_id` | integer | Trade fill identifier |
| `exch_order_id` | string | Exchange-generated order ID |
| `quantity` | integer | Quantity of shares/contracts traded |
| `price` | number | Trade execution price |
| `trade_date` | string | Trade timestamp (ISO 8601) |
| `trade_serial_no` | string | Exchange's unique serial number for the trade |
| `scrip_code` | string | Security / instrument code |
| `remarks` | string | Tag from the order that produced this fill; absent when none. Every fill of the same order repeats it |

> **Order Book vs Trade Book:** the order book shows all orders placed (pending, cancelled and
> executed); the trade book shows only executed trades with fill prices and quantities. A single
> order can produce multiple trade entries if filled in parts. Trade-book rows carry no
> `order_id` (only `exch_order_id`).

---

## Reference Values

**Transaction types:** `BUY`, `SELL`

**Exchanges:** `NSE`, `BSE`, `MCX` (`MCX` only with `COMMODITY`)

**Segments:** `EQUITY`, `DERIVATIVE`, `COMMODITY`

**Products:** `CNC` (equity delivery), `INTRADAY`, `MARGIN` (derivatives and commodity)

**Order types:** `LIMIT`, `MARKET` (MARKET is converted to LIMIT before submission).
`STOP_LOSS` / `STOP_LOSS_MARKET` are not order types on `/order` — use
[Smart Orders (GTT)](10-smart-orders.md) with `order_type: "TRIGGER"` or the
`sl_trigger_price` / `sl_limit_price` legs for stop-loss behaviour.

**Validity:** `DAY` only (`IOC` is not accepted)

**Order ID prefixes:** `EQ-` (equity), `DRV-` (derivative), `COM-` (commodity), `GTT-`
(smart/GTT)
