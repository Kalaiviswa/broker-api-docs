# FAQ

> Source: https://api-docs.indstocks.com/faq/

Condensed from the official FAQ. Where the FAQ and the endpoint pages disagree, the endpoint
pages win — see the **Caveats** section at the bottom.

## General

**Who can use INDstocks APIs?** Individual traders and investors with completed KYC, algo
traders, fintech developers, algo-platform users (e.g. Tradetron), institutional and quant
traders. The API is free to access with no subscription fees — you pay **₹10 flat brokerage
per order**.

**What API categories exist?** User Management & Authentication, Market Data, Order
Management, Smart Orders (GTT), Portfolio & Risk, WebSocket Streaming, and Utility APIs (option
chain with Greeks and IV).

**Can I integrate with an existing platform?** Yes — either connect via an algo platform such
as Tradetron using an access token, or build directly against the REST API.

**Is there a minimum investment?** No minimum to access the APIs (you can generate a token with
zero balance); you only need enough funds/margin for the trades you place.

## Getting Started

**Prerequisites:** an INDstocks account, completed KYC, funds for live trading, and basic
programming knowledge. No additional approvals or subscriptions needed.

**Is there a sandbox?** **No.** All API calls run in the live environment — start with small
quantities.

## Authentication & Security

**How long is a token valid?** Until **07:00 IST the day after it was generated**, whatever
time it was generated. Only one TOTP-generated token is live at a time.

**Can I generate a token from a script?** Yes — set up TOTP once on the website, then call
`POST /generate/token` with your Client ID, MPIN, and current TOTP code. Generate once per
session (1 per 60 seconds hard limit; a new token invalidates the previous one). Setup, reset
and disable are web-only. See [Authentication & Users](04-authentication-users.md).

**I'm locked out of TOTP generation.** Five wrong codes within 15 minutes → 15-minute lockout;
three lockouts within an hour → 1-hour lockout plus an email alert. Retrying during a lockout
fails but does not extend it. Check server clock sync via NTP — the most common cause. Your
existing access token keeps working until 07:00 IST the next day.

**I lost my authenticator phone.** The secret is shown once and can't be re-displayed. Log in
to the website, choose **Disable TOTP** (deletes the secret and revokes the active token), run
**Setup TOTP** again, then generate a new token. If you can't log in, use forgot-password /
account-unlock or contact support.

**My token is compromised.** Revoke it from the dashboard, generate a new one, update your
application, review account activity, and contact support if anything looks suspicious.

