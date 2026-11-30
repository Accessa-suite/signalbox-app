# Fix conflicts

> Resolve merge, rebase, cherry-pick, revert and stash conflicts in the Changes view, block by block or a whole file at a time, or hand them to an agent.

Section: Work on code · Updated: 2026-11-30

When git can't combine two versions of a file on its own, it stops and leaves the file "in conflict". The Changes view shows what git was doing, puts the conflicted files at the top, and lets you pick what to keep. You can also hand the whole thing to an agent.

![The Changes view during a merge: the banner at the top, three conflicted files pinned in red, and the first conflict in reconcile.py set to Use theirs](images/fix-conflicts.png)

## What the banner tells you

Open the [Changes view](changes.md) for the checkout. While git is stopped on conflicts, a banner sits under the header, for example "Merging develop into feature/DUKA-142: 3 files in conflict".

It knows these:

| Git was… | The banner says |
|---|---|
| merging | Merging *branch* into *your branch* |
| rebasing | Rebasing *your branch* onto *branch* (step 2 of 5) |
| cherry-picking | Cherry-picking *commit* onto *your branch* |
| reverting | Reverting *commit* on *your branch* |
| applying a stash | Stashed changes conflict with *your branch* |

Once every file is resolved, the banner turns green and says "All conflicts resolved".

## Mine and theirs

Signalbox always calls your branch **mine** and the other side **theirs**.

- In a merge, mine is the branch you're on and theirs is the branch you're merging in.
- In a rebase, mine is your branch's commits and theirs is the branch you're rebasing onto. Git itself calls these the other way round during a rebase ("ours" is the branch you're rebasing onto). Signalbox swaps them for you, so **Take mine** always keeps your work.
- In a cherry-pick or revert, mine is your branch and theirs is the commit being picked or reverted.
- In a stash conflict, mine is the committed branch and theirs is the stashed changes.

## The conflicted files

Conflicted files sit at the top of the list under **In conflict**, in red, with the kind of conflict:

| Kind | Meaning |
|---|---|
| both modified | Both sides changed the same lines. |
| added by both | Both sides added a file with this name, with different contents. |
| deleted by us | You deleted the file; the other side changed it. |
| deleted by them | You changed the file; the other side deleted it. |
| added by us / added by them | Only one side has the file. |
| deleted by both | Both sides deleted it. |

Each row has two quick buttons:

- **Take mine** keeps your whole version of the file and marks it resolved.
- **Take theirs** keeps their whole version and marks it resolved.

If the side you take deleted the file, the file is deleted. If you've already edited the file by hand, the button asks **Overwrite your edits?** first. Click it again to go ahead.

## Resolve a file block by block

Click a conflicted file to open it. Each conflict in the file is a block, numbered "Conflict 1 of 3" with its line number. Around the blocks you see the rest of the file, read-only; long stretches fold into "17 unchanged lines", which you can click to open.

Each block shows **Mine** and **Theirs** side by side, labelled with the names git wrote in the file (such as `HEAD` and `develop`). If your git is set to the diff3 or zdiff3 conflict style, the **Base** (the version both sides started from) is shown between them.

For each block, pick one:

- **Use mine**
- **Use theirs**
- **Both, mine first**: your lines, then theirs.
- **Both, theirs first**: their lines, then yours.

The **Result** box below shows what the block becomes. You can type in it to fix it by hand, for example to keep both imports but only once. A hand edit counts as a choice.

When every block has a choice, click **Mark resolved**. Signalbox writes the file and stages it with `git add`. The counter next to the button, such as `1/2`, shows how many blocks are done.

**Mark resolved** won't save while a conflict marker (`<<<<<<<`, `|||||||` or `>>>>>>>`) is left in a result. The block says which line it's on.

If the file changes on disk while you're choosing (an agent edited it, say), a bar says so. Click **Reload it** to start again from the new version.

### Edit the whole file

Click **Whole file** to edit the file directly, conflict markers and all. Click **Back to the conflicts** when you're done. If you've removed every marker, the view says "No conflict markers left in this file", and **Mark resolved** stages it.

### Deleted files and binary files

- When one side deleted the file and the other changed it, you get **Keep file** and **Delete file** instead of blocks. **Keep file** keeps the file as it is on disk, with any edits you made.
- Binary files, such as images, can't be merged line by line. Pick **Use mine** or **Use theirs** for the whole file.

## Continue or abort

When no files are left in conflict, **Continue merge** (or **Continue rebase**, **Continue cherry-pick**, **Continue revert**) lights up. It finishes the operation with git's usual commit message; no editor opens.

During a rebase, continuing may stop at the next commit with new conflicts. The view just shows the new step and its files.

**Abort merge** (or rebase, and so on) asks first: "This throws away the merge and puts your branch back as it was." Click **Abort merge** again to confirm, or **Keep going** to carry on.

![Abort asks before it throws anything away](images/fix-conflicts-abort.png)

A stash conflict has no continue or abort. Resolve the files, and the stash is kept in `git stash list` until you drop it yourself.

## Fix with an agent

Click **Fix with Claude** in the banner (the button names the ticket's agent, so it may say Codex or another). Signalbox starts a session in that checkout, on the ticket that owns the branch. Its first message tells the agent:

- what git was doing, which branches are involved, and which files are in conflict;
- to resolve them so both sides' intent is kept, and to ask you when it's unclear which side should win;
- to run the project's tests if there's an obvious way to;
- to stage the files, and **not** to continue, commit or abort.

When the agent is done, check its work in the Changes view and click **Continue** yourself. If no ticket owns the branch, link it to one first; see [Branches & worktrees](branches-and-worktrees.md).

## Related

- [Changes](changes.md)
- [Branches & worktrees](branches-and-worktrees.md)
- [Sessions](sessions.md)

---

Also on the website: https://signalbox.accessa.co.ke/docs/fix-conflicts/
