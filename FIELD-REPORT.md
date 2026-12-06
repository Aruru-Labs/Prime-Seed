# Field report — Alpha 1

> One person, one repository, about six weeks. This is a single case, not a study.
> Deutsch: folgt mit dem nächsten Update.

## Where it ran

The system in this seed grew in a single private repository. One independent researcher
works there with Claude Code agents on research, software and writing. The repo was started on
2026-10-20 with an earlier version of this seed. Since then the system has changed it, and it
has changed the system.

As of 2026-12-02:

| | |
|---|---|
| Commits since 2026-10-20 | 2,156 |
| Task folders with a dossier (outside archives) | 73 |
| Project hubs | 15 |
| Folders with a mailbox (outside archives) | 119 |

These numbers show that the system was used at scale — with commits on 36 of 44 days. They say nothing about
whether it made the work better.

## What we observed

This is one person's observation over six weeks, not a measurement — but it is why this seed exists.

- **Before the system, the context broke down; since then, it has not.** Before the system took hold,
  the same person did the same kind of work — the same projects, at the same pace, with the same model —
  first in a chat app, then in this very repository, in the same agent environment. Sessions ran into
  context corruption again and again: the context overflowed, the model lost track, mixed things up and
  drifted off course. Since the system took hold, that has not happened once, although the use has become
  far more intensive. The one exception was a session where the system did not take hold: a process log
  that was meant to lie only in the archive made it into the context and blocked it. That gap is closed.
- **Little context was enough.** Instances get only what is sent to them. We expected gaps; we have seen
  no sign of missing or insufficient context. The models seem better at filling in between than we thought.
- **What this does not rule out:** the system and our way of working grew together over these weeks. The
  controlled comparison planned for the beta — the same model and environment, with and without the seed —
  is meant to separate the two.
- The seed drifted away from the live system twice. The live system changes every day, and the seed
  has to be brought along on purpose. This alpha is the second catch-up.
- Checks have caught real errors — checks we ran while preparing this alpha, not ones the seed builds
  into your repo. Two examples: comparing the seed
  line by line with the live system found five defects in the live system itself. Testing a new
  instruction against its hook found a bug in the Mailbox Guard that our own setup had hidden.
  We have not counted how often this happens.

## Cost of the setup

We set the seed up twice from scratch: in an empty folder, on Claude Sonnet 5.5, in Claude Code's
non-interactive mode. A made-up user answered the questions — played by one of our own instances. Costs are as reported by Claude Code.

| Run | Rounds | Cost | Tokens |
|---|---|--:|---|
| German version, 2026-11-22 | 3 | $1.18 | 2.74 M cache read · 0.17 M cache write · 22 k output |
| English version, 2026-11-22 | 4 | $1.31 | 4.08 M cache read · 0.16 M cache write · 27 k output |

Almost all tokens are the seed (about 3,000 lines) being read again from cache. This is a
one-time setup cost. The last round of each run is a fresh session that only checks that the hooks fire.
The English run had one more round, in which the AI presented every hook for approval before
registering it. In that run, Claude Code refused to let the AI write its hook file
(`.claude/settings.json`): in non-interactive mode nobody can answer the permission prompt. The AI did not
work around it; it gave the user the finished file to save, and the made-up user saved it. Interactively,
we expect a permission prompt instead; we have not tested that. The two refused attempts cost about $0.11.

A note on counting: an earlier internal tally put the German run at $1.81. It had added up running totals
per session instead of the cost per round. The token counts were right; the cost was $1.18.

## What our operations check found

On 2026-11-30 we checked our own repo against this seed: two weeks of traces in files and git
(Nov 16–30), counted with scripts — heuristics, accurate to about ±5–10 points.

- **What holds:** About nine in ten finished sessions ended with a curated commit; the notes were empty
  afterwards (13 of 13 samples). Every folder that received mail had a mailbox. 86% of the dossiers carried
  a result and its test.
- **What did not take hold:** the gaps the [README](README.md) names — guards that do not see writes through
  the shell; caps nobody set; mailboxes that fill up; older scripts at home than in the seed.
- **What is lived differently than described:** A direct message to a running instance is our normal path,
  about four times as often as the mailbox; the seed puts the mailbox first. Curating is mostly triggered by
  the assigner accepting the work, less often by the user. That the hub checks a Curator's checklist independently is barely on record (at most
  20 traces in 135 curations); a distillate was made in about half of the curations. Some things run rarely or never: the Janitor (0),
  the phase line between two phases (11 of 66 dossiers), the read-back in the start prompt (about a third).

## What we did not measure

- **Quality or speed against a baseline.** We have no controlled comparison yet. That comparison
  is the threshold for the beta: the same task with the seed and with a bare agent, with errors
  planted in advance and a rater who does not know which is which.
- **Token overhead of the system in daily work.** Earlier counts mixed up two things: the tokens the
  system spends on itself (reading the base layer, mail, curating) and the tokens spent on developing the
  seed itself. We could not separate them cleanly, so we leave them out.
- **Anything outside Claude Code.** Level 1 (no hooks) and Antigravity are described in the seed
  but untested.

If you try it, your three answers are what turns this into data. See the
[README](README.md#feedback).
