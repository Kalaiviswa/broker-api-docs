# WebSocket Streaming

> Source: https://api-docs.indstocks.com/Websockets/

INDstocks provides two WebSocket streams — one for live prices and one for order updates.

## Endpoints

| Stream | URL |
|--------|-----|
| Price Feed | `wss://ws-prices.indstocks.com/api/v1/ws/prices` |
| Order Updates | `wss://ws-order-updates.indstocks.com/api/v1/ws/trades` |

## Authentication

Send the access token in the `Authorization` header during the WebSocket handshake (both
endpoints):

```
Authorization: YOUR_ACCESS_TOKEN
```

## Limits

From [API Conventions](03-conventions.md#rate-limits):

- Up to **3** WebSocket connections per user.
- Up to **3,000** instruments subscribed per connection.

---

## Price Feed

Connect to `wss://ws-prices.indstocks.com/api/v1/ws/prices`, then send JSON messages to
subscribe / unsubscribe.

### Request Structure

| Parameter | Type | Description |
|-----------|------|-------------|
| `action` | string | Enum: `"subscribe"`, `"unsubscribe"` |
| `mode` | string | Enum: `"ltp"`, `"quote"` |
| `instruments` | array | Array of instrument tokens |

### Instrument Format

Instruments use `SEGMENT:TOKEN` notation (note the **colon**, unlike the REST `_` separator):

| Type | Prefix | Example |
|------|--------|---------|
| NSE Equity | `NSE:` | `"NSE:2885"` |
| BSE Equity | `BSE:` | `"BSE:500325"` |
| NSE Derivatives (F&O) | `NFO:` | `"NFO:51011"` |
| BSE Derivatives (F&O) | `BFO:` | `"BFO:12345"` |
| NSE Index | `NIDX:` | `"NIDX:26000"` |
| BSE Index | `BIDX:` | `"BIDX:1"` |

> ⚠️ **No MCX prefix is documented for the price feed.** The prefix table lists only NSE, BSE,
> NFO, BFO, NIDX and BIDX; the page never mentions MCX or commodity. (MCX is documented only for
> REST quotes, as `MCX_`.)
>
> **Observed live (2026-11-30):** `MCX:<SECURITY_ID>` works anyway, in both `ltp` and `quote`
> mode, for MCX futures and options (e.g. `"MCX:576264"`, CRUDEOIL 18 Dec Fut, and the
> near-expiry CRUDEOIL options). Ticks come back with the bare token in `instrument`, like every
> other segment, and the quote payload has the same fields (`open`, `high`, `low`, `close`,
> `prev_close`, `volume`). Undocumented, so it could change without notice.
>
> **Observed live (2026-11-30), quote payload:** the `quote` frame has no `ltp` key. Its fields
> are `open`, `high`, `low`, `close`, `prev_close`, `volume`, and `close` is the **last traded
> price** (it moves tick by tick with the `ltp` frames), not the previous close.
>
> **Observed live (2026-11-30), undocumented `full` mode:** `"mode": "full"` streams on NSE, NFO
> and MCX (no frames for `NIDX:40000001`). Fields: `ltp`, `ltt` (epoch ms), `ltq`, `atp`,
> `volume`, `total_buy_qty`, `total_sell_qty`, `bid_price`, `ask_price`, `oi`, `open`, `high`,
> `low`, `close`, `prev_close`. Best bid/ask **price only** - no quantities and no 5-level depth.
> `total_buy_qty`/`total_sell_qty`, `ltq` and `atp` are often 0. The modes `depth`, `snapquote`
> and `market_depth` are accepted silently and send nothing.

### Subscribe — LTP Mode

```json
{
  "action": "subscribe",
  "mode": "ltp",
  "instruments": ["NSE:2885"]
}
```

### Subscribe — Quote Mode

```json
{
  "action": "subscribe",
  "mode": "quote",
  "instruments": ["NSE:2885"]
}
```

To stop receiving data, send `"action": "unsubscribe"` with the same `mode` and `instruments`.

### Data Response

The server sends a JSON **string**; parse it to get the object.

LTP update:

```json
{
  "mode": "ltp",
  "instrument": "2885",
  "timestamp": 1750138351089,
  "data": {
    "ltp": 1426
  }
}
```

> The docs show a payload example only for `ltp` mode. The `quote` mode payload is not
> documented — inspect a live frame to confirm its field names.

---

## Order Updates

Connect to `wss://ws-order-updates.indstocks.com/api/v1/ws/trades` and send a single
subscription message. All updates for your orders (placement, execution, cancellation, …) are
then pushed automatically.

### Subscribe

```json
{
  "action": "subscribe",
  "mode": "order_update"
}
```

> ⚠️ The mode is **`order_update`** — singular. No unsubscribe action is documented for this
> feed.

### Frame encoding — double-encoded JSON

> ⚠️ Updates are published as a **JSON-encoded string**. Decode the frame to obtain the string,
> then decode **that string** to obtain the update object.

Example frame (raw, as received):

```
"{\"mode\":\"order_update\",\"timestamp\":1789628366550,\"data\":{\"order_id\":\"97603202\",\"entity_name\":\"SENSEX 17 SEP 74400 CE\",\"lot\":1,\"order_type\":\"BUY\",\"order_status\":\"S\",\"executed_price\":306.45,\"elapsed_time\":8,\"error_message\":\" \",\"timestamp\":1789628366544,\"req_quantity\":20,\"requested_lot\":1}}"
```

The same frame, decoded (an execution update, which carries every field this feed sends):

```json
{
  "mode": "order_update",
  "timestamp": 1789628366550,
  "data": {
    "order_id": "97603202",
    "entity_name": "SENSEX 17 SEP 74400 CE",
    "lot": 1,
    "order_type": "BUY",
    "order_status": "S",
    "executed_price": 306.45,
    "elapsed_time": 8,
    "error_message": " ",
    "timestamp": 1789628366544,
    "req_quantity": 20,
    "requested_lot": 1
  }
}
```

### Message envelope

| Field | Type | Description |
|-------|------|-------------|
| `mode` | string | Message type. This feed publishes `order_update`. **Filter on this field** — other message types share the connection |
| `timestamp` | integer | Epoch milliseconds (UTC) at which the update was published. **Sequence your messages on this field** |
| `data` | object | The order update |

### `data` fields

| Field | Type | When sent | Description |
|-------|------|-----------|-------------|
| `order_id` | string | Every update | Order reference, numeric and sent as a string. Correlate with Get Order Book |
| `entity_name` | string | Every update | Instrument name, for display |
| `order_type` | string | Every update | **Side** of the order: `BUY` or `SELL` (not LIMIT/MARKET) |
| `order_status` | string | Every update | Short status code (see below) |
| `req_quantity` | integer | Every update | Quantity requested, in units |
| `requested_lot` | integer | Every update | Number of lots requested |
| `timestamp` | integer | Every update | Epoch ms recorded by the OMS, for reference. Sequence on the envelope `timestamp` |
| `lot` | integer | On execution | Number of lots filled. Sent with `order_status` `S` |
| `executed_price` | number | On execution | Execution price. Sent with `order_status` `S` |
| `elapsed_time` | integer | With `P` and `S` | Time taken to place the order at the exchange, in ms, for this update |
| `error_message` | string | With `elapsed_time` | A single space (`" "`) indicates no message |

`data` **omits** a field rather than sending its default value — check presence before
reading. `elapsed_time` and `error_message` are sent together.

### `order_status` codes

This feed uses short codes; the long-form names in
[Order Management](09-order-management.md#order-status-types) are returned by the REST order
endpoints.

| Code | Meaning |
|------|---------|
| `R` | Received |
| `P` | Pending |
| `S` | Success (executed) |
| `F` | Failed |
| `C` | Cancelled |
| `RJ` | Rejected |
| `PF` | Partially filled |
| `PFC` | Partially filled, remaining quantity cancelled |

### Order lifecycle

A market order that fills moves through `R` → `P` → `S`:

```json
{
  "mode": "order_update",
  "timestamp": 1789628366508,
  "data": {
    "order_id": "97603202",
    "entity_name": "SENSEX 17 SEP 74400 CE",
    "order_type": "BUY",
    "order_status": "R",
    "timestamp": 1789628366508,
    "req_quantity": 20,
    "requested_lot": 1
  }
}

{
  "mode": "order_update",
  "timestamp": 1789628366540,
  "data": {
    "order_id": "97603202",
    "entity_name": "SENSEX 17 SEP 74400 CE",
    "order_type": "BUY",
    "order_status": "P",
    "elapsed_time": 11,
    "error_message": " ",
    "timestamp": 1789628366537,
    "req_quantity": 20,
    "requested_lot": 1
  }
}

{
  "mode": "order_update",
  "timestamp": 1789628366550,
  "data": {
    "order_id": "97603202",
    "entity_name": "SENSEX 17 SEP 74400 CE",
    "lot": 1,
    "order_type": "BUY",
    "order_status": "S",
    "executed_price": 306.45,
    "elapsed_time": 8,
    "error_message": " ",
    "timestamp": 1789628366544,
    "req_quantity": 20,
    "requested_lot": 1
  }
}
```

> **Applying updates:** a status may be published more than once for the same order, and
> repeated updates need not carry the same fields. Key state on `order_id`, sequence on the
> envelope `timestamp`, apply the most recent update, and take fill details from the most recent
> update that carries them.

> ⚠️ The documented `order_id` is a bare numeric string (`"97603202"`), with no `DRV-`/`COM-`
> style prefix and no segment field — correlating with REST order IDs may need a lookup.

### Heartbeats

The server may send periodic heartbeat messages to keep the connection alive; clients should
handle them, typically by ignoring them. No heartbeat interval or client-ping requirement is
specified.

> On a dropped connection, reconcile order state via Get Order Book rather than blindly
> retrying.
