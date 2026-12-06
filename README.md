# Prime Seed — Alpha 1

**One file you drop into a repo. Your AI reads it and builds itself a way of working:
four phases, a context system, and checks meant to catch what a single session misses.**

> **Alpha.** We have used it in one repo for six weeks. We have not measured it against a baseline yet.
> It will change. Read the [field report](FIELD-REPORT.md) for what we know and what we don't.
> Deutsch: folgt mit dem nächsten Update.

## What it is

`Prime-Seed.md` is written for an AI coding agent (Claude Code, Antigravity, or similar).
You put it into a repository and tell the AI to build. The AI asks you a few questions about
you and your repo, then creates the system: a base layer — `AGENTS.md` and `Handbook.md`, the rules
every instance reads first —, skills for its roles, and seven Python scripts, five of which run as hooks. They
keep an overview of open questions, show each instance its unread mail, warn when notes grow past a set cap
and block git commands that would sweep away someone else's work.

What you get is a way of working that splits every piece of work into four phases, each with
its own role:

| Phase | Role | What it does |
|---|---|---|
| Understand | **Consultant** | talks with you until the goal is clear, argues back, writes a short paper |
| Plan | **Loader** | turns the paper into a task another instance can start cold: one result, one test |
| Work | **Worker** | first repeats back its understanding, then builds that one result, reports when it snags |
| Hand over | **Curator** | when you are done: sorts what the session learned into core, mail and archive, then commits |

Around the phases sits the context system — the part we think matters most:

- **Little context, sent on purpose.** Instances do not read everything. What one knows and
  another needs travels as a message, into a mailbox in that instance's folder.
- **Living context and core.** A session's working memory is allowed to fade. What must stay
  becomes a *core* line: one claim, with source and date.
- **Markers.** `{RISK}`, `{TODO}`, `{ASSUMPTION}` and a few more mark what is uncertain or open.
  A hook collects every open question in the repo into one overview.
- **The tree is the map.** Folders mirror who works for whom, so you can see where work lives.
- **Built to learn.** Instances log what helped or got in the way. A CEO role reads the log
  and proposes changes — which you approve.

Large projects get a **Hub** that cuts tasks and runs several workers in parallel.
**Librarian**, **Web Librarian**, **Investigator** and **Janitor** are on call for reading,
web research, hard bugs and compressing old notes.

## What's different

Clarify → plan → build is common ground by now; Spec Kit, Kiro, BMAD and others do it too. Three things
we did not find elsewhere in a market search in November 2026 — each tried out, none measured yet:

- **A role for the hand-over.** The Curator is a phase of its own: when a session ends, it sorts what the
  session learned into core, mail and archive while the context is still there. Elsewhere we found
  mechanics for this (a progress file, a hand-off command), not a role.
- **Mail instead of one big knowledge file.** An instance gets what another instance knows it needs,
  in its own mailbox. Nobody reads a growing file of everything.
- **Markers, collected by a hook.** `{RISK}`, `{TODO}`, `{ASSUMPTION}` are written inline, where they
  arise; a hook gathers every open one into a single overview.

Whether this beats a bare agent is the measurement we plan for the beta.

## Three modules

Alpha 1 builds the whole. It consists of three parts that will come separately with the next versions —
one after the other —, so you only fetch what you need:

| Module | what it does | where it stands in the seed |
|---|---|---|
| **Roles and four phases** | Clarify, plan, build, hand over: Consultant, Loader, Worker, Hub, plus Librarian, Investigator and Janitor | Handbook › Phase work, Delegating · the skills |
| **Context system and grammar** | What an instance knows, where it flows and what stays: core, notes, mailbox, archive and the Curator; tags and markers | Handbook › Context, Messages · `AGENTS.md` › Tags and markers · Curator · Marker Collector, Core Guard, Mailbox Guard, Hop Counter, Distillate |
| **Recursive base layer and protection** | The system learns from its own use — chips at the start, log, CEO, board, casebook — and protects what carries it | `AGENTS.md` › Principles 4, Laws · CEO · Board Tally, Tree Shield |

You can already choose the scripts one by one: Alpha 1 also runs entirely without hooks, and your AI shows you
every hook before it switches it on — you say yes or no.

## Get started

**You need** an AI coding agent on a capable model (Claude Sonnet, Gemini Pro or stronger), git and
Python 3.

1. **Start with an empty folder or a fresh repo.** Alpha 1 builds only there: if it finds files
   already — a `CLAUDE.md`, an `AGENTS.md`, hooks or code —, the AI stops and shows you what it found.
   The seed creates around 30 files and several hooks.
2. Copy [`Prime-Seed.md`](Prime-Seed.md) into the repo (a German version follows with the next update)
   and start your AI agent in the repo root.
3. Say: **"Read Prime-Seed.md and build."**
4. Answer its questions. It suggests an answer for each one, so you can mostly say yes or change a word.
   Before it builds, it tells you what it records about you and where (below); you can decline any of it.
   It shows you each hook and asks for your approval. Your agent may also ask for permission to
   write its hook file (in Claude Code: `.claude/settings.json`) — allow it, or save the file the AI shows you.
   To switch the hooks off later, remove them from that file.

