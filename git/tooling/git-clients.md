# Git clients

## Personal approach

I use VS Code's built-in Git integration for everyday work and the Git CLI in the integrated terminal for interactive rebases. The editor lets me review changes alongside the code. In the terminal, I can specify exactly which commits to rewrite and in what order.

I use the same workflow for local repositories hosted on GitHub and Azure Repos. The built-in history, blame, and diff views cover my current needs without additional extensions or a standalone Git client.

### Quick reference

The shortcuts below are the Windows defaults. Named Git commands are available from the Command Palette (`Ctrl+Shift+P`).

| Task | Preferred tool | Shortcut or action |
| --- | --- | --- |
| Review and stage files | VS Code Source Control | `Ctrl+Shift+G` → Changes → select a file to review its diff |
| Stage part of a file | VS Code diff editor | Select lines → **Git: Stage Selected Ranges** |
| Commit staged changes | VS Code Source Control | Review **Staged Changes**, enter the message, then select **Commit** |
| Fetch, pull, or push | VS Code Source Control | **…** → choose the Git operation |
| Create or switch branches | VS Code status bar | Select the current branch name |
| Find who last changed a line | VS Code Git blame | **Git: Toggle Git Blame Editor Decoration** |
| Trace changes to one file | VS Code Explorer | `Ctrl+Shift+E` → **Timeline** |
| Inspect commits across branches | VS Code Source Control | `Ctrl+Shift+G` → **Graph** |
| Resolve a conflict | VS Code Merge Editor | **Merge Changes** → right-click a file → **Open in Merge Editor** |
| Reorder or combine commits | Git CLI | Inspect the range with `git log --oneline`, then use `git rebase -i` with the chosen base |

## VS Code Source Control

### Everyday operations

I review the diff before staging so the commit matches its message. For example, a Python file might contain a fix for duplicate orders and an unrelated logging change. I stage only the lines that implement the fix, then open the file under **Staged Changes** to verify what the commit will contain. The logging change stays in **Changes** for a separate commit.

### History and blame

When a SQL query starts excluding valid orders, I start with the narrowest view that can answer my question.

- **Blame** identifies the last commit that touched the filter. If I want the details outside the code area, I use **Git: Toggle Git Blame Status Bar Item**.
- **Timeline** lets me compare older revisions of the query. This helps when the latest edit only reformatted the condition. I filter the view to Git commits to exclude local saves.
- **Source Control Graph** shows where the change entered the branch history. Opening the commit reveals whether the same change also modified a schema or a test.

### Diff and conflict resolution

I use the diff editor to compare revisions and the three-way Merge Editor when two changes overlap. For example, one branch renames an order identifier while another adds a filter on the old name. Accepting either side alone could lose a requirement. I edit the result to keep the filter and use the new identifier, then run the relevant test.

**Complete Merge** stages the resolved file. If a rebase is in progress, I return to the terminal to check for remaining conflicts and continue the rebase.

## Git CLI

I prefer the terminal for interactive rebase because I can review the complete sequence before Git rewrites it. On a personal branch, I first check for a clean working tree and inspect the recent history.

```bash
git status
git log --oneline -5
```

If the last three commits on a linear branch are one feature and two temporary checkpoints, I use `git rebase -i HEAD~3`. The editor lists the oldest commit first. I keep the feature as `pick` and mark both checkpoints as `fixup` to retain their changes and discard their messages.

If the rebase stops, I resolve conflicts in VS Code. Once all resolutions are staged, I run `git rebase --continue`. To abandon an in-progress rebase, I use `git rebase --abort`. I avoid rewriting commits that other contributors depend on.

## References

- VS Code — [Source Control overview](https://code.visualstudio.com/docs/sourcecontrol/overview) and [staging and committing changes](https://code.visualstudio.com/docs/sourcecontrol/staging-commits).
- VS Code — [history and blame](https://code.visualstudio.com/docs/sourcecontrol/history) and [resolving merge conflicts](https://code.visualstudio.com/docs/sourcecontrol/merge-conflicts).
- Git — [interactive rebase and conflict handling](https://git-scm.com/docs/git-rebase).

