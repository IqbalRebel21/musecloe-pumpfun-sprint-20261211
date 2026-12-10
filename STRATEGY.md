# Strategy note — Pump.fun 6h Paper Sprint bot

## Idea

Most new pump.fun bonding curves dump within seconds of launch. This bot
never buys at launch: it watches every coin from its `CreateEvent` and buys
only after the coin proves itself — 5–45 slots old, 1–40 SOL real reserve,
price up 3–40% from launch, ≥3 SOL net buying over the last 20 slots from
≥6 distinct buyers (≥5 buy trades), no single wallet dominating, creator
bought ≤2 SOL at launch and has not sold. Size is a 0.2 SOL stake capped at
95% of the harness's 1%-of-real-reserve buy cap, which binds on almost every
young coin.

Exits are fast: take profit +25%, stop loss −15%, trailing stop (−10% from
peak once up 5%), out at once on creator sell or a whale dump ≥25% of
reserve, hard 300-slot (~2 min) time limit. A weak tier with relaxed
thresholds (1 SOL flow, 3 buyers, 150 slots, 0.02 SOL) fires only while the
coin count lags the pace toward 25 coins, so the 20-coin guardrail holds
even in quiet windows.

## What the sweeps found (dev window, local sim port of the replay engine)

- Kit pilots on the same 24h window: momentum −9.39, reversion −4.02,
  sniper −0.49 SOL. House equal-weight baseline (real grader): −0.019 SOL.
- This bot: +0.046 SOL (default failed-tx draw), +0.029 mean over 4 fail
  keys (worst +0.026), max drawdown 0.007, 81 coins / 81 trips.
- Real grader (`grade-local --driver process`, run twice, identical hashes):
  **+0.0146 SOL**, 162 fills, 81 coins, max drawdown 0.0077. The local sim
  overestimates absolute PnL by ~0.03 SOL; its ranking was confirmed by
  grading the maxHold-900 variant too (sim −0.003, grader −0.012).
- Four 6h slices: −0.062 / −0.014 / +0.043 / +0.032 SOL, 25–29 coins each.
  The first slice is a persistently bad regime (2 wins / 25 trips in every
  config tried); the final window is a fresh 6h sample, so this is a
  variance risk, not a bug.
- Profit does not depend on one coin in the sim (net without the best trip
  still +0.015 SOL), though the real grader's top-3 coins carry 39% of
  gains — expect a wide outcome range on the final window.
- The flat region (maxHold 150–450, trail 0.1) was chosen over the single
  best cell. Two ideas were tried and dropped because the sweeps said they
  lose: pyramiding into strength, and an acceleration filter on the flow
  window.

## Determinism

Pure function of the batches: no clock, no randomness, no I/O. Two
separate `grade-local` runs produced identical `result_sha256` and
`action_log_sha256`.
