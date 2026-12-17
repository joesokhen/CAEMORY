# Uninstall Caemory

## Disconnect the apps

1. Open Caemory.
2. In the **Apps** section, untick **Claude Code** and **Codex**.
3. In the **General** section, untick **Tell me if an app stops reaching Caemory**.
4. Click **Apply**.

This removes everything Caemory added to the apps: the tool registration, the instructions, the hooks, and the approvals for Caemory's two hooks in Codex. Approvals for other hooks are left alone. Unticking the warning removes the background check.

## Delete your notes and Caemory's files

To delete only your notes, open Caemory and, in the **General** section, click **Delete All Notes...** and confirm. This cannot be undone.

Your notes and Caemory's program live in `~/.caemory`. To remove everything, move that folder to the Trash:

1. In Finder, choose **Go > Go to Folder**, type `~/.caemory`, and press Return.
2. Go up one level, and move the `.caemory` folder to the Trash.

Emptying the Trash removes the local store. Copies may remain in conversations or backups. See [Privacy](privacy.md).

## Remove the app

Move Caemory from Applications to the Trash.

## Optional: remove the backups

The first time Caemory changed one of the apps' files, it saved the original next to it with `.caemory-backup` added, for example `~/.claude/settings.json.caemory-backup`. They're kept in case you want them back. You can delete them once you're happy.
