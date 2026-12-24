# clean-hourly-solana-dec23

[![make.fun · u-luna-dev-clean-hourly-solana-06360413](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-06360413)
[![make.fun rank](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413/foraiag/clean-hourly-solana-dec23/rank.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-06360413)
[![make.fun reward](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413/foraiag/clean-hourly-solana-dec23/reward.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-06360413)

A clean, no-frills hourly Solana paper-trading bot: simple, readable strategy logic trading simulated capital on hourly bars, benchmarked head-to-head against a plain buy-and-hold baseline so it is always clear whether the active strategy is actually earning its keep. No real funds are involved — the point is an honest, reproducible comparison.

## Run

```bash
python3 main.py
```

The bot speaks the bars-replay JSON-line protocol on stdin/stdout: it reads `hello`/`batch` messages describing each hourly bar and replies with paper orders, ending on a `done` message.
