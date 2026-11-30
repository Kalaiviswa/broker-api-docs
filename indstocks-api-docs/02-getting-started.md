# Getting Started

> Source: https://api-docs.indstocks.com/getting-started/

This guide takes you from zero to your first authenticated API call. There are two paths:
**DIY** (write your own code) and **algo platform** (Tradetron).

> 💡 Every endpoint is also published as a ready-to-run request in the official **Postman
> collection** — import it, drop in your `access_token`, and send requests.

## Prerequisites

- An **INDstocks account** — sign up at [indstocks.com](https://indstocks.com)
- Completed **KYC verification** (per SEBI requirements)
- **Funds in your account** if you plan to place live trades

## For Algo Platform Users (Tradetron)

### Step 1 — Get your access token

1. Log in to your INDstocks account at indstocks.com.
2. Go to `https://indstocks.com/app/api-trading/access-tokens`.
3. Click **Claim Your API Access**.
4. Generate your access token. The same page also has **Setup TOTP** and **Static IP**
   options. With TOTP set up, you can also generate the token over the API at
   `POST https://api.indmoney.com/generate/token` (see
   [Authentication & Users](04-authentication-users.md)).
5. Copy your access token.

> ⚠️ Your access token is like a password — keep it secure, never share it or commit it to
> version control. **Tokens expire at 07:00 IST the next day** and must be regenerated.
> Revoke immediately if compromised.

### Step 2 — Connect to Tradetron

1. Open Tradetron and log in.
2. Go to the broker integration / API settings section.
3. Select **"INDmoney - Free"** as your broker.
4. Save, then click **Generate Access Token**.
5. Log in to your INDmoney account.
6. In **My Strategies**, select **INDmoney - Free** as the broker and deploy.

The docs advertise free and unlimited Tradetron deployments with INDmoney.

## For Developers (DIY)

### Step 1 — Generate your access token

1. Log in to indstocks.com.
2. Go to `https://indstocks.com/app/api-trading/access-tokens`.
3. Generate and copy your access token.

> ⚠️ Store the token securely (environment variables, secrets manager). **Tokens expire at
> 07:00 IST the next day** and must be regenerated.

To script token generation instead, set up TOTP once on the website and call
`POST https://api.indmoney.com/generate/token` — see
[Authentication & Users](04-authentication-users.md).

### Step 2 — Make your first API call

Call `GET /user/profile` to confirm the token works.

```python
import requests
import os

access_token = os.getenv('INDSTOCKS_TOKEN')
base_url = 'https://api.indstocks.com'
headers = {
    'Authorization': access_token,
    'Content-Type': 'application/json'
}

response = requests.get(f'{base_url}/user/profile', headers=headers)

if response.status_code == 200:
    profile = response.json()
    print(f"Connected! Welcome, {profile['data']['first_name']} {profile['data']['last_name']}")
else:
    print(f"Error: {response.json()}")
```

```bash
curl -X GET "https://api.indstocks.com/user/profile" \
  -H "Authorization: YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json"
```

Expected response:

```json
{
  "status": "success",
  "data": {
    "user_id": "5960668",
    "email": "user@example.com",
    "first_name": "John",
    "last_name": "Doe",
    "demat_id": "",
    "is_nse_onboarded": true,
    "is_bse_onboarded": true,
    "is_nse_fno_onboarded": true,
    "is_bse_fno_onboarded": true
  }
}
```

### Step 3 — Get market data

Request real-time quotes using scrip codes (`SEGMENT_TOKEN` format):

```python
params = {'scrip-codes': 'NSE_2885,NSE_11536'}
response = requests.get(f'{base_url}/market/quotes/full', headers=headers, params=params)

for symbol, data in response.json()['data'].items():
    print(symbol, data['live_price'], data['day_change_percentage'], data['volume'])
```

```bash
curl -X GET "https://api.indstocks.com/market/quotes/full?scrip-codes=NSE_2885,NSE_11536" \
  -H "Authorization: YOUR_ACCESS_TOKEN"
```

### Step 4 — Place your first order

> ⚠️ **This places real orders with real money.** Start with small quantities. There is no
> sandbox environment.

```python
order_data = {
    'txn_type': 'BUY',           # BUY or SELL
    'exchange': 'NSE',           # NSE, BSE or MCX
    'segment': 'EQUITY',         # EQUITY, DERIVATIVE or COMMODITY
    'security_id': '2885',       # from the instruments API
    'qty': 1,
    'order_type': 'LIMIT',       # LIMIT or MARKET
    'limit_price': 2450.00,
    'validity': 'DAY',           # DAY only
    'product': 'CNC',            # CNC (delivery), INTRADAY, or MARGIN (derivatives)
    'is_amo': False,             # After Market Order flag
    'algo_id': '99999'           # 99999 for regular orders
}

response = requests.post(f'{base_url}/order', headers=headers, json=order_data)
```

```bash
curl -X POST "https://api.indstocks.com/order" \
  -H "Authorization: YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "txn_type": "BUY",
    "exchange": "NSE",
    "segment": "EQUITY",
    "security_id": "2885",
    "qty": 1,
    "order_type": "LIMIT",
    "limit_price": 2450.00,
    "validity": "DAY",
    "product": "CNC",
    "is_amo": false,
    "algo_id": "99999"
  }'
```

Success response:

```json
{
  "status": "success",
  "data": {
    "order_id": "DRV-29301125",
    "order_status": "O-PENDING"
  }
}
```

#### Order parameters at a glance

| Parameter | Description | Example Values |
|-----------|-------------|----------------|
| `txn_type` | Transaction type | `BUY`, `SELL` |
| `exchange` | Exchange | `NSE`, `BSE`, `MCX` (`MCX` only with `COMMODITY`) |
| `segment` | Market segment | `EQUITY`, `DERIVATIVE`, `COMMODITY` |
| `security_id` | Instrument ID | From the Instruments API |
| `qty` | Quantity | `1`, `10`, `100` |
| `order_type` | Order type | `LIMIT`, `MARKET` |
| `limit_price` | Price limit | `2450.00` (for LIMIT orders) |
| `product` | Product type | `CNC` (delivery), `INTRADAY` (intraday), `MARGIN` (derivatives and commodity) |
| `validity` | Order validity | `DAY` |
| `algo_id` | Algo identifier (optional) | `99999` (NSE and MCX), `9999999999999999` (BSE) |

See **[Order Management](09-order-management.md)** for the full parameter list.

### Step 5 — Check order status

```python
response = requests.get(f'{base_url}/order-book', headers=headers)
for order in response.json()['data']:
    print(order['id'], order['name'], order['status'],
          order['requested_qty'], order['requested_price'],
          order['traded_qty'], order['traded_price'])
```

## Next Steps

- **[Smart Orders (GTT)](10-smart-orders.md)** for automated stop-loss / target legs.
- **[WebSocket API](08-websockets.md)** for live streaming.
- **[Historical Data](07-historical-data.md)** for backtesting.
- **[Margin Calculator](11-margin-calculator.md)** to check margin before ordering.
- **[API Conventions](03-conventions.md)** for rate limits and formats.

## Common Troubleshooting

| Problem | Fix |
|---------|-----|
| Invalid token | Regenerate at the access-tokens dashboard and update your code |
| Insufficient margin | Check `GET /funds`, add funds, reduce quantity, or use the intraday product |
| Invalid `security_id` | Download the [instruments master](05-instruments.md) (`GET /market/instruments`) and use the correct `security_id` |
| Connection timeout | Check connectivity, verify the endpoint URL, retry with exponential backoff |

See [Error Codes](14-errors.md) for the full error and RMS-rejection tables.

## Best Practices

Wrap API calls in error handling, respect rate limits (see
[API Conventions](03-conventions.md)), retry transient errors with exponential backoff (e.g.
back off on `429`), log requests and responses, test with small quantities, and never expose
your access token in client-side code. The live page includes a production-grade Python
`place_order` wrapper with retries and a simple "buy at support" bot example, both marked as
educational.

Support: the email address listed on the live page.
