# Troubleshooting

## An app shows as not connected

Open CAE, make sure the app is ticked, and click **Apply** again. Then start a new session in that app.

## Codex ignores CAE's hooks

Codex runs a hook only after you trust it, and it asks again whenever a hook changes. Tick **Trust CAE's hooks in Codex** and click **Apply**, or approve the hooks in Codex's settings, under Hooks.

If CAE's page says the hooks are untrusted after a Codex update, trust them again the same way.

## No card appears with my prompt

CAE shows a card only when a note matches your prompt. If you know a note exists, ask the assistant to check its memory. You can also search for the note on the **Memory** tab.

## The assistant used an old fact

Tell the assistant the correct fact. It will save a new revision of the same note, and from then on assistants see the new version.

## I got a "CAE stopped working" notification

The check sends one when CAE's program is missing or can't start, an app no longer lists CAE or its hooks, Codex's hooks are untrusted, or an app was used for two hours without its hooks reaching CAE. Open CAE: the **Connect** tab shows which app needs attention. Clicking **Apply** usually fixes it.

## Two sessions in the same folder

Two sessions of the same app, open in the same folder at the same time, share one identity in CAE: the latest prompt wins. Notes are still saved, but they may be credited to the other session.

## macOS won't open CAE

Download CAE only from this repository's Releases page. Releases are signed and notarized by Apple. If macOS still refuses, please [report it](https://github.com/joesokhen/CAE/issues/new?template=bug_report.yml).

## Still stuck?

[Open a bug report](https://github.com/joesokhen/CAE/issues/new?template=bug_report.yml). Please don't paste your notes or private file contents into it.
