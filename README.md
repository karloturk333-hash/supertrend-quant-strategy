# Supertrend Quant Strategy

A simple, low-filter **trend-following strategy** for [TradingView](https://www.tradingview.com/) written in PineScript v6. Built from scratch, hardened with proper risk management, and validated out-of-sample across four markets in three asset classes — **every market profitable using identical settings, with zero per-market tuning.**

> ⚠️ **This is a backtesting research project, not financial advice.** Past backtest performance does not predict future results. Trade real money at your own risk.

---

## What it is

A trend-following system on the 4-hour chart. The core signal is **Supertrend** (an ATR-based trailing line): go long when the trend flips up, short when it flips down. Three components were layered on top, each earned through testing:

- **Risk-based position sizing** — risk a fixed 1% of equity per trade, with size calculated from an ATR stop. This is what eliminates margin calls.
- **Regime gate for shorts** — only take shorts when price is below the daily 200-MA, so the system doesn't fight a bull market with doomed counter-trend shorts.
- **Chandelier trailing exit** (22-bar / 5×ATR) — lets winners run while protecting gains, chosen for smoother year-to-year results.

Everything is toggleable so you can test one variable at a time.

---

## Results

Same script, same settings, only the symbol changed. The real out-of-sample test:

| Market | Class | Period | Return | CAGR | Profit Factor | Win Rate | Max DD |
|--------|-------|--------|-------:|-----:|--------------:|---------:|-------:|
| BTC    | Crypto    | 2017–2026 | +171% | 12.1% | 1.49 | 38.0% | −9.9%  |
| ETH    | Crypto    | 2017–2026 | +312% | 17.5% | 1.46 | 35.5% | −10.6% |
| SPY    | Equity    | 2018–2026 | +22%  | 2.4%  | 1.53 | 46.1% | −4.5%  |
| NASDAQ | Equity    | 2023–2026 | +6%   | 2.2%  | 1.38 | 44.6% | −5.2%  |
| Gold*  | Commodity | 2022–2026 | +25%  | 5.3%  | 3.13 | 48.0% | −4.5%  |

\* Gold figures are reported from a manual test (no CSV included).

**The pattern:** the edge's *quality* is universal (every market profitable), but its *magnitude* scales with the asset's volatility. Crypto → big returns, ~10% drawdowns. Stocks and gold → small returns but pristine ~5% drawdowns and high win rates. This is textbook trend-following behavior, and it's why the strategy is designed to be run **diversified across many markets** — when one market chops sideways, another is usually trending.

See the [reports folder](./reports) for the full interactive analysis of each stage.

---

## How to use it (TradingView)

1. Open [TradingView](https://www.tradingview.com/) and go to any chart.
2. Open the **Pine Editor** (bottom of the screen).
3. Copy the contents of [`strategy/Supertrend_Strategy.pine`](./strategy/Supertrend_Strategy.pine) into the editor.
4. Click **Add to chart**.
5. Set the chart to a **4-hour** timeframe and pick a symbol (e.g. `BITSTAMP:BTCUSD`).
6. Open the **Strategy Tester** tab at the bottom to see the backtest.
7. Click the strategy's **settings (gear icon)** to tune the inputs.

### Recommended starting config

| Setting | Value | Why |
|---------|-------|-----|
| Timeframe | 4H | What it was validated on |
| Supertrend ATR | 10 / 3.0 | Core signal |
| EMA trend filter | ON, 200 | Keeps trades with the trend |
| Gate shorts by HTF regime | ON (daily 200-MA) | Avoids fighting bull markets |
| Chandelier trailing exit | ON, 22 / 5.0 | Smoother exits |
| Risk per trade | 1% | Controls drawdown, prevents margin calls |
| Max position size | 25% of equity | Safety cap against over-leverage |

### Exporting your own results

In the Strategy Tester, open **List of Trades** and use **Export** to download a CSV. That's the raw data behind every report in this repo.

---

## Honest caveats

This is a trend system, so it has real, inherent weaknesses you must understand before trading it:

- **Dead periods.** In choppy / sideways markets it goes flat — sometimes for a year or more. It makes money in trends and treads water otherwise.
- **Trails buy-and-hold** on smoothly-trending assets (gold, SPY). Its value there is downside protection, not raw return.
- **Lives on a few big winners.** Win rates of 27–48% mean long losing streaks are normal. You must be able to sit through them.
- **Backtest ≠ live.** Real slippage, fills, and shorting costs (especially on stocks) will reduce results.

---

## Repo contents

```
strategy/   The PineScript v6 strategy (paste into TradingView)
reports/    Interactive HTML reports for each stage of development & validation
README.md   This file
LICENSE     MIT
```

## The journey

This strategy wasn't designed in one shot — it was built iteratively, fixing one problem at a time:

1. Raw Supertrend lost money → established a baseline.
2. Added EMA filter → became profitable but exposed over-leverage (margin calls on 16 of 25 trades).
3. Added risk-based sizing → margin calls went to zero.
4. Added regime gate for shorts → cut dead trades, profit factor 1.37 → 1.62.
5. Tested exits → chose a loosened Chandelier for smoothness.
6. Validated across BTC / ETH / SPY / NASDAQ / Gold → edge held everywhere.

---

## License

MIT — see [LICENSE](./LICENSE).
