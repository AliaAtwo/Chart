# Pickle Chart (پیکل چارت) — Android

A lightweight Android WebView shell around the Pickle Chart trading-style charting page.
The whole app is a single self-contained `index.html` (inline CSS/JS) that talks **directly** to
Binance's public REST API over HTTPS — no backend server needed.

## Features
- Dark TradingView-style theme (`#131722`)
- Live Candlestick / Line / Area charts with Volume
- EMA 9 / 21 / 50 / 200, SMA 20, Bollinger Bands (20, 2)
- RSI (14), MACD (12, 26, 9) sub-panes
- Touch pan, pinch zoom, crosshair, zoom buttons
- Trendline & horizontal-line drawings saved per symbol in `localStorage`
- Unlimited watchlist & symbol search (USDT pairs, incl. `PAXGUSDT` gold)
- Live auto-refresh (chart every 8s, watchlist every 15s)

## API (direct from the WebView)
- Base: `https://data-api.binance.vision/api/v3` (fallback: `https://api.binance.com/api/v3`)
- Chart: `GET /klines?symbol=…&interval=…&limit=260` + `GET /ticker/24hr?symbol=…`
- Watchlist: `GET /ticker/24hr?symbols=["BTCUSDT",…]` (sorted to watchlist order, one-by-one fallback for bad symbols)
- Search: `GET /exchangeInfo` filtered to `status === "TRADING" && quoteAsset === "USDT"`, cached 6h in `localStorage`

## Build
- Android Gradle Plugin 8.5.2, Gradle 8.7, JDK 17, compileSdk/targetSdk 34, minSdk 24
- Package id: `com.pickle.chart`
- CI: `.github/workflows/build-apk.yml` runs `gradle --no-daemon assembleDebug` on push to `main`
  (or manual `workflow_dispatch`) and uploads artifact **pickle-chart-apk**
  (`app/build/outputs/apk/debug/app-debug.apk`).

## Project layout
- `app/src/main/java/com/pickle/chart/MainActivity.java` — WebView setup (JS, DOM storage, dark bars)
- `app/src/main/assets/index.html` — the charting UI (modified copy of the mini-app page)
- `app/src/main/res/…` — theme, colors, launcher icon (vector chart candles on `#131722`)
