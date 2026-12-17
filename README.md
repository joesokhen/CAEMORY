<div align="center">

# Caemory

**One continual memory for AI agents.**

Everything your agents learn (preferences, decisions, fixes, corrections) keeps growing in one memory, with its history. Each prompt gets just the part that fits.

[![Watch the demo](docs/media/caemory-demo-poster.png)](docs/media/caemory-demo.mp4)

[Watch the 2 minute demo](docs/media/caemory-demo.mp4): Codex saves a note, Claude corrects it, and a new Codex chat uses the correction.

</div>

## What Caemory does

Caemory is one memory that every agent you connect reads and writes, on your Mac. Claude Code and Codex connect today.

When an agent learns something worth keeping (a preference, a decision, a fix, a fact about your project), it saves a short note. The memory keeps growing across sessions and apps: the next session, in any connected app, gets the note when it matters. When something changes, the note gets a new revision, and the earlier one stays readable as history.

- **One memory for all your agents.** What you tell Codex, Claude Code knows, and the other way round.
- **Revisions, not overwrites.** A correction becomes revision 2 of the same note. Ask "what changed?" and the agent can tell you before and after.
- **Only what's relevant.** With each prompt, the agent gets a short card for a matching note, and reads the full note only when it needs it. Your context stays small.
- **Stays on your Mac.** Notes are stored in your home folder. Caemory does not connect to the internet.
- **You stay in control.** Turn note saving off, browse and delete notes, or remove Caemory from an app with one checkbox.

## Status

Caemory 0.2.0 is the first release: signed and notarized, for macOS. Download it from [Releases](https://github.com/joesokhen/CAEMORY/releases), then follow [Install](docs/install.md).

To hear about new releases, click **Watch** at the top of this page, then **Custom**, then **Releases**.

## Requirements

- A Mac with Apple silicon, running macOS 13 Ventura or later.
- Claude Code, Codex, or both, installed and signed in.

## Install

1. Download Caemory from [Releases](https://github.com/joesokhen/CAEMORY/releases). Download it only from this page.
2. Open the download and move Caemory to Applications.
3. Open Caemory. Tick the apps you use, then click **Apply**.

Then start a new session in either app and tell it something worth remembering.

Full steps, and the exact list of what Caemory changes: [Install](docs/install.md).

## Documentation

| Guide | What's in it |
|---|---|
| [How it works](docs/how-it-works.md) | Notes, revisions, cards and history, in plain words |
| [Install](docs/install.md) | Setup, and every file Caemory adds or changes |
| [Uninstall](docs/uninstall.md) | Removing Caemory completely |
| [Privacy](docs/privacy.md) | What is stored, where, and what never leaves your Mac |
| [Troubleshooting](docs/troubleshooting.md) | Fixes for common problems |
| [FAQ](docs/faq.md) | Short answers |

## Feedback and support

- Found a bug? [Open a bug report](https://github.com/joesokhen/CAEMORY/issues/new?template=bug_report.yml).
- Have an idea? [Suggest a feature](https://github.com/joesokhen/CAEMORY/issues/new?template=feature_request.yml).
- Found a security problem? Please don't open an issue. See [SECURITY.md](SECURITY.md).

More in [SUPPORT.md](SUPPORT.md).

## License

Caemory is free to download and use, for personal or commercial work. All rights reserved. See [LICENSE](LICENSE) for the full terms.
