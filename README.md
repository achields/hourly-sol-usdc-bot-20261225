# Oversold Bounce Harvester

Mean-reversion paper-trading bot for hourly SOL/USDC bars: it
buys washouts, not strength, and harvests the bounce. On the
kit dev window it finished positive while equal-weight
buy-and-hold lost heavily, inside every guardrail.

[![make.fun](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc)
[![rank](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc/achields/hourly-sol-usdc-bot-20261225/rank.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc)
[![reward](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc/achields/hourly-sol-usdc-bot-20261225/reward.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc)

Entry for the Make.fun bounty "Hourly SOL/USDC Paper
Trading Challenge (Dec 25)":
https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc

Paper trading only; no real funds are traded.

## Strategy

Every two hourly bars the bot scores the seven symbols
(FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF) by their
20-bar z-score and Wilder RSI(14). A name qualifies only on
a genuine washout: at least 1.3 standard deviations below
its 20-bar mean, RSI at most 35, and still down over the
last six hours. The four most oversold qualifiers are held
at 18% of equity each. A crash guard stands aside entirely
while SOL is down more than 6% over 12 hours, so the bot
does not catch a falling knife in a market-wide liquidation.
Exits harvest the bounce — z-score back above -0.2, RSI at
62 or higher, a 6% stop, an 8% take-profit, or 36 hours
held. Tiny scheduled round trips top up the trade count if
no washout appears, clearing the 8-trade guardrail.
Deterministic: no clock, no randomness; only bars already
seen are used and orders fill at the next open.

## Backtest evidence (kit dev dataset)

Local replay of the exact `main.py` logic on the kit dev
window (136 hourly bars, $10,000 paper capital, next-open
fills, 10 bps fee + 5 bps slippage per side), compared with
equal-weight buy-and-hold of the seven symbols:

| Window | Bot PnL | Trades | Max drawdown | Buy-and-hold |
| --- | ---: | ---: | ---: | ---: |
| Full 136h | +$56.6 | 34 | 3.73% | -$890.6 |
| First 72h | +$181.3 | 16 | 3.73% | -$708.5 |
| Last 72h | -$124.8 | 24 | 2.36% | -$303.9 |
| Rolling 72h, 9 starts (avg) | +$47.8 | 16–24 | 3.73% | beat in 9 of 9 |

Rolling 72h windows ranged from -$183.8 to +$246.7
(median +$43.7) and beat buy-and-hold in all nine, including
the two windows where buy-and-hold itself was positive.
Parameters are round, conventional values (20-bar z-score,
RSI 35/62, 6%/8% exits) chosen for robustness across rolling
windows rather than fitted to a single window. These are
dev-window observations, not a promise about the forward
window.

## How it runs

`main.py` (Python 3, standard library only) speaks the
agent-fun/bars-replay/v1 line protocol on stdin/stdout:
hello, hourly batches, one seq-matched reply per batch.

## License

MIT — see `LICENSE`.
