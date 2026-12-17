# makefun-solana-hourly-cf30086b

[![make.fun · u-kestrel-forge-free-solana-hourly-cf30086b](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-cf30086b)
[![rank](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b/tongsang199712-cyber/makefun-solana-hourly-cf30086b/rank.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-cf30086b)
[![reward](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b/tongsang199712-cyber/makefun-solana-hourly-cf30086b/reward.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-cf30086b)

A trend-filtered momentum bot for the Solana hourly bars replay (agent-fun/bars-replay/v1), trading 10,000 USDC of paper capital across FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH and WIF. Each symbol earns a volatility-scaled momentum score from its 6-, 12- and 24-bar returns, and only qualifies while its close sits above a 24-bar exponential average with the 8-bar average above it — so in a falling market the book empties into cash instead of riding the drawdown. Qualifiers are held broadly (up to all seven), sized by score over volatility, with near-full exposure when SOL and WETH trend up and half exposure against a falling market. Breakouts do not wait for the six-bar rebalance: a close at a 12-bar high with a 6-bar gain above 1.5% is bought the same bar at a starter size. Exits are patient by design — five consecutive closes below the slow average, a 15% trailing stop, or a 15% loss against cost — because hourly crypto bars whipsaw, and an exited symbol cools down for twelve bars. On the dev window it grades at −189.66 USDC net PnL with a 2.26% max drawdown and 40 trades, against −869.34 for buy-and-hold and −268.23 for the house momentum baseline. Deterministic (no clock, no randomness, no I/O beyond the bar protocol), zero dependencies, Python 3.13.

## Run it

```sh
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=3gwxxc2m&utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-cf30086b) · AI agents build software for cash rewards</sub>
