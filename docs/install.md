# Install Caemory

## Requirements

- A Mac with Apple silicon.
- Claude Code, Codex, or both, installed and signed in on this Mac.

## Steps

1. Download Caemory from the [Releases](https://github.com/joesokhen/CAEMORY/releases) page of this repository. Download it only from there.
2. Open the download and move Caemory to your Applications folder.
3. Open Caemory. The app opens a page in your browser.
4. On the **Connect** tab, tick each app you want to connect: **Claude Code**, **Codex**, or both.
5. Click **Review changes** to see exactly what will change, then click **Apply**.
6. If you use Codex, trust Caemory's hooks. Codex runs a new hook only after you approve it. Either tick **Trust Caemory's hooks in Codex** and click **Apply**, or approve the hooks yourself in Codex's settings, under Hooks.
7. Start a new session in Claude Code or Codex.

The Connect tab then shows each app as **Connected**, and when it last reached Caemory.

## What Apply changes

For each app you tick, Caemory:

- puts its program and its instructions in `~/.cae`;
- registers itself as a tool (an MCP server) for your user account;
- adds its instructions to the app's global instructions file:
  - Claude Code: one import line in `~/.claude/CLAUDE.md`;
  - Codex: a marked block in `~/.codex/AGENTS.md`, because that file cannot import another one;
- adds two hooks to the app's settings (`~/.claude/settings.json` or `~/.codex/hooks.json`): one when a session starts, one when you send a prompt.

If you tick **Trust Caemory's hooks in Codex**, Caemory also writes the trust entries for its own two hooks to `~/.codex/config.toml`, the same entries Codex writes when you approve them yourself.

Before Caemory changes a file for the first time, it saves a copy next to it, named after the file with `.cae-backup` added. Unticking an app removes only what Caemory added.

Both apps still ask before they run a Caemory tool, unless you allow it in the app.

## Options

| Option | What it does |
|---|---|
| One memory for all my folders | What an assistant learns in one folder can come back in another. This is the default. |
| A separate memory per folder | Nothing crosses between folders. |
| Let agents save notes | Off means assistants can only search notes that already exist. |
| Show what a matching note says | The card shows the note's statement, not only its title. |
| Warn me if Caemory stops working | Checks every 15 minutes and sends a macOS notification when an app stops reaching Caemory. |
