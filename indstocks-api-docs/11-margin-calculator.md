# Margin Calculator

> Source: https://api-docs.indstocks.com/margin_calculation/

Calculates the margin required and estimated charges for a single prospective order before you
place it.

| Request Type | Path | Description |
|--------------|------|-------------|
| `GET` | `/margin` | Calculate margin requirement for an order |

## Calculate Margin

**Endpoint:** `GET /margin` (full URL `https://api.indstocks.com/margin`)

> ⚠️ This is a **`GET` request with a JSON body**. Note the camelCase keys (`securityID`,
> `txnType`) and that `quantity` / `price` are **strings**.

### Request Body

| Parameter | Type | Required | Details |
|-----------|------|----------|---------|
| `segment` | string | ✅ | `"DERIVATIVE"`, `"EQUITY"`, `"COMMODITY"` |
| `exchange` | string | ✅ | `"NSE"`, `"BSE"`, `"MCX"` (`MCX` only with `segment: "COMMODITY"`) |
| `securityID` | string | ✅ | Instrument identifier |
| `txnType` | string | ✅ | `"BUY"`, `"SELL"` |
| `quantity` | string | ✅ | Trade quantity |
| `price` | string | ✅ | Per-unit price. **May be empty or `"0"`, in which case the live price is used** |
| `product` | string | ✅ | `"MARGIN"`, `"INTRADAY"`, `"CNC"` |

### Request

```bash
curl --location --request GET 'https://api.indstocks.com/margin' \
--header 'Authorization: YOUR_ACCESS_TOKEN' \
--header 'Content-Type: application/json' \
--data '{
    "segment": "DERIVATIVE",
    "txnType": "BUY",
    "quantity": "75",
    "price": "10",
    "product": "MARGIN",
    "securityID": "40131",
    "exchange": "NSE"
}'
```

### Response

```json
{
  "status": "success",
  "data": {
    "total_margin": 750,
    "span_margin": 0,
    "ha": false,
    "hedge_benefit": 0,
    "exposure_margin": 0,
    "available_balance": 0,
    "var_margin": 0,
    "insufficient_balance": 0,
    "delivery_margin": 0,
    "brokerage": 0,
    "charges": {
      "stt": 0,
      "exchange_charges": 0,
      "stamp_duty": 0,
      "sebi_turn_over_charges": 0,
      "brokerage": 10,
      "gst": 1.8,
      "IPFTCharges": 0,
      "total_charges": 11.8
    }
  }
}
```

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `total_margin` | number | Total margin (funds) required for the order |
| `span_margin` | number | SPAN margin requirement |
| `ha` | boolean | Whether a hedge benefit applies to the order |
| `hedge_benefit` | number | Margin benefit from hedged positions |
| `exposure_margin` | number | Exposure margin requirement |
| `available_balance` | number | Available balance after margin requirement |
| `var_margin` | number | Value at Risk (VAR) margin |
| `insufficient_balance` | number | Shortfall amount if balance is insufficient |
| `delivery_margin` | number | Delivery margin for equity trades |
| `brokerage` | number | Brokerage amount (typically ₹10 per order for API users) |

### Charges Breakdown

| Field | Type | Description |
|-------|------|-------------|
| `stt` | number | Securities Transaction Tax |
| `exchange_charges` | number | Exchange transaction charges |
| `stamp_duty` | number | Government stamp duty |
| `sebi_turn_over_charges` | number | SEBI turnover charges |
| `brokerage` | number | Brokerage charges (₹10 per order) |
| `gst` | number | GST on brokerage and charges (18%) |
| `IPFTCharges` | number | Investor Protection Fund Trust charges |
| `total_charges` | number | Sum of all charges |

> **Notes:** all amounts in INR. Brokerage is a flat **₹10 per order** regardless of size (the
> page previously said ₹5). GST is 18% on brokerage and other charges. Derivatives may carry
> SPAN and exposure margins; equity delivery may carry delivery margin.

---

## Commodity (MCX) Margin

Send `segment: "COMMODITY"` with `exchange: "MCX"` and `product` `"MARGIN"` or `"INTRADAY"`.

```bash
curl --location --request GET 'https://api.indstocks.com/margin' \
--header 'Authorization: YOUR_ACCESS_TOKEN' \
--header 'Content-Type: application/json' \
--data '{
    "segment": "COMMODITY",
    "exchange": "MCX",
    "txnType": "BUY",
    "quantity": "100",
    "price": "8632",
    "product": "MARGIN",
    "securityID": "565899"
}'
```

```json
{
  "status": "success",
  "data": {
    "total_margin": 117480.5,
    "span_margin": 86320,
    "ha": false,
    "hedge_benefit": 0,
    "exposure_margin": 31160.5,
    "available_balance": 0,
    "var_margin": 0,
    "insufficient_balance": 0,
    "delivery_margin": 0,
    "brokerage": 0,
    "charges": null
  }
}
```

### Commodity margin rules

- The response fills `total_margin`, `span_margin`, `exposure_margin` and `delivery_margin`.
  Other amounts are `0`, and **`charges` is `null`** — commodity charges are not estimated.
- `quantity` must be a positive whole number in **units** — `quantity must be a positive integer`.
- `price`, when sent, must be non-negative. Leave it empty or send `"0"` to use the live price.
- `exchange` must be `MCX` and `product` `MARGIN` or `INTRADAY` — e.g.
  `Product is missing or invalid; allowed values: MARGIN, INTRADAY`.
- These are `400` errors returned before any calculation. If the margin service rejects a valid
  request, the response is **`512`** with `Unable to fetch margin details`.

> There is no basket / multi-leg margin endpoint — one order per call.
