# ChartVF

A tiny Discord chart bot for stocks, futures, and crypto. It renders local PNG charts from market data:
candles, volume, SMA20/50/200, regular/extended sessions where they make sense, and simple line charts.
Nothing else.

<img width="1280" height="478" alt="AAPL_d_1781687477" src="https://github.com/user-attachments/assets/aa7b1a92-bbdf-4c92-b647-bee0e654b45b" />


## Commands

```text
;TICKER [timeframe] [type] [range] [theme] [scale]      stocks
;fut ROOT [timeframe] [type] [range] [theme] [scale]    futures
;crypto COIN [timeframe] [type] [range] [theme] [scale] any coin
```

Options can be in any order after the ticker.

| Command | What it shows |
| --- | --- |
| `;AAPL` | latest 5-minute stock candles |
| `;AAPL d` | daily candles |
| `;AMD 3` | 3-minute intraday candles |
| `;AAPL w` | weekly candles |
| `;AAPL m line` | monthly line chart |
| `;AAPL 1y` | 1-year daily chart |
| `;AAPL w 5y` | 5-year weekly chart |
| `;AAPL dark log` | dark theme, log scale |
| `;AAPL percent` | percent scale |
| `;SPY d vp` | daily chart with volume profile |
| `;HIMS w vp` | weekly chart with volume profile |
| `;BTC d` | Bitcoin daily chart |
| `;ETH 1y percent` | Ethereum 1-year percent chart |
| `;XLM d` | Stellar daily chart |
| `;PEPE 15` | Pepe 15-minute perpetual chart |
| `;crypto LINK` | Chainlink; `;LINK` alone is Interlink Electronics |
| `;LINK-USD`, `;chainlink` | Chainlink too |
| `;BTC 5` | Bitcoin 5-minute perpetual chart |
| `;BTC max` | full available Binance spot Bitcoin chart history with volume |
| `;fut ES` | E-mini S&P futures |
| `;fut ES 15` | 15-minute futures |
| `;fut CL w line` | crude oil weekly line chart |
| `;futures GC 1y` | 1-year gold futures |
| `;help` | command help |

Chat that just happens to start with `;` is ignored: faces like `;)`, `;_;`, `;p`, and `;D`
don't trigger the bot. `;d` or `;D d` still charts Dominion Energy (`D`).

<img width="1280" height="478" alt="ES_i15_1781687948" src="https://github.com/user-attachments/assets/d98b2db3-8256-4c99-82cc-2519e2efda7a" />


## Options

| Option | Values |
| --- | --- |
| Timeframes | stocks: `d`, `w`, `m`, `1`, `2`, `3`, `5`, `15`, `30`, `60`, `4h`; crypto and futures also: `10`, `2h` |
| Chart types | `candle`, `line` |
| Ranges | `1m`, `3m`, `6m`, `ytd`, `1y`, `2y`, `5y`, `max` |
| Themes | `light`, `dark` |
| Scales | `linear`, `log`, `percent` |
| Volume profile | `vp` (also `vpvr`, `vrvp`, `profile`) |

The volume profile covers the visible bars, like TradingView's VRVP: 24 price rows with buying
volume in blue and selling volume in violet, a shaded 70% value area, and a gold POC line. The
POC price is listed under the SMA legend.

Bare stock and crypto commands default to the latest 5-minute chart. U.S. stock
intraday charts use real-time Webull candles (anonymous tick-level stream plus native interval history,
pre/post market included), with TradingView 24-hour candles as fallback. Crypto intraday charts use
OKX perpetual data; crypto daily/weekly/monthly and range charts use Binance spot OHLCV history.
Each falls back to the other. Crypto embeds show rolling 24-hour price changes consistently across
timeframes. Use `;BTC max` for full available Binance spot history with volume.

## Crypto

Every coin with a USDT pair on Binance spot or OKX perpetuals charts. The bot loads those
listings at startup and every 6 hours. It also loads the Nasdaq Trader list of US-listed
symbols, so that a stock or index wins when it shares a coin's ticker: `;LINK` is Interlink
Electronics, `;SUI` is Sun Communities, and `;SPX` is the S&P 500. Use `;crypto LINK`,
`;LINK-USD`, or a coin name such as `;chainlink` or `;litecoin` for the coin. A short built-in
list of major coins (`MAIN_COINS` in `charting.py`) always charts as crypto. This list also
makes `BTC`, `ETH` and `XRP` beat the ETFs that use those tickers. Coin names come from
Coinbase. None of these sources needs an API key.

Binance blocks its futures API from US hosts, so the bot uses Binance spot only.

## Futures

Futures use `;fut`/`;future`/`;futures`; `;f` remains Ford (`F`). All futures charts use Yahoo
continuous contracts, which run 10 minutes behind for CME/CBOT/NYMEX/COMEX. The `2h` and `4h`
candles count from the 6 PM ET session open, like TradingView's. TradingView can't be the source:
as of December 2026 it gives signed-out clients only end-of-day bars for these exchanges.

## Setup

```bash
python -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
printf 'DISCORD_TOKEN=your_discord_bot_token\n' > .env
python main.py
```

Enable **Message Content Intent** for the bot in the Discord Developer Portal.

## Railway

1. Push this repo to GitHub.
2. In Railway, create a new project from the GitHub repo.
3. Add a Railway variable named `DISCORD_TOKEN` with your Discord bot token.
4. Confirm **Message Content Intent** is enabled for the bot in the Discord Developer Portal.
5. Deploy the service.

`.railway/railway.py` holds the service settings: the `python main.py` start command, watch
paths so test- and docs-only pushes don't redeploy, one replica, and 1 vCPU / 512 MB limits.
Railway doesn't read that file during deploys. After a change, preview and apply it from an
activated virtualenv:

```bash
railway config plan
railway config apply
```

This bot is a long-running Discord worker, not an HTTP web service, so it does not need a
`PORT` binding or Railway healthcheck path.

## Checks

```bash
pip install -r requirements.txt -r requirements-dev.txt
for test in test_*.py; do python "$test"; done
pyright
ruff check
pip check
```

Run them from an activated virtualenv so `pyright` picks up its packages.

## Layout

| File | What it does |
| --- | --- |
| `main.py` | Discord bot: commands, replies, embeds |
| `charting.py` | command parsing, timeframes, chart data model, PNG rendering |
| `market_data.py` | picks the provider for each request |
| `webull.py` | real-time stock intraday (REST + MQTT tick stream) |
| `tradingview.py` | the stock intraday fallback |
| `crypto.py` | OKX perpetuals and Binance spot |
| `yahoo.py` | futures, indexes, daily/weekly/monthly |
| `market_http.py` | shared HTTP session, retries, provider errors |
