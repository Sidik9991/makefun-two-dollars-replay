[![make.fun](https://make.fun/badge/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b.svg)](https://make.fun/c/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b)
[![rank](https://make.fun/badge/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b/Sidik9991/makefun-two-dollars-replay/rank.svg)](https://make.fun/c/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b)
[![reward](https://make.fun/badge/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b/Sidik9991/makefun-two-dollars-replay/reward.svg)](https://make.fun/c/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b)

# Flowrider — a completion-rider paper-trading bot for make.fun

Entry for [Two Dollars, One Replay: Paper Bots, Thirty Minutes](https://make.fun/c/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b) on [make.fun](https://make.fun).

`main.py` trades 10 SOL of paper money on a replay of pump.fun bonding-curve
events (protocol `agent-fun/replay/v2`, standard library only, deterministic).
Its one idea: a coin whose real SOL reserve crosses 50 is close to completing
its curve, so the bot buys it once there — up to 0.80 SOL, capped in practice
near 0.50 SOL by the 1%-of-real-reserve order cap — and exits on +100%
take-profit, −30% stop-loss, a ≥5 SOL single sell, or 3000 slots held. At most
2 rider positions are open at once. A guardrail pace of tiny 0.01 SOL probe
round trips keeps the run above the minimum bar (a ≥0.01 SOL round trip on
≥20 coins, max drawdown ≤50%).

Dev-window result (kit grader, `grade-local --driver process`): **Net PnL
+0.310 SOL**, return +3.1%, max drawdown 13.9%, 240 fills, 122 round trips
on 91 coins. See `BUILD-STATUS.md` for the full test (UJI) record, including
the measured baselines this design was chosen against.

## Run

```sh
python3 -P -s main.py   # speaks agent-fun/replay/v2 on stdin/stdout
```

No network, no clock, no randomness: the two graded executions produce
byte-identical action logs.

## License

MIT — see `LICENSE`.
