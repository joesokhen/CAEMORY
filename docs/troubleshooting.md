# Troubleshooting

## An app shows as not connected

Open Caemory, make sure the app is ticked, and click **Apply** again. Then start a new session in that app.

## Codex ignores Caemory's hooks

Codex runs a hook only after you trust it, and it asks again whenever a hook changes. Tick **Trust Caemory's hooks in Codex** and click **Apply**, or approve the hooks in Codex's settings, under Hooks.

If Caemory's page says the hooks are untrusted after a Codex update, trust them again the same way.

## No card appears with my prompt

Caemory shows a card only when a note matches your prompt. If you know a note exists, ask the assistant to check its memory. You can also search for the note on the **Memory** tab.

## The assistant used an old fact

Tell the assistant the correct fact. It will save a new revision of the same note, and from then on assistants see the new version.

## I got a "Caemory stopped working" notification

The check sends one when Caemory's program is missing or can't start, an app no longer lists Caemory or its hooks, Codex's hooks are untrusted, or an app was used for two hours without its hooks reaching Caemory. Open Caemory: the **Connect** tab shows which app needs attention. Clicking **Apply** usually fixes it.

## Two sessions in the same folder

Two sessions of the same app, open in the same folder at the same time, share one identity in Caemory: the latest prompt wins. Notes are still saved, but they may be credited to the other session.

## macOS won't open Caemory

Download Caemory only from this repository's Releases page. Releases are signed and notarized by Apple. If macOS still refuses, please [report it](https://github.com/joesokhen/CAEMORY/issues/new?template=bug_report.yml).

## Still stuck?

[Open a bug report](https://github.com/joesokhen/CAEMORY/issues/new?template=bug_report.yml). Please don't paste your notes or private file contents into it.
