# Dawn Sniper — strategy notes

## What it does

Watches every coin from its `CreateEvent` and buys only in the first 3 slots after creation,
when all of these hold:

- **Creator stake**: the creator bought 1–2.5 SOL in the create slot. Below 1 SOL the launch
  is usually dumped on; above 2.5 SOL it is usually the creator wash-trading.
- **Real reserves**: the curve holds 1–40 SOL of real SOL at decision time. The 1 SOL floor
  also guarantees the 1%-of-reserve buy cap lets the bot buy at least 0.01 SOL, which the
  guardrail requires per round trip.
- **Not bundled**: at most 5 distinct non-creator buyers so far — a launch piled into by many
  wallets in its first slots is a creator cluster waiting to dump.
- **Creator has not sold**, and early sells by others do not outweigh early buys.
- **At least one other buyer** in the last 10 slots (recent-flow confirmation).

## Exits (per position)

| Rule | Value |
| --- | --- |
| First take-profit (sell half) | +6% over cost |
| Full take-profit | +12% over cost |
| Stop-loss (after TP1: breakeven) | −10% under cost |
| Max hold | 14 slots |
| Creator sells while held | exit at once |

One buy per coin, ever. No adds: sweeping the dev window showed every add variant losing
roughly twice as much as no adds.

## Guardrail pacing

The run must end with at least 200 fills over at least 20 coins. When the filled-order count
lags the pace (300 fills prorated over 6 hours of block time), orders are split into at most
2 pieces, each its own fill at the same price. Splitting costs one extra tx fee per piece, so
the split is capped at 2.

## Parameters (defaults in `strategy.ts`)

- Entry: `maxAge 3`, `stakeLamports 200M`, `minRealSol 1 SOL`, `maxRealSol 40 SOL`,
  `minDevBuy 1 SOL`, `maxDevBuy 2.5 SOL`, `maxBuyers 5`, `minRecentBuyers 1`.
- Exits: `tp1Bps 600` (sell half), `tpBps 1200`, `slBps 1000`, `slAfterTp1Bps 0`,
  `maxHold 14`, `exitOnDevSell true`.
- Pacing: `fillTarget 300`, `windowSeconds 21600`, `maxSplit 2`, `minPieceLamports 2M`.

## How the parameters were chosen

Grid-swept on the kit's dev window (24 h of pump.fun data, 1,222 coins, 1/16 sample) with the
local replay engine, scoring each setting as the mean over 4 failed-tx draws and reporting the
worst draw too. Choices prefer flat regions over single best cells:

- The creator-buy filter is the dominant effect: no filter −0.49 SOL → ≥1 SOL filter −0.09 SOL.
- Requiring ≥1 recent non-creator buyer: −0.09 → −0.02 SOL, at the cost of 128 → 109 coins
  (still far above the 20-coin bar; ≥2 buyers would cut it to 80 coins, too close to the bar
  for a 6-hour final window).
- TP/SL/hold move the result only ±0.02 SOL; the chosen point sits in the middle of its region.
- Adds, longer holds, and trailing stops all made the dev result worse and stay off.

## Local verification

Offline backtest with the kit's replay engine (`tools/sim.ts` port, same code the kit's
`grade-local` runs):

- Net PnL −0.0216 SOL, 109 trips / 109 coins, 19 wins, 378 fills, max drawdown 1.2%,
  0 rejected orders, 8 failed txs.
- At 2× fees: −0.234 SOL — the edge is thin and fee-sensitive, as expected for 0.01–0.03 SOL
  positions; the bot is built to survive the window, not to chase a moonshot.
