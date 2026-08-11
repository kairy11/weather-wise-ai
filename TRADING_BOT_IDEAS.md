# AI Trading Bot — Ideas & Proposal

A working doc for scoping a trading bot / trading assistant project. Written to give
an honest picture of what's realistic, the main approaches people actually use, and
a concrete phased plan we could build toward.

---

## Reality check first

Worth saying up front, because it changes what "success" should mean here:

- **Markets are adversarial and mostly efficient at short horizons.** The obvious
  edges (simple moving-average crossovers, basic RSI signals, etc.) are known to
  everyone and priced in. A backtest that looks great is very often overfit,
  suffering from look-ahead bias, or ignoring transaction costs/slippage.
- **Most public "AI trading bot" success stories are survivorship-biased.** For
  every one you see posted, many quietly lost money and went quiet.
- **A bot that "actually makes money" reliably, net of fees/taxes/slippage, is a
  genuinely hard research problem** — not a weekend build. That doesn't mean it's
  not worth doing; it means the first real milestone should be "does this beat a
  buy-and-hold baseline in rigorous backtests and paper trading," not "let's go
  live with real money."
- The safest version of this project is one where the "AI" augments a
  well-understood, risk-managed strategy — not one where an LLM is making
  unsupervised buy/sell calls with real capital from day one.

None of that means don't build it — it's a genuinely fun, high-learning project.
Just want to calibrate expectations before we sink time in.

---

## Approaches, roughly ranked by realism for a first project

1. **Rule-based / technical strategies** (moving average crossovers, momentum,
   mean reversion, breakout). Simple, transparent, easy to backtest. Low chance
   of a durable edge, but the best starting point to build the *infrastructure*
   (data, backtesting, execution, risk management) correctly.
2. **Statistical / quant strategies** (pairs trading, stat arb, volatility
   targeting). More sophisticated, still fully explainable, no "AI" required —
   good middle step.
3. **LLM-assisted signal generation** — use Claude to summarize news/earnings
   calls/filings/social sentiment into a structured signal (bullish/bearish score
   + confidence + rationale), which feeds into a quant strategy as *one input*
   alongside price/volume features, rather than making the trade decision itself.
   This is where "AI trading assistant" products mostly actually live today.
4. **ML price prediction** (gradient boosted trees, LSTMs, transformers on price
   series). Hardest to do well; extremely easy to fool yourself with backtest
   overfitting. I'd treat this as a later experiment, not the MVP.
5. **Fully autonomous LLM agent trading live** — an LLM directly deciding trades
   with no other guardrails. Fun demo, bad idea for real capital.

**Recommendation:** build the infrastructure around approach 1, add approach 3 as
the "AI" layer once the base pipeline works, treat 4 as a research track.

---

## Suggested architecture

```
                ┌────────────────────┐
                │   Data Layer        │  Market data (price/volume), news/sentiment
                │  (Alpaca/Polygon/   │  feeds, fundamentals
                │   yfinance/ccxt)    │
                └─────────┬───────────┘
                          │
                ┌─────────▼───────────┐
                │  Feature / Signal    │  Technical indicators, quant factors,
                │      Layer           │  + Claude-generated sentiment/news score
                └─────────┬───────────┘
                          │
                ┌─────────▼───────────┐
                │  Strategy Layer      │  Combines signals → position decisions
                └─────────┬───────────┘
                          │
                ┌─────────▼───────────┐
                │  Risk Management     │  Position sizing, stop-loss, max drawdown,
                │                       │  exposure limits, kill switch
                └─────────┬───────────┘
                          │
                ┌─────────▼───────────┐
                │  Execution Layer     │  Paper trading first (Alpaca paper,
                │                       │  Binance testnet), broker API later
                └─────────┬───────────┘
                          │
                ┌─────────▼───────────┐
                │  Monitoring/Alerts   │  Dashboard, logs, Slack/email alerts,
                │                       │  performance tracking vs. benchmark
                └────────────────────┘
```

**Suggested stack:**
- Python: `pandas`, `numpy`, `vectorbt` or `backtrader` for backtesting
- Data/execution: `alpaca-py` (US equities, has free paper trading) or `ccxt`
  (crypto, many exchanges incl. testnets)
- Claude API for news/sentiment summarization and structured signal extraction
- Simple dashboard: Streamlit or a small web app for monitoring performance
- Scheduling: cron / a serverless function, depending where it runs

---

## Phased roadmap

- **Phase 0 — Scope it.** Pick asset class (stocks vs. crypto — crypto is easier
  to start with: 24/7 markets, no PDT rule, good free APIs incl. testnets), and
  write down the actual edge hypothesis we're testing (e.g. "does an LLM-derived
  news sentiment score improve a momentum strategy's Sharpe ratio vs. price-only").
- **Phase 1 — Data + backtest engine.** Pull historical data, get a backtest
  framework running with realistic fees/slippage assumptions, and a baseline
  strategy (e.g. SMA crossover) as a sanity check against buy-and-hold.
- **Phase 2 — Strategy + metrics.** Build the actual strategy, evaluate with
  walk-forward validation (not just one in-sample backtest), track Sharpe ratio,
  max drawdown, win rate, and comparison to a passive benchmark.
- **Phase 3 — Paper trading.** Run the strategy live against a paper account for
  real, ideally for weeks/months, to see how it holds up outside the backtest.
- **Phase 4 — Add the AI layer.** Layer in Claude-based sentiment/news signals as
  an additional feature, A/B against the non-AI version.
- **Phase 5 — Small live capital, with a kill switch.** Only after Phase 3/4 show
  a real, repeatable edge — start with an amount you're fully OK losing, hard
  daily-loss limits, and automatic shutoff conditions.

---

## Things to keep in mind

- **Regulatory/legal:** this is not investment advice; US equities day trading
  has the Pattern Day Trader rule (needs $25k account to day-trade freely on
  margin); crypto exchanges have their own ToS around bots; if this ever scales
  up or takes outside money, that's a different regulatory conversation entirely.
- **Taxes:** every trade is a taxable event (short-term capital gains in the US
  for anything held under a year); wash sale rules apply to securities.
- **Overfitting is the #1 way these projects fail.** Rigorous out-of-sample /
  walk-forward testing, and being suspicious of great-looking backtests, matters
  more than strategy cleverness.

---

## Open questions to lock down before writing code

1. Asset class: crypto (easier to start, 24/7, good testnets) vs. US equities
   (PDT rule, market hours) vs. something else?
2. End goal: fully autonomous live trading, or an "assistant" that surfaces
   signals/research for a human to act on?
3. How hands-on do you want to be — do you want to write strategy logic
   together, or mostly review/direct while I build it?
4. Timeline/effort: weekend project to learn, or something you want to keep
   iterating on for months?
