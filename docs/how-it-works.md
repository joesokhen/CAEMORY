# How Caemory works

Caemory gives Codex and Claude Code one searchable memory on your Mac. Your agent can save a result in one chat and use it in another, even if you switch apps.

See [Install](install.md) to connect both apps and review the settings each connection changes.

## Notes

A note is one piece of knowledge worth keeping: "Biscuit is allergic to beef", "we ship on Fridays", "use the staging database for tests". The agent decides what deserves a note and writes it in its own words, with a title and a few tags.

Caemory's instructions ask agents to save only knowledge you'd want reused, never secrets, transcripts or activity logs. Each note records which app and session saved it.

## Tags and links

A **tag** is a label that helps an agent find notes with something in common. A release checklist and a decision about signing builds might both have the tag `release`. A **link** connects two specific notes and can explain why the checklist depends on that decision.

## How scoped lookup works

By default, all folders share one memory. Choose **A separate memory for each folder** if you want to keep projects apart. The folder setting determines which collection the agent searches. Tags help it narrow the results within that collection.

A request can bring up a **card**, a short preview showing a note’s title and tags. The agent can open the full note, search by tag or follow a link to a related note. This lets it check a promising result without reading every saved note.

A match can be wrong, and different wording can miss a useful note. Ask the agent which note it used and whether the details still apply.

## Reusing a result across domains

Imagine Claude Code saves a release decision. The team moved the launch from Friday to Thursday to keep Friday free for support. The note has the tags `launch`, `schedule` and `support`.

Later, you ask Codex to schedule a customer workshop on the Friday of launch week. If both chats use the same memory, Codex can find the decision and flag the Friday conflict. The reason for the date change matters just as much as the date.

You can also reuse a method. An agent that traced duplicate invoices by comparing records before and after an import might try that comparison when calendar events appear twice. It still has to check what caused the duplicate events.

## Revisions and history

When something changes, the agent updates the existing note instead of writing a second one. The update becomes a new revision of the same note, and the newest revision is what agents see by default.

For example, if shipping moves from Fridays to Thursdays, your agent can use Thursday for the next shipment and still tell you what the old schedule was.

Earlier revisions are kept as history. Ask "what changed, and why?" and the agent can read the history and show you before and after.

Deleting a note removes it and its earlier revisions from Caemory. Copies in conversations or backups can remain.

## Reported, not verified

A note is what an agent reported. Caemory keeps track of where each note came from, but it does not check whether the note is true. That's why the app shows notes as "reported".
