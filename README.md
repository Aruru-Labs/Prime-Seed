# Prime Seed — Alpha 1

**A complete, general-purpose AI workflow in one file. Your AI unpacks it, builds it herself and tailors
it to you and your repo — through a few questions, or your own wishes. Its main features: a four-phase
system for attention management, a two-tier context system for context minimization, and a built-in
self-diagnosis through which the system corrects itself — under your supervision.**

> **Alpha.** Grown and used daily since October 2026, on long-running projects. A controlled baseline
> measurement is next — the [field report](FIELD-REPORT.md) has what we have seen so far.
> Deutsch: folgt mit dem nächsten Update.

## Heads-up: the context system takes some nerve

Before I steal your time: this is the part you should know first. It won't be for everyone.

The system keeps far less context than you are used to. An instance only saves what fits one of the
system's markers — risk (`{RISK}`), key fact (`{KEY}`), your task (`{TODO}`), deferred task (`{OPEN}`), assumption (`{ASSUMPTION}`), dead end (`{DEAD}`), number (`{VALUE}`), coupling (`{COUPLING}`), stopgap (`{PATCH}`), approved (`{FIX}`), intended block (`{LOCK}`). Everything else goes to the archive.
The first time I used it, that felt scary: *"Oh gosh, it will miss something."* It didn't. In my repo the
working context shrank to around 70 to 90 percent less — and in months of daily use I
have not found a single gap I could trace back to the system. Before, with the AI keeping its own "natural"
context, gaps and confusion were routine. Research points the same way: a 2026 study from ETH Zürich found that
context files generally do not raise task success but add over 20 % inference cost
([Gloaguen et al.](https://arxiv.org/abs/2602.11988)).

Nothing is thrown away. Your context lives in layers:

- **Core** — only the marked essentials, one line each, with source and date.
- **Living context** — notes and messages the instances pass to each other, used and then let go.
- **Archive** — everything else, and everything old. A cheap Librarian role searches it when needed —
  so far, never really.
- **Git history** — of course.

This is my personal workflow, built from the start to be used by others, and I keep improving it. If you try
it, I'd love to hear how it went for you and what thoughts, complaints or ideas you have.
I would be happy to hear from you!

## The system at a glance

```mermaid
flowchart LR
    U([You]) -->|idea or project| C

    subgraph P["① Four phases — roles"]
        direction LR
        C[Consultant<br/>understand] --> L[Loader<br/>plan + test] --> W[Worker<br/>build] --> K[Curator<br/>hand over]
    end

    subgraph X["② Context system"]
        direction TB
        LC[Living context<br/>notes · mailboxes] -->|sieve: what carries?| CO[Core<br/>marker lines]
        LC -->|the rest| AR[(Archive · git)]
        CO --> MO[Marker overview<br/>every open RISK · TODO · ASSUMPTION]
    end

    subgraph S["③ Self-adjustment"]
        direction TB
        CH[Chips & cases<br/>each station rates the one before] --> LG[Log] --> CEO[CEO round<br/>board · casebook] -->|proposal| U2([Your yes])
        U2 --> BL[Base layer · roles · docs]
    end

    W -. messages .-> LC
    K -->|curates| LC
    C & L & W & K -. chip on arrival .-> CH
    BL -. the next round works with it .-> P
```

Four parts, one loop: **the phases** do the work, **the context system** decides what each instance knows,
**the self-adjustment** watches both and improves them — but only through you —
and the **multi-agent system** gives your agent swarm an emergent structure.

## What is different

Phased workflows, role-based agents and instruction files are common ground by now. What this seed adds:

1. **A context system built on markers — the heart of it.** Instances keep only what fits a marker:
   a risk, a key fact, an open task, an assumption, a dead end. The core becomes a checklist an AI can go
   through yes/no, without noise; short-lived knowledge travels as messages and fades; the rest goes to the
   archive. As far as we know, this is the one part that has not been widely adopted yet.
2. **Attention management through layered roles.** The whole system is built around the Worker: it gets one
   prepared task and nothing else to watch out for. Everything around it — Consultant, Loader, Hub, Curator —
   exists so that the Worker can put its full attention on the task.
3. **A check system woven through the layers.** Every hand-over is a check: each instance reads what it
   receives cold and rates the station before it. The ratings feed a CEO round that proposes improvements,
   and nothing changes the workflow without your yes.
4. **Multi-agent management out of plain files.** Folders mirror who works for whom, every running instance
   has an ID card in its folder, and mailboxes carry what one needs from another. No server, no framework — the
   tree is the map, and you can read the whole organisation in your file browser.

In our own daily work the difference was night and day. Before the system, on the same kind of projects
— some of them the same projects — I had to step in and fix the context well over a hundred times; since then,
practically never. A bare agent simply collapses once a long-running project grows past a certain size — that was
still true with the strongest models we used. With the seed, it keeps going. A controlled measurement against a
baseline is next.

## ① Four phases, each with a role

Every piece of work runs through four phases — at large scale as separate instances, at small scale inside one.
Each phase is a **role**: a skill written as a place in the chain, not as a single trick.

| Phase | Role | What it does |
|---|---|---|
| Understand | **Consultant** | talks with you until the goal is clear, argues back, writes a short paper |
| Plan | **Loader** | turns the paper into a task another instance can start cold: one result, one test |
| Work | **Worker** | first repeats back its understanding, then builds that one result, reports when it snags |
| Hand over | **Curator** | when you are done: sorts what the session learned into core, mail and archive, then commits |

Large projects get a **Hub** that cuts tasks and runs several workers in parallel.
**Librarian**, **Web Librarian**, **Investigator** and **Janitor** are on call for reading,
web research, hard bugs and compressing old notes.

## ② The context system — the part to pay attention to

**The one thing you need to know as a human:** at the end of a session, let the instance wrap up before you close
it. Just say so — "wrap up", "done for today", any words. That is when the Curator runs and nothing gets lost.

**While working,** the Worker jots down everything noticeable on its notes, without thinking twice — add and
forget. **When it is done,** the Curator runs it all through three layers:

1. **Core — the marker system.** A small set of markers covers what an AI usually needs to know about its
   context: `{RISK}` what can break · `{KEY}` what a lot builds on · `{TODO}` what you have to decide ·
   `{OPEN}` what the AI deferred · `{ASSUMPTION}` what it guessed · `{DEAD}` what was tried and failed ·
   `{VALUE}` numbers everyone needs · `{COUPLING}` what moves together · and a few more. One line per claim,
   with source and date. This turns context into a checklist — almost a spreadsheet — that an AI goes through
   yes/no, without noise. The structure itself steers attention the shortest way to the right place: *What is
   risky? What carries? What's next? What is only assumed? What not to try again?* AIs work well in it.
2. **Living context — the messages.** What one instance knows and another needs travels as a message into
   that instance's mailbox, compacted to the relevant part. This layer is at once the coordination system, the
   sorting system and the home of everything short-lived: the instances keep it alive while it is needed, pass
   it on, and it leaves no trash in your files.
3. **Archive — everything else.** Whatever does not carry the work goes here, with a pointer; git keeps the
   history on top. A cheap Librarian role searches it when needed.

**The tree is the map.** Folders mirror who works for whom, so you and every instance can see where work lives.
**Guards** — hooks show each instance its unread mail, warn when notes grow past a cap, count how many hands a
message went through, and block git commands that would sweep away someone else's work.

And once more, because it matters: **let the instance wrap up before you close it.**

## ③ Self-adjustment — how the system corrects itself

The workflow does not rewrite itself on the fly. It changes in rounds, and you decide:

1. **Chips.** Every instance that takes over work first reads what it received — cold — and rates the station
   before it in one line: *helped* or *hindered*, and why. Rules, hooks and tools get rated the same way.
2. **Cases.** When something goes wrong or is saved at the last minute, the instance writes a short case.
3. **The CEO round.** When the log is full, a CEO role reads it, tallies the chips on a board, sees where
   *hindered* piles up and proposes changes — to a role, the base layer or a document.
4. **Your yes.** Nothing is changed without it. You can approve each change, or let routine ones through —
   as much automation as you want.

So every hand-over is also a check, and every check feeds back into the next round.

## What we are working on

No promises — just where our attention is now:

- **More self-checking.** Checking is most of the work for most people who build with AI, and it was for me.
  I want to bring ideas, not proofread. The next steps automate more of it, intelligently.
- **Context experiments.** Assembling each instance's context into one short page before it starts,
  from the markers and mailboxes — and measuring whether it helps.
- **Closing the known gaps** below, and shipping the three modules separately.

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
- **Untested with GPT models:** the mail system may grow out of hand with models that network very
  eagerly. This is an assumption from studies and related tests, not a measurement.
- **Not yet measured under controlled conditions:** our evidence is months of daily use on real projects
  (above and in the field report). The baseline comparison is planned for the beta.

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

Each update is a new version of `Prime-Seed.md`. The seed builds a repo from scratch; a way to
bring an already built repo up to a new version does not exist yet.

## Feedback

This is what we need most. Open an issue with the **Feedback** form and answer three questions:

1. What *kind* of work do you use it for? (The kind is enough. We don't need to know what you built.)
2. Where did it snag?
3. Do you keep using it?

Your experience in your own repo is what turns our report into data. And if you just want to tell us how
you built your own workflow — open an issue for that too. We read every one.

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
