# Merge strategies and history management

Choose an integration method based on what future readers need to recover. A release may need the original reviewed commits, while a small feature may be easier to revert as one unit.

## What reaches the target?

| Method | History and identity | When it helps and what it costs |
| --- | --- | --- |
| Git merge commit (`git merge --no-ff topic`) | Joins histories with a new commit when integrating new work. Original commits and IDs remain reachable. | Preserves branch boundaries and detailed provenance. Frequent merges make the graph busier. |
| Git fast-forward (`git merge --ff-only topic`) | Advances the target pointer if it is an ancestor of the topic tip. Keeps IDs without a merge commit. Refuses divergent histories. | Useful for a linear series of reviewed commits. No separate integration marker. |
| Git squash (`git merge --squash topic`) | Prepares the combined result in the index and working tree. A separate commit records it with one parent. | Easy to revert as a unit. Source commits gain no ancestry link through this operation. |
| Git rebase (`git rebase main` on the topic) | Replays topic changes on a new base. Rewritten commits get new IDs. The target still needs integration. | Can enable fast-forward integration. Conflicts may recur per commit and published references can diverge. |
| Hosted Rebase and Merge | Applies individual changes to the target in sequence. GitHub creates new IDs even when a local fast-forward would suffice. | Retains individual messages in linear history. Original IDs may no longer identify the integrated commits. |
| Git interactive rebase (`git rebase -i`) | Lets the author reorder, edit, combine or omit commits before integration. | Improves review of a draft series. Rewriting can disrupt collaborators and change intermediate states. |

Merge examples assume the target is checked out. Hosting platforms can combine operations and apply repository policies. Check the resulting graph before relying on a button label.

## Personal workflow

Create a [development branch](branch-naming.md), work incrementally, and make meaningful commits whenever possible. Use personal checkpoints only when needed, for example `git commit -m "wip: adjust SHAP plots"` after staging work. Synchronize with `git push origin feat/my-new-feature` for that branch.

```mermaid
flowchart TD
    A[Create development branch] --> B[Make meaningful commits and optional WIP checkpoints]
    B --> C[Sync personal branch with remote]
    C --> D{Would cleanup help review?}
    D -->|Yes| E[Rebase interactively and verify history]
    E --> F[Update remote personal branch]
    F --> G[Open or update pull or merge request]
    D -->|No| G
    G --> H[Review final message and use Squash and Merge]
    H --> I[Meaningful Conventional Commit on target]
```

## Interactive rebase

Clean up repeated checkpoints, clarify messages or organize logical changes when that improves review. Skip this step for an already useful history.

1. Check for a clean working tree and index. Save pending work first. Inspect the branch and confirm the intended target. The following example assumes a current `origin/main` after fetching.

```bash
git status
git log --oneline
git fetch origin
git merge-base origin/main HEAD
git log --oneline --reverse origin/main..HEAD
```

2. On a simple linear topic, the merge base is the common ancestor before the work to review. Inspect the commits unique to the branch. For a history with merges, inspect `git log --graph --oneline --decorate` first. Ordinary rebase can flatten merges and a graph can have multiple best common ancestors.

3. Choose **one** range. Use `git rebase -i HEAD~5` only if the last five commits on a linear branch are exactly the intended set. For four, use `HEAD~4`. To select the entire linear topic from a verified single base instead, use the following in Bash.

```bash
git rebase -i "$(git merge-base origin/main HEAD)"
```

This organizes work on the existing base. Rebasing onto the latest target tip is a separate decision.

| Action | Effect |
| --- | --- |
| pick | Keep the change. |
| reword | Edit the message. |
| edit | Pause to amend or split the commit. |
| squash | Fold into the previous commit and edit the combined message. |
| fixup | Fold into the previous commit and discard the incoming message. |
| drop | Omit the commit and its change. |

The editor shows the series oldest first, unlike the usual log. Keep the first feature and fold its three plot checkpoints into it. Use the actual IDs shown by Git.

```text
pick  a123456 feat(xai): add SHAP analysis
fixup b123456 wip: adjust SHAP plots
fixup c123456 wip: continue plot implementation
fixup d123456 wip: finish plot adjustments
pick  e123456 test(xai): add explanation tests
```

Save and close the editor. On conflict, inspect `git status`, resolve the affected files, stage each resolution (for example `git add src/plots.py`), then run `git rebase --continue`. Repeat as needed. To abandon the in-progress operation and restore the starting branch state, run `git rebase --abort`.

Review `git status` and `git log --oneline --reverse origin/main..HEAD`, inspect the diff and run project tests. Expect these subjects in order, with new IDs for rewritten commits and their rewritten descendants.

```text
feat(xai): add SHAP analysis
test(xai): add explanation tests
```

For future staged corrections, `git commit --fixup=a123456` marks the intended target by its ID. Include both commits in a later `git rebase -i --autosquash origin/main` to arrange the fixup automatically. This example also rebases onto the target tip. Inspect the proposed order before saving.

## Updating published work

A normal push can fail after a rewrite because the previous remote tip is no longer an ancestor of the new tip. Anyone based on the old commits may have to reconcile diverging histories. Coordinate explicitly before rewriting shared work. Protected branches should normally block force pushes to preserve reviewed history.

For your own branch, inspect the remote work before replacing it. With a suitable upstream and push configuration, use the first form below, or specify the remote and branch explicitly.

```bash
git push --force-with-lease
# Explicit alternative:
git push --force-with-lease origin feat/my-new-feature
```

Plain `--force` bypasses the normal ancestry check without verifying the expected tip. These lease forms require the remote tip to match the local remote-tracking reference. A background fetch can advance that reference to work you have never reviewed. A matching lease therefore cannot prove that your update preserves everyone's work. For stronger control, record a reviewed remote ID before rewriting and use it as the explicit expected value in `--force-with-lease=<ref>:<expect>`. If rejected, inspect and reconcile remote changes before retrying.

## Squash and Merge

For personal projects, prefer one meaningful target commit per completed delivery. A concise mainline makes deliveries easier to find and can feed configured release automation. Use a [Conventional Commits](commit-messages.md) request title such as `feat(xai): add SHAP analysis` and ensure the **final message** follows that specification, covers the whole delivery, and records any breaking changes. Remove checkpoint text from suggested messages.

A squash sacrifices commit-level ancestry and can make individual changes harder to trace or bisect. Preserve the series when separate commits carry important review or audit context. Default messages vary by host and repository settings. GitLab can add a merge commit alongside the squash commit depending on the merge method.

Interactive rebase improves the current source branch. Squash and Merge consolidates delivery on the target and leaves the source history untouched. Earlier messages may remain visible in request records or feed suggested squash text. Cleaning up before review can reduce noise, but previously published commits may survive in activity logs, other clones or references.

## References

- Git history — [merge](https://git-scm.com/docs/git-merge), [rebase](https://git-scm.com/docs/git-rebase), [merge-base](https://git-scm.com/docs/git-merge-base)
- Publishing — [push and lease semantics](https://git-scm.com/docs/git-push), [commit and fixup](https://git-scm.com/docs/git-commit)
- Hosted integration — [GitHub merge methods](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/about-merge-methods-on-github), [GitLab squash settings](https://docs.gitlab.com/user/project/merge_requests/squash_and_merge/), [Azure Repos completion options](https://learn.microsoft.com/en-us/azure/devops/repos/git/complete-pull-requests?view=azure-devops)
