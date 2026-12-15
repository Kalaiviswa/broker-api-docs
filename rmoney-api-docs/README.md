# RMoney API docs

RMoney runs Symphony XTS. These two files are the live Symphony v2.0 pages that RMoney pointed partners to (fetched 2026-12-15), converted to markdown:

- [01-interactive-api.md](01-interactive-api.md): https://developers.symphonyfintech.in/doc/interactive/
- [02-marketdata-api.md](02-marketdata-api.md): https://developers.symphonyfintech.in/doc/apimarketdata/

## RMoney hosts (from RMoney, 2026-12-15)

| Use | URL |
|---|---|
| Interactive API | `https://xts.rmoneyindia.co.in//interactive` |
| Market Data API | `https://xts.rmoneyindia.co.in//apimarketdata` |
| Binary Market Data API | `https://xts.rmoneyindia.co.in/apibinarymarketdata` |
| HostLookup | `https://xts.rmoneyindia.co.in/hostlookup` |
| Base URL | `https://xts.rmoneyindia.co.in/` |

RMoney's note: "We are not following auth flow as of now. All the partners are working with API key & secret user put and connect." So there is no OAuth redirect (`/interactive/thirdparty`). The user enters the API key and secret, and the client posts them to `POST /interactive/user/session` with `{"appKey", "secretKey", "source": "WebAPI"}`. Market data logs in the same way at `/apibinarymarketdata/auth/login`.

Checked 2026-12-15: `https://xts.rmoneyindia.co.in/hostlookup` answers (HTTP 200); `https://xts.rmoneyindia.co.in:4000/hostlookup` no longer connects; `:3000` still answers.

## Changes against the generic XTS mirror ([xts-api-docs](../xts-api-docs/))

- New **SLBM** section: place, modify, cancel, order book, trade book.
- Margin section is now titled **Margin Calculator**.
- GTT order book is `GET /orders/gttorderbook?clientID=` (the mirror headed it POST).
- Market data: new **Price Divisors** table per exchange segment, **Instrument Property Change event (1105)**, and **Candle Data event (1505)**.
- The OAuth Login Flow text is still on the generic page; RMoney does not use it.
- Example paths use `/interactive` and `/apimarketdata` (the mirror samples used `/1interactive`).
