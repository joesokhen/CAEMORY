# Install Caemory

## Requirements

- A Mac with Apple silicon, running macOS 13 Ventura or later.
- Claude Code, Codex, or both, installed and signed in on this Mac.

## Updating from 0.2

1. Finish any active work in Claude Code and Codex, then quit both apps and Caemory. Use **Quit Caemory** in the menu bar.
2. Open the new disk image, drag Caemory into Applications and choose **Replace**. Leave your notes in place.
3. Open Caemory and check that your apps show **Connected**. Caemory refreshes its tools and the instructions it manages. If you edited those instructions yourself, review your changes before reconnecting.
4. Restart Claude Code or Codex and start a new session. Existing chats may still list the previous tools.

## First installation

1. Download Caemory from the [Releases](https://github.com/joesokhen/CAEMORY/releases) page of this repository. Download it only from there.
2. Open the download and move Caemory to your Applications folder.
3. Open Caemory. Its window opens, and Caemory stays in the menu bar after you close it.
4. In the **Apps** section, tick each app you want to connect: **Claude Code**, **Codex**, or both.
5. A bar appears at the bottom of the window. Click **Review changes** to see exactly what will change, then click **Apply**.
6. Start a new session in Claude Code or Codex.

The Apps section then shows each app as **Connected**, and when it last reached Caemory.

## What Apply changes

For each app you tick, Caemory:

- puts its program and its instructions in `~/.caemory`;
- registers itself as a tool (an MCP server) for your user account;
- adds its instructions to the app's global instructions file:
  - Claude Code: one import line in `~/.claude/CLAUDE.md` (none if that file already imports `~/.codex/AGENTS.md`, which then carries the block);
  - Codex: a marked block in `~/.codex/AGENTS.md`, because that file cannot import another one;
- adds two hooks to the app's settings (`~/.claude/settings.json` or `~/.codex/hooks.json`): one when a session starts, one when you send a prompt.

Codex runs a hook only after you approve it, so connecting Codex also approves Caemory's own two hooks: Caemory writes their entries to `~/.codex/config.toml`, the same entries Codex writes when you approve hooks in its settings. Without them Codex would skip both hooks.

Before Caemory changes a file for the first time, it saves a copy next to it, named after the file with `.caemory-backup` added. Unticking an app removes only what Caemory added.

Both apps still ask before they run a Caemory tool, unless you allow it in the app.

## Settings

The window has four sections in its sidebar: **Apps**, **Memory**, **Notes** and **General**.

| Section | Setting | What it does |
|---|---|---|
| Memory | One memory for all my folders | What an agent learns in one folder can come back in another. This is the default. |
| Memory | A separate memory for each folder | Nothing crosses between folders. |
| Memory | Agents can save new notes | Off means agents can only search notes that already exist. |
| Notes | Search and refresh | Browse, search and delete the notes agents have saved. |
| General | Tell me if an app stops reaching Caemory | Checks every 15 minutes and sends a macOS notification when an app stops reaching Caemory. |
| General | Appearance | System, Light or Dark. Changes right away. |
| General | Reset settings | Puts the settings above back as they came, after you confirm. Only settings change: your notes stay, and apps stay connected. |
| General | Delete all notes | Erases every note in every folder from this Mac, after a red warning that you must tick to confirm. This cannot be undone. |
