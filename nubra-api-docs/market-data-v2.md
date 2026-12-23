# Nubra Market Data V2 reference

Written from Nubra's published pages, read on 2026-12-23. Wording is ours; names,
limits and wire numbers are Nubra's. Check the source page when something here
disagrees with a live response.

| Topic | Source page |
| --- | --- |
| Overview | https://nubra.io/products/api/docs/rest-api-v3/market-data-v2/overview.html |
| Quotes | https://nubra.io/products/api/docs/rest-api-v3/market-data-v2/quotes.html |
| Option chain | https://nubra.io/products/api/docs/rest-api-v3/market-data-v2/option-chain.html |
| Timeseries | https://nubra.io/products/api/docs/rest-api-v3/market-data-v2/timeseries.html |
| WebSocket | https://nubra.io/products/api/docs/rest-api-v3/market-data-v2/realtime-data.html |
| Errors | https://nubra.io/products/api/docs/rest-api-v3/market-data-v2/errors.html |
| Rate limits | https://nubra.io/products/api/docs/rest-api-v3/RateLimits.html |
| Other recent changes | https://nubra.io/products/api/docs/rest-api-v3/latest-updates.html |

## Deadline

Nubra's client email (received by 2026-12-22) plans to retire Market Data V1 in
production by **31 December 2026**, and in UAT in the week of the email. The
documentation pages themselves say only "soon". V1 covers the REST quotes, current
price, option chain and timeseries endpoints and the V1 market WebSocket, all
described in `api-docs.md`. Login, instruments, orders and portfolio are not part
of it.

## V1 to V2

| Purpose | V1 | V2 |
| --- | --- | --- |
| Quote, depth | `GET orderbooks/{ref_id}?levels=` (one instrument) | `POST marketdata/v2/entity/quotes` (up to 500) |
| Index or stock price | `GET optionchains/{name}/price?exchange=` | the same quotes call, index sent as a ticker |
| Option chain | `GET optionchains/{asset}?exchange=&expiry=` | `POST marketdata/v2/entity/optionchain/{asset}` |
| Candles | `POST charts/timeseries` | `POST marketdata/v2/charts/timeseries` |
| Live feed | `wss://api.nubra.io/apibatch/ws` | URL from `GET /userinfo`, `env_info.market_v2_ws_url` |

| V1 field | V2 field |
| --- | --- |
| `ref_id` | `refId` |
| `ts` | `timestamp` |
| `ltp`, `ltq` | `lastTradedPrice`, `lastTradedQuantity` |
| `prev_close` | `prevClosePrice` |
| `bid[]` / `ask[]` with `p`, `q`, `o` | `bids[]` / `asks[]` with `price`, `quantity`, `orders` |
| `sp`, `ls` | `strikePrice`, `lotSize` |
| `oi`, `prev_oi` | `openInterest`, `prevOpenInterest` |
| `volume` | `volumeQuantity` |
| `iv` | `impliedVolatilityMid` |
| `atm`, `cp` | `atmStrike`, `underlying.price` |

## Common to every REST call

- Base URL `https://api.nubra.io`. The V2 pages list production only.
- Headers: `Authorization: Bearer <session_token>`, `x-device-id: <device_id>`,
  `Content-Type: application/json`.
- Prices and strikes are integers in paise. Timestamps are Unix nanoseconds, UTC.
- REST keys are camelCase. WebSocket protobuf fields are snake_case.
- Enum values and asset names are case-sensitive and upper case.
- **A field whose value is zero or unknown is left out**, so a missing key is normal
  (an option not traded today has no `lastTradedPrice`).
- The server gives each request 10 seconds, then answers 504.

### Asset types

| Exchange | Instruments | Indices |
| --- | --- | --- |
| NSE, BSE | `STOCKS` (ETFs too), `STOCK_FO`, `INDEX_FO` | `INDEX` |
| MCX | `COM_FO`, `COM_INDEX_FO` | `COM_INDEX` |

An instrument is asked for by its `refId` (from `refdata/refdata/{date}`). An index
has no `refId` and is asked for by its symbol.

## Quotes

`POST marketdata/v2/entity/quotes?levels={0-20}&dayCandle={true|false}`

| Query | Default | Effect |
| --- | --- | --- |
| `levels` | 0 | Order book levels per side, instruments only; 0 sends no book |
| `dayCandle` | false | Adds today's open, high, low, close and volume |

