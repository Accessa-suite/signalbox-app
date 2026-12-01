# Write… overview

> Have an agent write a summary, PR description, QA note, daily log or release notes from the work. You review and edit it before anything is saved.

Section: Writing · Updated: 2026-12-01

Signalbox can have an agent write text from the work it already knows about: the branch diff, the commits and the ticket's sessions. For a ticket, the session that did the work can write it, so it knows why things changed and what was tried. Nothing is saved, copied or posted until you click.

## What it can write

| Text | Where you start it | What you can do with it |
|---|---|---|
| [Summary](summary.md) | Ticket drawer → **Write…** | Add it to the ticket's notes, or replace them |
| [PR description](pr-description.md) | Ticket drawer → **Write…** | Copy it, or create a PR with it |
| [QA note for the board](qa-note.md) | Ticket drawer → **Write…** (needs a linked issue) | Post it as a comment or into the issue's description |
| [Daily log](daily-log.md) | **Daily log** in the left rail | Copy it, or save it as a draft |
| [Release notes](release-notes.md) | **Release notes** buttons on Loose ends | Copy it, or save it to a file |

## Write for a ticket

1. Open the ticket.
2. Click **Write…** at the top of the drawer.
3. Pick **Summary**, **PR description** or **QA note for the board**.

![The Write… menu on a ticket](images/write-menu.png)

The menu's footer says who writes. When one of the ticket's sessions can write, it says "Written by this ticket's session or a fresh one; you pick in the editor." Otherwise it names the agent, for example "Written by Claude Code." **QA note for the board** is greyed out with **Link an issue first** until the ticket has a linked tracker issue.

You can also start any of these from the palette: with a ticket open (or its session tab in front), press Ctrl+K (⌘K on Mac) and type "Write". Actions such as "Write… Summary for DUKA-142" open the ticket and start writing. See [Search & palette](search-and-palette.md).

## Written by: this ticket's session or a fresh one

At the top of the editor, **Written by** shows who writes the text:

- **This ticket's session:** the session that did the work writes it. It already knows why things changed, what was tried and the edge cases, so the text is usually better. This is the default when the ticket has a session that can do it.
- **Fresh session:** a new agent run that only sees the diff, the commits and excerpts of the ticket's sessions. This is how Write… always worked before.

If the ticket has more than one session that can write, a list next to the choice lets you pick one. The newest is picked first. Changing the choice writes the text again that way.

Signalbox remembers your choice separately for the summary, the PR description and the QA note.

Your session is not changed. Signalbox runs a copy of it in the background and throws the copy away afterwards. The copy doesn't appear in your session list, and nothing is added to the session you work in.

Things to know:

- **It uses the session's full history.** The hint under the choice shows the session's size. A long session takes longer and costs more than a fresh one.
- **The session can be open in a tab.** If it's working right now, the hint says so: the text is written from the session as of its last finished turn.
- **The diff and commits are always fresh.** The session also gets the current diff and commits, in case the code changed after it last worked.

### Which sessions can write

A session can write when:

- it belongs to this ticket and isn't archived;
- it ran in Claude Code or Codex (see the table below);
- its conversation is still saved on this computer, and the folder it ran in still exists.

Sessions in Gemini CLI or opencode can't write: those agents can only continue a session by adding to it, and Signalbox won't change your work session. For them, and when there's no session at all, **This ticket's session** is greyed out and a fresh session writes.

## While it writes

The editor opens and starts at once.

- First it says **Gathering the diff, commits and sessions…**.
- Then **Writing with** the agent's name, or **Writing with this ticket's session** and the session's name, with a timer, how much material it read, and the agent's latest output line.
- Click **Cancel** to stop it and close the editor.

A run that takes longer than 3 minutes is stopped (5 minutes when the ticket's session writes). If the agent fails, the editor shows the error and **Try again**.

If writing from the session fails, for example because the session is too long to continue, the editor also offers **Try with a fresh session**. One click writes it again with a fresh session. Your saved choice doesn't change.

![Writing from the ticket's session failed, with Try with a fresh session](images/write-session-failed.png)

## When it's done

![The writer with a generated QA note](images/write-editor.png)

1. Read the text. Switch between **Edit** and **Preview** to see the Markdown rendered.
2. Change anything you like in **Edit**.
3. Use the buttons at the bottom to save, copy or post it. Each text's page explains its buttons.

Next to the tabs you see the agent, "from this ticket's session" when the session wrote it, how long it took and how much material it read. If some material was cut to fit, a link such as "2 cuts for size" lists what was left out, for example part of a long diff.

**Write again** writes it again from the current state of the work, using the **Written by** choice. Press Escape or click the close button to close without saving.

## Who writes

When **Fresh session** is picked, or the ticket has no session that can write, the agent that new sessions on the ticket use writes the text. To pick a different one for a project:

1. Open **Projects & settings → Projects**, and click **Edit** on the project.
2. Under **Writing agent**, pick an agent. **Same as new sessions** follows the ticket's agent.

Daily logs and release notes use the project's writing agent too, else the project's or default agent. They cover many tickets, so they always use a fresh session. **Write with the agent** in [Create a PR](create-a-pr.md) follows the **Written by** choice you made for the PR description.

## What the agent can do

The writing agent runs once in the background, not as a session. It gets the material on its input and is told this is a read-only task: it may read files in the repo, but not edit files, run commands or commit.

| Agent | Fresh session | This ticket's session |
|---|---|---|
| Claude Code | `claude -p` with only the Read, Grep and Glob tools, and no saved session | `claude --resume <id> --fork-session -p`, with the same tools and no saved session: a copy of the session that isn't kept |
| Codex | `codex exec` with a read-only sandbox | `codex exec --ephemeral fork <id> -` with a read-only sandbox: a copy that isn't kept, given the instructions and the material together on its input (needs a Codex version with `exec fork`) |
| Gemini CLI | `gemini -p` | Not supported: a fresh session writes |
| opencode | `opencode run` | Not supported: a fresh session writes |

Signalbox never adds permission-skipping flags.

## Related

- [Summary](summary.md) · [PR description](pr-description.md) · [QA note](qa-note.md)
- [Daily log](daily-log.md) · [Release notes](release-notes.md)
- [Supported agents](agents.md)

---

Also on the website: https://signalbox.accessa.co.ke/docs/write/
