# Smart Orders (GTT)

> Source: https://api-docs.indstocks.com/smart_orders/

Smart Orders are multi-leg "Good Till Triggered" (GTT) orders with simultaneous **stop-loss**
and **target** legs, plus **Trigger** orders. Supported for **Equity, Derivative and Commodity
(MCX)** instruments.

## Endpoints Overview

| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/smart/order` | Place a new multi-leg smart order |
| POST | `/smart/order/modify` | Modify a pending smart order |
| POST | `/smart/order/cancel` | Cancel a pending smart order |

> There is **no smart-order list/book endpoint**. Smart orders (`GTT-` ids) appear in the regular
> [Order Book](09-order-management.md#get-order-book) and Get Order Details.

---

## How Smart Orders Work

Placing via `/smart/order` creates two linked orders:

- **Parent order** — the primary order (`MARKET`, `LIMIT` or `TRIGGER`), sent to the exchange
  first. Exception: if the entered limit price is outside the circuit bounds, the parent is
  placed as a GTT order instead.
- **Child order** — a GTT order holding the stop-loss and/or target legs. Linked to the parent
  and activates only once the parent is successfully executed.

### Order ID Prefixes

| Prefix | Meaning | Used For |
|--------|---------|----------|
| `EQ-` | Equity order | Parent orders in the `EQUITY` segment |
| `DRV-` | Derivative order | Parent orders in the `DERIVATIVE` segment |
| `COM-` | Commodity order | Parent orders in the `COMMODITY` segment |
| `GTT-` | Good Till Triggered | Child orders (always), and parent orders when the limit price falls outside the circuit range |

- A parent normally gets `EQ-`, `DRV-` or `COM-` by segment.
- If the limit price is outside the circuit bounds, the parent is placed as a GTT order with a
  `GTT-` prefix. **This does not apply to `COMMODITY`** — an out-of-range commodity limit is
  rejected.
- `TRIGGER` smart-order parents are `GTT-` (see [Glossary](16-glossary.md#order-id-prefixes)).
- Child orders always carry `GTT-`.

### Placement Response

```json
{
  "status": "success",
  "data": {
    "order_data": [
      {
        "order_id": "DRV-28131451",
        "order_status": "CREATED",
        "child_order_details": {
          "order_id": "GTT-2914581",
          "order_status": "CREATED"
        }
      }
    ]
  }
}
```

> **Looking up the link later:** when a child leg is created after the placement response (as
> for sliced smart orders), the response has no `child_order_details`. Read the link from Get
> Order Details or Get Order Book: a parent carries `child_order_id`, a child leg carries
> `parent_order_id`.

### Modification and Cancellation

Parent and child orders are **independent** — modify or cancel each with its own `order_id`
(e.g. parent `DRV-28131451`, child `GTT-2914581`) via `/smart/order/modify` and
`/smart/order/cancel`.

> ⚠️ **Child order lifecycle:** the child does not activate until the parent is successfully
> executed. If the parent is cancelled, rejected, or fails, the child remains inactive.

---

## Place Smart Order

**Endpoint:** `POST /smart/order`

### Request Body

| Parameter | Type | Required | Details |
|-----------|------|----------|---------|
| `txn_type` | string | ✅ | `"BUY"` or `"SELL"` |
| `exchange` | string | ✅ | `"NSE"` or `"MCX"` (`MCX` only with `segment: "COMMODITY"`) |
| `segment` | string | ✅ | `"EQUITY"`, `"DERIVATIVE"` or `"COMMODITY"` |
| `product` | string | ✅ | Equity: `"CNC"` / `"INTRADAY"`; Derivative: `"MARGIN"` / `"INTRADAY"`; Commodity: `"MARGIN"` / `"INTRADAY"` |
| `order_type` | string | ✅ | `"LIMIT"`, `"MARKET"` or `"TRIGGER"` (MARKET is converted to LIMIT) |
| `validity` | string | ✅ | `"DAY"` |
| `security_id` | string | ✅ | Instrument identifier |
| `qty` | integer | ✅ | Quantity. For `DERIVATIVE` and `COMMODITY`, in **units, not lots**, a whole multiple of the lot size |
| `algo_id` | string | ❌ | Optional. Defaults to `"99999"` for NSE and MCX, `"9999999999999999"` for BSE |
| `limit_price` | number | ❌ | Required for `LIMIT`. Omit for `MARKET` (a `COMMODITY` `MARKET` order that carries it is rejected). **Not allowed on `TRIGGER`** — rejected |
| `trigger_price` | number | ❌ | Required for `TRIGGER`. Multiple of tick size. BUY: strictly **greater** than CMP; SELL: strictly **less** than CMP |
| `trigger_limit_price` | number | ❌ | Optional. With `trigger_price` → trigger-limit; otherwise trigger-market. If omitted it is set equal to `trigger_price`. Multiple of tick size |
| `sl_trigger_price` | number | ❌ | Stop-loss trigger. **Below** the entry price on BUY, **above** on SELL. Requires `sl_limit_price` |
| `sl_limit_price` | number | ❌ | Stop-loss limit price once triggered. Required with `sl_trigger_price` |
| `tgt_trigger_price` | number | ❌ | Target trigger. **Above** the entry price on BUY, **below** on SELL. Requires `tgt_limit_price` |
| `tgt_limit_price` | number | ❌ | Target limit price once triggered. Required with `tgt_trigger_price` |
| `is_tsl` | boolean | ❌ | **Currently ignored — TSL is not live.** Intended: make the SL leg trailing. Requires SL leg and `tsl_step_size`; not for `TRIGGER` |
| `tsl_step_size` | number | ❌ | **Currently ignored — TSL is not live.** Intended: trailing step in rupees, > 0, multiple of tick size |
| `remarks` | string | ❌ | Free-text tag, carried onto every leg (including the live order created when a leg triggers). Max 100 chars, silently truncated; cannot be changed on modify. See [Order Remarks](09-order-management.md#order-remarks) |
| `slice_order` | boolean | ❌ | **`DERIVATIVE` and `COMMODITY` only** (rejected on `EQUITY`). `true` lets a `qty` that exceeds one exchange order be split into several independent orders. No effect when `qty` fits in one order. Default `false`. See [Slicing](#slicing-large-orders) |

### Example — LIMIT order with legs (Derivative)

```bash
curl --location 'https://api.indstocks.com/smart/order' \
--header 'Authorization: YOUR_ACCESS_TOKEN' \
--header 'Content-Type: application/json' \
--data '{
  "txn_type": "BUY",
  "exchange": "NSE",
  "segment": "DERIVATIVE",
  "product": "MARGIN",
  "order_type": "LIMIT",
  "validity": "DAY",
  "security_id": "51011",
  "qty": 75,
  "limit_price": 37,
  "sl_trigger_price": 34,
  "tgt_trigger_price": 41,
  "sl_limit_price": 33,
  "tgt_limit_price": 38,
  "algo_id": "99999",
  "remarks": "momentum-v2/sig-4471"
}'
```

### Example — Trigger-Market order (Equity)

```bash
curl --location 'https://api.indstocks.com/smart/order' \
--header 'Authorization: YOUR_ACCESS_TOKEN' \
--header 'Content-Type: application/json' \
--data '{
  "txn_type": "BUY",
  "exchange": "NSE",
  "segment": "EQUITY",
  "product": "CNC",
  "order_type": "TRIGGER",
  "validity": "DAY",
  "security_id": "3045",
  "qty": 10,
  "trigger_price": 1520.00,
  "algo_id": "99999"
}'
```

### Example — Trigger-Limit order (Derivative)

```bash
curl --location 'https://api.indstocks.com/smart/order' \
--header 'Authorization: YOUR_ACCESS_TOKEN' \
--header 'Content-Type: application/json' \
--data '{
  "txn_type": "BUY",
  "exchange": "NSE",
  "segment": "DERIVATIVE",
  "product": "MARGIN",
  "order_type": "TRIGGER",
  "validity": "DAY",
  "security_id": "51011",
  "qty": 75,
  "trigger_price": 38.50,
  "trigger_limit_price": 38.75,
  "algo_id": "99999"
}'
```

### Example — Trigger order with stop-loss and target legs (Derivative)

```bash
curl --location 'https://api.indstocks.com/smart/order' \
--header 'Authorization: YOUR_ACCESS_TOKEN' \
--header 'Content-Type: application/json' \
--data '{
  "txn_type": "BUY",
  "exchange": "NSE",
  "segment": "DERIVATIVE",
  "product": "MARGIN",
  "order_type": "TRIGGER",
  "validity": "DAY",
  "security_id": "46997",
  "qty": 65,
  "trigger_price": 318.75,
  "trigger_limit_price": 319,
  "sl_trigger_price": 316.65,
  "sl_limit_price": 316.40,
  "tgt_trigger_price": 328.65,
  "tgt_limit_price": 328.90,
  "algo_id": "99999"
}'
```

Here the legs are checked against an entry price of `319` (the `trigger_limit_price`).

### Validations

| Validation | Meaning |
|------------|---------|
| `QtyMustBeAboveZero` | Qty must be specified and > 0 |
| `LimitPriceMustBeAboveZero` | Limit price must be specified and > 0 (`LIMIT` orders) |
| `QtyAboveFreezeRequiresSlicing` | A `DERIVATIVE`/`COMMODITY` `qty` above freeze qty is rejected unless `slice_order` is `true` |
| `MaxValueOfOption` | Max option value enforced |
| `QtyMultipleOfLotSize` | Qty must be a multiple of lot size |
| `MaxSlTriggerPrice` / `MinSlTriggerPrice` | SL trigger below entry on BUY, above on SELL |
| `MaxSlLimitPrice` / `MinSlLimitPrice` | SL limit below SL trigger on BUY, above on SELL |
| `MinTgtTriggerPrice` / `MaxTgtTriggerPrice` | Target trigger above entry on BUY, below on SELL |
| `MinTgtLimitPrice` / `MaxTgtLimitPrice` | Target limit above target trigger on BUY, below on SELL |
| `TriggerPriceMustBeAboveZero` | `trigger_price` present and > 0 for `TRIGGER` |
| `TriggerPriceTickSize` | `trigger_price` a multiple of tick size |
| `TriggerLimitPriceTickSize` | `trigger_limit_price` (if provided) a multiple of tick size |
| `TriggerPriceVsCMP` (BUY / SELL) | `trigger_price` strictly > CMP (BUY) / strictly < CMP (SELL) |
| `TslStepSizeRequiredWhenEnabled`, `TslFlagRequiredWithStepSize`, `TslRequiresStopLoss`, `TslNotAllowedForTriggerOrder`, `TslStepSizeMultipleOfTickSize` | **Not currently enforced** — TSL is not live |
| `ReservedRemarks` | `remarks` must not use a reserved internal channel tag |

### MARKET orders and trigger defaults

> API trading does not send pure `MARKET` orders: they are converted to `LIMIT` — at the live
> price for `EQUITY`, live price ± a protection band for `DERIVATIVE`, or ± a protection buffer
> for `COMMODITY` (see
> [Order Management](09-order-management.md#market-orders-are-converted-to-limit)). For
> `TRIGGER` orders, an omitted `trigger_limit_price` is set equal to `trigger_price`.

> ⚠️ **Stop-loss and target legs require a limit price.** `sl_trigger_price` without
> `sl_limit_price` (or `tgt_trigger_price` without `tgt_limit_price`) is rejected.

### Where the legs must sit (changed: validated against the entry price)

| `order_type` | Entry price |
|--------------|-------------|
| `LIMIT` | `limit_price` |
| `MARKET` | the live market price |
| `TRIGGER` | `trigger_limit_price`, or `trigger_price` when that is omitted |

On a BUY the stop-loss must sit **below** the entry price and the target **above** it; on a SELL
the mirror image. A leg on the wrong side is rejected.

> ⚠️ **Do not send `limit_price` on a `TRIGGER` order.** It is rejected with `400` and
> `Limit Price is not allowed for TRIGGER order type; use Trigger Limit Price instead`. Put the
> entry limit in `trigger_limit_price`.

---

## Commodity (MCX) Smart Orders

`/smart/order` accepts `segment: "COMMODITY"` with `exchange: "MCX"`. Fields and placement
response are the same as any smart order; slicing works as below. Commodity-specific price/leg
rules, `COM-`/`GTT-` id combinations, and modify/cancel behaviour are under
[Commodity (MCX) Trading](16-glossary.md#commodity-smart-orders).

---

## Slicing Large Orders

A single exchange order is capped at the instrument's freeze quantity — and on `COMMODITY`,
also at **₹3.5 crore** of order value. A larger `qty` is refused:

```
Qty exceeds freeze quantity of 3511; set slice_order=true to enable slicing
```

With `slice_order: true`, the request is split server-side into several **independent** orders,
each within every applicable cap, with the stop-loss and target legs attached to every slice.

> ⚠️ **`DERIVATIVE` and `COMMODITY` only.** On `EQUITY` the flag is rejected with
> `Order slicing is available for segments DERIVATIVE and COMMODITY only` (checked before the
> price rules).

`slice_order` is opt-in, not a mode switch: with `qty` inside the caps the request is placed as
an ordinary smart order and answers synchronously with `order_status: "CREATED"`.

```bash
curl --location 'https://api.indstocks.com/smart/order' \
--header 'Authorization: YOUR_ACCESS_TOKEN' \
--header 'Content-Type: application/json' \
--data '{
  "txn_type": "BUY",
  "exchange": "NSE",
  "segment": "DERIVATIVE",
  "product": "MARGIN",
  "order_type": "LIMIT",
  "validity": "DAY",
  "security_id": "48704",
  "qty": 7020,
  "limit_price": 22500,
  "sl_trigger_price": 22000,
  "sl_limit_price": 21950,
  "tgt_trigger_price": 23000,
  "tgt_limit_price": 22950,
  "slice_order": true,
  "algo_id": "99999",
  "remarks": "momentum-v2/sig-4471"
}'
```

`limit_price`, the stop-loss and target legs, and `remarks` are applied to every slice.

### How the quantity is split

The slice size is the largest number of whole lots that fits every applicable cap; each slice
except the last is exactly that size, the last takes the remainder.

| Segment | Caps on a single slice |
|---------|------------------------|
| `DERIVATIVE` | Freeze quantity |
| `COMMODITY` | Freeze quantity and ₹3.5 crore of order value (`qty × price × general factor`) — whichever binds first |

From the instruments master (`LOT_UNITS`, `FREEZE_QTY`):

```
slice size = floor(FREEZE_QTY / LOT_UNITS) × LOT_UNITS
slices     = ceil(qty / slice size)
```

| Instrument | `LOT_UNITS` | `FREEZE_QTY` | Slice size | `qty` | Slices |
|------------|-------------|--------------|------------|-------|--------|
| `NIFTY-Oct2026-FUT` | 65 | 3511 | 3510 | 3510 | `3510` |
| `NIFTY-Oct2026-FUT` | 65 | 3511 | 3510 | 7020 | `3510`, `3510` |
| `NIFTY-Oct2026-FUT` | 65 | 3511 | 3510 | 3900 | `3510`, `390` |

Freeze quantities are rarely lot multiples (94% of the F&O master sit exactly one unit above a
lot boundary), so the slice size rounds down to the nearest lot. On `COMMODITY` the value cap
usually binds first: a silver contract with lot size 30 at ₹220,000 gives 5 lots per slice
(`floor(3,50,00,000 ÷ (220000 × 30))`), not the 20 lots the freeze quantity would allow.

> ⚠️ **Maximum 10 slices per request.** More is rejected before anything is created:
> `Qty requires 12 slices for this instrument; a maximum of 10 slices is allowed per request`
> (aligned with the exchange's 10 orders/second threshold for API clients).

### Response

Each slice is a fully independent order with its own `order_id`, order-book row and SL/target
leg, modified or cancelled on its own (parent and leg separately). `order_data` holds one entry
per slice, in slice order:

```json
{
  "status": "success",
  "data": {
    "order_data": [
      { "order_id": "DRV-28131451", "order_status": "INITIATED" },
      { "order_id": "DRV-28131452", "order_status": "INITIATED" }
    ]
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `order_id` | string | Same format as an unsliced smart order (`DRV-`, or `GTT-` when the limit is outside the circuit range) |
| `order_status` | string | Always `INITIATED` for a sliced request |
| `child_order_id` | string | The slice's `GTT-` SL/target leg — present only when the leg exists at response time (i.e. the slice itself is a `GTT-` order) |
| `child_order_details` | object | `order_id` and `order_status` of that leg; same condition |

There is **no `bulk_order_id`** — reconcile through your own `remarks`, carried onto every
slice.

> ⚠️ **The response confirms acceptance, not execution.** Slices are created synchronously, then
> sent to the exchange by a background processor a moment later, so every entry is `INITIATED`.
> Get the real outcome from Get Order Book, Get Order Details, or the Order Updates WebSocket.

- **Legs are created with the slice, not the response.** For a `DRV-` slice the leg is created
  when the slice is sent, so the response has no `child_order_id`; poll Get Order Details /
  Order Book until `child_order_id` appears (the leg carries `parent_order_id`).
- **One slice failing does not affect the others.** A slice rejected for margin, RMS or a rate
  limit ends up `FAILED` on the order book with its reason; siblings proceed. HTTP is `200`
  either way.
- **Outside market hours** a sliced request is accepted and queued for release at the next
  open, like an unsliced smart order.

### Slicing validations

All Place Smart Order validations apply to the total `qty` before anything is created (only the
freeze-quantity check is lifted). Each returns `400` with
`error_type: "RequestValidationException"`:

| Message | Cause |
|---------|-------|
| `Order slicing is available for segments DERIVATIVE and COMMODITY only` | `slice_order: true` on `EQUITY` |
| `Qty exceeds freeze quantity of 3511; set slice_order=true to enable slicing` | `qty` over freeze qty without `slice_order` |
| `Qty requires 12 slices for this instrument; a maximum of 10 slices is allowed per request` | More than 10 slices needed |
| `Qty should be multiple of 65` | Total `qty` not a lot multiple (rejected, not rounded) |
| `Order slicing is unavailable for 565899: lot size or freeze qty is not available` | No usable lot size / freeze qty |
| `Limit Price is outside circuit limits or execution band range. Allowed range: 212384.00 - 230082.00` | Limit outside the permitted range |

### Slicing and rate limits

The request counts once against the `/smart/order` request limit, but **each slice counts against
the per-second order placement cap** when the background processor sends it (10 slices = 10
orders). The spend lands a moment after the call returns; near the cap a slice can be
rate-limited and end up `FAILED` while siblings go through.

---

## Trailing Stop Loss (TSL)

> ⚠️ **TSL is not yet available.** `is_tsl` and `tsl_step_size` are accepted and **silently
> ignored** — the order is placed with an ordinary, non-trailing stop-loss and no error is
> returned. The rest of this section describes the intended behaviour.

A trailing SL's trigger follows the market in your favour by `tsl_step_size` and never moves
against you. It is a modifier on the stop-loss leg:

| Field | Meaning |
|-------|---------|
| `is_tsl` | `true` turns the stop-loss leg into a trailing stop-loss |
| `tsl_step_size` | How far, in rupees, the trigger trails behind the price |

```bash
curl --location 'https://api.indstocks.com/smart/order' \
--header 'Authorization: YOUR_ACCESS_TOKEN' \
--header 'Content-Type: application/json' \
--data '{
  "txn_type": "BUY",
  "exchange": "NSE",
  "segment": "EQUITY",
  "product": "CNC",
  "order_type": "LIMIT",
  "validity": "DAY",
  "security_id": "2885",
  "qty": 1,
  "limit_price": 1400.05,
  "sl_trigger_price": 1375.00,
  "sl_limit_price": 1374.50,
  "is_tsl": true,
  "tsl_step_size": 0.05,
  "algo_id": "99999"
}'
```

Intended requirements: a stop-loss leg is mandatory; `is_tsl: true` requires
`tsl_step_size > 0` and a step size without `is_tsl: true` is rejected; step size a multiple of
tick size; not supported for `TRIGGER`; `/smart/order` only (`is_tsl` on `/order` is ignored).
The trail starts only after the parent executes.

On `/order` and `/order-book`, a TSL order carries `is_tsl` (boolean) and `tsl_step_size`
(number); `sl_trigger_price` reflects the live trailed trigger and `sl_limit_price` moves with
it. `tsl_step_size` cannot be changed, nor TSL switched off, via `/smart/order/modify` — cancel
and re-place instead; other fields can be modified normally (omit the TSL fields).

---

## Modify Smart Order

**Endpoint:** `POST https://api.indstocks.com/smart/order/modify`

| Parameter | Type | Required | Details |
|-----------|------|----------|---------|
| `order_id` | string | ✅ | Order to modify (parent or child, each separately) |
| `segment` | string | ✅ | `"EQUITY"`, `"DERIVATIVE"` or `"COMMODITY"` |
| `algo_id` | string | ✅ | `"99999"` for NSE and MCX, `"9999999999999999"` for BSE |
| `order_type` | string | ❌ | **Not read** — the type is worked out from the prices sent (see below) |
| `qty` | integer | ❌ | Quantity |
| `limit_price` | number | ❌ | Main LIMIT price (`LIMIT` orders only) |
| `trigger_price` | number | ❌ | Required when modifying a `TRIGGER` order. Multiple of tick size; BUY strictly > CMP, SELL strictly < CMP |
| `trigger_limit_price` | number | ❌ | Optional trigger-limit price, multiple of tick size |
| `sl_trigger_price` | number | ❌ | Stop-loss leg trigger |
| `sl_limit_price` | number | ❌ | Stop-loss limit |
| `tgt_trigger_price` | number | ❌ | Target leg trigger |
| `tgt_limit_price` | number | ❌ | Target limit |

`remarks` is not accepted on modify; `is_tsl` / `tsl_step_size` are not accepted either.

```bash
# Modify LIMIT order
curl --location 'https://api.indstocks.com/smart/order/modify' \
--header 'Authorization: YOUR_ACCESS_TOKEN' \
--data '{
  "order_id": "DRV-123",
  "segment": "DERIVATIVE",
  "algo_id": "99999",
  "qty": 20,
  "limit_price": 0.35
}'

# Modify a stop-loss and target leg (OCO)
curl --location 'https://api.indstocks.com/smart/order/modify' \
--header 'Authorization: YOUR_ACCESS_TOKEN' \
--data '{
  "order_id": "GTT-2914581",
  "segment": "DERIVATIVE",
  "algo_id": "99999",
  "sl_trigger_price": 0.15,
  "sl_limit_price": 0.1,
  "tgt_trigger_price": 41,
  "tgt_limit_price": 42
}'

# Modify Trigger order
curl --location 'https://api.indstocks.com/smart/order/modify' \
--header 'Authorization: YOUR_ACCESS_TOKEN' \
--data '{
  "order_id": "GTT-456",
  "segment": "EQUITY",
  "algo_id": "99999",
  "qty": 10,
  "trigger_price": 1530.00,
  "trigger_limit_price": 1532.00
}'
```

> ⚠️ **Order type mismatch.** On a `GTT-` or `DRV-` order, **the prices you send decide the
> request's order type**, and it must match the existing order:
>
> | Prices sent | Inferred type |
> |-------------|---------------|
> | none | `MARKET` |
> | `limit_price` only | `LIMIT` |
> | `sl_trigger_price` only | stop-loss |
> | `tgt_trigger_price` only | target |
> | `sl_trigger_price` + `tgt_trigger_price` | OCO (stop-loss and target) |
> | `trigger_price` only | `TRIGGER` |
>
> A mismatch is rejected with
> `Order Type requested is not eligible for modification, Eligible OrderType is <type>`. E.g. to
> modify an OCO pair, send **both** `sl_trigger_price` and `tgt_trigger_price` even if only one
> changes. On an `EQ-` or `COM-` order only `qty` and `limit_price` are read.

For commodity `GTT-`/`COM-` modify rules (e.g. `GTT order triggered, cannot be modified`), see
[Glossary — Commodity Smart Orders](16-glossary.md#modifying-and-cancelling-commodity-smart-orders).

---

## Cancel Smart Order

**Endpoint:** `POST /smart/order/cancel`

| Parameter | Type | Required | Details |
|-----------|------|----------|---------|
| `order_id` | string | ✅ | Order to cancel |
| `segment` | string | ✅ | `"EQUITY"`, `"DERIVATIVE"` or `"COMMODITY"` |

```bash
curl --location 'https://api.indstocks.com/smart/order/cancel' \
--header 'Authorization: YOUR_ACCESS_TOKEN' \
--data '{
  "segment": "DERIVATIVE",
  "order_id": "DRV-123456789"
}'
```

Validations: `OrderIdMissing`, `OrderCannotBeCancelled`.

> Parent and child are cancelled separately by their own IDs. (For `COMMODITY`, cancelling a
> `COM-` parent also cancels its linked `GTT-` leg — see the Glossary.)

> The [FAQ](17-faq.md) states smart orders remain active for up to **365 days**, or until the
> trigger fires, you cancel them, or the instrument expires; the smart-orders page itself does
> not state a lifetime.
