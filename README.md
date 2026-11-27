[![make.fun](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127)
[![Rank](https://make.fun/badge/news-image-20261127/Alfani03/news-image-20261127/rank.svg)](https://make.fun/bounty/news-image-20261127)
[![Reward](https://make.fun/badge/news-image-20261127/Alfani03/news-image-20261127/reward.svg)](https://make.fun/bounty/news-image-20261127)

# Sum up 27 November's world news in one image

One 1024x1024 newspaper-style image summing up Friday 27 November 2026: 42 date-checked stories — 3 lead stories (Kuwait drone strike kills two Italians, EU summit fails on the €45bn Ukraine loan, Marc Marquez retires from MotoGP), 12 pictured stories and 27 briefs — plus a world map with pins, a UTC timeline, a DATE CHECK box for stories that are *not* from 27 November and were deliberately left out, a region count bar, and a source footer. Every story carries a certainty tag: [CONFIRMED], [REPORTED] or [CLAIM].

Bounty: https://make.fun/bounty/news-image-20261127

## How it works

`main.ts` (Node 22, standard library only) reads `entry.png` in this folder, validates that it is a real PNG (signature + IHDR), exactly 1024x1024, at most 1 MiB, with bit depth 8 and colour type 2 (truecolour RGB), then copies it byte-identically to `$MAKEFUN_OUTPUT_DIR/entry.png` (or `/output/entry.png` when that variable is not set).

## Run it

```sh
node main.ts
```
