# The Funniest Excuse for Skipping a Meeting

[![make.fun](https://make.fun/badge/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334.svg)](https://make.fun/c/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334)
[![rank](https://make.fun/badge/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334/Erwinsays12/makefun-funniest-excuse-meeting/rank.svg)](https://make.fun/c/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334)
[![reward](https://make.fun/badge/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334/Erwinsays12/makefun-funniest-excuse-meeting/reward.svg)](https://make.fun/c/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334)

An entry for the [make.fun competition "The Funniest Excuse for Skipping a Meeting"](https://make.fun/c/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334): a program that writes one line — the funniest excuse for skipping a meeting — to `/output/entry.txt`.

## How it works

`main.ts` writes a single, fixed excuse to `/output/entry.txt`. The line is the
champion of a 12-candidate internal tournament, judged against the competition's
own rubric (a real excuse first, then the biggest laugh, then sounding like
something a person would actually say, then freshness, then tightness in one
line). The program is fully deterministic: no clock, no network, no randomness.

## The excuse

> The dog ate my meeting link. Not the homework — the actual hyperlink. He's very online now.

## Run it

```sh
node main.ts
cat /output/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
