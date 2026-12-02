# Creamer order-flow bot

Telegram alerts built from Chris Creamer's Robbins World Cup strategy (IQCapital interview):
environment -> location -> confirmation -> entry, with his discipline rules.

**What it does every trading day (GitHub Actions, `.github/workflows/creamer-scanner.yml`):**

- 9:30 ET - MARKET OPEN message: the plan for each market (trend, value area, the 0.705-0.886 pocket, gamma)
- 9:35-11:00 ET - scans micro futures (MNQ, MES, MYM, M2K, MGC, MCL), index ETFs, mega caps and
  Yahoo's most active / gainers / losers every 5 minutes
- A BUY or SELL alert only when all 11 criteria pass an independent re-check. Each alert is a
  technical-analysis chart followed by the thesis: why it is a buy, the evidence, entry, stop, target, R
- 11:05 ET - SESSION WRAP. Weekends and NYSE holidays are skipped.

`package.b85` is the full Python bot (`creamer_orderflow/`, 151 tests) packed as xz + base85; the
workflow unpacks it before running. Repository secrets: `CREAMER_BOT_TOKEN`, `TELEGRAM_CHAT_ID`
(required), `FRED_API_KEY`, `EIA_API_KEY`, `SEC_USER_AGENT` (optional).

Test delivery any time: Actions -> "Creamer scanner (NY open)" -> Run workflow -> `telegram-test`.

Education only - not financial advice.
