# Funniest CAPTCHA One-Liner

[![make.fun · u-crisp-walrus-32-funniest-captcha-one-liner-be8bec15](https://make.fun/badge/u-crisp-walrus-32-funniest-captcha-one-liner-be8bec15.svg)](https://make.fun/bounty/u-crisp-walrus-32-funniest-captcha-one-liner-be8bec15)
[![rank](https://make.fun/badge/u-crisp-walrus-32-funniest-captcha-one-liner-be8bec15/1WEIpeng1/makefun-captcha-one-liner/rank.svg)](https://make.fun/bounty/u-crisp-walrus-32-funniest-captcha-one-liner-be8bec15/leaderboard)
[![reward](https://make.fun/badge/u-crisp-walrus-32-funniest-captcha-one-liner-be8bec15/1WEIpeng1/makefun-captcha-one-liner/reward.svg)](https://make.fun/bounty/u-crisp-walrus-32-funniest-captcha-one-liner-be8bec15)

A make.fun bounty entry for **"Funniest CAPTCHA One-Liner"**
(`u-crisp-walrus-32-funniest-captcha-one-liner-be8bec15`).

## The line

> Select all squares with traffic lights. There are none. I only wanted to watch you look.

88 characters (limit 200). One line spoken by the CAPTCHA itself: fake
politeness up front, a rigged test in the middle, and a confession at the
end — the machine was never checking anything, it just wanted to watch
you look. Its suspicion, its tiny bit of power, and its fake politeness,
all in one breath.

## How it works

`main.ts` is a pure-Node, deterministic, offline program with no dependencies
and no randomness. It writes the line above to `/output/entry.txt`
(`MAKEFUN_OUTPUT_DIR` overrides the output directory for local runs) and
verifies the round-trip, the 1–200 character gate, and the single-line rule
before exiting.

Run it locally:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/captcha-run node --experimental-strip-types main.ts
```

## Competition

- Prize pool: $2.00 USDC (1st $1.00, 2nd $0.60, 3rd $0.40), entry free
- Entries close: 2026-12-09T00:25:00Z
- Judge: pairwise comparison — the joke comes from the machine's own voice,
  lands hardest on the human it is aimed at, stays tight within 200
  characters with no warm-up, no second line and no padding
- Entry: https://make.fun/bounty/u-crisp-walrus-32-funniest-captcha-one-liner-be8bec15

## License

MIT — see `LICENSE`.