Body, with at least one entry and at most **500 in total** across both lists:

```json
{
  "refIds": [71878],
  "tickers": [{"ticker": "NIFTY", "exchange": "NSE", "assetType": "INDEX"}]
}
```

`assetType` is required in every ticker; without it the ticker counts as unknown.

The answer is `{"quotes": [...]}`, **in no fixed order**: match instruments by
`refId`, indices by `ticker` and `exchange`.

| Field | Meaning |
| --- | --- |
| `refId` | Instruments only |
| `ticker`, `exchange`, `assetType`, `calendarCategory` | Identity |
| `invalid` | `true` for an entry Nubra does not know; nothing else useful is sent for it |
| `timestamp` | Last update |
| `lastTradedPrice`, `prevClosePrice` | Last price or index value, previous close |
| `indicativePrice` | Auction price, only while there is one |
| `dayCandle` | `openPrice`, `highPrice`, `lowPrice`, `closePrice`, and `bucketVolumeQuantity` for a traded instrument |
| `bids[]`, `asks[]` | `price`, `quantity`, `orders`, best first; an empty side is left out |
| `marketState` | For example `CONTINUOUS`, `CLOSING`, `POST_CLOSE`, `INVALID` |
| `lastTradedQuantity` | Instruments only |
| `totalBuyQuantity`, `totalSellQuantity` | Whole book, instruments only |

The quotes page lists **no open interest**. Take it from the option chain, from the
`openInterest` timeseries field, or from the WebSocket `stats` channel. The last two
are the documented sources for futures.

One unknown entry does not fail the call; it fails with 400 only when all are unknown.

## Option chain

`POST marketdata/v2/entity/optionchain/{asset}?exchange=&assetType=&expiry=`

| Parameter | Required | Value |
| --- | --- | --- |
| `asset` (path) | yes | Underlying, exact case: `NIFTY`, `RELIANCE`, `CRUDEOIL` |
| `exchange` | yes | `NSE`, `BSE`, `MCX` |
| `assetType` | yes | `INDEX_FO` or `STOCK_FO` on NSE and BSE; `COM_FO` or `COM_INDEX_FO` on MCX |
| `expiry` | no | `YYYYMMDD`; the nearest expiry when left out |

The body is optional. Without one, every strike comes with every leg field. It can
hold `strikeFields` (a list of leg fields to return) and `filters`:

```json
{
  "strikeFields": ["lastTradedPrice", "openInterest"],
  "filters": {
    "CE": {"strikeDistance": {"ranges": [{"from": -10, "to": 10}]}},
    "PE": {"strikeDistance": {"ranges": [{"from": -10, "to": 10}]}}
  }
}
```

A leg must pass every filter on its side, and either end of a range may be omitted.

| Filter | Compares |
| --- | --- |
| `strikeDistance` | Strikes from ATM, negative below |
| `strikePercentage` | Strike's distance from spot, percent |
| `premium` | Last price times lot size, paise |
| `oiChange` | Open interest change on the day, percent |
| `impliedVolatilityMid`, `impliedVolatilityMidChange` | IV in percent; its change on the day |
| `delta` | Absolute delta |
| `bidAskSpread` | Spread as a percent of mid |
| `oiConcentration` | Leg's share of its side's open interest, percent |
| `openInterest`, `volumeQuantity`, `gamma`, `vega` | Percentile within the side, 0 to 100 |
| `theta` | Absolute theta x lot size x 100 |
| `thetaDeltaRatio` | The theta value above divided by absolute delta |
| `volumeQuantitySpike` | Volume over average daily volume |
| `ltpChange`, `ltpChangeAbs` | Price change from previous close, percent, signed or absolute |
| `dayHighPrice`, `dayLowPrice`, `bidPrice`, `askPrice`, `vwapPrice` | The price, paise |
| `oiBuildup` | Takes `{"selected": [...]}` instead of ranges |

Top level of the answer:

