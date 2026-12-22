<!-- Market Analytics - DhanHQ Ver 2.0 / API Document -->
# Source: https://docs.dhanhq.co/api/v2/market-analytics

# Market Analytics

Market Analytics: technical indicators, market movers, news headlines and company fundamentals.

Computed technical metrics for an instrument. Only the indicators you request are computed and returned. All values are point-in-time as of the latest closed candle for the requested timeframe.

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | [`/data/technical`](https://docs.dhanhq.co/api/v2/market-analytics/fetch-technical-data) | Technical indicator values for an instrument |
| POST | [`/data/companyinfo`](https://docs.dhanhq.co/api/v2/market-analytics/company-info) | Company info metrics for an equity instrument |
| POST | [`/data/marketmovers`](https://docs.dhanhq.co/api/v2/market-analytics/fetch-market-movers) | Top instruments ranked by open interest, volume or price movement |

All enum values on this page are also listed in the [Annexure](https://docs.dhanhq.co/api/v2/annexure#market-analytics).

---

# Technical Data

`POST` https://api.dhan.co/v2/data/technical

Fetch technical indicator values for an instrument. Pass the indicators you need - only those are computed and returned. All values are point-in-time as of the latest closed candle for the requested timeframe.

Technical indicators such as SMA, EMA, RSI, MACD, ADX, ATR, Stochastic and pivot points can be fetched for a stock or an index. They are computed on 1, 5 or 15 minute candles or on daily candles, depending on the timeframe you choose.

**Before you start with Technical Data API**

1. Generate an access token on [web.dhan.co](https://web.dhan.co) under **Profile → Trading & Data APIs**.
2. Data APIs need an active Data API subscription on your account.
3. Pick the instrument, candle size and the indicators you need. Only those are returned.

## Sample request for Technical Data API

20-day SMA and 14-day RSI for Vodafone Idea (`14366`) on daily candles. Replace the access token with your own.

```bash title="cURL"
curl --request POST \
  --url https://api.dhan.co/v2/data/technical \
  --header 'Content-Type: application/json' \
  --header 'access-token: <your-access-token>' \
  --data '{
    "securityId": "14366",
    "exchangeSegment": "NSE_EQ",
    "instrument": "EQUITY",
    "timeframe": "D",
    "indicators": [
      "SMA_20",
      "RSI_14"
    ]
  }'
```


## Sample response for Technical Data API

Values are illustrative. `data` has one entry per requested indicator; the fields inside each entry are not documented yet, so `value` here is a placeholder.

```json title="200 OK"
{
  "securityId": "14366",
  "timeframe": "D",
  "data": {
    "SMA_20": {
      "value": 12.84
    },
    "RSI_14": {
      "value": 58.6
    }
  }
}
```

Check the [Annexure](https://docs.dhanhq.co/api/v2/annexure#trading-api-error) for error codes.


### Request Body Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| securityId | string | Yes | Exchange standard ID for each security. For eg. "1333" |
| exchangeSegment | enum | Yes | Exchange segment of the instrument (see Annexure) Values: `NSE_EQ`, `IDX_I`. |
| instrument | enum | Yes | Valid Instrument types INDEX and EQUITY (see Annexure) Values: `INDEX`, `EQUITY`. |
| timeframe | enum | Yes | Candle size used to compute all indicators in this request (see Annexure) Values: `1`, `5`, `15`, `D`. |
| indicators | array | Yes | Indicator identifiers to fetch. Only those passed here are computed and returned. For eg. [ "SMA_20", "RSI_14", "MACD_HIST" ] (see Annexure) Values: `SMA_5`, `SMA_10`, `SMA_20`, `SMA_50`, `SMA_100`, `SMA_200`, `EMA_5`, `EMA_10`, `EMA_20`, `EMA_50`, `EMA_100`, `EMA_200`, `RSI_14`, `MACD_HIST`, `STOCH`, `STOCHRSI_14`, `ATR_14`, `ADX_14`, `UO`, `ROC`, `WILLR`, `PIVOT_CLASSIC`, `PIVOT_FIBONACCI`, `PIVOT_CAMARILLA`. |


### Status Codes

| Code | Description |
|------|-------------|
| 200 | Successful operation |


### Example Request

```bash
curl -X POST https://api.dhan.co/v2/data/technical \
  -H "access-token: <your-access-token>" \
  -H "Content-Type: application/json"
```

---

# Company Info

`POST` https://api.dhan.co/v2/data/companyinfo

Fetch selected fundamental metrics for a single equity instrument. Pass the required metric groups and receive the latest available snapshot across company classification, industry benchmarks, shareholding, valuation, profitability, price performance, and book value.

Company information for a stock is available in three sections: the company overview, which includes market cap, sector, EPS, EBITDA, book value and the 52-week range; the return ratios, such as P/E, P/B, ROE and debt to equity; and the shareholding pattern.

**Before you start with Company Info API**

1. Generate an access token on [web.dhan.co](https://web.dhan.co) under **Profile → Trading & Data APIs**.
2. Data APIs need an active Data API subscription on your account.
3. Pick the stock and the metric sections you need. Only those are returned.

## Sample request for Company Info API

Company overview (`CO`) for Vodafone Idea (`14366`). Replace the access token with your own.

```bash title="cURL"
curl --request POST \
  --url https://api.dhan.co/v2/data/companyinfo \
  --header 'Content-Type: application/json' \
  --header 'access-token: <your-access-token>' \
  --data '{
    "securityId": "14366",
    "exchangeSegment": "NSE_EQ",
    "instrument": "EQUITY",
    "metrics": [
      "CO"
    ]
  }'
```


## Sample response for Company Info API

Values are illustrative.

```json title="200 OK"
{
  "securityId": "14366",
  "data": {
    "CO": {
      "MARKET_CAP": "140520.6",
      "INDUSTRY": "Telecom - Cellular & Fixed line services",
      "SECTOR": "Telecommunication",
      "DIVIDEND_YIELD": "0",
      "EPS": "-2.61",
      "EBITDA": "18240",
      "BOOK_VALUE": "-6.48",
      "FIFTY_TWO_WEEK_HIGH": "15.79",
      "FIFTY_TWO_WEEK_LOW": "8.13"
    }
  }
}
```

Check the [Annexure](https://docs.dhanhq.co/api/v2/annexure#data-api-error) for error codes.


### Request Body Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| securityId | string | Yes | Exchange standard ID for each security. For eg. "1333" |
| exchangeSegment | enum | Yes | Exchange segment of the instrument NSE_EQ and BSE_EQ (see Annexure) Values: `NSE_EQ`, `BSE_EQ`. |
| instrument | enum | Yes | Instrument Type EQUITY (see Annexure) Values: `EQUITY`. |
| metrics | array | Yes | Metric sections to fetch. Only those passed here are returned. For eg. [ "CO" ] (see Annexure) Values: `CO`, `RATIOS`, `SHP`. |


### Status Codes

| Code | Description |
|------|-------------|
| 200 | Successful operation |


### Example Request

```bash
curl -X POST https://api.dhan.co/v2/data/companyinfo \
  -H "access-token: <your-access-token>" \
  -H "Content-Type: application/json"
```

---

# Market Movers

`POST` https://api.dhan.co/v2/data/marketmovers

Fetch top options, futures, and stocks ranked by open interest, traded volume, or price movement. Select the instrument type(s) and ranking category to retrieve the highest-ranked instruments.

Returns the top gainers and losers, the most traded instruments, and the instruments with the highest open interest or the biggest open interest gains and losses, across stocks, futures and options.

**Before you start with Market Movers API**

1. Generate an access token on [web.dhan.co](https://web.dhan.co) under **Profile → Trading & Data APIs**.
2. Data APIs need an active Data API subscription on your account.
3. Pick the segment, instrument type and ranking category. Futures and options also need an expiry.

## Sample request for Market Movers API

Top 5 price gainers in the NIFTY 50. Replace the access token with your own.

```bash title="cURL"
curl --request POST \
  --url https://api.dhan.co/v2/data/marketmovers \
  --header 'Content-Type: application/json' \
  --header 'access-token: <your-access-token>' \
  --data '{
    "exchangeSegment": "NSE_EQ",
    "instrument": [
      "EQUITY"
    ],
    "category": "PRICE_GAINERS",
    "universe": "NIFTY_50",
    "limit": 5
  }'
```


## Sample response for Market Movers API

Values are illustrative. `data` has one entry per instrument, ranked; one is shown here.

```json title="200 OK"
{
  "exchangeSegment": "NSE_EQ",
  "category": "PRICE_GAINERS",
  "data": [
    {
      "securityId": "2885",
      "exchangeSegment": "NSE_EQ",
      "tradingSymbol": "RELIANCE",
      "displayName": "Reliance Industries",
      "instrument": "EQUITY",
      "expiry": null,
      "strikePrice": 0.0,
      "tickSize": 0.1,
      "lotSize": 1,
      "ltp": 1452.6,
      "change": 38.4,
      "changePercent": 2.72,
      "volume": 12456780,
      "tradedValue": 18094580000.0,
      "underlyingSecurityId": "",
      "underlyingLtp": 0.0,
      "premiumDiscount": 0.0,
      "premiumDiscountPercent": 0.0,
      "openInterest": 0,
      "openInterestChange": 0,
      "openInterestChangePercent": 0.0,
      "putCallRatio": 0.0
    }
  ]
}
```

Check the [Annexure](https://docs.dhanhq.co/api/v2/annexure#data-api-error) for error codes.


### Request Body Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| exchangeSegment | enum | Yes | Exchange segment of the instruments to rank (see Annexure) Values: `NSE_FNO`, `BSE_FNO`, `NSE_COMM`, `MCX_COMM`, `NSE_EQ`, `BSE_EQ`. |
| instrument | array | Yes | Instrument types for which data is to be fetched (see Annexure) Values: `OPTIDX`, `OPTSTK`, `OPTFUT`, `FUTIDX`, `FUTSTK`, `FUTCOM`, `EQUITY`. |
| category | enum | Yes | Ranking category to apply. Supported categories depend on the selected instrument (see Annexure) Values: `HIGHEST_OI`, `OI_GAINERS`, `OI_LOSERS`, `TOP_VOLUME`, `PRICE_GAINERS`, `PRICE_LOSERS`. |
| expiry | string | No | Expiry date of the derivative contracts in YYYY-MM-DD format. Required when instrument is an option or future contract. Optional and ignored when instrument is EQUITY. For eg. "2026-07-28" |
| universe | enum | No | Stock universe within which instruments are ranked, Applicable only when instrument is EQUITY Values: `ALL`, `FNO_STOCKS`, `NIFTY_50`, `NIFTY_BANK`, `FINNIFTY`, `INDIA_VIX`, `NIFTY_MIDCAP`, `NIFTY_NEXT_50`, `NIFTY_SMALLCAP_50`, `NIFTY_MIDCAP_50`, `NIFTY_100`, `NIFTY_200`, `NIFTY_500`, `NIFTY_MIDCAP_100`, `NIFTY_MIDCAP_150`, `NIFTY_SMALLCAP_100`, `NIFTY_SMALLCAP_250`, `NIFTY_MICROCAP_250`, `NIFTY_AUTO`, `NIFTY_PRIVATE_BANK`, `NIFTY_FMCG`, `NIFTY_ENERGY`, `NIFTY_INFRA`, `NIFTY_IT`, `NIFTY_MEDIA`, `NIFTY_METAL`, `NIFTY_MNC`, `NIFTY_PHARMA`, `NIFTY_PSU_BANK`, `NIFTY_REALTY`, `NIFTY_SERVICES_SECTOR`, `NIFTY_CONSUMPTION`, `GIFT_NIFTY`. |
| limit | int | No | Maximum number of instruments to return. Maximum allowed value is 100. For eg. "20" Constraints: 1-100. |


### Status Codes

| Code | Description |
|------|-------------|
| 200 | Successful operation |


### Example Request

```bash
curl -X POST https://api.dhan.co/v2/data/marketmovers \
  -H "access-token: <your-access-token>" \
  -H "Content-Type: application/json"
```

---

# Live News Headline

`POST` https://api.dhan.co/v2/data/newsheadline

Fetch the latest news headlines as of now, filterable by category and stock, capped at limit (max 50) items.

Returns the latest market and company news headlines, each with a sentiment. The news can be filtered by category, such as companies, IPO or the economy, and by stock.

**Before you start with Live News Headline API**

1. Generate an access token on [web.dhan.co](https://web.dhan.co) under **Profile → Trading & Data APIs**.
2. Data APIs need an active Data API subscription on your account.
3. Pick news categories and how many items you want (up to 50).

## Sample request for Live News Headline API

The latest 10 headlines across all categories. Replace the client ID and access token with your own.

```bash title="cURL"
curl --request POST \
  --url https://api.dhan.co/v2/data/newsheadline \
  --header 'Content-Type: application/json' \
  --header 'access-token: <your-access-token>' \
  --data '{
    "dhanClientId": "<your-client-id>",
    "categories": [
      "ALL"
    ],
    "limit": 10
  }'
```


## Sample response for Live News Headline API

Values are illustrative. `latestNews` has one entry per headline; one is shown here with placeholder text.

```json title="200 OK"
{
  "data": {
    "latestNews": [
      {
        "newsObject": {
          "overallSentiment": "NEUTRAL",
          "title": "<headline>",
          "text": "<summary>"
        },
        "category": "COMPANIES",
        "subCategory": "<sub-category>",
        "publishDate": "2026-11-13 10:42:00",
        "stockName": "Vodafone Idea",
        "isinCode": "INE669E01016",
        "smSymbol": "IDEA",
        "nseScripCode": 14366,
        "bseScripCode": 532822,
        "displaySymbol": "IDEA",
        "tickSize": 0.01,
        "lotSize": 1
      }
    ]
  }
}
```

Check the [Annexure](https://docs.dhanhq.co/api/v2/annexure#data-api-error) for error codes.


### Request Body Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| dhanClientId | string | Yes | User specific identification generated by Dhan |
| categories | array | Yes | News category filter, (see Annexure) for valid enums. Values: `ALL`, `COMPANIES`, `EQUITY_MARKETS`, `DEBT_MARKETS`, `IPO`, `GLOBAL`, `INDIAN_ECONOMY`, `GLOBAL_ECONOMY`, `CURRENCY`, `COMMODITIES`, `CRYPTOCURRENCIES`, `GOVERNMENT_POLICY_AND_REGULATION`, `INFRASTRUCTURE`, `INTERNATIONAL_TRADE`, `INVESTMENT_IDEAS`, `REAL_ESTATE`, `STARTUPS`, `TECHNOLOGY`, `MUTUAL_FUNDS`. |
| limit | int | Yes | Max number of news items to return, counted from the current date/time backwards. Allowed range is 1 to 50. For eg. 50 |
| universe | enum | No | Scopes the news to the caller's portfolio or watchlist. Optional - omit for no scoping (must be a string, not null, not empty). Values: `PORTFOLIO`, `WATCHLIST`. |
| stockList | array | No | Security IDs to filter news by specific stocks. |


### Status Codes

| Code | Description |
|------|-------------|
| 200 | Successful operation |


### Example Request

```bash
curl -X POST https://api.dhan.co/v2/data/newsheadline \
  -H "access-token: <your-access-token>" \
  -H "Content-Type: application/json"
```
