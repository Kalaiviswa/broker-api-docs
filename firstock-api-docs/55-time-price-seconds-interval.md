# Time Price Seconds Interval (1-Second Historical Data)

> Source: `Firstock-TimePriceSeries.pdf`, supplied by Firstock (not on the docs site as of 30 December 2026)

> **Note (conversion):** This uses the same endpoint as
> [Time Price Regular Interval](40-time-price-regular-interval.md). The web page lists `3s`, `5s`,
> `15s` and `30s` but not `1s`; the `1s` interval and the limits below come only from the PDF.

## Endpoint & Method

`POST` `https://api.firstock.in/V1/timePriceSeries`

**Header:** `Content-Type: application/json`

## Request

| Field | Description |
|---|---|
| `userId` | Your Firstock user ID |
| `jKey` | Session token from the login API |
| `exchange` | `NSE`, `BSE`, `NFO` or `BFO` |
| `tradingSymbol` | For example `RELIANCE-EQ` |
| `interval` | `1s` (also `3s`, `5s`, `15s`, `30s`, `1mi` and above) |
| `startTime` | IST, `HH:MM:SS DD-MM-YYYY` |
| `endTime` | IST, `HH:MM:SS DD-MM-YYYY`, inclusive |

Replace the dates in the samples with a recent market day.

```bash
curl --location 'https://api.firstock.in/V1/timePriceSeries' \
--header 'Content-Type: application/json' \
--data '{
  "userId": "{{userId}}",
  "jKey": "{{jKey}}",
  "exchange": "NSE",
  "tradingSymbol": "RELIANCE-EQ",
  "interval": "1s",
  "startTime": "09:15:00 29-12-2026",
  "endTime": "09:31:39 29-12-2026"
}'
```

## Limits

- **Last 2 market days only** for all seconds intervals.
- **`1s`: at most 1000 candles (1000 seconds of market time) per request.** For more, send consecutive windows (see the Python sample).
- Market hours: NSE and BSE 09:15:00 to 15:29:59, NFO and BFO 09:15:00 to 15:39:59. Special sessions and holidays follow the exchange calendar.

## Sample responses

Prices and volumes below are illustrative.

### Success (200)

```json
{
  "status": "success",
  "message": "Successfully fetched charts data",
  "data": [
    {
      "time": "09:15:00 29-12-2026",
      "epochTime": 1798515900,
      "open": 1540.1,
      "high": 1540.5,
      "low": 1540,
      "close": 1540.4,
      "volume": 1250,
      "oi": 0
    },
    {
      "time": "09:15:01 29-12-2026",
      "epochTime": 1798515901,
      "open": 1540.4,
      "high": 1540.6,
      "low": 1540.3,
      "close": 1540.6,
      "volume": 310,
      "oi": 0
    }
  ]
}
```

`time` is IST. `epochTime` is Unix seconds. `oi` applies to NFO and BFO.

### More than 1000 candles (400)

```json
{
  "status": "failed",
  "code": "400",
  "name": "BAD_REQUEST",
  "error": {
    "field": "timeRange",
    "message": "For 1s interval, time range cannot exceed 1000 candles (1000 seconds of market time)"
  }
}
```

### Date older than the last 2 market days (400)

```json
{
  "status": "failed",
  "code": "400",
  "name": "BAD_REQUEST",
  "error": {
    "field": "startTime",
    "message": "Seconds-level intervals are only available for the last 2 market days (28-12-2026 to 29-12-2026)"
  }
}
```

### Wrong or expired session (401)

```json
{
  "status": "failed",
  "code": "401",
  "name": "INVALID_CREDENTIALS",
  "error": {
    "field": "userId or jKey",
    "message": "Invalid credentials or session expired"
  }
}
```

## Python sample

Downloads a time range in 1000-second windows. Needs `pip install requests`.

```python
import os
from datetime import datetime, timedelta

import requests

URL = "https://api.firstock.in/V1/timePriceSeries"
FMT = "%H:%M:%S %d-%m-%Y"


def fetch_1s(exchange, symbol, start, end):
    candles = []
    while start <= end:
        window_end = min(start + timedelta(seconds=999), end)  # 1000 candles
        response = requests.post(URL, timeout=30, json={
            "userId": os.environ["FIRSTOCK_USER_ID"],
            "jKey": os.environ["FIRSTOCK_JKEY"],
            "exchange": exchange,
            "tradingSymbol": symbol,
            "interval": "1s",
            "startTime": start.strftime(FMT),
            "endTime": window_end.strftime(FMT),
        })
        body = response.json()
        if response.status_code != 200:
            raise RuntimeError(f"{response.status_code}: {body}")
        candles += body.get("data") or []
        start = window_end + timedelta(seconds=1)
    return candles


if __name__ == "__main__":
    day = datetime.now().replace(microsecond=0)  # use the last market day on holidays
    rows = fetch_1s("NSE", "RELIANCE-EQ",
                    day.replace(hour=9, minute=15, second=0),
                    day.replace(hour=10, minute=15, second=0))
    print(len(rows), "candles")
    for row in rows[:5]:
        print(row)
```

## Notes

- A second with no trade still returns a candle, repeating the previous values, **including `volume`**. Do not add up `volume` across `1s` candles to get total traded volume.
- A full NSE day is 22,500 candles, or 23 requests. For NFO it is 23,100 candles, or 24 requests.
- Times after the current moment return no candles.
