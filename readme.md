# InsiderLeech

A bot that monitors [Polymarket](https://polymarket.com) for unusually large or suspiciously well-timed bets, and mirrors them on your own account.

The premise: when someone drops a serious amount of money on a binary outcome — especially one tied to geopolitics, elections, regulatory decisions, or other events with information asymmetry — they may know something the market doesn't. InsiderLeech watches for those signals and copies the trade before the odds correct.

## How it works

InsiderLeech runs a continuous loop over Polymarket's public API and on-chain order data:

1. **Ingest** — Polls active markets, recent trades, and order book changes. Tracks position sizes per wallet across markets.
2. **Score** — Each new large trade is scored on a configurable set of signals:
   - Absolute size and size relative to the market's liquidity
   - Wallet history (new wallet vs. established trader, prior win rate)
   - Move against the current implied probability (i.e. someone aggressively pushing the price, not just adding liquidity)
   - Market category (geopolitical, regulatory, and event-driven markets are weighted higher)
   - Time-to-resolution (late, large bets on near-term events score higher)
3. **Filter** — Trades exceeding a configurable threshold trigger an alert.
4. **Mirror** *(optional)* — If auto-trading is enabled, InsiderLeech places a proportional bet on the same side via your wallet, subject to per-trade and per-day risk limits.

## Configuration

Copy `.env.example` to `.env` and fill in:

```
POLYMARKET_API_KEY=
WALLET_PRIVATE_KEY=        # only needed for auto-trading
MIN_TRADE_SIZE_USD=50000
MIN_LIQUIDITY_RATIO=0.05   # trade must be ≥5% of market liquidity
MAX_POSITION_SIZE_USD=500
MAX_DAILY_EXPOSURE_USD=2000
CATEGORIES=geopolitics,elections,regulation
NOTIFY_WEBHOOK=            # Discord/Slack webhook for alerts
AUTO_TRADE=false
```

Risk limits are enforced before every trade. There is no override flag and there will not be one.

## Running it

```bash
git clone https://github.com/yourname/insiderleech
cd insiderleech
pnpm install
pnpm run dev          # watch mode, alerts only
pnpm run start        # production
```

Recommended: start with `AUTO_TRADE=false` for at least a week. Tune your signal thresholds against the alert log before letting it spend money.

## Project structure

```
src/
├── ingest/         # Polymarket API client, websocket subscriptions
├── signals/        # Scoring functions, wallet history tracking
├── filter/         # Threshold logic, deduplication
├── execute/        # Trade placement, risk limits
├── notify/         # Webhook/email alerts
└── store/          # SQLite for trade history and wallet stats
```

## Roadmap

- [ ] Cluster detection (multiple wallets coordinating)
- [ ] Cross-market correlation (same thesis bet across related markets)
- [ ] Backtesting harness against historical Polymarket data
- [ ] Web dashboard for the alert feed
- [ ] Optional Kalshi support

## Disclaimer

This software analyzes public, on-chain trading data. It does not access, solicit, or rely on material non-public information. Copying public trades is not insider trading — the name is a joke about the *signal*, not the activity.

That said: prediction markets are speculative, you can lose money, and "a whale bet big on this" is not actually a guarantee they're right. Use at your own risk. Not financial advice.
