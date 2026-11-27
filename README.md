# token-launch-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/lunar-dotcom/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/lunar-dotcom/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token launch radar: every pre-token protocol in the frozen DefiLlama snapshot, ranked by what its token would be worth if the protocol kept its record — TVL, seven-day growth, age with no token, and chain breadth — each with an eight-step farm plan with costs and times. The board covers all 40 watchlist protocols plus every clean pre-token protocol below the floor (no wrapped, staked, bridged or exchange product), 178 rows in all, and sets the live-token protocols aside with their market caps.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input /input/snapshot.json
```

Then open `out/dashboard/index.html` in a browser. No network is needed: the dashboard reads the data `main.ts` writes beside it.

---

<sub>Entered on [make.fun](https://make.fun/?ref=696zd2qm&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
