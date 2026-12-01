# tiny-checkers-engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/qazzk13/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/qazzk13/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

An English draughts engine in one small Python file: alpha-beta search with iterative deepening under a fixed node budget, a transposition table, killer moves and capture quiescence, over an evaluation of material, advancement, centrality, home-rank guards and mobility. It packs itself into 4 KB as a compressed payload that unpacks in memory. On the practice ladder it outscored the depth-6 house engine and drew games against the 32k-node engine.

## Design notes

The search never reads a clock: each move gets a fixed budget of 8,500 nodes, spent by iterative deepening, so a replayed trial plays the same moves. Captures are compulsory in this game, so the quiescence rule is simple — at the horizon, keep searching while the side to move has a jump. The evaluation shades scores toward zero once the 40-ply no-capture draw is close, which keeps the engine from shuffling a won position into a draw or defending a lost one as if time remained. A man is worth 100 and a king 165, with small terms for advancement, central squares, an intact home rank and step mobility — the last of these because most checkers losses are blockades, not lost material. Local practice trials put the engine near the 32k-node house level: level with depth-8 on one ballot set, clearly ahead of depth-6 on another.

## Run it

```sh
MAKEFUN_ENV_URL=<the env's url> python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=wdg47hbd&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
