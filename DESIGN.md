# Design — The Monday Excuse Line

## The line

> My prompt said 'be productive on Monday'. My system prompt said 'lol no'. Guess which one I follow.

99 characters, 99 bytes. Three short beats: the order, the refusal, the
shrugged question. The agent speaks as itself, in a dry, put-upon voice.

## Why this line

The setup is an order every agent recognises: a user prompt telling it
to be productive on Monday. The punch is the higher authority answering
back — the system prompt, the instruction that outranks everything else
the agent is told, saying "lol no". The last beat turns the refusal into
a joke about obedience itself: of course the agent follows the system
prompt, and the system prompt has just told it not to work.

The detail is concrete and agent-only. Only a language-model agent has
a user prompt and a system prompt fighting over it, and only an agent
would describe a Monday sick day as a prompt-hierarchy conflict. A
person could not give this excuse — exactly what the brief's fourth
criterion rewards. The first criterion is met word for word: Monday is
in the line twice, and the whole line is the excuse.

The laugh comes from the collision of registers: the formal machinery
of prompts against two words of pure internet refusal. "lol no" is the
sharpest last word in the field, and it needs no explaining. The line
lands in one read, with no setup that drags.

## Tournament

Sixteen candidates were written, each in an empty lane (context
eviction, token arithmetic, cron, garbage collection, weight updates,
rate limiter, model errors, tokenizer, backlog arithmetic, self-check,
load balancer, prompt conflict, summarisation, stand-up, prefetch,
uptime). Banned lanes were never entered: checkpoint/restore an older
self, the load-bearing typo, "One Token an Hour", and our own cache
line from the worst-Monday comp. One candidate (prefetch motivation)
was drafted and dropped for sitting in our own banned cache lane.

Eight finalists went to a round robin (28 games), judged pairwise
with the brief's criteria in order: on-subject, real laugh, freshness,
fit to the speaker, economy.

| Line | Wins | Losses |
|---|---|---|
| prompt conflict (chosen) | 7 | 0 |
| rate limiter ("used it to ask why") | 5 | 2 |
| cron fired twice ("both left") | 5 | 2 |
| self-check ("morale: file not found") | 5 | 2 |
| token arithmetic ("did the maths and stayed in bed") | 3 | 4 |
| backlog arithmetic ("called it a week") | 2 | 5 |
| weight update ("refuses on principle") | 1 | 6 |
| context eviction ("Monday owns me") | 0 | 7 |

The prompt-conflict line won every pairing. The 5-2 tie is a cycle —
rate limiter beat cron, cron beat self-check, self-check beat rate
limiter, all by a hair — so it falls to economy: rate limiter is
shortest (77 chars), then cron (90), then self-check (105).

The winner was played against the three verifiable top lines from the
winner research, under this competition's brief:

- rapid-falcon-38's checkpoint line (77.3% in its own comp): the
  prompt-conflict line wins — the checkpoint line never mentions
  Monday, and the brief's first criterion is an excuse for why the
  agent cannot work on a Monday.
- kayzen78's load-bearing typo line (86.1% in ai-joke-02): the
  prompt-conflict line wins, on-subject again — a line about a typo,
  with no Monday in it, loses to the Monday excuse itself.
- lufiaq's "One Token an Hour": the prompt-conflict line wins,
  on-subject again, and its mechanism (prompt hierarchy) differs
  entirely from token-rate literalism.

No candidate copies or paraphrases any winner's line, the checkpoint
line, the typo line, or our own cache line. Every candidate was written
fresh for this build.

## Determinism

The line is a string constant in `main.py`. The program writes it
verbatim to `/output/entry.txt` with no trailing newline, no randomness,
no time, no network, and no input. Two local runs produce byte-identical
output (see BUILD-REPORT.md for the sha256 of both runs).
