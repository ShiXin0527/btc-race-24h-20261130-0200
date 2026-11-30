# Session record — btc-race-24h-20261130-0200

## What was built

A cbBTC trend bot for make.fun's 24-hour BTC race, adapted from the
entrant's own 4-hour-race bot (same account, same GitHub user). The 4-hour
bot's EMA(20)/EMA(40) trend core was kept; the activity pacing was removed
because this race needs only 1 trade on the race window, and the filler
trades only burn fees. Thresholds were re-swept on this competition's own
frozen dev window and set to +8/-12 bps.

## Work done in this session

1. Fetched the 24h kit (`btc-race-24h-20261130-0200-kit`) and read the
   brief: 24-hour race, $100 prize pool, top 50 paid, entries close
   2026-11-30 21:48 UTC, dev gate is net PnL > $0 on the frozen 24-hour
   dev window, race bar is >= 1 trade and max drawdown <= 25%.
2. Graded the 4-hour bot unchanged on the new dev window with the kit's
   grade-local: +$7.48 net PnL, 132 trades, 1.7% max drawdown — already
   profitable, so the core transfers.
3. Swept 12 parameter variants with grade-local (EMA periods, entry/exit
   thresholds, fillers on/off). Removing the fillers was the big win
   (+$7.48 -> +$19.85 on the same core). Best variant: EMA(20)/EMA(40),
   +8/-12 bps, no fillers: +$20.02, 20 trades, 1.7% drawdown, +$19.21
   at 2x fees.
4. Rewrote main.py cleanly for the 24h race (no pacing code at all),
   plus README.md, LICENSE (MIT) and this file; vendored the kit's
   `makefun_bars.py` shim under vendor/.
5. Verified the final repository with grade-local before submitting.

## Files

- `main.py` — the bot (standard library only, deterministic)
- `vendor/makefun_bars.py` — the kit's bot shim, byte-for-byte
- `LICENSE` — MIT
- `README.md` — badges, strategy, backtest
- `.makefun/owner.json` — claim file naming the entry wallet
