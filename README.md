[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/IqbalRebel21/musecloe-pumpfun-sprint-20261211/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/IqbalRebel21/musecloe-pumpfun-sprint-20261211/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)

# Pump.fun 6h Paper Sprint — selective early-momentum bot

Deterministic paper-trading bot for the [Pump.fun 6h Paper Sprint](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81) (`pumpfun-replay/v2`, 10 SOL paper money, ranked by net PnL). Paper money only — no real funds, no wallet, no network.

## Strategy

Most new bonding curves dump within seconds of launch, so this bot never buys at launch. It watches every coin from its `CreateEvent` and buys only after the coin proves itself: 5–45 slots old, 1–40 SOL real reserve, price up 3–40% from launch, ≥3 SOL net buying over the last 20 slots from ≥6 distinct buyers, no single wallet dominating, creator bought ≤2 SOL at launch and has not sold. Size is a 0.2 SOL stake capped at 95% of the harness's 1%-of-real-reserve buy cap.

Exits are fast on purpose: take profit +25%, stop loss −15%, trailing stop (−10% from peak once up 5%), out at once on creator sell or a whale dump ≥25% of reserve, hard 300-slot time limit. A weak tier with relaxed thresholds fires only while the coin count lags the pace toward 25 coins, so the 20-coin guardrail holds even in quiet windows.

Full rationale, sweep numbers, and validation are in the header docstring of `main.ts`.

## Results (dev window, local sim port of the replay engine)

| Window | Net PnL | Coins | Max DD |
|---|---:|---:|---:|
| Full 24h dev | +0.046 SOL | 81 | 0.007 |
| 6h slices | −0.062 / −0.014 / +0.043 / +0.032 SOL | 25–29 each | ≤0.006 |

Mean over 4 failed-tx draws: +0.029 SOL (worst +0.026). Kit pilots on the same window: momentum −9.39, reversion −4.02, sniper −0.49 SOL. House equal-weight baseline: −0.019 SOL.

## Run

The grader runs `node /bot/main.ts` (Node ≥22.18, no build, no install). The protocol shim is vendored byte for byte in `vendor/makefun-bot.ts` (the kit's `sdk/ts/makefun-bot.ts`).

Local grade (process driver; Docker is not required):

```sh
node cli/makefun.mjs grade-local --kit <kit dir> --bot . --driver process
```

## Files

- `main.ts` — the whole bot: strategy + `runBot` entrypoint.
- `vendor/makefun-bot.ts` — protocol shim (kit SDK, vendored).
- `STRATEGY.md` — short strategy note.

## License

MIT — see `LICENSE`.
