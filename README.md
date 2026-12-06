# Roblox Breakout Radar

[![make.fun](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/jekojek/roblox-breakout-radar/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/jekojek/roblox-breakout-radar/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

Entry for the [make.fun bounty "Undervisited Radar: Rank the Next Roblox Breakout"](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4) ($500 USDC, 15 paid places).

## What it does

`main.py` reads one snapshot of Roblox game records (`{"snapshot_date": ..., "games": [...]}`) and writes a ranked shortlist of at most 10 game ids (`{"ranked": [...]}`): the games under 25,000 total visits most likely to reach 100,000 visits within the next 30 days, likeliest first. An empty list is a valid answer for a week where nothing breaks out.

## How it works

All constants were fitted on the 12 public practice snapshots; nothing is
hard-coded to a single week.

- **Week kind from platform drift.** The median last-7-days / first-7-days
  daily-visits ratio of established games (25,000+ visits, spike games
  excluded) tells the week apart: viral weeks drift up (~1.2), quiet weeks
  drift down (~0.93), no-breakout weeks drift down harder (~0.86). The
  drift shifts both the growth projection and how the list is sized.
- **Spikes are ruled out, not rewarded.** A day above 4x the median of the
  nonzero counts of the previous 6 days is a single-day spike. In the
  practice snapshots, 240 eligible games had such a jump and **none** broke
  out: a spike after a flat baseline fades within days, even when its
  decaying tail is still high at the snapshot.
- **Two regimes.** Games up to 6 days old are launches: their future
  30-day visits are predicted from their mean nonzero daily level, whether
  the last day is still rising or already fading (declining launches: 0 of
  54 broke out in practice), their favorites ratio and session length.
  Older games are projected in log space from their spike-cleaned last 7
  days: `log(30-day gain / last-3-days mean) ~ log-slope + drift +
  favorites ratio + session length`, with the slope contribution capped.
- **Probabilities, then list length by expected bars.** Each projected gain
  becomes a breakout probability through a normal CDF around the fitted
  residual spread. For each list length the program computes the expected
  number of score bars (0.2 / 0.4 / 0.6) the list would clear, averaging
  over the plausible breakout counts for the week's drift band and over
  which picks are correct, and keeps the best length. That is what the
  hidden tests pay for — passing a bar, not the raw score — so a short,
  sure list beats a long guessy one in a quiet week, while in a viral week
  the denominator is capped at 10 ranks, so filling all 10 slots is free.
  In a no-breakout-like week the answer is an empty list (worth 1 point;
  any pick scores 0) unless one game is near-certain.

## Running it

The grader runs `python3 -P -s main.py` with no arguments: it reads the
single `*.in` file in `/input` and writes `/output/<same id>.out`. For
local testing, paths can be passed explicitly:

```sh
python3 main.py examples/input/p01.in /tmp/p01.out
```

Fully deterministic (no randomness, no timestamps, fixed tie-breaks), no
network, no dependencies beyond the Python 3.13 standard library, and
each run takes ~0.05 s on a practice snapshot (limit: 2 s).

## Dev results

All 13 public examples pass the kit checker at their bars (run
`node <kit>/examples/reference/checker/pack/main.ts <input> <reference>
<answer>`):

| case | kind | score | bar |
|------|------|-------|-----|
| ex1  | example | 1.0000 | 1 |
| p01  | quiet | 0.6131 | 0.4 |
| p02  | quiet | 0.4693 | 0.4 |
| p03  | quiet | 0.5307 | 0.4 |
| p04  | normal | 0.4329 | 0.4 |
| p05  | normal | 0.4539 | 0.4 |
| p06  | normal | 0.4728 | 0.4 |
| p07  | viral | 0.7066 | 0.4 |
| p08  | viral | 0.8630 | 0.4 |
| p09  | viral | 0.4915 | 0.4 |
| p10  | no-breakout | 1.0000 (empty list) | 0.4 |
| p11  | no-breakout | 1.0000 (empty list) | 0.4 |
| p12  | no-breakout | 1.0000 (empty list) | 0.4 |

Honest limits: games that are flat at the snapshot and only start rising
in the 30 days after it cannot be predicted from anything in the data
(several practice breakouts are of this kind), and new launches carry
little signal beyond their first days, so the program will miss some
breakouts. It is built to rank the predictable ones well and to stay
silent on weeks where nothing breaks out.

## License

MIT — see [LICENSE](LICENSE).
