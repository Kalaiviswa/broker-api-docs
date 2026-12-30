# Cancel OCO Order

> Source: https://firstock.in/api/docs/cancel-oco-order/

## Overview

The Cancel OCO Order API lets you withdraw an existing OCO order pair before either leg has triggered. This is used when you no longer want the stop-loss/target condition to remain active on a position.

**Key benefits:**

- **Single Call Cancels Both Legs**: Cancelling the OCOid removes both linked legs together — no need to cancel each leg separately.
- **No Market Re-Validation Required**: Unlike Place and Modify, cancellation doesn't require trigger prices to straddle the current LTP, since you're withdrawing the order, not changing its condition.
- **Immediate Effect**: Once cancelled, neither leg can trigger, freeing up any margin or quantity blocked against the order.

## Endpoint & Method

`POST` `/cancelOcoOrder`

**URL**:

```
https://api.firstock.in/V1/cancelOcoOrder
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

> **Note (conversion):** The source page shows two body tables. The one above is a copy of the Place OCO table;
> the one below matches the request sample. It names the exchange field `exch`, not `exchange`, and
> the curl and SDK samples send only `userId`, `jKey` and `OCOid`. The sample shown under the
> **400** tab carries code `401`.

| Field | Type | Mandatory | Description | Example |
|---|---|---|---|---|
| userId | string | Yes | Unique identifier for your Firstock account | AB1234 |
| jKey | string | Yes | Active session token obtained from a successful login. | 6c83407h89jbt8om0n8... |
| OCOid | string | Yes | The OCO order ID to cancel. | 26100600000035 |
| exch | string | Yes | Exchange segment. | NSE |
| tradingSymbol | string | Yes | Trading symbol. | VIKASECO-EQ |

**Request:**

```json
{
  "userId": "{{userId}}",
  "jKey": "{{jKey}}",
  "OCOid": "26100600000035",
  "exch": "NSE",
  "tradingSymbol": "VIKASECO-EQ"
}
```

## Example Usage

**Curl**

```bash
curl --location 'https://api.firstock.in/V1/cancelOcoOrder' \
--header 'Content-Type: application/json' \
--data '{
  "userId": "{{userId}}",
  "jKey": "{{jKey}}",
  "OCOid": "26100600000035"
}'
```

**Python**

```python
from firstock import firstock
result= firstock.cancelOcoOrder(
  userId="{{userId}}",
  OCOid="{{OCOid}}"
)

print(cancelOcoOrderData)
```

**Nodejs**

```javascript
firstock.cancelOcoOrder(
  {
    userId: userDetails.userId,
    OCOid: "26100800000049",
  },
  (err, result) => {
    console.log("cancelOcoOrder Error, ", err);
    console.log("cancelOcoOrder Result: ", result);
  }
);
```

**Golang**

```go
import (
	"github.com/the-firstock/firstock-developer-sdk-golang/Firstock"
)

cancelOcoOrderRequest := Firstock.CancelOcoOrderRequest{
		UserID: userId,
		OCOID:  "{{OCOID}}", 
	}

cancelOcoOrder, err := Firstock.CancelOcoOrder(cancelOcoOrderRequest)
fmt.Println("Error:", err)
fmt.Println("Result:", cancelOcoOrder)
```

## Response

**200**

```json
{
  "status": "success",
  "message": "OCO order cancelled",
  "data": {
    "OCOid": "26100600000035",
    "Status": "OI deleted"
  }
}
```

**400**

```json
{
  "status": "failed",
  "code": "401",
  "name": "UNAUTHORIZED",
  "error": {
    "field": "auth",
    "message": "User ID not found in context"
  }
}
```
