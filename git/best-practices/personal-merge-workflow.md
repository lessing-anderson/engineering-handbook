# Personal merge workflow

I use **Squash and Merge** for personal projects when one pull request delivers one logical change. A single commit on `main` makes the delivery easy to find and revert. I use [interactive rebase](#interactive-rebase) only when cleaning up the development branch makes the review easier.

## Personal workflow

1. I create a feature branch from `main` and commit each logical step. I reserve `wip` commits for unfinished work on my own branch.
2. I push the branch to synchronize my work. If the history is already clear, I skip cleanup.
3. I open or update the pull request, review the complete diff, and check the test results.
4. I review the final commit message and select **Squash and Merge**.

For example, an incremental loader and its retry protection belong together because a failed run could otherwise duplicate orders. I test the same batch twice and check that the order count and sales total stay unchanged.

| Development branch | Final commit on `main` |
| --- | --- |
| `feat(ingestion): add incremental loads`<br>`fix(ingestion): prevent duplicates on retry`<br>`test(ingestion): cover repeated imports` | `feat(ingestion): add retry-safe incremental loads` |

I use the pull request title as a starting point, remove any temporary messages from the suggested text, and keep relevant breaking change notices. Squashing leaves the source branch history intact. Earlier messages may remain visible in the pull request.

## Interactive rebase

If several checkpoints obscure a useful commit, I fold them into it before review. For example, on my own branch I first check that the working tree is clean and inspect the latest commits.

```bash
git status
git log --oneline -5
```

If the last three commits on a linear branch are exactly the ones I want to organize, I run `git rebase -i HEAD~3`. The editor lists them oldest first. I keep the feature and mark its two checkpoints as `fixup` to retain their changes and discard their messages.

```text
pick  a123456 feat(xai): add SHAP analysis
fixup b123456 wip: adjust SHAP plots
fixup c123456 wip: finish plot adjustments
```

After saving, I review the log and run the tests. If a conflict occurs, I resolve it, stage the corrected files, and run `git rebase --continue`. I can return to the starting state with `git rebase --abort` while the rebase is in progress.

## Pushing the branch

For a normal update, I replace the example name with my branch name.

```bash
git push origin feat/my-new-feature
```

Rewriting commits changes their IDs. If I already pushed the old history, I check for remote changes before replacing it. I use the following command only for that case on my personal branch.

```bash
git push --force-with-lease origin feat/my-new-feature
```

The lease rejects an unexpected remote tip, but a background fetch can update the local reference before I review it. If someone else has pushed work, I reconcile it first. I avoid rewriting shared history.

## Further reading

- [Git rebase](https://git-scm.com/docs/git-rebase) and [Git push](https://git-scm.com/docs/git-push) describe the commands and their safeguards.
- [GitHub merge methods](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/about-merge-methods-on-github) explains how GitHub builds the squash message.
