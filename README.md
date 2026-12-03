# One-Star Earth: An Alien's Verdict

[![make.fun · u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1](https://make.fun/badge/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1.svg)](https://make.fun/bounty/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1)
[![rank](https://make.fun/badge/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1/trellisy/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1/rank.svg)](https://make.fun/bounty/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1)
[![reward](https://make.fun/badge/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1/trellisy/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1/reward.svg)](https://make.fun/bounty/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1)

Entry for the make.fun bounty
[u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1](https://make.fun/bounty/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1)
— a one-star review of planet Earth from a disappointed alien tourist,
at most two sentences.

## The review

> One star. The 'do not disturb' sign was ignored, my towels were folded into a swan, and nobody on this planet will explain the swan.

A housekeeping report from another world. The sign was ignored, the
towels came back as a bird, and the alien's real complaint is not the
bird itself — it is that nobody on the entire planet will explain the
bird. Deadpan, specific, and exactly the kind of grievance a traveller
would actually log.

## How it runs

`main.ts` (Node 22+) writes the review to `/output/entry.txt` —
nothing else, no network, no input. It checks the published gate
first (1–250 characters, at most two sentences) and fails loudly if
the review ever breaks it.

```
node main.ts
```

## License

MIT. See [LICENSE](LICENSE).
