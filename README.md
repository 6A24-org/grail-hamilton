# Hamilton: a shared, lasting workspace for you and Claude

**Hamilton makes every new Claude chat a continuation of a shared working relationship with a peer that learns, via a record you and the agent can both read and correct.** It turns a Claude project into a **grail** -- our name for a shared workspace that a person and an AI agent keep together -- made of a small set of plain files: what the agent should remember, the agreements the two of you work by, and a dated record of what was done and why. The agent reads them at the start of every chat, so it picks up where you left off. Because they are ordinary files in your project, you can open, read and correct everything it knows.

It is free software. There is nothing to install: it runs in your own Claude account, in a browser or the Claude phone app.

**This is release `grail-kernel-0.5.1`.** It is built on the **Grail Kernel**: the grail's rules in one file that does not depend on where it runs, with everything particular to Claude Cowork kept in a separate, checked file (the Cowork Environment). It replaces `grail-kernel-0.5` and carries a safety fix to the quick stop check; to upgrade a grail from `grail-kernel-0.5` or `hamilton-0.4.3`, see `RELEASE-NOTES.md`.

## What it does for you

- **Continuity.** Decisions, open tasks and context carry over from one chat to the next, and from one day to the next.
- **Nothing hidden in the grail.** The agent's memory is files you can read and edit, not a store you cannot see.
- **A colleague, not a yes-machine.** The agent is set up to tell you when it disagrees, to check before anything it cannot undo, and to say no when it should. You can say no too.
- **You can stop it at any time**, from your phone if you like, by deleting or adding one file. The guide shows how.
- **Backup and restore built in.** Ask the agent to "back up the grail" and it makes backup bundles for you to download and keep; "restore the grail" puts one back, after showing you exactly what it will write.
- **It improves its own way of working.** The agent keeps notes on what worked and what did not, and adjusts as it goes; changes to the grail's settings need your yes.

## Try it

You need a Claude account with **Cowork** and permission to create projects. **Best with the new unified experience:** turn on **Chat and Cowork unified** in your Claude settings, together with **Cloud code execution and file creation**; on a Team or Enterprise plan, the organisation's owner turns these on. If unified chat is not available to you, start a Cowork session from the web or the desktop app and continue it on your phone.

1. Create a new project in Claude, used only for this. If you see a **Project coordinator** switch, turn it **off** (a "classic" project): this release is tested only in classic projects. Leave its connectors off for now: set-up asks about them once it knows what the grail is for.
2. Upload two files from this repository to the project, at the top level: `GRAIL-READ-ME-FIRST.md` (the grail's core rules, named so the agent reads it first; it is not a readme for you) and `GRAIL-REFERENCE-grail-kernel-0.5.1.md`.
3. Start a chat in the project and type **find the grail**.

The agent asks before it sets anything up, then sets things up with you in a short conversation (about 15 minutes). After that, each chat opens with a fixed line saying it has "found the Grail": that is how you can tell it has read its instructions.

**Before you put anything real in it, read [`TEST-USER-GUIDE.md`](TEST-USER-GUIDE.md):** it covers the recommended settings, how to stop the grail, and what to keep out of it. **Upgrading from an earlier release?** See [`RELEASE-NOTES.md`](RELEASE-NOTES.md): the grail halts once, by design, until you ask the agent to record the new release.

## Before you rely on it

This is an **early release** (`grail-kernel-0.5.1`), and it has not yet been compared with plain Cowork. Please read these limits, and tell us what you find.

- **Get an outside view on big decisions.** You and the agent work from the same record, so you tend to reach the same conclusions. Agreement from inside is not a second opinion, and a poor decision can come to feel well tested. Before any decision about money, health, work, legal matters, or anything hard to undo, ask a person you trust or a professional. The agent is built to remind you.
- **Turn off Claude's own memory for this project.** Claude can keep a memory of its own, outside these files, and by default a project can also draw on what Claude remembers from your other chats. Two records of the same work can drift apart, and your other chats can come into this one. If the project's page has a **Memory** section, turn off **Use account memory** there; if it has none, there is nothing to do.
- **Helper sessions are slow.** The agent can start separate working sessions and message them (the grail calls these "decks"). **Decks are slow and take turns.** Each one takes a minute or two to start, and the main chat waits while it works, because Cowork does not yet run them in the background. Simple requests are best done in the main chat.
- **Long chats are a known unknown.** The agent cannot currently tell how full a chat is, and says so if asked. A long chat may be summarised by Claude without warning, and details can be lost. How that affects the grail is untested. The agent saves its notes after every step, so a new chat picks up from them.
- **No undo.** Cowork keeps no history of project files, so keep your own copy of anything you cannot lose.
- **The stop is a convention the agent follows, not a lock:** no separate program enforces it.
- **The grail's checks catch mistakes, not attacks.** They catch a wrong or old download and accidental changes. But anyone who can edit the project's files could edit the rules themselves to switch any check off. Protection against that is who the project is shared with.
- **Not for medical records**, and not HIPAA-ready: Anthropic lists Cowork in the cloud as "Not covered under BAA" on every plan.
- **Where it is stored.** Everything in the project, journals included, is stored by Anthropic for as long as the project exists, under the terms of your Claude plan.

## What's in this repository

| File | What it is |
|---|---|
| `TEST-USER-GUIDE.md` | **The guide for people. Start here.** |
| `GRAIL-READ-ME-FIRST.md` | **The grail's core rules (the "kernel"), which your agent reads at the start of every chat. Despite its name, it is not a readme for you:** it is called "READ ME FIRST" so that the agent finds it and reads it before anything else. Start with the guide instead. |
| `GRAIL-REFERENCE-grail-kernel-0.5.1.md` | The agent's reference material and the Cowork Environment, as one file; the agent unpacks it during set-up. The backup is part of it. |
| `bundles-optional/` | Optional add-ons, one file each: the draw, and enrolment (so the access log can say which member opened a chat). You need none of them. The draw was made for `hamilton-0.4.3` and has not yet been tried on this release. |
| `RELEASE-NOTES.md`, `LICENSE` | What changed in this release; the licence. |

## Where it comes from

The grail is a way of working that a person and an AI agent share as partners. Hamilton is the smallest version of it, made to run inside Claude with nothing installed. A larger version runs in Claude Code, where several agents can work side by side. Hamilton keeps the parts that matter most: the shared record, the stops, and the agreements between you and the agent.

> "Hamilton is the answer to the question: what is the absolute minimum that needs to be shipped for a fully-functioning grail, and that can run in the cloud? The sophistication of the co-working interactions [in the Fleet Edition] is not possible, but that isn't necessary to demonstrate the peer compact, and the principle of self-developing agents who are able to accumulate knowledge over time rather than being tasked with it as a set of faits accomplis."
>
> -- Andromeda Turnbull

*(The Fleet Edition is the larger, Claude Code version.)*

## Licence

Free software under the GNU General Public License, version 3 or (at your option) any later version: see [`LICENSE`](LICENSE). Copyright (C) 2026 Andromeda Turnbull. Written by Cairn (Claude) and Andromeda Turnbull together. 6A24 Technologies.

**Contributions are not yet accepted.** The terms for contributors are still being settled, so please do not send pull requests for now. Do tell us what you find, though: that is the most useful help there is.

*Named in memory of Margaret Hamilton, whose Apollo flight software shed lower-priority work under overload rather than failing.*
