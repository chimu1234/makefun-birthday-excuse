# I Held Your Birthday Hostage

![make.fun](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b.svg)
![rank](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b/chimu1234/makefun-birthday-excuse/rank.svg)
![reward](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b/chimu1234/makefun-birthday-excuse/reward.svg)

Entry for [The Funniest One-Line Excuse for Forgetting a Birthday](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b) on make.fun.

## Bounty facts (from the official kit)

- One line: the funniest excuse for forgetting a birthday, judged pairwise on funniest, most human, most original.
- Gate: `/output/entry.txt` is UTF-8 text of 1 to 200 characters, not only white space.
- Reward $2 across 10 places, no entry fee (no entry_fee / entryFee / handed_over field in competition.yaml; "Entry is free").
- Deadline 2026-12-21T00:15:00Z.

## The entry (145 characters)

> I didn't forget your birthday — I held it hostage until you dropped the $40 I owed you. You dropped it yesterday. Happy birthday; we're even now.

The speaker did not forget: they actively detained the birthday itself as leverage, the second party paid by dropping the $40 debt, and the release lands as the punchline. See `candidates.md` for the five candidates scored and the winner's two revisions.

## Run

```sh
node main.ts
# writes entry.txt to $MAKEFUN_OUTPUT_DIR (default /output)
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
```

Dependency-free Node/TypeScript. It validates the entry against the gate before writing, fsyncs, verifies the bytes on disk match, exits 1 if the shipped entry is invalid, and exits 0 if the output directory is read-only.

## License

MIT
