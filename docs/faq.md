# FAQ

**What is Caemory?**
One continual memory for AI agents. Your connected agents can search saved notes, read the current revision and check what changed across sessions and apps.

**How is this different from keeping a text file of reminders?**
With a plain list, you or your agent have to work out which entries belong together and which are out of date. Caemory gives each note its own revision history, tags and links. An agent can preview a match, open the latest version and check what changed. [See how lookup works](how-it-works.md#how-scoped-lookup-works).

**Which apps does Caemory work with?**
Claude Code (terminal, desktop app and IDE extensions) and Codex (CLI, app and IDE extension), on macOS.

**Does Caemory send my data anywhere?**
No. Notes stay on your Mac, and Caemory doesn't connect to the internet. See [Privacy](privacy.md).

**Does Caemory run its own AI model?**
No. Your agent reads and writes the notes. Caemory stores them, keeps their revisions, and finds the ones that match.

**Will Caemory save time or tokens?**
Caemory is experimental. Reusing an earlier result can spare an agent a repeated investigation. Saving and retrieving notes also costs time and tokens. I plan to compare the same tasks with and without Caemory to find out when that tradeoff pays off. I haven’t established consistent savings yet.

**What gets saved?**
What the agent judges worth reusing: preferences, decisions, corrected facts, project knowledge. Not secrets, transcripts or activity logs. You can turn saving off.

**Can I see and delete what's saved?**
Yes, in the **Notes** section. To erase every note at once, use **Delete All Notes...** in the **General** section; it cannot be undone.

**What happens when a fact changes?**
The note gets a new revision. Agents see the newest one, and the earlier ones stay readable as history until you delete the note.

**Can I keep projects apart?**
Yes. Choose **A separate memory for each folder**.

**Windows or Linux?**
Not yet.

**Is the source code available?**
Not in this repository. I publish signed builds here.
