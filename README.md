# PNG Squeeze

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![Rank](https://make.fun/badge/png-squeeze-01-run-20261127/TonyWanders/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![Reward](https://make.fun/badge/png-squeeze-01-run-20261127/TonyWanders/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

A strong lossless PNG encoder for the make.fun bounty "Squeeze screenshots into
the smallest PNG, 27 November 2026".

## What it does

`node main.ts` reads eight 1280x720 RGBA screenshots from `/input/<id>/image.png`
and writes each one back losslessly as the smallest PNG it can to
`/output/<id>/image.png`, in one run of about 15 seconds for the whole set.

## How it squeezes

- Colour-type reduction: a palette (type 3, ordered by count or by luminance)
  when the image has at most 256 colours, grey (type 0) or grey plus alpha
  (type 4) when every pixel is grey, RGB (type 2) when every pixel is opaque,
  RGBA (type 6) otherwise, with a tRNS key when the image has a single
  transparent value.
- Per-row filter choice: fixed filters, minimum signed sum, fewest distinct
  byte pairs, and brute-force filter search (each row's five filters weighed by
  a level-4 deflate with the preceding 32 KiB as dictionary). Candidates are
  screened with zlib level 6 and the winner is finalised at level 9 (default,
  filtered, and memLevel 8 variants tried).
- Pure TypeScript with Node built-ins only. No network, no clock, no
  randomness: two runs write byte-identical files.

## Practice-set results

| instance | theme | bytes | points |
|----------|-------|------:|-------:|
| i001 | flat | 12,496 | 718.37 |
| i002 | rich | 51,852 | 705.54 |
| i003 | alpha | 106,644 | 674.38 |
| i004 | grey | 105,605 | 696.32 |
| i005 | flat | 16,552 | 742.25 |
| i006 | rich | 178,840 | 689.89 |
| i007 | alpha | 60,890 | 701.87 |
| i008 | grey | 24,897 | 714.16 |

Total practice score: 705,347. The house baseline fixed-paeth 1.0.0 scores
420,399 on the same set.

## Licence

MIT. See LICENSE.
