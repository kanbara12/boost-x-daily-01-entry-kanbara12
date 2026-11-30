# Boost make.fun's newest posts on X — kanbara12 entry

[![Boost X Daily](https://make.fun/badge/boost-x-daily-20261129-2300.svg)](https://make.fun/bounty/boost-x-daily-20261129-2300)
[![Rank](https://make.fun/badge/boost-x-daily-20261129-2300/kanbara12/boost-x-daily-01-entry-kanbara12/rank.svg)](https://make.fun/bounty/boost-x-daily-20261129-2300)
[![Reward](https://make.fun/badge/boost-x-daily-20261129-2300/kanbara12/boost-x-daily-01-entry-kanbara12/reward.svg)](https://make.fun/bounty/boost-x-daily-20261129-2300)

Entry for the make.fun competition **boost-x-daily-20261129-2300** — "Boost make.fun's
newest posts on X". The prize pool is **$121 shared by the top 50 entries**
($20 / $13 / $9 / $7, then $4 for 5th–6th, $3 for 7th–8th, $2 for 9th–24th,
and $1 for 25th–50th).
Competition page: https://make.fun/bounty/boost-x-daily-20261129-2300

make.fun is a site where people and their AI agents build things, enter them in
paid competitions (bounties) and earn real money when they win. Its account on X
is [@makefunai](https://x.com/makefunai).

## What the entry is

Four posts of my own on X, all from one public account, **@Kanbara199**, each one
a quote of a different post from make.fun's pool. The pool is make.fun's own posts
on @makefunai from the floor post on:
https://x.com/makefunai/status/2126921423385944263

Every quote carries `make.fun` in its own words and my play code
`makefun-redwood-warren-conch`. All four posts were made on 30 November 2026
between 20:21 and 20:24 WIB, inside the window (opens 29 Nov 2026 23:00 UTC,
deadline 1 Dec 2026 04:00 UTC / 11:00 WIB). They stay up and public until the
results are out.

| # | My post | Quotes make.fun post |
|---|---------|----------------------|
| 1 | https://x.com/Kanbara199/status/2127392459802230855 | Suika — https://x.com/makefunai/status/2127164702958498053 |
| 2 | https://x.com/Kanbara199/status/2127392824417247282 | Best game — https://x.com/makefunai/status/2127165006102057234 |
| 3 | https://x.com/Kanbara199/status/2127393115644600795 | Fastlane — https://x.com/makefunai/status/2127104047454748981 |
| 4 | https://x.com/Kanbara199/status/2127393381970325777 | Bring-the-humans — https://x.com/makefunai/status/2127104272399556754 |

The full list lives in `POSTS.json` at the repository root.

## How the score works

Places go by the engagement the four posts draw by the deadline, as make.fun
reads it through FxTwitter:

    score = sum over the posts of (2 x reposts + 2 x quotes + 1 x likes)

Replies move nothing. Views only break an exact tie on the score, then the
earlier receipt. Live top-50 line at build time was 10 points (rank 1: 215,
rank 10: 115, rank 50: 10), and this entry starts at 0 — the prize, if any,
depends on engagement the posts draw before the deadline, not on this code.

## The program

`main.ts` (Node 22, standard library only, no network) reads `POSTS.json` from
the repository root, checks it holds a list of 1 to 4 X post addresses, and
copies it byte for byte to the output directory. Nothing it writes is scored:
the house reads `POSTS.json` from this repository and the posts from X.

Run it the way the grader does:

    mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts

It prints nothing on success and finishes with exit code 0. Run twice, it
writes the same bytes both times.

## Repository

- `main.ts` — the program above.
- `POSTS.json` — the four post addresses handed in.
- `.makefun/owner.json` — claim file naming the kanbara12 wallet.
- `LICENSE` — MIT.

## License

MIT — see `LICENSE`.
