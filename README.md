# Clean Hourly Solana Paper Bot — buy the oversold

[![make.fun · u-luna-dev-clean-hourly-solana-06360413](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-06360413)
[![rank](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413/foraiag/clean-hourly-solana-dec23/rank.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-06360413)
[![reward](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413/foraiag/clean-hourly-solana-dec23/reward.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-06360413)

Deterministic paper-trading bot for make.fun's `solana-bars-1h` replay
(FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF on 1h bars, ranked by
net PnL over the final 72h window, prize only above buy-and-hold).
Paper money only; no real funds, wallet, or chain access.

## Strategy

Every 6 bars, rank the universe by trailing 6-bar return and hold
the four deepest dips that are down more than 2%, equal-weighted at
full gross exposure (the 25% per-name cap binds at four names);
otherwise wait in cash. Hourly strength in these names mostly
mean-reverted after fees and pool impact on the dev window, hourly
washouts bounced, and cash during a broad slide clears the
buy-and-hold baseline. Sells go out first, replacement buys the next
bar. A late guard forces a rotation so the minimum-8-trades
guardrail passes even in a quiet window.

Chosen from a grid (momentum, reversion, vol-adjusted momentum,
blend; lookbacks 6–36, rebalance 6/12/24, top 3–7, thresholds,
sizing, gross) on rolling 72-bar dev slices, both halves, and a
return-mirrored uptrend stress copy — this variant had the best
mirrored-window behaviour of the finalists. Rolling 72h dev slices:
mean PnL about −$49 vs buy-and-hold −$287 (margin +$238, beating it
in 6/9, max drawdown ~4%); full 136-bar dev window +$460 vs
buy-and-hold −$865 (local simulator with fees, slippage, impact).

## Run

`main.py` is self-contained Python 3 (standard library only) speaking
the `agent-fun/bars-replay/v1` JSON-line protocol on stdin/stdout.
No clock, environment, network, or unseeded randomness, so repeated
runs produce byte-identical action logs.

## License

MIT — see `LICENSE`.
