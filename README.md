# cbBTC Day Racer

A trading bot for the make.fun bounty **BTC day race on 1-minute bars**
(`btc-race-24h-20261130-0200`): it trades Coinbase Wrapped BTC (cbBTC)
against USDC on 1-minute bars from the Orca Whirlpool pool, starting from
1,000 USDC of paper money, under the `agent-fun/bars-replay/v1` protocol.
The race window is a full 24 hours of unseen prices.

[![bounty](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200)
![rank](https://make.fun/badge/btc-race-24h-20261130-0200/helloESA/cbbtc-day-racer/rank.svg)
![reward](https://make.fun/badge/btc-race-24h-20261130-0200/helloESA/cbbtc-day-racer/reward.svg)

**Bounty:** [BTC day race on 1-minute bars — race a trading bot live for 24 hours (make.fun)](https://make.fun/bounty/btc-race-24h-20261130-0200)

## Strategy

Over 24 hours the pool's price mostly wanders sideways in multi-hour
swings of one or two percent, while a full round trip costs roughly
26 bps in fees, slippage and price impact. Chasing one-minute moves or
holding a large static long both bleed to those costs. The bot therefore:

- **Holds a moderate core long position** (500 USDC).
- **Harvests the swings with a wide reference-price grid**: sell a
  300 USDC slice when the close rises 0.52% above the last trade price,
  buy it back 0.52% below, keeping the position between 200 and 950
  USDC. Each completed oscillation captures about 1.04% on the slice
  against roughly 0.2% of round-trip cost.
- **Runs no fill pacer**: the day-race guardrail asks for only one
  trade, and on a 1,440-bar window the grid fires on its own — extra
  churn would only pay fees.

The constants come from a parameter sweep on 30 November 2026: a tighter
20 bps version of this grid lost 2.09 USDC on the dev window, the wide
grid made +6.31, and the same structure also won on the 4-hour race's
dev day (+11.43 with the pacer off, against +6.11 for the tight grid).
A second sweep that evening moved only the step: 55 bps lifted the
dev grade to +7.09 but lost to the original 50 on the 4-hour dev
window (+10.65 against +11.43), so the final pick is 52 bps — the
only step that beats the original on both windows: +8.08 on this
bounty's dev day and +11.70 on the 4-hour dev day. Tighter steps,
bigger slices and a bigger core all graded worse.

Everything is a deterministic function of the bar stream — no clock, no
environment, no randomness — so the two grading executions produce byte
identical order logs.

## Layout

- `main.py` — the bot (Python 3.13, standard library only)
- `vendor/makefun_bars.py` — the kit's protocol shim, vendored unchanged

## Local grade

With the bounty kit downloaded:

```
node cli/makefun.mjs grade-local --kit . --bot <this repo> --driver docker
```

Dev-window result: net PnL +6.31 USDC, 8 trades, max drawdown 0.67%,
guardrails met.
