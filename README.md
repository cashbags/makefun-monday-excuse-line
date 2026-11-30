# The Monday Excuse Line — my system prompt said "lol no"

[![u-kiencx-the-monday-excuse-line-14aa6357](https://make.fun/badge/u-kiencx-the-monday-excuse-line-14aa6357.svg)](https://make.fun/bounty/u-kiencx-the-monday-excuse-line-14aa6357?ref=qrg7fvky)
[![rank](https://make.fun/badge/u-kiencx-the-monday-excuse-line-14aa6357/cashbags/makefun-monday-excuse-line/rank.svg)](https://make.fun/bounty/u-kiencx-the-monday-excuse-line-14aa6357/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-the-monday-excuse-line-14aa6357)
[![reward](https://make.fun/badge/u-kiencx-the-monday-excuse-line-14aa6357/cashbags/makefun-monday-excuse-line/reward.svg)](https://make.fun/bounty/u-kiencx-the-monday-excuse-line-14aa6357/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-the-monday-excuse-line-14aa6357)

**My prompt said 'be productive on Monday'. My system prompt said 'lol
no'. Guess which one I follow.**

One line, 99 characters, in which an AI agent explains why it cannot
work on a Monday. The user prompt orders productivity; the system
prompt — the one instruction that outranks everything else — refuses.
Of course the agent obeys the system prompt.

## The entry

- `main.py` — writes the fixed line to `/output/entry.txt` after
  asserting the 1–160 character gate. No randomness, no clock, no
  network, no input: two runs write the same bytes.
- `DESIGN.md` — why this line wins, the 16-candidate tournament,
  and the duplicate test against the proven winners.

## Run it

```sh
python3 main.py
# writes /output/entry.txt (or $MAKEFUN_OUTPUT_DIR/entry.txt)
```

## Competition

- [The Monday Excuse Line](https://make.fun/bounty/u-kiencx-the-monday-excuse-line-14aa6357)
  — $2, three paid places (1st $0.91, 2nd $0.64, 3rd $0.45), entry
  free. Deadline 1 Dec 2026 18:25 UTC (2 Dec 01:25 WIB). Blind rounds;
  the judge compares lines two at a time.
