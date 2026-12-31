# Merge strategy comparison

A branching strategy determines where work happens. The integration method determines what the target branch will remember. Two methods can produce identical files while preserving different evidence about who changed what, which commits belong together, and when the work was integrated.

[Comparison](#comparison) · [Diverged branches](#diverged-branches) · [Fast-forward](#fast-forward) · [Interactive rebase](#interactive-rebase) · [Published work](#updating-published-work) · [Decision guide](#decision-guide)

## Comparison

| Method | What reaches the target | Original feature IDs preserved on target? | Main trade-off |
| --- | --- | --- | --- |
| Merge commit | Original commits plus a commit with two parents | Yes | Explicit integration point, more branches in the graph. |
| Fast-forward | Existing commits, with the target pointer moved forward | Yes | No extra commit, but the target must be an ancestor of the feature tip. |
| Squash and Merge | One combined commit in the single-parent case | No | The delivery is easy to locate, but its individual steps are harder to isolate. |
| Rebase followed by fast-forward | A linear series of replayed commits | No, for rewritten commits | Separate changes remain visible, but conflict resolution can repeat across commits. |

A local `git rebase` on a feature branch prepares that branch. It leaves `main` where it was. A hosting platform's **Rebase and Merge** action also integrates the result into the target.

## Diverged branches

Two engineers start from **A**, a working sales pipeline. One adds incremental loading in **B**, then makes retries safe in **C**. Meanwhile, **D** changes the order identifier on `main`. The feature branch is called `topic` in the commands below.

```mermaid
flowchart LR
    A["A · Full load"] --> D["D · New order ID · main"]
    A --> B["B · Incremental load"] --> C["C · Safe retries · topic"]
```

Arrows run from parent to child. Letters stand for commit IDs. Each option below starts from this same graph with a clean working tree. The diagrams show ancestry reachable from `main` after integration.

### Merge commit

```mermaid
flowchart LR
    A["A"] --> D["D"] --> M["M · main"]
    A --> B["B"] --> C["C"] --> M
```

With `main` checked out, `git merge --no-ff topic` records **M** with parents **D** and **C**. Both original IDs remain reachable. In this diverged example a normal merge also creates a merge commit. The option makes the integration point explicit even when a fast-forward is possible.

**When it helps.** A reviewer investigating duplicate orders can inspect C as originally reviewed and M for changes made during conflict resolution. The additional merge commits can make a busy repository harder to scan. `git log --first-parent --oneline main` shows the mainline integration points.

### Squash and Merge

```mermaid
flowchart LR
    A["A"] --> D["D"] --> S["S · Combined load and retry changes · main"]
```

**S** contains the combined changes from B and C adapted to D. Its only parent is D. The original commits remain on `topic` while that branch exists. They do not become ancestors of `main` through the squash.

In local Git, the first command prepares the combined changes in the index and working tree. The second records them after inspection and testing. This example assumes `main` is checked out.

```bash
git merge --squash topic
git diff --cached
# After reviewing the staged changes and testing the result:
git commit -m "feat(ingestion): add retry-safe incremental loads"
```

**When it helps.** B alone can duplicate orders after a retry. I would squash this delivery so the incomplete behavior never appears as a separate revision on `main`. If only C later needs to be reversed, S cannot isolate it. A targeted correction may be safer than undoing the entire loader.

For a hosted request, I use a Conventional Commit as the title and check that the final subject describes the entire delivery. I remove checkpoint text and retain breaking change notices so release tools can interpret the result.

### Rebase followed by fast-forward

```mermaid
flowchart LR
    A["A"] --> D["D"] --> B2["B2 · Load"] --> C2["C2 · Retries · main"]
```

The following local sequence assumes a current local `main` and a private `topic` branch. Switching to `topic` and rebasing it replays B and C onto D. Only the final command advances `main`.

```bash
git switch topic
git rebase main
# Verify the replayed changes before integration.
git switch main
git merge --ff-only topic
```

**B2** and **C2** have new IDs because their parents changed. A review link to C still identifies the original commit. If both steps touch the order identifier, the same decision may need to be resolved twice.

**When it helps.** I would preserve a linear series if B were an independently useful change, such as adding a compatible checkpoint table, and C enabled the loader. Each revision could then be tested separately. Replaying the original unsafe B would leave a misleading intermediate state for anyone bisecting a regression.

### When a clean merge still fails

D renames the business key in a mapping file. C still deduplicates on the old field in a separate SQL query. Git can combine both files without a textual conflict, yet the pipeline may now fail or count orders twice.

The integration test runs the same batch twice against the new schema. The second run should leave both the order count and sales total unchanged. A passing test on the original feature branch does not cover its interaction with D.

## Fast-forward

Suppose D never landed. The target still points to A, which is already an ancestor of C.

```mermaid
flowchart LR
    A["A · main before"] --> B["B"] --> C["C · topic and main after"]
```

On `main`, `git merge --ff-only topic` moves the branch pointer to C without creating a commit or changing any IDs. There is no separate record in the graph of when the feature entered `main`.

With D present, the same command refuses the update. This is useful when a project requires a linear history. In this example the refusal reflects divergent ancestry, even if the files would merge cleanly.

## Hosting platforms

Repository settings affect the graph produced by a pull or merge request.

| Platform | Behavior worth checking |
| --- | --- |
| GitHub | Rebase and Merge creates new commit IDs even when a local fast-forward could have kept them. |
| GitLab | Squashing can add both a squash commit and a merge commit, depending on the configured merge method. |
| Azure Repos | A semi-linear merge rebases the source commits and then creates a two-parent merge commit. |

## Interactive rebase

I use interactive rebase when the order or wording of commits makes a review difficult. A clear series can go straight to review. The following example keeps a SHAP feature and its tests separate while removing three temporary messages.

### Selecting the range

On the personal branch, check that the working tree and index are clean. Save pending work before starting. This example uses `origin/main` as the review target.

```bash
git status
git log --oneline
git fetch origin
git merge-base origin/main HEAD
git log --oneline --reverse origin/main..HEAD
```

For a linear branch, compare the commits unique to the branch with the range you intend to rewrite. If the history contains merges, inspect `git log --graph --oneline --decorate` first. Ordinary rebase can flatten merges, and some graphs have multiple best common ancestors.

Use `git rebase -i HEAD~5` only when the last five commits are exactly the intended set. To select the whole linear branch from a verified single merge base instead, use the following in Bash.

```bash
git rebase -i "$(git merge-base origin/main HEAD)"
```

This organizes work on the existing base. Rebasing onto the latest target tip is a separate decision.

### Organizing the commits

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

### Resolving conflicts and verifying the result

1. If the replay stops, inspect `git status`. Resolve the affected files and stage the resolutions, for example with `git add src/plots.py`.
2. Run `git rebase --continue` after resolving each conflict. To abandon the in-progress rebase and restore the branch to its starting state, use `git rebase --abort`.
3. Review `git status` and `git log --oneline --reverse origin/main..HEAD`. Compare the resulting changes with the intended delivery and run the tests.

The resulting series should have these subjects. The combined feature and the test commit that follows it receive new IDs.

```text
feat(xai): add SHAP analysis
test(xai): add explanation tests
```

For a future staged correction, `git commit --fixup=a123456` marks the intended target. Replace the example ID with the current ID of the commit to fix. Include both commits in a later `git rebase -i --autosquash origin/main` to arrange the fixup automatically. This example also rebases onto the target tip. Inspect the proposed order before saving.

## Updating published work

A normal push can fail after a rewrite because the remote tip is no longer an ancestor of the new tip. Anyone who built on the original commits may need to reconcile diverging histories. I avoid rewriting shared branches without explicit coordination. Protected branches should normally block force pushes.

**Example.** I publish a personal branch and start cleaning up its history. A colleague pushes a test to that branch. An ordinary force push can replace the remote tip and remove the test from the branch. A lease can detect this change if the expected tip still matches the revision I reviewed.

For your own branch, inspect the remote work before replacing it. With a suitable upstream and push configuration, use the first form below, or specify the remote and branch explicitly.

```bash
git push --force-with-lease
# Explicit alternative:
git push --force-with-lease origin feat/my-new-feature
```

Plain `--force` bypasses the normal ancestry check without verifying the expected tip. These lease forms require the remote tip to match the local remote-tracking reference. A background fetch can advance that reference to work you have never reviewed. A matching lease therefore cannot prove that your update preserves everyone's work. For stronger control, record a reviewed remote ID before rewriting and use it as the explicit expected value in `--force-with-lease=<ref>:<expect>`. If rejected, inspect and reconcile remote changes before retrying.

## Decision guide

| What matters most? | My choice | What I verify |
| --- | --- | --- |
| One coherent delivery with temporary checkpoints | Squash and Merge | The final message covers the change and the combined result passes tests. |
| Original commit IDs and an explicit integration point | Merge commit | The project permits merge commits and the conflict resolution preserves both changes. |
| A linear history with the original IDs | Fast-forward only | The target is an ancestor of the source tip and every commit belongs on the target. |
| A linear history after divergence | Rebase and fast-forward, or hosted Rebase and Merge | Rewriting is acceptable and each replayed change is worth preserving. |
| A confusing draft series | Interactive rebase before choosing an integration method | The selected commits are mine to rewrite and the cleanup improves review. |

## References

- Git history — [merge](https://git-scm.com/docs/git-merge), [rebase](https://git-scm.com/docs/git-rebase), [merge-base](https://git-scm.com/docs/git-merge-base)
- Publishing — [push and lease semantics](https://git-scm.com/docs/git-push), [commit and fixup](https://git-scm.com/docs/git-commit)
- Hosted integration — [GitHub merge methods](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/about-merge-methods-on-github), [GitLab squash settings](https://docs.gitlab.com/user/project/merge_requests/squash_and_merge/), [Azure Repos completion options](https://learn.microsoft.com/en-us/azure/devops/repos/git/complete-pull-requests?view=azure-devops)
