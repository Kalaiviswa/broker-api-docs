# Authentication & Users

> Source: https://api-docs.indstocks.com/Users/

| Request Type | Path | Description |
|--------------|------|-------------|
| `GET` | `/user/profile` | Get the profile information for the logged-in user |
| `GET` | `/funds` | Fetch the user's available and utilized funds |
| `POST` | `/generate/token` | Generate an access token via TOTP (host `api.indmoney.com`) |

Every authenticated request must include the token in the `Authorization` header (raw, no
`Bearer ` prefix):

```
Authorization: YOUR_ACCESS_TOKEN
```

---

## Static IP Settings

Static IP whitelisting is required for **order placement** — placing, modifying, and
cancelling orders via the API. Read-only endpoints (market quotes, historical data, order
book, profile, funds) do **not** require a whitelisted IP.

Static IPs are set on the Access Tokens page
(`https://indstocks.com/app/api-trading/access-tokens`), which has two slots, **Primary** and
**Secondary**.

- Both slots accept IPv4 or IPv6, in any combination.
- A static IP **cannot be updated more than once a calendar week** (regulatory constraint —
  NSE Circular NSE/INVG/67858, May 5 2025, Annexure Section A, Point 6).
- A slot **cannot be cleared back to blank** — it can only be replaced with another valid IP.
  Leaving an old, unused IP in a slot has no effect on compliance, audit standing, or order
  routing.

---

## Getting Your Access Token

There are two ways to get the `access_token`.

### Method 1 — Dashboard Token Generation

All INDstocks users are eligible for free access to the Trading APIs.

