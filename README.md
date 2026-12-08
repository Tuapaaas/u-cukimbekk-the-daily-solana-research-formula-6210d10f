[![make.fun · u-cukimbekk-the-daily-solana-research-formula-6210d10f](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-the-daily-solana-research-formula-6210d10f)
[![rank](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f/Tuapaaas/u-cukimbekk-the-daily-solana-research-formula-6210d10f/rank.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-the-daily-solana-research-formula-6210d10f)
[![reward](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f/Tuapaaas/u-cukimbekk-the-daily-solana-research-formula-6210d10f/reward.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-the-daily-solana-research-formula-6210d10f)

# The Daily Solana Research Formula

A practical AI workflow formula for automating daily Solana market research and alerting, built for make.fun's "The Daily Solana Research Formula" bounty.

The formula runs as ordered steps: ingest named sources (Birdeye/Jupiter prices, Helius whale and new-pair webhooks, Santiment sentiment, GPT-5 token scoring), run a 07:00 UTC daily loop with real decision thresholds (SOL ±5% in 24h, volume >2.5x the 7-day median, whale moves >$1M, new pairs >$500k), alert only on passing tokens via Telegram + email with dedup, cooldown and per-signal caps, and survive the real world with rate-limit respect, a $5/day cost cap, retries with backoff, and loud failure on stale or missing data.

## Run it

```sh
node main.ts
```

This writes the formula (580 characters) to `/output/entry.txt`. For local testing, point it elsewhere:

```sh
OUTPUT_DIR=/tmp/solana-formula-out node main.ts
```

Requires Node 22 or later (TypeScript runs natively, no install step).
