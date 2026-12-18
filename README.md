<div align="center">

# Caemory

**One continual memory for AI agents.**

[Visit caemory.l2ita.com](https://caemory.l2ita.com/) | [Download for Mac](https://github.com/joesokhen/CAEMORY/releases/latest)

If Claude Code already ruled out three fixes, why should Codex try them all again?

Caemory gives your agents a shared, searchable memory on your Mac. A new chat can pick up what worked, what failed and why.

| [Meet Caemory (1:10)](docs/media/caemory-intro.mp4) | [Watch the full demo (2:41)](docs/media/caemory-demo.mp4) |
| :---: | :---: |
| [![Watch the Caemory introduction](docs/media/caemory-intro-poster.png)](docs/media/caemory-intro.mp4) | [![Watch the Codex and Claude Code demo](docs/media/caemory-demo-poster.png)](docs/media/caemory-demo.mp4) |

I save a note in Codex, correct it in Claude Code, then open a fresh Codex chat. Watch which version it remembers.

</div>

## What makes a note useful later?

Saving a note is the first step. The next agent needs to find it, see what changed and decide whether the earlier result still applies.

- **Revisions and history.** A correction updates the same note. Agents see the latest revision by default and can compare it with earlier ones. You can ask “What changed?” and, if the reason was saved, “Why?”
- **Scoped lookup.** Share one memory across folders or keep a separate memory for each folder. Within that memory, agents can narrow a search by tag, preview matching notes as cards and follow links to related work.
- **Reuse across domains.** A decision made in one task can guide another. If Claude Code records why Friday is reserved for launch support, Codex can use that decision when scheduling a customer workshop.

Your agent decides what’s worth saving. Caemory keeps notes and their history on your Mac until you delete them. You can browse notes or turn saving off. [How it works](docs/how-it-works.md) explains how agents find a note. [Privacy](docs/privacy.md) covers what a connected agent can share with its provider.

## What I’m testing

Caemory is new and experimental. I’m looking for a measurable improvement in at least one of three areas, while keeping the quality of the answer at least as high.

- **Less repeated work.** Does the agent avoid retrying approaches that already failed under the same conditions?
- **Less reasoning time.** Can it use an earlier result to reach a sound answer sooner?
- **Fewer tokens.** Does the whole task use fewer tokens, including the cost of saving and reading notes?

The demo shows a correction carrying across apps and sessions. I haven’t established consistent savings on these measures yet. [See how I plan to measure them](https://caemory.l2ita.com/about.html#goals).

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
