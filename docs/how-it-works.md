# How Caemory works

Caemory is one continual memory for AI agents: what your agents learn keeps growing in one place, with its history, and each prompt gets just the part that fits.

## Notes

A note is one piece of knowledge worth keeping: "Biscuit is allergic to beef", "we ship on Fridays", "use the staging database for tests". The agent decides what deserves a note and writes it in its own words, with a title and a few tags. Caemory stores it under a stable **note ID**.

Caemory's instructions ask agents to save only knowledge you'd want reused, never secrets, transcripts or activity logs. Each note records which app and session saved it.

## Tags and links

A **tag** is a label that helps an agent find notes with something in common. A release checklist and a decision about signing builds might both have the tag `release`. A **link** connects two specific notes and can explain why the checklist depends on that decision.

## Cards

A **card** is a short preview of a note that matches your prompt. It can include the title, tags and a **handle**. A handle is a shortcut the agent can use in this session to read more. The note ID stays the same across sessions.

The agent checks whether a note fits your question. It can consult other sources when something may have changed.

## Revisions and history

When something changes, the agent updates the existing note instead of writing a second one. The update becomes a new revision of the same note, and the newest revision is what agents see by default.

For example, if shipping moves from Fridays to Thursdays, the same note can have revision 1 for Friday and revision 2 for Thursday. The note ID identifies the shipping rule. The revision number identifies a version of that rule.

Earlier revisions are kept as history. Ask "what changed, and why?" and the agent can read the history and show you before and after.

Deleting a note removes it and its earlier revisions from Caemory. Copies in conversations or backups can remain.

## One memory for every connected app

Caemory connects to Claude Code and Codex through MCP, the standard way these apps add tools. It also adds two small hooks to each app, which tell Caemory which session is talking to it and attach the card to your prompt.

By default, every folder shares one memory. If you'd rather keep projects apart, choose **A separate memory for each folder** in the app.

## Reported, not verified

A note is what an agent reported. Caemory keeps track of where each note came from, but it does not check whether the note is true. That's why the app shows notes as "reported".