| Field | Meaning |
| --- | --- |
| `asset`, `exchange`, `expiry`, `lotSize` | Identity |
| `availableExpiries` | Every expiry, nearest first |
| `atmStrike` | Strike nearest the underlying |
| `underlying` | `ticker`, `exchange`, `assetType`, `price`, `prevClosePrice` and others; the near-month future on MCX |
| `strikes[]` | `strikePrice`, `CE`, `PE`, ascending |
| `totalStrikes` | Count after filters |
| `openInterestTotal`, `openInterestMax` | Per side, `CE` and `PE` |
| `openInterestPutCallRatio`, `volumeQuantityPutCallRatio` | Put-call ratios |
| `openInterestTopStrikes`, `volumeQuantityTopStrikes` | Up to five strikes per side |
| `openInterestResistance`, `openInterestSupport`, `openInterestMaxPain` | Strikes |

Each leg always has `refId`, `ticker`, `assetType`, `calendarCategory`,
`displayName`, `derivativeType` and `timestamp`. The selectable fields are:

`lastTradedPrice`, `prevClosePrice`, `openInterest`, `prevOpenInterest`, `oiBuildup`,
`volumeQuantity`, `prevVolumeQuantity`, `impliedVolatilityMid`, `delta`, `gamma`,
`theta`, `vega`, `dayHighPrice`, `dayLowPrice`, `bidPrice`, `askPrice`, `vwapPrice`,
`marginRequired`, `buyPremium`, `timeValue`.

`oiBuildup` values: `OI_BUILDUP_BUYING`, `OI_BUILDUP_WRITING`,
`OI_BUILDUP_LONG_UNWIND`, `OI_BUILDUP_SHORT_COVER`, `OI_BUILDUP_NO_SIGNAL`.

To watch for:

- `impliedVolatilityMid` in the answer is a fraction (0.144 is 14.4%), while the
  filter of the same name takes percent.
- Totals, ratios and max pain cover the whole chain whatever the filters.
- A strike without both a call and a put is left out.
- If no strike passes, `strikes` and `totalStrikes` are missing.
- Only the best bid and ask price are given, with no quantities.

## Timeseries

`POST marketdata/v2/charts/timeseries`

```json
{
  "exchange": "NSE",
  "type": "STOCKS",
  "tickers": ["RELIANCE"],
  "resolution": "5m",
  "fields": ["openPrice", "highPrice", "lowPrice", "closePrice", "bucketVolumeQuantity"],
  "startTime": "2026-12-22T09:15:00+05:30",
  "endTime": "2026-12-22T15:30:00+05:30"
}
```

| Key | Notes |
| --- | --- |
| `tickers`, `refIds` | Either or both, **at most 10 together**; indices by ticker only |
| `exchange`, `type` | Required with `tickers`; `type` is an asset type from the table above. Not needed for `refIds` alone, which may mix exchanges |
| `resolution` | `1m 2m 3m 5m 10m 15m 30m 1h 2h 4h 1d 1w 1mt` |
| `startTime`, `endTime` | RFC 3339 with a zone; start included, **end excluded** |
| `fields` | See below; case-sensitive; do not ask for `bucketTimestamp` |

Nubra's page does not list `1s`, but it is served (see [Measured](#measured-on-23-december-2026)); `10m`, `2h` and `4h` are listed.
V1's `intraDay` and `realTime` flags are not among the V2 parameters.

| Group | Fields |
| --- | --- |
| Prices | `openPrice`, `highPrice`, `lowPrice`, `closePrice` (the only ones for an index) |
| Volume | `bucketVolumeQuantity` (candle), `volumeQuantity` (day so far), `lastTradedQuantity` |
| Value | `bucketPremiumTraded` (candle), `premiumTraded` (day so far) |
| Open interest | `openInterest` |
| Best bid and ask | `bidPrice`, `bidQuantity`, `bidOrders`, `askPrice`, `askQuantity`, `askOrders` |
| Options | `delta`, `gamma`, `theta`, `vega`, `impliedVolatilityMid`, `impliedVolatilityBid`, `impliedVolatilityAsk`, `impliedVolatilityPcpMid`, `priceMid`, `pricePcp` |

The answer has `fields` (the column names, `bucketTimestamp` first, then yours in
order) and `series[]`. Each series has `ticker`, `refId` when asked by it, `values`
(rows, oldest first; empty when there is no data) and `error` when that item alone
could not be served. A value missing from a candle is `null`. Match series by
`ticker` or `refId`, not by position.

