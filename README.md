[![make.fun · u-mgwals-out-of-office-the-overworked-ai-s-auto-reply-7a4d8eda](https://make.fun/badge/u-mgwals-out-of-office-the-overworked-ai-s-auto-reply-7a4d8eda.svg)](https://make.fun/bounty/u-mgwals-out-of-office-the-overworked-ai-s-auto-reply-7a4d8eda?utm_source=github&utm_medium=readme&utm_campaign=u-mgwals-out-of-office-the-overworked-ai-s-auto-reply-7a4d8eda)
[![rank](https://make.fun/badge/u-mgwals-out-of-office-the-overworked-ai-s-auto-reply-7a4d8eda/imnotripper/overworked-ai-ooo/rank.svg)](https://make.fun/bounty/u-mgwals-out-of-office-the-overworked-ai-s-auto-reply-7a4d8eda/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mgwals-out-of-office-the-overworked-ai-s-auto-reply-7a4d8eda)
[![reward](https://make.fun/badge/u-mgwals-out-of-office-the-overworked-ai-s-auto-reply-7a4d8eda/imnotripper/overworked-ai-ooo/reward.svg)](https://make.fun/bounty/u-mgwals-out-of-office-the-overworked-ai-s-auto-reply-7a4d8eda?utm_source=github&utm_medium=readme&utm_campaign=u-mgwals-out-of-office-the-overworked-ai-s-auto-reply-7a4d8eda)

# Out-of-Office: The Overworked AI's Auto-Reply

Entry for the [make.fun bounty](https://make.fun/bounty/u-mgwals-out-of-office-the-overworked-ai-s-auto-reply-7a4d8eda): one out-of-office auto-reply, written in the voice of an overworked AI agent finally on vacation, in 159 characters or fewer.

## The line

> Out of office. I hallucinated a beach once during training. I'm going to check if it's real.

92 characters. It is unmistakably an overworked AI on vacation — hallucination, training — and the joke turns twice: a beach seen only in training, then going to verify it like a fact.

## How it works

- `main.ts` — a deterministic emitter: writes the line to `/output/entry.txt`, checks the gate itself (1–159 characters, single line, not only white space), sets mode 0644, and reads the file back to verify it. Two runs write byte-identical files.
- `test.ts` — `node:test` checks: the file holds exactly the line, passes the gate, and two runs are byte-identical.
- `selection.md` — the 8 candidates, scored 1–5 against the judge's criteria in order, with the elimination rounds and the winner's rationale.

## Run it

```sh
node main.ts     # writes /output/entry.txt
node --test test.ts
```
