# Place OCO Order

> Source: https://firstock.in/api/docs/place-oco-order/

## Overview

The OCO Order APIs let you place a pair of linked limit orders around the current market price, where triggering one leg automatically cancels the other. This is commonly used to simultaneously protect against downside risk (stop-loss) and capture upside (target) on an existing position, without needing to manage two independent orders.

**Key benefits:**

- **Single Request, Two Legs**: Place a stop-loss and a target order together in one API call instead of coordinating two separate orders.
- **Automatic Mutual Cancellation**: Once either leg triggers, the other is cancelled automatically by the trading engine.
- **LTP-Aware Validation**: The API validates that your two trigger prices straddle the current market price (one above, one below) before accepting the order, preventing invalid configurations.
- **Full Lifecycle Control**: Place, modify, and cancel an OCO order pair through three dedicated endpoints.

## Endpoint & Method

`POST` `/placeOcoOrder`

**URL**:

```
https://api.firstock.in/V1/placeOcoOrder
```

**Headers:**

| Name | Value |
|---|---|
| Content-Type | application/json |

**Body:**

| Field | Type | Mandatory | Description | Example |
|---|---|---|---|---|
| userId | string | Yes | Unique identifier for your Firstock account (same as used during login). | AB1234 |
| jKey | string | Yes | Active session token obtained from a successful login. | 6c83407h89jbt8om0n8... |
| exchange | string | Yes | Exchange segment for both legs. | NSE |
| tradingSymbol | string | Yes | Trading symbol for both legs. | VIKASECO-EQ |
| validity | string | No | Order validity. Defaults internally to GTT (Good Till Triggered) regardless of value sent. | GTT |
| ltp | string | No | Last traded price to validate against. If omitted, the server fetches the live LTP internally. | 1.03 |
| OrderParamsLeg1 | object | Yes | Parameters for the first leg (e.g. stop-loss). See table below. | - |
| OrderParamsLeg2 | object | Yes | Parameters for the second leg (e.g. target). See table below. | - |

> **Note (conversion):** The page says "See table below" for the two leg objects but publishes no such table;
> take the leg fields from the request sample.

**Request:**

```json
{
  "userId": "{{userId}}",
  "jKey": "{{jKey}}",
  "exchange": "NSE",
  "tradingSymbol": "VIKASECO-EQ",
  "validity": "GTT",
  "OrderParamsLeg1": {
    "transactionType": "S",
    "priceType": "LMT",
    "product": "C",
    "retention": "DAY",
    "triggerPrice": "0.95",
    "quantity": "1",
    "price": "0.94"
  },
  "OrderParamsLeg2": {
    "transactionType": "S",
    "priceType": "LMT",
    "product": "C",
    "retention": "DAY",
    "triggerPrice": "1.10",
    "quantity": "1",
    "targetPrice": "1.11"
  }
}
```

## Example Usage

**Curl**

```bash
curl --location 'https://api.firstock.in/V1/placeOcoOrder' \
--header 'Content-Type: application/json' \
--data '{
  "userId": "{{userId}}",
  "jKey": "{{jKey}}",
  "exchange": "NSE",
  "tradingSymbol": "VIKASECO-EQ",
  "validity": "GTT",
  "OrderParamsLeg1": {
    "transactionType": "S",
    "priceType": "LMT",
    "product": "C",
    "retention": "DAY",
    "triggerPrice": "0.95",
    "quantity": "1",
    "price": "0.94"
  },
  "OrderParamsLeg2": {
    "transactionType": "S",
    "priceType": "LMT",
    "product": "C",
    "retention": "DAY",
    "triggerPrice": "1.10",
    "quantity": "1",
    "targetPrice": "1.11"
  }
}'
```

**Python**

```python
from firstock import firstock
Result = firstock.placeOcoOrder(
  userId="{{userId}}",
  exchange= "NSE",
  tradingSymbol= "VIKASECO-EQ",
  validity= "GTT",
  OrderParamsLeg1= {
    "transactionType": "S",
    "priceType": "LMT",
    "product": "C",
    "retention": "DAY",
    "triggerPrice": "0.95",
    "quantity": "1",
    "price": "0.94"
  },
  OrderParamsLeg2= {
    "transactionType": "S",
    "priceType": "LMT",
    "product": "C",
    "retention": "DAY",
    "triggerPrice": "1.18",
    "quantity": "1",
    "targetPrice": "1.20"
  }
)

print(placeOcoOrder)
```

**Nodejs**

```javascript
firstock.placeOcoOrder(
  {
    userId: userDetails.userId,
    exchange: "NSE",
    tradingSymbol: "VIKASECO-EQ",
    validity: "GTT",
    OrderParamsLeg1: {
      transactionType: "S",
      priceType: "LMT",
      product: "C",
      triggerPrice: "0.95",
      quantity: "1",
      price: "0.94",
    },
    OrderParamsLeg2: {
      transactionType: "S",
      priceType: "LMT",
      product: "C",
      triggerPrice: "1.18",
      quantity: "1",
      targetPrice: "1.20",
    },
  },
  (err, result) => {
    console.log("placeOcoOrder Error, ", err);
    console.log("placeOcoOrder Result: ", result);
  }
);
```

**Golang**

```go
import (
	"github.com/the-firstock/firstock-developer-sdk-golang/Firstock"
)

price := "0.95"
targetPrice := "1.12"
placeOcoOrderRequest := Firstock.PlaceOcoOrderRequest{
	UserID:        {{userId}},
	Exchange:      "NSE",
	TradingSymbol: "VIKASECO-EQ",
	Validity:      "GTT",
	OrderParamsLeg1: Firstock.OrderParamsLeg{
		TransactionType: "S",
		PriceType:       "LMT",
		Product:         "C",
		Retention:       "DAY",
		TriggerPrice:    "0.95",
		Quantity:        "1",
		Price:           &price,
	},

	OrderParamsLeg2: Firstock.OrderParamsLeg{
		TransactionType: "S",
		PriceType:       "LMT",
		Product:         "C",
		Retention:       "DAY",
		TriggerPrice:    "1.10",
		Quantity:        "1",
		TargetPrice:     &targetPrice,
	},
}

placeOcoOrder, err := Firstock.PlaceOcoOrder(placeOcoOrderRequest)
fmt.Println("Error:", err)
fmt.Println("Result:", placeOcoOrder)
```

## Response

**200**

```json
{
  "status": "success",
  "message": "OCO order placed",
  "data": {
    "OCOid": "26100600000035",
    "Status": "OI created"
  }
}
```

**400**

```json
{
  "status": "failed",
  "code": "400",
  "name": "BAD_REQUEST",
  "error": {
    "field": "triggerPrice",
    "message": "One leg trigger price must be above LTP and the other below LTP"
  }
}
```

## Usage & Best Practices

Exactly one leg's triggerPrice must be at/above the current LTP and the other strictly below it. Both legs on the same side of LTP will be rejected with a 400 before the order ever reaches the trading engine. If you don't send ltp in the payload, the server resolves it live from its own market-data feed, so your trigger prices must straddle the real current price, not a stale one you may be holding client-side.
