<div align="center">

# Caemory

**One continual memory for AI agents.**

[Visit caemory.l2ita.com](https://caemory.l2ita.com/) | [Download for Mac](https://github.com/joesokhen/CAEMORY/releases/latest)

Everything your agents learn (preferences, decisions, fixes, corrections) keeps growing in one memory, with its history. Each prompt gets just the part that fits.

| [Meet Caemory (1:10)](docs/media/caemory-intro.mp4) | [Watch the full demo (2:41)](docs/media/caemory-demo.mp4) |
| :---: | :---: |
| [![Watch the Caemory introduction](docs/media/caemory-intro-poster.png)](docs/media/caemory-intro.mp4) | [![Watch the Codex and Claude Code demo](docs/media/caemory-demo-poster.png)](docs/media/caemory-demo.mp4) |

I save a note in Codex, correct it in Claude Code, then open a fresh Codex chat. Watch which version it remembers.

</div>

## What Caemory does

Caemory is one memory that every agent you connect reads and writes, on your Mac. Claude Code and Codex connect today.

When an agent learns something worth keeping (a preference, a decision, a fix, a fact about your project), it saves a short note. The memory keeps growing across sessions and apps: the next session, in any connected app, gets the note when it matters. When something changes, the note gets a new revision, and the earlier one stays readable as history.

- **One memory for all your agents.** What you tell Codex, Claude Code knows, and the other way round.
- **Revisions and history.** A correction updates the existing note and keeps the earlier version in its history. Ask "what changed?" to compare it with the earlier version.
- **Only what's relevant.** Your agent can use the notes that fit your question without loading your entire history.
- **Stays on your Mac.** Notes are stored in your home folder. Caemory does not connect to the internet.
- **You stay in control.** Turn note saving off, browse and delete notes, or remove Caemory from an app with one checkbox.

## Status

Download [Caemory 0.3.0 for macOS](https://github.com/joesokhen/CAEMORY/releases/tag/v0.3.0), signed with a Developer ID and notarized by Apple. If you already use Caemory, follow [Updating Caemory](docs/install.md#updating-caemory).

To hear about new releases, click **Watch** at the top of this page, then **Custom**, then **Releases**.

## Roadmap

I want more people to be able to switch agents without repeating what they’ve already shared. My next goals are to connect Caemory to Gemini models in Google Antigravity and bring the app to Windows and Linux.

These are goals for future releases. Today, Caemory works with Codex and Claude Code on macOS.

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
| [How it works](docs/how-it-works.md) | Notes, tags, links and revision history |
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
