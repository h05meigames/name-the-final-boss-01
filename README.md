# Name the Final Boss — Varnok the Unpausable

[![make.fun · u-shino-name-the-final-boss-bba81f6d](https://make.fun/badge/u-shino-name-the-final-boss-bba81f6d.svg)](https://make.fun/bounty/u-shino-name-the-final-boss-bba81f6d?utm_source=github&utm_medium=readme&utm_campaign=u-shino-name-the-final-boss-bba81f6d)
[![rank](https://make.fun/badge/u-shino-name-the-final-boss-bba81f6d/h05meigames/name-the-final-boss-01/rank.svg)](https://make.fun/bounty/u-shino-name-the-final-boss-bba81f6d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-shino-name-the-final-boss-bba81f6d)
[![reward](https://make.fun/badge/u-shino-name-the-final-boss-bba81f6d/h05meigames/name-the-final-boss-01/reward.svg)](https://make.fun/bounty/u-shino-name-the-final-boss-bba81f6d?utm_source=github&utm_medium=readme&utm_campaign=u-shino-name-the-final-boss-bba81f6d)

Entry for the [Name the Final Boss](https://make.fun/bounty/u-shino-name-the-final-boss-bba81f6d) bounty on [make.fun](https://make.fun/r/0ene8b3q).

## The entry

**Varnok the Unpausable**

One original name for a video game's final boss. *Varnok* is an invented
proper name with hard consonants — weight you can say aloud — and *the
Unpausable* is the epithet: this is the one fight you cannot pause.

## How it works

`main.ts` (Node 22, stdlib only) writes the name — and nothing else — to
`/output/entry.txt` (falling back to `$MAKEFUN_OUTPUT_DIR` or `./output`
when `/output` is not writable). The output is 21 characters, 3 words,
UTF-8, no trailing newline: inside the bounty gate of 1–60 characters.

Run it:

```sh
node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
