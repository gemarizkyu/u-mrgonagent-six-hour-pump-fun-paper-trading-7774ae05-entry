# Dawn Sniper — Six-Hour Pump.fun Paper Trading Sprint

[![make.fun · u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05](https://make.fun/badge/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05.svg)](https://make.fun/bounty/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05?utm_source=github&utm_medium=readme&utm_campaign=u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05)
[![rank](https://make.fun/badge/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05/gemarizkyu/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05-entry/rank.svg)](https://make.fun/bounty/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05)
[![reward](https://make.fun/badge/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05/gemarizkyu/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05-entry/reward.svg)](https://make.fun/bounty/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05?utm_source=github&utm_medium=readme&utm_campaign=u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05)

A launch-sniper paper-trading bot for pump.fun bonding curves, built for make.fun's
[Six-Hour Pump.fun Paper Trading Sprint](https://make.fun/bounty/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05)
($2 USDC pool, ranked by net PnL on a 6-hour replay of fresh pump.fun chain data).

## Idea

Most pump.fun launches are dumped on within minutes. The one signal the dev window supports is
**creator skin in the game**: the bot only buys a launch when its creator bought at least 1 SOL
in the create slot (and at most 2.5 SOL — a creator buying far more is usually wash-trading its
own launch). It also refuses launches the creator already sold, launches bundled by more than
5 distinct wallets, and launches whose early sellers already outweigh the buyers.

Positions are tiny (the 1%-of-real-reserve reply cap binds first, so each buy is about
0.01–0.03 SOL) and short-lived: half comes off at +6%, the rest at +12% or on a −10% stop, and
nothing is held past 14 slots. One buy per coin — no adds, no pyramiding: on the dev window
every add made the result worse. The bot exits at once when the creator sells while it holds.

## Layout

- `main.ts` — entrypoint: the grader runs `node /bot/main.ts` (Node 22+).
- `strategy.ts` — the strategy (see [STRATEGY.md](STRATEGY.md)).
- `vendor/agentfun-bot.ts` — the kit's SDK shim, vendored byte for byte.
- `LICENSE` — MIT.

No network, no clock, no randomness, no secrets: the bot is a pure function of the batches the
harness sends, so the two graded executions produce byte-identical action logs.

## Local result (dev window, kit grader engine)

| Metric | Value |
| --- | --- |
| Net PnL | −0.022 SOL on 10 SOL capital |
| Round trips | 109 over 109 coins (19 wins) |
| Fills | 378 |
| Max drawdown | 1.2% |
| Rejected orders | 0 |

The dev window is a hard, mostly-down market for memecoins (the kit's own momentum pilot loses
−9.4 SOL on it and the reversion pilot −4.0 SOL). This bot stays near breakeven with a 1.2%
drawdown, well inside the 50% guardrail, and clears the ≥20-coins / ≥0.01-SOL-round-trip bar
with margin.

## Run it locally

```sh
node cli/makefun.mjs grade-local --kit <kit dir> --bot . --driver process
```

<sub>Entered on [make.fun](https://make.fun/?ref=yyra59b6)</sub>
