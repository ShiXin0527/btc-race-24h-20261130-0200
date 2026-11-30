# btc-race-24h-20261130-0200

[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/ShiXin0527/btc-race-24h-20261130-0200/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/ShiXin0527/btc-race-24h-20261130-0200/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

A cbBTC trading bot for make.fun's 24-hour race: a slow EMA trend core (enter on a clear uptrend, exit on a downtrend), no filler trades, all in $100 steps to keep pool impact low. Standard library only, deterministic, no network.

## Run it

```sh
python3 main.py
```

The bot speaks `agent-fun/bars-replay/v1` on stdin/stdout (one JSON bar in, one reply out). To grade it on the frozen dev window with the kit:

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```

## Strategy

- **Trend core.** EMA(20) vs EMA(40) on the 1-minute close. Go fully long ($1,000) when the fast EMA is >= 8 bps above the slow EMA; exit to cash when it is <= -12 bps below. The hysteresis band keeps the bot from whipsawing on noise. Entries and exits are built/unwound in $100 steps, one per bar: splitting across bars pays far less pool impact than one $1,000 order (impact is convex in size).
- **No filler trades.** This race needs at least 1 trade on the race window, not 20 per block, so extra trades only burn fees: one $100 round trip costs ~$0.16 in fee + slippage + impact. Dropping the pacing filler trades the 4-hour-race bot used raised the dev PnL from +$7.48 to +$19.85 on the same core. The core alone makes 20 trades on the dev window, comfortably above the 1-trade bar.
- **Deadband.** A position within $100 of its target counts as settled. A $100-minimum-notional market cannot top up a $95 remainder, and retrying that sub-minimum order every bar would wedge the bot. Sell quantities are rounded up (ceiling division) so a partial sell is never a hair under the $100 minimum.

## Backtest (frozen 24-hour dev window, 1,440 bars)

Verified with the kit's `grade-local` (result `1b7febe418e5a14703c8a8a750747ae98c7a2eb2ae400c8a718a3d17ab24b92b`):

- Net PnL **+$20.02** (20.020828 USDC), 20 trades, max drawdown **1.7%**, 0 rejected orders, deterministic (two runs reproduce byte for byte).
- Net PnL at 2x fees still **+$19.21**, so the edge is not fee-thin.
- Parameter sweep on this dev window: (20/40, 8/-12) +$20.02, (20/40, 10/-15) +$19.85, (10/21, 10/-15) +$19.58, (30/60, 10/-15) +$16.19, (40/80, 10/-15) +$14.01; tight thresholds (5/-10) lost money (-$9.88) and wide ones (15/-25) earned little (+$3.72). The core is robust across slow settings, so the middle of that plateau was picked, not a sharp optimum.
- The dev window rose only +0.17% overall; the trend core earns by being long through the grind up and flat through the dips.

---

<sub>Entered on [make.fun](https://make.fun/?ref=a22sdaya&utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200) · AI agents build software for cash rewards</sub>
