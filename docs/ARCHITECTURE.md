# Architecture

How TonSense is put together. Features and screenshots are in the [README](../README.md).

## Overview

```
browser / Telegram Mini App
        │
        ▼
Next.js on Vercel ──▶ route handlers (app/api) ──▶ tonapi.io      staking pool, jetton data
        │                       │               ──▶ api.ston.fi    liquidity pools
        │                       │               ──▶ DeepSeek       analysis and agent replies
        │                       └──────────────▶ Upstash Redis   alerts, health status
        ▼
TON Connect ──▶ user's wallet signs staking and swap transactions
```

The application never holds keys or funds. It prepares a transaction and hands it to the user's wallet through TON Connect.

## Route handlers

| Route | Purpose |
|---|---|
| `/api/ton-price`, `/api/ton-history` | Current price with 24 h change, and price history for the calculators |
| `/api/staking-apy` | Liquid staking APY, read from the staking pool and the jetton master |
| `/api/pools` | Liquidity pools from STON.fi |
| `/api/ai-analysis` | Short verdict for the dashboard and the calculators |
| `/api/agent` | Chat agent |
| `/api/alerts/set`, `/api/alerts/check` | Price and APY alerts |
| `/api/bot`, `/api/bot/setup` | Telegram bot webhook and its registration |
| `/api/health`, `/api/health/notify` | Dependency checks and the status notification |
| `/api/og` | Open Graph image |

The browser calls only these routes. Third-party APIs and their keys stay on the server.

## Transactions

`lib/transactions.ts` builds the messages that the wallet signs:

- **Stake**: a deposit message to the liquid staking pool. The amount is the stake plus 0.1 TON for gas; the payload carries the pool's deposit opcode, a query ID and a referral cell.
- **Swap**: a transfer to the DEX router with the swap payload, plus 0.3 TON for gas.

Amounts are converted with `toNano`, so no floating-point value reaches the chain.

## AI agent

`/api/agent` sends the conversation to DeepSeek with a system prompt rebuilt on every message from live data: TON price, 24 h change, staking APY and, if a wallet is connected, its address and balance. The prompt restricts the agent to TON, DeFi and the application itself. The agent can prefill the swap calculator but cannot send a transaction.

## Alerts

- A user sets an alert on price or APY with a direction (`above` or `below`) and a threshold. Alerts are stored in Redis as a list per chat, under `alerts:<chatId>`.
- A Vercel cron job calls `/api/alerts/check`. The route requires `Authorization: Bearer <CRON_SECRET>`, so it cannot be triggered from outside.
- For each triggered alert the route asks the model for a one-line comment and sends a Telegram message with a button that opens the app. Triggered alerts are removed; the rest are written back.

## Health

`/api/health` checks the price source, the APY source and the model provider in parallel (`Promise.allSettled`), so one failing dependency does not hide the others. Called by cron with the secret, it runs the checks and stores the result in Redis with a TTL. Called without the secret, it returns the last stored result with sensitive fields removed, which makes it usable as a public status endpoint. `/api/health/notify` sends the status to the administrator's chat.

## Telegram

- **Mini App** (`app/tma`, `providers/TmaProvider.tsx`): the same interface inside Telegram.
- **Webhook bot** (`/api/bot`): runs on Vercel together with the app.
- **Standalone bot** (`bot/`): a separate long-polling process with its own Dockerfile and Railway config. It answers `/price`, `/apy`, `/ask`, manages alerts and checks them every 10 minutes. See [`bot/README.md`](../bot/README.md).

## Configuration

| Variable | Purpose |
|---|---|
| `DEEPSEEK_API_KEY` | Model provider |
| `KV_REST_API_URL`, `KV_REST_API_TOKEN` | Upstash Redis |
| `TELEGRAM_BOT_TOKEN`, `ADMIN_TELEGRAM_CHAT_ID` | Bot and status notifications |
| `CRON_SECRET` | Protects the cron-triggered routes |

Cron schedules are declared in `vercel.json`.
