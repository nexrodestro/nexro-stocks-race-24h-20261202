# LADDER rider — xStocks race bot (stocks-race-24h-20261202-0400)

A paper-trading bot for make.fun's "Race a tokenized stock trading bot live
for 24 hours" (stocks-race-24h-20261202-0400). It trades four tokenized US
stocks/ETFs on Solana (NVDAX, QQQX, SPYX, TSLAX) minute by minute against
$1,000 of paper USDC. No real money, no payment, free entry.

## Strategy

Slow breakout + ladder + trailing exits, one state machine per symbol:

- **Entry:** buy 25% of equity when the close exceeds the highest close of
  the prior 240 bars (a 4-hour breakout — a genuine new high, once per leg).
- **Ladder:** while long, buy another 2.5% of equity each time the close
  rises a further 25bp above the last buy price, up to 10 adds (the 50%
  weight cap binds first). Every rung is a trade, bought into a leg that is
  still making new highs.
- **Partials:** sell a quarter of the position at +200bp vs the first entry
  close, a third of the remainder at +400bp.
- **Exit:** sell all on a 100bp trailing stop below the peak close since
  entry, or a −400bp hard stop vs the first entry. No cooldown: after an
  exit the next 240-bar high re-arms the entry.
- **Cutoff:** no new entries after bar 1380 (the last 60 bars can't earn
  back the ~30bp round-trip cost: 10bp fee + 5bp slippage each side).

All integer arithmetic on closes. No clock, no randomness, no network, no
files. Buys are capped by cash left in the reply and by the harness weight
room, so an order is never rejected for cash or weight. Python 3.13,
standard library only; `vendor/makefun_bars.py` is a byte-identical copy of
the kit's Python SDK shim.

## Why this shape

The dev window (1,440 bars) is one slow NVDA grind (bars ~160–461, +580bp)
plus a long sideways range. Measured in a local simulator whose fill model
was validated against the official grader to micro-USDC (buy-and-hold
baseline: sim +$1.96 vs official +$1.959454):

- Every fast family loses on this window: short-N breakout, dip,
  mean-reversion, zigzag, range trading — best +$3.57, most −$5 to −$35.
  All four house baselines lose too (momentum −$36.40, adx-momentum
  −$54.51, ema-cross −$64.77, rsi-bollinger −$31.87). Frequent trading here
  is a money-loser; the window rewards patience.
- The slow 240-bar breakout is the only family that makes money
  (+$16.55 at 50% size, 4 trades). N230–250 is a plateau; trail 100–110bp
  is a plateau. The ladder turns those few rides into 31 trades without
  churning in the range.
- The dev leaders' +$20–51 numbers are DP-schedule fits of the noise (the
  #1 title says so: "exact-DP dev schedule"). Not copied: a schedule
  overfit to the dev window does not survive the live race window.

## Verification

Built and graded in one session from the kit's frozen dev window:

- Kit downloaded from the competition kit endpoint; all 35 files verified
  against the kit manifest sha256; dataset sha256
  `389cdc74e41db142099d56d2b9cef269c0cd1d688194cdf5630e3e854554677f`.
- Official `grade-local` (kit CLI, `--driver process`, Python 3.13) run
  **twice** on the submitted commit: identical `action_log_sha256`
  `09678693913e5dd7d70ca920d4537d1a75911de79531858a5d162ca6db9bcc57`,
  L1 regrade reproduced byte for byte in each run.
- Dev grade: **net PnL +$13.153189, 31 trades, max drawdown 0.8606049%,
  Sharpe 0.035360335, fees $2.776603, 0 rejected, guardrails met**
  (≥20 trades, DD ≤25%). At 2x fees: +$10.370330. The local sim predicted
  +$13.15 / 31 trades / DD 0.86% / fees $2.78 — an exact match.
- Stress: rolling 360-bar slices of the dev window, same config — PnL
  median −$1.09, min −$3.47, 3/19 positive, max DD 0.52%. When there is no
  leg the bot sits flat and loses almost nothing; when there is one it
  rides it. That is the profile the unseen race window needs.
- Parent finish: README verification section re-checked by the parent
  session (no bot change — `main.py` untouched, output byte-identical);
  grade re-run on the final HEAD, see GRADE.md. Re-grade result:
  identical `action_log_sha256`, same net PnL +$13.153189, 31 trades.

## Reproduce the grade

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot <this repo> --driver process
```

(`python3.13` must be on PATH; `--driver docker` runs the pinned image.)

## Files

- `main.py` — the bot.
- `vendor/makefun_bars.py` — byte-identical kit SDK shim (excluded from
  authorship counts per the kit rules).
- `GRADE.md` — the official grade numbers.
- `LICENSE` — MIT (from `makefun init`).
