# Uninstall CAE

## Disconnect the apps

1. Open CAE.
2. On the **Connect** tab, untick **Claude Code** and **Codex**.
3. Untick **Warn me if CAE stops working**.
4. Click **Apply**.

This removes everything CAE added to the apps: the tool registration, the instructions, the hooks, and the Codex trust entries CAE wrote. Trust you gave Codex yourself is left alone. Unticking the warning removes the background check.

## Delete your notes and CAE's files

Your notes and CAE's program live in `~/.cae`. To remove them, move that folder to the Trash:

1. In Finder, choose **Go > Go to Folder**, type `~/.cae`, and press Return.
2. Go up one level, and move the `.cae` folder to the Trash.

Once you empty the Trash, your notes are gone for good. Nothing else keeps a copy.

## Remove the app

Move CAE from Applications to the Trash.

## Optional: remove the backups

The first time CAE changed one of the apps' files, it saved the original next to it with `.cae-backup` added, for example `~/.claude/settings.json.cae-backup`. They're kept in case you want them back. You can delete them once you're happy.
