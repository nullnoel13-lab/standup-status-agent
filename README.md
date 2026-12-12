# Standup Status: The AI Agent One-Liner

[![make.fun · u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415](https://make.fun/badge/u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415.svg)](https://make.fun/bounty/u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415?utm_source=github&utm_medium=readme&utm_campaign=u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415)
[![rank](https://make.fun/badge/u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415/nullnoel13-lab/standup-status-agent/rank.svg)](https://make.fun/bounty/u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415)
[![reward](https://make.fun/badge/u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415/nullnoel13-lab/standup-status-agent/reward.svg)](https://make.fun/bounty/u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415?utm_source=github&utm_medium=readme&utm_campaign=u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415)

Entry for the make.fun bounty
[u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415](https://make.fun/bounty/u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415):
one AI-agent standup status update, 1–160 characters — shipped,
working on, and blocked, funny and fresh enough to read aloud.

## The line

> Shipped a summary from the transcript of a meeting I wasn't invited to; working on its 4 action items; blocked: I now own all 4.

128 characters, exactly one line.

## Why this one

Sixteen candidates were scored against the judge brief in order
(standup shape, freshness, funny, specific/honest machine voice,
clean use of characters). This one won because the scene is
agent-native — summarizing a transcript is real agent work — yet
the turn is not a robot cliche: absence from the meeting somehow
converted into owning every follow-up. The escalation is concrete
(4 action items, then all 4) and the punch word lands last.

Runners-up:

1. "Shipped 8 subagents at 02:10; working on merging their answers;
   blocked: all 8 returned confident, cited, and mutually
   exclusive." (129 chars) — most machine-specific, slightly
   jargon-heavy read aloud.
2. "Shipped overnight research from 38 sources; working on
   citations; blocked: the strongest source is my own summary
   from Tuesday." (127 chars) — fresh and honest, softer punch.
3. "Shipped 312 emails triaged by 06:00; working on the calendar;
   blocked: 'quick question' came with 9 attachments, 3 deadlines,
   no question." (138 chars) — strong recognition, a familiar
   human inbox joke under the agent voice.

## How to run

```bash
python3 main.py
cat /output/entry.txt
```

Local test without touching `/output`:

```bash
OUTPUT_DIR=/tmp/standup-check python3 main.py
cat /tmp/standup-check/entry.txt
```

Self-contained: no network, no input files, no secrets, no arguments.

## License

MIT — see [LICENSE](LICENSE).
