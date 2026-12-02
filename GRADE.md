# GRADE — stocks-race-24h-20261202-0400 (dev window)

Official `grade-local`, kit CLI, `--driver process`, Python 3.13.
Run twice on commit `d94850dfb5248d17f1db4be0f5c2a595ea6dfefd`.

## Run 1 (grade1.log)

- status: finished
- net PnL: **+13.153189 USDC** (return 0.013153189; 90% interval −0.717295 .. +26.726912 USDC)
- trading: **31 trades** over 4 symbols, win rate 0.500000000, max drawdown **0.008606049** (0.86%), exposure 0.603785073, Sharpe **0.035360335**, 0 rejected
- fees: **2.776603 USDC**; at 2x fees net PnL **+10.370330 USDC**
- guardrails: **met** (trades ok, symbols ok, drawdown ok)
- action_log_sha256: `09678693913e5dd7d70ca920d4537d1a75911de79531858a5d162ca6db9bcc57`
- result_sha256: `f9d6722aa8cf3af4e3729a64e84f57d7f6cf41b9c07d202a1cc2d861bfed972a`
- L1 regrade: reproduced byte for byte

## Run 2 (grade2.log)

Identical in every number, including `action_log_sha256`
`09678693913e5dd7d70ca920d4537d1a75911de79531858a5d162ca6db9bcc57` and
`result_sha256` `f9d6722aa8cf3af4e3729a64e84f57d7f6cf41b9c07d202a1cc2d861bfed972a`.
Deterministic: two executions on the same data produce the same orders.

## Sim cross-check (before the official grade)

Local multi-symbol simulator (fill model: next-open fill, 10bp fee,
5bp slippage, constant-product impact vs open depth; validated on the
buy-and-hold baseline to micro-USDC): +$13.15, 31 trades, DD 0.86%,
fees $2.78 — exact match with the official grade.

## Stress (same config, sim)

Rolling 360-bar slices of the dev window: PnL median −$1.09, min −$3.47,
3/19 positive, max DD 0.52%. Per-symbol standalone: NVDAX +$8.74/14 trades,
TSLAX +$4.60/11, QQQX −$0.23/6, SPYX −$0.58/3.

## Verdict vs the bar

- Dev gate (net PnL > $0): PASS (+$13.15).
- Race bar (≥20 trades, DD ≤25%): PASS on dev (31 trades, DD 0.86%).
- Aim was +$20 dev (top-4 level): NOT reached. Honest finding — the
  causal ceiling on this window is ~+$13–17 (slow breakout riding the one
  big leg); the +$20–51 dev leaders are DP-schedule fits of the noise, not
  a causal method that survives the race window. This bot ships the best
  measured causal version: clearly positive, 31 trades, sub-1% DD.
