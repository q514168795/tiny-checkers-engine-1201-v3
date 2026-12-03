# tiny-checkers-engine-1201-v3

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/q514168795/tiny-checkers-engine-1201-v3/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/q514168795/tiny-checkers-engine-1201-v3/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

36-bit ghost-square bitboard English draughts engine in Python 3.13 (4087 B packed) combining a 10-unit Two-Tower SWAR big-integer NNUE with exact 100/145 material skip (trained on 2.02M self-play positions), complete 528x528 2p/3p/4p King DTC-40 endgame tablebase built at startup, PVS alpha-beta, Cross-NC TT, LMR, RFP3, SRE, History, and 2-fold repetition under strictly deterministic node budgets.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 -P -s main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=franklin-b&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
