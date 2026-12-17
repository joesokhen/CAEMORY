# Changelog

All notable changes to Caemory are listed here. Versions follow [Semantic Versioning](https://semver.org).

## 0.3.0 (2026-12-17)

- Claude Code and Codex now use consistent names for saving, finding and updating notes.
- Caemory updates its instructions when you upgrade, including the shared instructions both apps can read.
- I verified that a note saved in 0.2 could be updated in 0.3 with its earlier revisions intact.

See [Updating from 0.2](docs/install.md#updating-from-02) before replacing the app.

## 0.2.0 build 2 (2026-12-17)

I clarified the wording in Notes. The delete warning now explains that deleting a note also removes its earlier revisions. Updating from build 1 keeps existing notes and their history.

The replacement disk image has SHA-256 `d1459c5039bf6096b7700a039ba92dacc5a963930f7a640f1f214245ca09569c`.

## 0.2.0 (2026-12-16)

The first public release, for Macs with Apple silicon running macOS 13 or later. Signed with a Developer ID and notarized by Apple.

- One continual memory for Claude Code and Codex: notes an agent saves in one app reach the next session in either app.
- Notes keep their revisions: a correction becomes a new revision, and earlier ones stay readable as history.
- Agents can find relevant notes without reading your entire history.
- Connect or disconnect each app with one checkbox, and review every file change before it is applied. Connecting Codex also approves Caemory's two hooks.
- One memory for all folders, or a separate memory for each folder, and a switch to stop agents saving new notes.
- Browse, search and delete notes in the app, or delete all notes at once, behind a warning, since it cannot be undone.
- An optional check every 15 minutes that notifies you when an app stops reaching Caemory.
- System, Light or Dark appearance, and Reset settings, which keeps your notes.
- A standard Mac app: Dock icon and menus while its window is open, and a menu bar icon after you close it.