- Intraday candles start at the open: 09:15 on NSE and BSE, 09:00 on MCX.
- `1d` is stamped 00:00 UTC, `1w` on Monday, `1mt` on the 1st.
- The newest candle may still be forming.
- Asking for prices only returns candles that had a trade; adding a field such as
  `openInterest` also returns the ones without.
- There is no paging, and the page gives no limit on range or history depth. The V1
  page's depth figures are not repeated for V2.

### Measured on 23 December 2026

Seen on the production service, not stated in Nubra's documentation:

- `1s` works for about the last five sessions, at most one hour per request.
- `1m` reached back at least a year for RELIANCE, and 180 days fit in one request.
  `1d` reached back to February 2015.
- For `1d`, a candle that starts exactly at `endTime` is included. For `1m` it is left
  out, as documented.
- Intraday candles also come from before the open and after the close.
- Asking for `openInterest` together with prices adds candles without trades, and
  changed the open and low of some thinly traded ones (GOLDM 5m). Ask for it alone.
- `bucketVolumeQuantity` is refused for an index (400).
- WebSocket `vwap_price` was below the day's low (RELIANCE 1196.54 against 1223.40).

## WebSocket

1. `GET /userinfo` with the usual headers. Take `env_info.market_v2_ws_url`. Do this
   on every connect; Nubra says the address can change.
2. Connect to `<market_v2_ws_url>?token=<session_token>`. The token goes in the
   address, so never log it. The token must come from an API login.
3. Send text commands. They do **not** carry the token, unlike V1.

```
subscribe <channel> <json>
unsubscribe <channel> <json>
```

| Channel | Items | Weight per item | Fastest and default rate | Carries |
| --- | --- | --- | --- | --- |
| `fast` | instruments, indices | 2 | 100 ms | Last price or index value |
| `stats` | instruments, indices | 3 | 1 s | Volume, OI, VWAP, last quantity, Greeks, IV |
| `orderbook` | instruments | 5 | 1 s | Bids, asks, total quantities |
| `candle` | instruments, indices | 2 | 1 s | The forming candle |

```
subscribe fast {"refIds":[71878],"indexes":["NIFTY","SENSEX"]}
subscribe stats {"refIds":[71878]}
subscribe orderbook {"refIds":[71878]}
subscribe candle {"bucket":"1m","refIds":[71878],"indexes":["NIFTY"]}
```

`candle` takes one `bucket` per message: `1s 5s 10s 1m 2m 3m 5m 10m 15m 30m 1h 2h 4h
1d`. Weekly and monthly are refused.

Settings, for the whole connection, sent with `subscribe` only:

```
subscribe throttle {"channel":"fast","interval":"1s"}
subscribe orderbook_depth {"depth":20}
```

`fast` accepts `100ms`, `1s`, `1m`; the others `1s`, `1m`. Depth is 1 to 20, default 5.

**Limit:** the weights of all subscriptions on one connection may total 50,000 on the
free plan. One instrument on `fast`, `stats` and `orderbook` costs 10, so 5,000 such
instruments.

### Behaviour

- A new subscription is answered with each item's current value, then updates. An
  item with no value yet is left out.
- That first value can arrive after a newer update: keep the later `timestamp`.
- Success is silent. A text frame means something was refused; the valid items of
  the same message are still subscribed.
- Batches go out every 30 ms when something changed.
- A zero or missing field means the value is not available.
- No index `stats` field gives a previous close or a day's open, high or low. The
  documented sources for those are the quotes call and the `candle` channel (`1d`).

### Binary frames

Each binary frame is one protobuf `MdsWsApiBatch` (proto3, package
`protos.zanskarsecurities.marketdata`), with no outer wrapper to unpack first.
Field numbers:

