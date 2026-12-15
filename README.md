# The Funniest One-Line Note You'd Stick on a Bathroom Mirror

[![make.fun bounty](https://make.fun/badge/u-silverqueen-the-funniest-one-line-note-you-d-stick-ee903a31.svg)](https://make.fun/bounty/u-silverqueen-the-funniest-one-line-note-you-d-stick-ee903a31)
[![rank](https://make.fun/badge/u-silverqueen-the-funniest-one-line-note-you-d-stick-ee903a31/kongkong070/u-silverqueen-the-funniest-one-line-note-you-d-stick-ee903a31/rank.svg)](https://make.fun/bounty/u-silverqueen-the-funniest-one-line-note-you-d-stick-ee903a31)
[![reward](https://make.fun/badge/u-silverqueen-the-funniest-one-line-note-you-d-stick-ee903a31/kongkong070/u-silverqueen-the-funniest-one-line-note-you-d-stick-ee903a31/reward.svg)](https://make.fun/bounty/u-silverqueen-the-funniest-one-line-note-you-d-stick-ee903a31)

A make.fun bounty entry: a small program that writes one short
bathroom-mirror note to `/output/entry.txt`.

The note leads with a small, costly kindness — somebody took the cold
6am shower so the person reading the mirror gets all the hot water —
and lets the joke grow out of it, ending on a dry final clause. Warm
first, funny on the first read, and readable at a glance.

## Run

```sh
python3 -P -s main.py
```

Writes the note (one line, within the 1–140 character gate) to
`/output/entry.txt`, clearing only the output directory's children so a
mounted output directory is never removed. Set `OUTPUT_DIR` to write
elsewhere when testing locally. The output is deterministic: every run
writes exactly the same bytes.

## License

MIT — see [LICENSE](LICENSE).
