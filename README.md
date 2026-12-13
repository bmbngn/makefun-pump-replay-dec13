# Established-coin dip buyer: +0.63 SOL dev-window net PnL, 42 mints round-tripped, 2.2% max drawdown

[![make.fun · u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)
[![make.fun rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/bmbngn/makefun-pump-replay-dec13/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)
[![make.fun reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/bmbngn/makefun-pump-replay-dec13/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)

A paper-trading bot for the pump.fun 6-hour replay (`agent-fun/replay/v2`):
10 SOL of paper capital, at most 5 open positions, each reply's buys capped
at 1% of a curve's real SOL reserve, 2-slot order latency, and a minimum
bar of at least 20 distinct mints round-tripped at 0.01 SOL or more with
maximum drawdown at most 50%. Only net PnL above zero after all fees can
take a paid place, so the bot is built to lose slowly in a typical window
and keep the occasional large bounce.

## Why it buys dips instead of pumps

On the kit's frozen dev window (128,058 events, 1,222 mints, ~403k slots),
the exciting signals point the wrong way: recent momentum, SOL inflow and
one-sided buy flow all precede negative forward returns on bonding curves,
because late buyers are the exit liquidity. A momentum-chasing control lost
money in every 6-hour slice tested. The least-bad long trade is a coin that
already attracted real money and then capitulated:

- age at least 2,000 slots (~13 minutes), real reserve at least 3 SOL,
  at least 25 trades;
- price 30-70% below its all-time peak -- capitulation, not a corpse;
- creator not dumping (creator sells at most 35% of creator buys, and no
  creator sell in the last 250 slots);
- no holder above 45% of the bought supply;
- price stabilising, at least 3% above its 300-slot low.

Those setups are rare (about 17 main entries in the whole dev window), so a
separate guardrail sleeve of tiny 0.016 SOL dip buys on younger curves
paces toward 25 distinct round-tripped mints over ~45,000 slots, relaxing
its filters in two steps if it falls behind pace. Without it, a 6-hour
final would see only ~2-3 distinct mints and fail the minimum bar no
matter how good the main trades were.

## Sizing, exits, and measured numbers

Position size targets 5% of a curve's real reserve (capped at 1.1 SOL),
built in tranches of at most 0.18 SOL and at most 0.9% of real reserve per
reply -- the harness cap is 1%, and the headroom keeps a decision legal
when it lands 2 slots later. Tranches are added at most every 15 slots
while the dip persists and price stays within 8% of the average entry. A
mint is bought at most once per run: re-entering exited mints repeatedly
was the fastest way to give back the tail in backtests. Exits are +22%
take profit on liquidation value versus fee-inclusive cost, a -9% stop, a
9-point trailing giveback once +16% has printed, a 1,200-slot time stop,
and an immediate exit if the creator starts dumping. At most 4 main
positions are held so the sleeve always has room inside the 5-position
cap, and 0.3 SOL of cash stays free.

Measured with a local fill simulator over the dev dataset (95+30 bps fees
each way, 105k-lamport tx fees, 2-slot latency, 1% order cap, flatten at
the end), driving the shipped `main.py` through the wire protocol:

- Full dev window: **+0.634 SOL** net on 10 SOL paper capital, **42**
  distinct mints round-tripped, **2.2%** maximum drawdown, 142 fills,
  1 rejected order.
- Non-overlapping 6-hour slices: -0.028 / -0.042 / -0.018 / -0.025 /
  -0.013 / +0.095 / -0.042 SOL, 24-27 counted mints and at most 0.9%
  drawdown per slice. Median slice slightly negative, tail positive --
  parameters sit in the middle of a broadly-behaved region, not at the
  dev-score maximum, because the final window's coins are new.

## Running it

No dependencies beyond Python 3.13's standard library; no network, files,
clock or randomness, so two executions on the same stream produce
byte-identical replies as the harness requires.

```sh
python3 -P -s main.py   # agent-fun/replay/v2: hello/batch JSON lines in, one reply per batch out
```

## Design notes

One file, `main.py`, including a hand-written protocol shim. Per-mint state
(peak price, creator flows, holder balances, short price history) is folded
from the event stream; candidate ties break on mint address. Sell slippage
is wide open so exits cannot fail on slippage; buy slippage is 25%.

## License

MIT. See [LICENSE](LICENSE).