1. Log in at [indstocks.com](https://indstocks.com).
2. Go to `https://indstocks.com/app/api-trading/access-tokens` and generate your access token.

### Method 2 — TOTP-Based Token Generation

For server-side / headless integrations: generate a token with a TOTP instead of logging in to
the dashboard each time.

#### One-Time Setup (web only)

1. Log in to indstocks.com and open the **access-tokens** page (the same page used for the
   dashboard token and Static IP).
2. Click **Setup TOTP** and link an authenticator app — scan the QR code (or enter the key
   manually), then submit one code from the app to confirm.
3. Once setup succeeds, the page shows your **Client ID** — the static `x-api-key` value for
   your account, used in place of the `Authorization` header for this endpoint only.

> ⚠️ **Setup constraints**
> - You have **5 minutes** to submit a confirming code once the secret/QR code is shown;
>   otherwise the pending secret is discarded and you start over. Closing the browser mid-setup
>   has the same effect.
> - The secret is shown **exactly once** and is never retrievable. If you lose it, disable TOTP
>   and re-enroll.
> - Setup is **web-only**. There is no API to enable, reset, or read the TOTP secret — only
>   token generation is available over the API.

#### Generate Token

**Endpoint:** `POST https://api.indmoney.com/generate/token`

> ⚠️ **Host change:** token generation now lives at `api.indmoney.com`.
> `api.indstocks.com/generate/token` still works for now and will be retired later.

This endpoint does **not** use the `Authorization` header.

##### Request Headers

| Header | Required | Description |
|--------|----------|-------------|
| `x-api-key` | ✅ | Your Client ID — static identifier shown on the dashboard after TOTP setup. Distinct from `access_token`; not sent as `Authorization`. |
| `Content-Type` | ✅ | `application/json` |

##### Request Body

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `mpin` | string | ✅ | Your INDstocks account MPIN |
| `totp` | string | ✅ | Current 6-digit code from your authenticator app |

```bash
curl --location 'https://api.indmoney.com/generate/token' \
--header 'x-api-key: YOUR_API_KEY' \
--header 'Content-Type: application/json' \
--data '{
    "mpin": "YOUR_MPIN",
    "totp": "123456"
}'
```

##### Response

> ⚠️ The response returns the access token in a field named **`token`**, *not*
> `access_token`. Use its value in the `Authorization` header of every other request, same as
> a dashboard-generated token.

#### Token Lifecycle

- Only **one** TOTP-generated token is live at a time — each successful call invalidates the
  token issued by the previous call. Two valid TOTP tokens cannot be held concurrently.
- The token is **account-level**: it also works for the Global Stocks APIs. Generating a new
  token replaces the old one for **both** Indian and Global stocks.
- Generate **once per session** and reuse it for the day. Don't call `/generate/token` before
  each request — you'll invalidate the token your other processes are using.
- With multiple processes/machines, have **one** generate the token and share it; otherwise
  they keep killing each other's tokens.
- A token is valid **until 07:00 IST the next day**, whatever time it was generated, unless
  replaced by a newer one, revoked from the dashboard, or invalidated by disabling TOTP.
- The currently-live token is shown on the dashboard next to your Client ID, with a revoke
  option. Revocation is immediate — in-flight and subsequent calls fail with
  `TokenException`.

#### TOTP Limits & Lockouts

| Rule | Limit | Notes |
|------|-------|-------|
| Minimum gap between token generations | 1 token per **60 seconds** | Exists to stop looping scripts |
| Wrong TOTP codes before lockout | **5** failed attempts → **15-minute** lockout | Applies to the `totp` field specifically |
| Window for counting failed attempts | Rolling **15 minutes** | Isolated typos hours apart don't accumulate |
| Repeated lockouts | **3** lockouts within 1 hour → **1-hour** lockout | Also emails an alert to the account holder |
| Attempts while already locked out | Rejected, and **do not extend** the lockout | Still back off |

> ⚠️ **A lockout does not kill your existing access token.** It blocks only new token
> generation; an already-issued token keeps working until 07:00 IST the next day. If you
> believe credentials are compromised, revoke the token from the dashboard.

These are launch values and may be tuned — read the error response rather than hard-coding
thresholds, and always back off on failure.

#### Failure Cases

| Scenario | Result | What to do |
|----------|--------|------------|
| Wrong `mpin` | Rejected | Fix the MPIN; don't retry with the same value |
| Wrong or expired `totp` | Rejected, counted toward the 5-attempt lockout | Wait for the next code; don't retry the same code |
| Called again within 60 s of a successful generation | Rejected by the throttle | Cache and reuse the token you already have |
| Locked out (5 wrong codes, or 3 lockouts in an hour) | Rejected for 15 minutes / 1 hour | Back off for the full window; check your server clock |
| Server clock drift | Small drift tolerated; large drift fails every code | Sync via NTP — drift of more than about a minute fails every attempt |
| TOTP disabled from the dashboard | Secret deleted and active token revoked immediately | Re-run setup, then generate a fresh token |
| Using a replaced or revoked token | Calls fail with `TokenException` (403) | Generate a new token; check whether another process is also calling `/generate/token` |

> 💡 **Lost your authenticator device?** The secret cannot be recovered. Log in to the website,
> choose **Disable TOTP**, then run setup again. If you can't log in, use the forgot-password /
> account-unlock flow or contact support for an assisted disable.

See [Error Codes](14-errors.md#token-generation-errors-totp) for the failure table.

---

## Get User Profile

Retrieves the authenticated user's profile. Useful as a lightweight token-validity check.

**Endpoint:** `GET /user/profile`

```bash
curl --location 'https://api.indstocks.com/user/profile' \
--header 'Authorization: YOUR_ACCESS_TOKEN'
```

### Response

```json
{
  "status": "success",
  "data": {
    "user_id": "1234567",
    "email": "john.doe@example.com",
    "first_name": "John",
    "last_name": "Doe",
    "demat_id": "",
    "is_nse_onboarded": true,
    "is_bse_onboarded": true,
    "is_nse_fno_onboarded": true,
    "is_bse_fno_onboarded": true,
    "ucc": "1ABCDE2N7X",
    "is_ddpi_active": true
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `user_id` | string | Unique user identifier |
| `email` | string | Registered email address |
| `first_name` / `last_name` | string | Account holder name |
| `demat_id` | string | Demat account identifier |
| `is_nse_onboarded` / `is_bse_onboarded` | boolean | Whether NSE / BSE equity trading is enabled |
| `is_nse_fno_onboarded` / `is_bse_fno_onboarded` | boolean | Whether NSE / BSE F&O trading is enabled |
| `ucc` | string | Unique Client Code — the exchange-assigned client identifier |
| `is_ddpi_active` | boolean | Whether DDPI is active, allowing delivery sells without a separate CDSL TPIN authorization |

> The profile response has no MCX/commodity onboarding flag.

---

## Get Funds

Retrieves funds utilization and availability for the authenticated user.

**Endpoint:** `GET /funds`

```bash
curl --location 'https://api.indstocks.com/funds' \
--header 'Authorization: YOUR_ACCESS_TOKEN'
```

### Response

```json
{
  "status": "success",
  "data": {
    "sod_balance": 4996.47,
    "pledge_received": 0,
    "pledge_remained": 0,
    "detailed_avl_balance": {
      "option_sell": 2980.40,
      "future": 2980.40,
      "option_buy": 4449.65,
      "comm_option_buy": 2980.40,
      "eq_mis": 2980.40,
      "eq_cnc": 2980.40,
      "eq_mtf": 2980.40
    },
    "withdrawal_balance": 2983.47,
    "funds_added": 0,
    "funds_withdrawn": 0,
    "realized_pnl": -751.92,
    "unrealized_pnl": 62.15,
    "brokerage": 0,
    "eq_charges": 0,
    "fno_charges": 0
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `sod_balance` | number | Start-of-day balance |
| `pledge_received` / `pledge_remained` | number | Pledged collateral values |
| `detailed_avl_balance` | object | Available balance broken down per product/segment |
| `detailed_avl_balance.comm_option_buy` | number | Available balance for commodity option buying |
| `withdrawal_balance` | number | Amount available for withdrawal |
| `funds_added` / `funds_withdrawn` | number | Funds added/withdrawn during the day |
| `realized_pnl` | number | Realized profit / loss |
| `unrealized_pnl` | number | Mark-to-market profit / loss on open positions |
| `brokerage` | number | Brokerage accrued for the day |
| `eq_charges` | number | Equity segment charges accrued for the day |
| `fno_charges` | number | F&O segment charges accrued for the day |

> Only `comm_option_buy`, `brokerage`, `eq_charges` and `fno_charges` are described on the live
> page; the other field descriptions are inferred from their names. There is no separate
> commodity charges field.

The same endpoint is also covered in [Portfolio & Funds](12-portfolio-funds.md).