**Static IP:** whitelisting is required for order placement, modification and cancellation
(NSE Circular NSE/INVG/67858, May 5 2025, Section A); read-only endpoints are not affected. Two
slots (Primary, Secondary — identical for whitelisting; Secondary is for backup/failover), each
IPv4 or IPv6. A static IP can be changed at most **once a calendar week**; a slot cannot be
cleared to blank; leaving a decommissioned IP in a slot is harmless. See
[Authentication & Users](04-authentication-users.md#static-ip-settings).

## Pricing

API access is free — no subscription, usage, or hidden charges. Brokerage is **₹10 per order**
regardless of size. Rate limits vary by category; see
[API Conventions](03-conventions.md#rate-limits). Contact support for higher institutional
limits. No minimum deposit to open an account.

## Trading & Orders

**Why is my order rejected?** Insufficient margin, price outside circuit limits or off
tick-size, quantity not a lot-size multiple (for F&O **and MCX commodity**, quantity is in
units and must be a lot multiple), market closed, or instrument blocked by RMS. See
[Error Codes](14-errors.md#order-specific-errors-rms).

**Can I place orders outside market hours?** The FAQ says yes — orders are queued for execution
when the market opens.

**How do I modify or cancel?** `POST /order/modify` with `order_id`, `qty`, `limit_price`;
`POST /order/cancel` with `order_id`. (The FAQ examples omit `segment`, which the endpoint
pages mark as required.)

## Market Data

**How much history is available?** The FAQ claims 10+ years for all instruments, across
1-minute, 5-minute, 15-minute, 1-hour, and daily candles. (The Historical Data page caps each
call by interval and does not state history depth.)

**REST vs WebSocket?** REST for occasional on-demand snapshots; WebSocket for continuous
low-latency streaming.

## WebSockets

**Why does my connection drop?** The FAQ lists: missing heartbeats ("send ping messages every
30 seconds"), network issues (implement auto-reconnect), exceeding 3,000 instruments per
connection, or invalid authentication.

**I'm not receiving updates.** Confirm the connection opened, authentication succeeded, the
subscribe message is correct, symbol format is correct, listeners are attached, and heartbeats
are being sent.

## Smart Orders (GTT)

**What are they?** Conditional orders that execute when their conditions are met — single
trigger, OCO (stop-loss and target together), and multi-leg strategies.

**How long do they last?** Up to **365 days**, or until the trigger fires, you cancel, or the
instrument expires (derivatives).

## Performance & Reliability

The FAQ describes redundant multi-AZ infrastructure, monitoring, automatic failover and
maintenance during non-trading hours, but gives no uptime or latency numbers (it advertises
"sub-100ms latency for order execution"; the API Overview says "sub-20ms"). It points to a
status page at status.indstocks.com.

## SDKs & Integration

Official Python, JavaScript/Node.js, and Java SDKs are **in progress** — not yet published.
Until then use the REST API directly; every endpoint page has cURL, Python and JavaScript
examples (Java and C# "coming soon").

## Versioning

Semantic versioning; current stable version is **v1**. 12-month deprecation notice before
breaking changes, backwards compatibility guaranteed for 2 years. Include an `API-Version: v1`
header in requests.

## Support

- Support email (decoded from the live page): **instockssupport@indmoney.com** — the same
  obfuscated address is used for support, bug reports, lockout help and security reports on the
  current site
- Docs: https://api-docs.indstocks.com
- Status page: status.indstocks.com
- Developer community: coming soon

---

## Caveats

The FAQ is written loosely and contradicts the endpoint reference in several places. Trust the
endpoint pages:

| FAQ claim | Reality per the endpoint docs |
|-----------|-------------------------------|
| "Order types supported: MARKET, LIMIT, STOP_LOSS, STOP_LOSS_MARKET, GTT" | `/order` accepts only `LIMIT` and `MARKET`, and MARKET is converted to LIMIT. Stop-loss is available only through [Smart Orders](10-smart-orders.md) (`TRIGGER` / SL legs). |
| "Send ping messages every 30 seconds" | The WebSocket page documents only *server*-sent heartbeats and specifies no client ping interval. |
| Symbol format `'NSE:RELIANCE'`; quotes called with `params={'symbols': 'NSE:RELIANCE,...'}` | WebSocket instruments are `SEGMENT:TOKEN` with a **numeric** token (`NSE:2885`). REST quotes take `scrip-codes=NSE_2885` (underscore, numeric). |
| WebSocket URL `wss://api.indstocks.com/ws` with `{"action": "subscribe", "symbols": [...]}` | Price feed is `wss://ws-prices.indstocks.com/api/v1/ws/prices` with `action`/`mode`/`instruments` ([08](08-websockets.md)). |
| Modify/cancel examples without `segment` | `segment` is mandatory on `/order/modify` and `/order/cancel`. |
| "Orders placed outside market hours are queued" | For equity/F&O this depends on `is_amo`; for MCX, INDstocks queues the order as `O-PENDING` automatically ([Glossary](16-glossary.md#orders-placed-while-mcx-is-shut)). |
| "Multi-exchange support (NSE, BSE)", "Portfolio change notifications" over WebSocket | MCX is now also supported for orders/quotes; no portfolio-change WebSocket stream is documented. |
| "Real-time P&L calculations" | Holdings and positions return no live price or unrealized P&L ([12](12-portfolio-funds.md)). |
