# How Caemory works

Caemory is one continual memory for AI agents: what your agents learn keeps growing in one place, with its history, and each prompt gets just the part that fits.

## Notes

A note is one piece of knowledge worth keeping: "Biscuit is allergic to beef", "we ship on Fridays", "use the staging database for tests". The agent decides what deserves a note and writes it in its own words, with a title and a few tags.

Caemory's instructions ask agents to save only knowledge you'd want reused, never secrets, transcripts or activity logs. Each note records which app and session saved it.

## Tags and links

A **tag** is a label that helps an agent find notes with something in common. A release checklist and a decision about signing builds might both have the tag `release`. A **link** connects two specific notes and can explain why the checklist depends on that decision.

## Finding relevant notes

The agent checks whether a note fits your question. It can consult other sources when something may have changed.

## Revisions and history

When something changes, the agent updates the existing note instead of writing a second one. The update becomes a new revision of the same note, and the newest revision is what agents see by default.

For example, if shipping moves from Fridays to Thursdays, your agent can use Thursday for the next shipment and still tell you what the old schedule was.

Earlier revisions are kept as history. Ask "what changed, and why?" and the agent can read the history and show you before and after.

Deleting a note removes it and its earlier revisions from Caemory. Copies in conversations or backups can remain.

## One memory for every connected app

Connect Claude Code and Codex in Caemory to use your notes in both apps. See [Install](install.md) for the settings each connection changes.

By default, every folder shares one memory. If you'd rather keep projects apart, choose **A separate memory for each folder** in the app.

## Reported, not verified

A note is what an agent reported. Caemory keeps track of where each note came from, but it does not check whether the note is true. That's why the app shows notes as "reported".