| Message | Fields |
| --- | --- |
| `MdsWsApiBatch` | 1 `timestamp` int64, 2 `update_type` enum, 3 `fast`, 4 `stats`, 5 `orderbook`, 6 `candles` |
| `MdsWsApiFast`, `MdsWsApiStats`, `MdsWsApiCandles` | 1 repeated `instruments`, 2 repeated `indexes` |
| `MdsWsApiOrderbook` | 1 repeated `instruments` |
| `MdsWsApiInstrumentFast` | 1 `ref_id`, 2 `timestamp`, 3 `last_traded_price` |
| `MdsWsApiIndexFast` | 1 `index_symbol` string, 2 `timestamp`, 3 `price` |
| `MdsWsApiInstrumentStats` | 1 `ref_id`, 2 `timestamp`, 3 `reference_price`, 4 `indicative_price`, 5 `last_traded_quantity`, 6 `vwap_price`, 7 `volume_quantity`, 8 `open_interest`, 9 `day_close_price`, 10 `delta`, 11 `gamma`, 12 `theta`, 13 `vega`, 14 `implied_volatility_mid` |
| `MdsWsApiIndexStats` | 1 `index_symbol` string, 2 `timestamp`, 3 `reference_price`, 4 `indicative_price` |
| `MdsWsApiInstrumentOrderbook` | 1 `ref_id`, 2 `timestamp`, 3 repeated `bids`, 4 repeated `asks`, 5 `total_buy_quantity`, 6 `total_sell_quantity` |
| `OrderBookLevel` | 1 `price`, 2 `quantity`, 3 `orders` |
| `MdsWsApiInstrumentCandle` | 1 `ref_id`, 2 `bucket` enum, 3 `bucket_timestamp`, 4 `open_price`, 5 `high_price`, 6 `low_price`, 7 `close_price`, 8 `bucket_volume_quantity` |
| `MdsWsApiIndexCandle` | 1 `index_symbol` string, then 2 to 7 as above, no volume |

Every number is `int64` except the marked strings, enums and messages, and stats
fields 10 to 14, which are 32-bit `float`. `OrderBookLevel` and the interval enum are
in package `protos.zanskarsecurities.common`.

`update_type`: 0 invalid, 1 fast, 2 stats, 3 orderbook, 4 candle.

`bucket` numbers (not in time order; 5 s is 17):

| 1s | 5s | 10s | 1m | 2m | 3m | 5m | 10m | 15m | 30m | 1h | 2h | 4h | 1d | 1w | 1mt | 1y |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 17 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |

`reference_price` and `indicative_price` are sent during the closing auction (CAS).

## Errors

A refused REST call answers `{"error": "<text>", "nubra_error_code": ""}`. The code is
always empty for now and the text may change, so decide on the HTTP status.

| Status | Meaning | Action |
| --- | --- | --- |
| 400 | Bad request, or nothing in it could be served | Fix it; do not retry as is |
| 401 | Session expired | Refresh the session, then retry |
| 440 | Session no longer valid | Log in again |
| 500, 503 | Server problem | Retry with a growing wait |
| 504 | Over the 10 second budget | Ask for less |

WebSocket text replies cover an invalid message, channel, bucket, throttle interval or
depth, an index sent to `orderbook`, unknown instruments or indices, and a reached
subscription limit. "Refreshing" replies mean Nubra is reloading its data (instruments
about 06:50 to 06:55 IST); try again shortly.

| Close code | Meaning | Action |
| --- | --- | --- |
| 4001 | Token missing or invalid | Log in |
| 4002 | Token expired, at connect or later | Log in, read `/userinfo` again, reconnect |
| 4003 | Wrong address for this account | Read `/userinfo` again, reconnect |
| 4004 | Account has no market data | Contact Nubra |
| 4005 | Too many connections for this client | Close another connection |
| 4006 | Token from Nubra's app or website | Use an API login's token |

The number of connections behind 4005 is not published on these pages.

## Rate limits

| Use | Limit |
| --- | --- |
| Historical data over REST | 60 requests a minute |
| Trading, UAT | 100 operations a second, per IP address |
| WebSocket V2, free plan | 50,000 weight per connection |

No separate figure is given for the V2 quotes and option chain calls.

## Other recent changes, outside Market Data V2

- **Order WebSocket:** use `env_info.order_service_ws_url` from `/userinfo`, not
  `user_ws_url`, which is the older route. Connect with `?token=<session_token>`, then
  send `subscribe <session_token> direct_intent notification`.
- **Portfolio WebSocket:** same connection, `subscribe <session_token>
  direct_portfolio NOTIFICATION_DIRECT_PORTFOLIO_UPDATE`.
- **V1 current price:** `exchange` should now always be sent, NSE included, and
  `indicative_close_price` may appear in the answer.
- **MTF:** `deliveryType` accepts `MTF` for eligible NSE stocks. Eligibility comes from
  `refdata/refdata/{date}?exchange=NSE&full_refdata=true` (about 85 to 94 MB).
