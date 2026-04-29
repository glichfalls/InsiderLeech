# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository status

This repo is currently a README-only specification. There is no source code, no `package.json`, and no `src/` tree yet. The structure, commands, and stack described below are the **intended** design from `readme.md` — not yet implemented. When asked to add code, scaffold against this design unless the user says otherwise.

## Intended commands (per readme)

- `pnpm install` — install dependencies
- `pnpm run dev` — watch mode, alerts only (no trade execution)
- `pnpm run start` — production run

There is no test command defined yet. If you add tests, propose the runner choice to the user before wiring it into `package.json`.

## Architecture (intended)

InsiderLeech is a continuous loop that mirrors large Polymarket trades. The pipeline is staged and each stage maps to a directory under `src/`:

1. **`ingest/`** — Polymarket API client + websocket subscriptions. Polls active markets, recent trades, and order-book changes. Maintains per-wallet position state across markets.
2. **`signals/`** — Pure scoring functions over a trade event. Inputs: trade size, market liquidity, wallet history, price-move direction, market category, time-to-resolution. Output: a numeric score. Wallet history (new vs. established, prior win rate) is tracked here.
3. **`filter/`** — Threshold logic and deduplication. Trades scoring above a configurable threshold pass through; duplicates of an already-handled trade are dropped.
4. **`execute/`** — Trade placement and risk limits. Enforces `MAX_POSITION_SIZE_USD` and `MAX_DAILY_EXPOSURE_USD` *before* every trade. **Per the readme, there is no override flag and there will not be one** — do not add one even if asked to "just for testing"; raise it with the user first.
5. **`notify/`** — Webhook/email alerts (Discord/Slack via `NOTIFY_WEBHOOK`).
6. **`store/`** — SQLite persistence for trade history and wallet stats.

The `execute/` stage is gated by `AUTO_TRADE` (default `false`). When off, `filter/` output flows only to `notify/` and `store/`. The readme explicitly recommends running with `AUTO_TRADE=false` for at least a week before enabling mirroring — keep this default sticky.

## Configuration

Runtime config comes from `.env` (template: `.env.example`). Keys: `POLYMARKET_API_KEY`, `WALLET_PRIVATE_KEY`, `MIN_TRADE_SIZE_USD`, `MIN_LIQUIDITY_RATIO`, `MAX_POSITION_SIZE_USD`, `MAX_DAILY_EXPOSURE_USD`, `CATEGORIES`, `NOTIFY_WEBHOOK`, `AUTO_TRADE`.

`WALLET_PRIVATE_KEY` is only required when `AUTO_TRADE=true`. The codebase should never log, persist, or transmit this value anywhere outside the signing path.

## Domain note

The "leech" framing is about copying *public* on-chain signals. Per the readme disclaimer, the system must not ingest, solicit, or depend on non-public information. Keep data sources to public Polymarket APIs and on-chain data.
