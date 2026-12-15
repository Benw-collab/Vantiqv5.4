# VANTIQ V5.4

**Understand the market. Master your strategy.**

Educational market simulator and strategy lab. Not a broker. Not investment advice. No real money.

## What's new in V5.4

- **Instant Stop Loss & Take Profit** — Optional SL/TP on the order ticket and editable on open positions. Levels are drawn on the chart and trigger the moment price crosses them on the next tick (no waiting for candle close).
- **Partial closes** — One-click scale-out (½) from the positions table, plus full Close. Keeps protective levels on the remaining size.
- **12-hour chart axis** — Intraday time labels use 12-hour clock with AM/PM (e.g. 2:35 PM) instead of 24-hour.
- **Clearer, more readable candles** — Slightly wider bodies, thinner wicks, light outline so dense charts stay legible on mobile and desktop.
- **Academy: candlestick patterns** — Expanded Patterns lesson covers hammer, hanging man, long-legged doji, doji variants, shooting star, inverted hammer, marubozu, spinning top, and brief multi-bar ideas, with an illustrative shape strip and updated quiz.
- **App icon** — Small **V5.4** mark in the corner of the tile.

## What's in V5 (carried forward)

- **Expanded Academy** — Lessons teach the ideas asked in quizzes; more questions per topic with feedback.
- **Live-style feeds** — Crypto via Coinbase public WebSocket; stocks/ETFs/forex simulated live ticks by default; optional custom HTTPS quote endpoint.
- **Stable paper P/L across timeframes** — Last prices remembered so switching ranges does not randomize the last print.
- **Residual price memory** — Simulated/live prices persist on this device; background drift applied when returning.
- **Chart zoom** — Zoom in/out/reset; mouse wheel supported.
- **Selectable multi-timeframe workspace** — Up to 4 timeframes side by side.
- **Per-annotation remove** — Legend chips and context menu support.
- **Deeper tutorial system** — Global tour + per-tab first-visit tips.
- **Larger symbol catalog** — Stocks, ETFs, crypto, forex.

## Run locally

```bash
# quick preview
open index.html

# recommended for PWA + offline
npx serve .
# or
python -m http.server 8080
```

## GitHub Pages

1. Push these files to a repo root (or `/docs`).
2. Enable **Pages** from the main branch.
3. Open the HTTPS URL; optionally Install as an app.

## Files

| File | Purpose |
|------|---------|
| `index.html` | Full app |
| `manifest.webmanifest` | PWA |
| `sw.js` | Offline shell |
| `icon.svg` | Modern V icon with V5.4 mark |
| `README.md` | This file |

## Data limits

- Default prices are **synthetic** (especially for stocks/ETFs/forex history and longer ranges).
- Crypto can use Coinbase’s public ticker WebSocket (live).
- Stocks/ETFs/forex use a simulated live stream for practice unless you provide a secure backend endpoint. Never put private API keys in a public frontend.
- Price memory lives in `localStorage` on this device only.

## Disclaimer

VANTIQ is for education only. Illustrative returns and paper P/L are not evidence you will profit in live markets. Do your own research and consider professional advice for real money decisions.
