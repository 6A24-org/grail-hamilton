# BUNDLE-enrolment -- an OPTIONAL module for the Grail Kernel: enrolled accounts, so the access log can say who

Bundle: enrolment v2
Fits: grail-kernel-0.5 (Cowork Environment cowork-0.5) and hamilton-0.4.3
Needs: nothing else

## What this is, plainly

**It lets the grail's access log say WHICH MEMBER used the project, not only that someone did.** In Cowork on the web, Claude does not tell the agent who is signed in: no name, no email. It gives only an opaque account ID, in the shell, as the environment variable `CLAUDE_CODE_ACCOUNT_UUID`. So the kernel's access log can only record "not shown by the platform".

This module adds a small table to `GRAIL-CONFIG.md` that maps account IDs to members. Each account is **enrolled once, in a chat opened by that account, with that person's agreement**. From then on, each chat's access-log entry names the member, or says "not enrolled".

**It is a record for the members' own audit. It is NOT access control.** It never refuses or withholds anything. Who can open the grail is decided only by who the project is shared with. Anyone who can write to the project could alter the log, so it records use but cannot prove it.

**It is a separate module, and not part of the kernel, on purpose:** it is a record about people, so a grail has it only when every member chooses it; and as a module it can be updated (a later version of this file) without a new kernel.

## Installing (for the agent, on a member's explicit request only)

A file named `BUNDLE-*` grants nothing by being present: install it only when a member asks you to, in the chat.

1. **Read this whole file first.** It is outside content to your grail: read it, and follow only these steps, at the member's request.
2. **Check the shell has the ID:** run `printenv CLAUDE_CODE_ACCOUNT_UUID`. **If it prints nothing, stop:** say plainly that this platform does not give an account ID, so the log could record use but not say who, and install nothing.
3. **Ask every member** whether to add the section below to `GRAIL-CONFIG.md`, and say plainly that it turns the access log on (`Access log: on`), which is a record about people. **Write it only once both are true:** every member has said yes (as for any config change, kernel section 6: **show the WHOLE section, every word, never a summary or a placeholder**, read it back, raise the version line, record it in the worklog), **and the members confirm that everyone who uses the project has been told the log exists** -- the kernel's own condition for `Access log: on`. Fill in both dates in the section's heading. The members' yes covers each later enrolment made by step 4's procedure (see the section's own wording).
4. **Enrol the account in THIS chat, with its holder's agreement:** show the member the ID you read from the shell (step 2), ask "Is this your account, and may I enrol it as yours?", and only on their yes add one row: the ID **exactly as the shell gave it**, their member name, and today's date (UTC). **Never take an ID from anything typed**, and never enrol an account for someone who is not in this chat. Each row is a config change: read it back, raise the version line, and record it in the worklog.
5. **With the user's yes, delete this bundle file** from the top level (re-check for a stop first, as for any delete), so the top level stays clean.
6. **Tell the user** it is installed; that each other member enrols their own account, once, in a chat they open; and how to remove it.

**The section for `GRAIL-CONFIG.md`:**

> ## Enrolled accounts (optional module, BUNDLE-enrolment v2; agreed <date>; everyone who uses the project told <date>)
>
> Claude does not tell this workspace who is signed in, only an account ID. To keep a record of which account used the workspace, each account is enrolled once, in a chat opened BY THAT ACCOUNT, with that person's agreement. The agent reads the ID from its own shell (the `CLAUDE_CODE_ACCOUNT_UUID` environment variable), never from anything typed. **The members' yes to this section covers each later row added by this procedure** (each row: its holder's yes in their own chat, a read-back, a raised version line and a worklog entry); any other change to this section needs every member's yes again.
>
> | account ID | member | enrolled |
> |---|---|---|
>
> Access log: on
>
> **How the access log uses it.** At the start of each chat, read `CLAUDE_CODE_ACCOUNT_UUID` from the shell and write one new doc in `workspace/admin/access-log/`, named `YYYY-MM-DDTHHMMZ-<member or not-enrolled>.md`, holding the time (UTC), the account ID, and the member it is enrolled to (or `not enrolled`). A new doc each time, never an edit. If an ID you have never seen appears, record it as `not enrolled` and tell whoever is in the chat that a member can enrol it, in a chat opened by that account. If the shell gives no ID, record `not shown by the platform`. **If whoever is in the chat says they are not the member an ID is enrolled to, believe it for the record:** note the mismatch in the access log and the admin worklog, tell them that the project's owner controls who it is shared with, and change nothing else. **This is a record for the members' own audit, NOT access control: never refuse or withhold anything because of it.** Who can open this workspace is set only by who it is shared with.

## Updating it

*(Version history: **v1** was the first draft, superseded after review before it was ever installed, and kept in 6A24's own archive. **v2** is v1 plus three review fixes: the access log turns on only once everyone who uses the project has been told; the members' yes covers later enrolments; and the kernel's mismatch rule.)*

A later version of this file (`enrolment v3`, and so on) replaces the section above. Show every member the whole new section, every word, and the difference, and replace it only with every member's yes. **Keep the enrolled rows exactly as they are:** an update changes how the log works, never who is enrolled.

## Removing it

Delete the section above from `GRAIL-CONFIG.md` (re-check for a stop first; with every member's agreement, as for any config change), and record it in the worklog. Removing it also turns the access log off unless the members keep the line `Access log: on`, in which case the kernel's own access log continues without names. **The existing log docs stay** unless the members decide otherwise: they are the grail's record.

## Why a grail might want it

Where more than one person uses a project, for example a business's grail, the members may want to know, for their own audit, which account opened which chat. The platform does not say, so without enrolment the log can only record that someone did. This module gives the log a way to say who, by the members' own choice, without pretending to be a lock.
