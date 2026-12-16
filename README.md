<div align="center">

# Caemory

**One memory for every agent you use.**

Tell one assistant something once. Every assistant you use knows it, corrections included.

[![Watch the demo](docs/media/caemory-demo-poster.png)](docs/media/caemory-demo.mp4)

[Watch the 2 minute demo](docs/media/caemory-demo.mp4): Codex saves a note, Claude corrects it, and a new Codex chat uses the correction.

</div>

## What Caemory does

Caemory gives Claude Code and Codex one shared memory on your Mac.

When an assistant learns something worth keeping (a preference, a decision, a fact about your project), it saves a short note. The next session, in either app, gets that note when it matters. When something changes, the note gets a new revision, and the earlier version stays readable as history.

- **One memory, two assistants.** What you tell Codex, Claude Code knows, and the other way round.
- **Revisions, not overwrites.** A correction becomes revision 2 of the same note. Ask "what changed?" and the assistant can tell you before and after.
- **Only what's relevant.** With each prompt, the assistant gets a short card for a matching note, and reads the full note only when it needs it. Your context stays small.
- **Stays on your Mac.** Notes are stored in your home folder. Caemory does not connect to the internet.
- **You stay in control.** Turn note saving off, browse and delete notes, or remove Caemory from an app with one checkbox.

## Where the name comes from

Caemory began as CAE, a Continual Agent Intelligence Engine: an engine that lets agents keep what they learn and carry it into the next session, in any app. Caemory keeps those letters, and says what it is: memory.

## Status

Caemory is in active development. I'm preparing the first signed and notarized release for macOS, and it will appear under [Releases](https://github.com/joesokhen/CAEMORY/releases).

To hear when it's out, click **Watch** at the top of this page, then **Custom**, then **Releases**.

## Requirements

- A Mac with Apple silicon.
- Claude Code, Codex, or both, installed and signed in.

## Install

1. Download Caemory from [Releases](https://github.com/joesokhen/CAEMORY/releases). Download it only from this page.
2. Open the download and move Caemory to Applications.
3. Open Caemory. Tick the apps you use, then click **Apply**.
4. If you use Codex, trust Caemory's hooks: tick **Trust Caemory's hooks in Codex**, or approve them yourself in Codex's settings.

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
