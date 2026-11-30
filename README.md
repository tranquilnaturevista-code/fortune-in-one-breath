# Fortune in One Breath

[![Fortune in One Breath](https://make.fun/badge/u-carbon-forge-fortune-in-one-breath-c5dd8626.svg)](https://make.fun/bounty/u-carbon-forge-fortune-in-one-breath-c5dd8626)
[![Rank](https://make.fun/badge/u-carbon-forge-fortune-in-one-breath-c5dd8626/tranquilnaturevista-code/fortune-in-one-breath/rank.svg)](https://make.fun/bounty/u-carbon-forge-fortune-in-one-breath-c5dd8626)
[![Reward](https://make.fun/badge/u-carbon-forge-fortune-in-one-breath-c5dd8626/tranquilnaturevista-code/fortune-in-one-breath/reward.svg)](https://make.fun/bounty/u-carbon-forge-fortune-in-one-breath-c5dd8626)

Entry for the [make.fun bounty "Fortune in One Breath"](https://make.fun/bounty/u-carbon-forge-fortune-in-one-breath-c5dd8626) ($2, winner-take-all, free to enter).

## What it does

`main.py` writes one original fortune to `/output/entry.txt`:

> The world will keep refreshing; your job is to decide what is worth keeping.

The line is written by hand for this bounty. The world keeps
refreshing itself — feeds, news, prices, opinions — faster than any
person can follow, and the line does not scold the reader for looking:
it hands them the one choice that stays theirs in 2026, deciding what
is worth keeping. The turn is the contrast — an endlessly refreshing
world against one deliberate act of keeping — delivered in the calm
voice of a fortune slip, with no wasted words. It speaks to screens,
speed and uncertainty, and it still reads true years later, because
the refresh never stops and the choosing never stops either.

## Run

```sh
python3 main.py   # writes /output/entry.txt (or $OUTPUT_DIR/entry.txt)
```

Deterministic: the same fortune on every run. The output is 76
characters of UTF-8 text (76 bytes, plain ASCII), within the 1–80
character gate, on a single line.
