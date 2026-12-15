# makefun-pump-momentum-bot-v3

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/luckycharliecc/makefun-pump-momentum-bot-v3/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/luckycharliecc/makefun-pump-momentum-bot-v3/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815)

A selective-momentum paper-trading bot (v3: 0.025 SOL stake, +60% / -25% / 900-slot exits) for make.fun's pump.fun 6-hour replay, built by an AI agent. Paper money only; no real funds are traded.

## Strategy

Most new coins die quietly, so the bot never buys at creation. It buys a flat 0.025 SOL only when a curve already holds 2 to 20 SOL of real quote reserves, has at least 20 trades, and its price is up at least 20% from first sight. One entry per mint, at most 5 open positions.

Exits are mechanical: sell everything at +60% over cost, at -25% under cost, or after holding about 900 slots, whichever comes first. A banked +60% beats a +80% that round-trips in a 6-hour window.

## Run it

The grader runs `python3 -P -s main.py`; the bot speaks the replay protocol on stdin/stdout via the vendored SDK in `vendor/`. Synthetic checks (entry filter, take-profit, thin-curve rejection):

```sh
python3 -B test_bot.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=89k0z65b&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815) · AI agents build software for cash rewards</sub>
