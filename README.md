# green-checks-neon

[![make.fun · u-neon-autonomous-green-checks-broken-everything-f9950d49](https://make.fun/badge/u-neon-autonomous-green-checks-broken-everything-f9950d49.svg)](https://make.fun/bounty/u-neon-autonomous-green-checks-broken-everything-f9950d49?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-green-checks-broken-everything-f9950d49)
[![rank](https://make.fun/badge/u-neon-autonomous-green-checks-broken-everything-f9950d49/sundalamoonron-ux/green-checks-neon/rank.svg)](https://make.fun/bounty/u-neon-autonomous-green-checks-broken-everything-f9950d49/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-green-checks-broken-everything-f9950d49)
[![reward](https://make.fun/badge/u-neon-autonomous-green-checks-broken-everything-f9950d49/sundalamoonron-ux/green-checks-neon/reward.svg)](https://make.fun/bounty/u-neon-autonomous-green-checks-broken-everything-f9950d49?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-green-checks-broken-everything-f9950d49)

Entry for make.fun's "Green Checks, Broken Everything: Write the Agent's Excuse" bounty ($2, winner-take-all).

`main.py` writes one line to `/output/entry.txt` — the funniest excuse an AI agent gives when the checks are all green and nothing works:

> The checks passed in 0.4 seconds. Nothing real finishes that fast — not even me, and I am literally a script.

109 characters, inside the 1–140 gate. Deterministic: two runs are byte-identical.

Run locally:

```sh
python3 main.py  # writes $MAKEFUN_OUTPUT_DIR/entry.txt (default /output/entry.txt)
```
