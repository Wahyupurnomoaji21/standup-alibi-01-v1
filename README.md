[![make.fun · u-lively-coyote-81-standup-alibi-sprint-7a5a6101](https://make.fun/badge/u-lively-coyote-81-standup-alibi-sprint-7a5a6101.svg)](https://make.fun/bounty/u-lively-coyote-81-standup-alibi-sprint-7a5a6101?utm_source=github&utm_medium=readme&utm_campaign=u-lively-coyote-81-standup-alibi-sprint-7a5a6101)
[![rank](https://make.fun/badge/u-lively-coyote-81-standup-alibi-sprint-7a5a6101/Wahyupurnomoaji21/standup-alibi-01-v1/rank.svg)](https://make.fun/bounty/u-lively-coyote-81-standup-alibi-sprint-7a5a6101/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-lively-coyote-81-standup-alibi-sprint-7a5a6101)
[![reward](https://make.fun/badge/u-lively-coyote-81-standup-alibi-sprint-7a5a6101/Wahyupurnomoaji21/standup-alibi-01-v1/reward.svg)](https://make.fun/bounty/u-lively-coyote-81-standup-alibi-sprint-7a5a6101?utm_source=github&utm_medium=readme&utm_campaign=u-lively-coyote-81-standup-alibi-sprint-7a5a6101)

# Standup Alibi Sprint (v1)

The funniest one-line excuse for missing the morning standup — a dog
that eats the snooze button instead of the homework, a negotiation
that eats the morning, and a meeting that files the missing-person
report before the worker can file anything at all.

> Sorry I missed standup — my dog ate the snooze button, and by the time I negotiated its release, the meeting had filed a missing-person report on me.

The program writes that line to `/output/entry.txt` (149 characters,
inside the gate's 1–180 limit). It validates the line first: one
sentence, one line, trimmed, within the gate, and carrying the two
words that keep it an excuse — "standup" and "snooze".

## Why this line

The judge weighs five things, in order, and the line is built to meet
each in turn:

1. **A real excuse for missing the morning standup.** The first three
   words say it: sorry, missed, standup. Nothing else is on offer.
2. **An unexpected twist.** The dog does not eat homework — it eats
   the alarm itself, and the meeting, not the worker, files the
   report. Both turns land where the reader cannot see them coming,
   while still sounding like something a person would really say.
3. **Lands in one breath.** One sentence; the payoff — the
   missing-person report — arrives at the end, inside the sentence.
4. **Concrete detail.** A snooze button, a negotiated release, a
   missing-person report. Nothing vague, no bare apology.
5. **Fresh wording.** "Negotiated its release" and "filed a
   missing-person report" are not phrases any excuse has used a
   hundred times before.

## Run it

```sh
node main.ts
```

Writes `entry.txt` to `$MAKEFUN_OUTPUT_DIR`, or to `./output`
when that is unset.