**What is recorded about you** — all local, outside git, and you can decline each part: your private profile file (who you are, how you work; every instance reads it) · distillates of your sessions (your words verbatim, the answers in full), stored next to the transcript where your environment keeps sessions — in Claude Code under `~/.claude/projects/`, so outside your repo. The log, on the other hand, is seen by git: a case in it about working with you describes what happened in the work — the answer, the question that got lost —, not you as a person.

Afterwards you work by bringing a project: the Consultant starts. When a session is done, say so —
in any words —, and the instance curates.

**Cost of the setup.** In our two test builds on Claude Sonnet 5.5, setting the system up cost
**$1.18** (German version) and **$1.31** (English version), as reported by Claude Code. Almost all
tokens were the seed being read again from cache. Your numbers will differ.

## What is missing — and what is untested

- **Untested:** level 1 — agents that cannot run hooks, where the instances do the hooks' work by
  hand — and Google's Antigravity CLI. The seed has instructions for both, but we have only built it
  on Claude Code (level 2).
- **Not in this alpha:** building into a repo that already has files — Alpha 1 stops there. The way in
  for existing repos comes with an update.
- **Not in this alpha:** the Reviewer role, a Manager for many projects, and a personal
  front desk between you and the tree.
- **Not measured:** whether it makes AI work better. We believe it does, from six weeks of use.
  That is not a measurement.

**Known gaps** — found when we checked our own repo against the seed on 2026-11-30. The seed names them to
your AI as well, so it tells you about them while it builds:

- **The guards see only the AI's write tool.** What is written through the shell (`>>`, `sed`) escapes them —
  in our repo, most writes to mailboxes and cores. The Hop Counter and Core Guard then rarely report; the
  marker overview is recounted when it is read with the read tool.
- **A cap on growing context applies only once a hub sets one.** None of ours did; some hub cores grew tenfold in two
  weeks without a signal.
- **Mailboxes do not empty themselves.** Read mail is often relabelled instead of cut out, and mail to
  instances that never start piles up. The Mailbox Guard counts only unread mail, so it does not notice.
- **The scripts are new.** They were sharpened for this alpha and tested in probe repos; our repo ran older
  versions day to day.
- **An intended way into the internet, no block.** The Web Librarian reads the web for the others, the
  Investigator goes in itself; Alpha 1 does not ship a block for the other instances.
- **Small requests often skip the phases.** "I'd like a small script" gets built right away, without a
  result sentence and test — for small work that is often fine. Whoever wants the chain says "new project".
- **Without hooks the guards measure late.** At level 1 the Hop Counter and Core Guard run only at
  wrap-up, by hand; until then a message is passed on uncounted, and a core may already have grown.
- **Mail at the very first start.** A freshly started Worker without an ID file is shown its mail by the
  Mailbox Guard only on resuming; a successor started by hand, whom you only tell "carry on", takes on
  no role. With the start prompt both work: it gives the role, and at the start every instance fetches its mail.
- **Two parts rarely took hold for us.** The Hub hardly checked a Curator's check list independently, and a
  distillate came about in roughly every second curation (field report). Hub and Curator are rewritten for this; it is not yet proven.

What held up in daily use: the chain of work (paper → task → worker) and curating at the end of a session —
about nine in ten finished sessions ended with a curated commit.

**Roadmap** — one piece per update:
Closing the gaps above (catching shell writes, a default cap, a Mailbox Guard that also reports read mail
and size, a web gatekeeper, a nudge for the Plan step at the first prompt) · the three modules
separately, one after the other · A way in for existing repos · Reviewer · Manager · a personal front desk, generalised with defaults you adjust · a controlled measurement as the
threshold for beta (the same task with the seed and with a bare agent, with planted errors and a blind
rater) · a video walkthrough.
Each update is a new version of `Prime-Seed.md`. The seed builds a repo from scratch; a way to
bring an already built repo up to a new version does not exist yet.

## Feedback

This is what we need most. Open an issue with the **Feedback** form and answer three questions:

1. What *kind* of work do you use it for? (The kind is enough. We don't need to know what you built.)
2. Where did it snag?
3. Do you keep using it?

Your experience in your own repo is what turns our report into data.

## About this repo

- **Version:** Alpha 1, git tag `alpha-1`. What changes from version to version is in the
  [changelog](CHANGELOG.md).
- **Where:** the same files are on GitHub (https://github.com/aruru-labs/prime-seed) and on Codeberg (https://codeberg.org/aruru-labs/prime-seed). We read issues on both.
- **What runs on your machine:** seven Python scripts, standard library only. They read your repo and your
  agent's session transcripts, write inside your repo — only the session distillates go outside it, next to your agent's transcripts (Claude Code: `~/.claude/projects/`) — and call `git`; none of them opens a network
  connection. They are printed in full in the appendix of the seed;
  read them before you approve the hooks.
- **Pull requests:** welcome for typos and script bugs. For anything larger, please open an issue first,
  so we can talk about it before you put in the work.

## License

[MIT License](LICENSE) — the seed, and everything it builds in your repo. Use it, change it, share it,
also commercially; keep the copyright notice. Contributions are accepted under the same license.
