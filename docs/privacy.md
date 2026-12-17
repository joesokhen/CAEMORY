# Privacy

## Where your notes are

Notes are stored in `~/.caemory/store` in your home folder. The files are readable only by your macOS user account.

## What leaves your Mac

Nothing, through Caemory. Caemory does not connect to the internet, has no account, and collects no analytics.

- Caemory's page runs only on your own Mac (`127.0.0.1`), behind a random key that changes each time it opens.
- When you send a prompt, Caemory uses its text to look for a matching note, on your Mac, and gives the assistant a short card.

Claude Code and Codex are a different matter. A note the assistant reads becomes part of that conversation, and the conversation goes to the app's model provider, as everything you type there does. Their own privacy terms apply.

## What gets saved

The assistants decide what to save, following Caemory's instructions: knowledge you'd want reused, such as preferences, decisions and project facts. The instructions tell them not to save secrets, transcripts or activity logs.

You stay in control:

- Turn off **Agents can save new notes**, and assistants can only search existing notes.
- Browse and delete notes in the **Notes** section, or erase them all with **Delete All Notes...** in the **General** section.
- Delete `~/.caemory` to remove everything. See [Uninstall](uninstall.md).

Deleting a note removes it from Caemory. Copies that already exist elsewhere, such as an app's conversation history or your Mac's backups, are outside Caemory's reach.
