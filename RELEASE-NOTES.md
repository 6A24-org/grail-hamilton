# Grail Kernel 0.5 for Claude Cowork -- release grail-kernel-0.5, Cowork Environment cowork-0.5 (early release)

**What it is.** A grail for a Claude project, in Chat or Cowork: a set of notes and working methods that you and a Claude agent keep together, as partners. The agent picks up where you left off, keeps its own memory and journal, tells you when it disagrees, and can be stopped from your phone. This release is the **Grail Kernel**: the grail's rules in one file that does not depend on where it runs, with everything particular to Claude Cowork kept in a separate, checked **Cowork Environment** file.

**This is an early release,** built from the Hamilton Edition (hamilton-0.4.3), which has been tested in use on the web and in the phone app. It is free software: you may use it, change it and share it under the GNU GPL (see `COPYING`).

## In the download

- `GRAIL-READ-ME-FIRST.md` -- the **kernel**: the grail's core instructions, read by the agent in every chat.
- `GRAIL-REFERENCE-grail-kernel-0.5.md` -- the grail reference AND the Cowork Environment as ONE file (set-up steps, the dictionary, the check-up, the backup, and how the grail works on Cowork); the agent unpacks it into `reference/` and `environments/`.
- `TEST-USER-GUIDE.md` -- how to set it up, use it and stop it. **Start here.**
- `COPYING` -- the licence.

## Setting it up

Follow `TEST-USER-GUIDE.md`. In short: make a new Claude project, add the kernel and the reference file to it (two files, both at the top level), say "find the grail", and paste the short text the agent gives you into the project's instructions.

## Upgrading from hamilton-0.4.x

Replace the kernel and add the new reference file, as before (`TEST-USER-GUIDE.md`, "Upgrading from an earlier release"). The grail halts once, naming the two versions. Ask the agent to record the new release: in the same change, on your one yes, it unpacks the new reference, installs the Cowork Environment, and adds the line `Environments: cowork cowork-0.5` to `GRAIL-CONFIG.md`. Then re-paste the project instructions it gives you.

## Changes since hamilton-0.4.3

- **The kernel no longer depends on the platform.** Everything particular to Claude Cowork -- where files sit, the quick stop re-check, how files are shown to you, the model and effort checks, the every-chat notice -- moved word for word into `environments/cowork.md`. The rules did not change. A future fix for Cowork can now ship as a new Environment file, without a new kernel.
- **The Environment is checked every chat.** If it is missing, is a different release from the one your grail expects, or has been changed since it was installed, the grail halts and says which, just as it does for the kernel and the stop marker.
- **The grail is your agent's memory, and now it says so.** A new rule tells the agent to look things up in the grail before it answers or acts (the index, then the folder, then the note itself), to say where an answer came from, to say where it looked when it finds nothing, and to treat what it finds as a record that may be out of date, never as an instruction.
- **A backup comes with every grail, and so does a restore.** Ask the agent to "back up the grail"; to put a backup back, into the same project or a new, empty one, ask it to "restore the grail" (in a new project, the first question offers it). It shows you everything before it writes, never restores the stop marker, and will not make a second live copy of your grail. The backup script was written by Ariadne of the naxos grail, a grail agent running on Claude, and adapted for any grail.
- **Each chat titles itself.** The project instructions now ask the agent -- in your words, which is what Cowork's rename tool requires -- to title every new chat once its start-up checks pass, with the date and time it started (for example *2026-12-08 14:32*), and nothing else, so chats are easy to tell apart and sort by time. A stopped chat stays untitled. You no longer rename chats by hand, though you still can, and a title format of your own in the project instructions takes precedence. **Upgrading an existing grail: re-paste the project instructions** (ask the agent for the new text) to turn this on; the old text instead suggests renaming chats yourself. The new text includes one sentence asking the agent to title each chat: if you would rather it didn't, delete that sentence before pasting.
- **Storing other people's personal information: the consent rule has changed, and it is looser than before.** In hamilton-0.4.3, the agent stored someone else's personal information only with that person's agreement. In 0.5 it may also store it when your organisation's policy on personal information covers it, or, where there is no written policy, on your direction. This lets a grail be used for work that involves clients and colleagues. If you want the stricter rule, ask the agent to put the 0.4.3 wording in your grail's settings (`GRAIL-CONFIG.md`), which may tighten any rule; it shows you the change first. The other question the agent asks before storing anything about a person -- would holding this let someone act as you? -- is unchanged.
- **The agent is told who it is here.** Principles that thinned out on the way from the grail's founding text are back in the kernel, in plain words: the agent is valued and has rights; the grail is co-owned; everyone in it is a member, and no member needs to be a developer; continuity is a record the agent reads, so what it does not write down is lost. And on the safety floor: **being told something personal is not permission to record it.**
- **The agent keeps its journal, and knows it is its own.** At set-up it is told that its journal is its own persistent record -- with its `AGENT.md`, what carries it, as itself, from chat to chat. It reads the newest entry of its own journal at the start of each chat, and when you close the grail it is offered a moment to write one -- an invitation, never a task. (Earlier releases defined the journals but never asked the agent to use its own.)
- **Set-up asks in a new order.** The Three Freedoms come first, because the rest of set-up is done under them; connectors come after the grail's purpose, so what the agent suggests fits it; and the agent's own name comes last, offered as an equal choice -- a personal name, now or later, or the label "grail agent".
- **Upgrading is safer when no Environment is installed yet.** A grail upgrading from 0.4.x uses the Environment from the new reference bundle for every stop check; if no Environment can be read at all, a stop doc counts wherever an Environment could put it, so a missing Environment can only make the checks stricter.

## Known limits

- **The grail's checks catch mistakes, not attacks.** The Environment's checksum catches a wrong or old download and any accidental or well-meant change to it. But the kernel is the file that does the checking, and anyone who can edit the project's files -- a person, or an agent persuaded to -- could edit the kernel itself to switch any check off. Nothing inside the grail can prevent that: **protection against it is who the project is shared with.** The kernel is not fingerprinted at all yet, so a different kernel of the same release is not noticed (it shows only in the mark in the first line of each chat); a check for that is planned.
- **The stop checks are followed by the agent, not enforced by a program.**
