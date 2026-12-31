# Branching strategies

A branching strategy determines where work starts, how soon changes meet, and which lines receive fixes. Git Flow, GitHub Flow, and Trunk-Based Development are established workflows. Git itself imposes none of them.

Start with two questions. Can the team release from the latest integrated code? How long can a change wait for review before other work depends on it?

## Comparison

| Strategy | Where changes meet | Main advantage | Main limitation | Good fit |
| --- | --- | --- | --- | --- |
| Git Flow | Features join `develop`. Releases reach `main` after stabilization. | A release candidate can be tested while the next version advances. | Fixes must reach multiple lines, and delayed integration can hide conflicts. | Versioned software with a distinct acceptance period and parallel development. |
| GitHub Flow | A focused branch returns to the default branch through a pull request. | Review, discussion and checks stay attached to one change. | Slow reviews let branches drift. The basic workflow leaves maintenance releases to the team. | Services, infrastructure and documentation with one active delivery line. |
| Trunk-Based Development | Contributors integrate small changes into one trunk at least daily, often several times a day. | Frequent feedback exposes incompatible changes early. | A broken trunk can block everyone. Small increments demand fast checks and prompt repairs. | Teams delivering frequent, independently testable changes to a shared system. |

GitHub Flow and Trunk-Based Development overlap. A team that merges small pull requests throughout the day can follow both. A feature branch open for three weeks can follow GitHub Flow while missing the integration cadence of trunk-based work. Pushing daily to that branch only synchronizes the author's copy.

## Git Flow

In the classic model, `main` records production releases and `develop` integrates upcoming work. This guide uses `main` for the original model's `master`.

1. Start feature branches from `develop` and merge completed work back there.
2. Cut a release branch from `develop` when the planned features are ready. Limit it to stabilization and release preparation while new work continues on `develop`.
3. Merge the release into `main`, tag the version, and merge the release branch back into `develop` so the fixes survive.

**Example.** A desktop application needs two weeks of acceptance testing for 4.2 while work on 4.3 continues. Isolating 4.2 protects the candidate from new features. Assign an owner to track fixes across branches. If the team ships directly after automated checks, maintaining two permanent branches may add work with little benefit.

## GitHub Flow

Branch from the default branch, commit a focused change, open a pull request, address review feedback and check the results of automated tests. Merge when ready and delete the completed branch. Define deployment timing separately. A merge can trigger deployment or produce an artifact for later promotion.

**Example.** A Terraform change adds a private storage endpoint. Attach the plan to the review, check for unintended replacements and refresh the plan if the target changes. The pull request keeps the rationale and review together. If approvals routinely take days, split unrelated edits and arrange review earlier.

This is a practical starting point for the handbook's [personal workflow](merge-strategies.md#personal-workflow). The choice of [branch name](branch-naming.md) and whether to squash are separate project decisions.

## Trunk-Based Development

Work directly on the trunk where policy permits, or use very short-lived branches for review and CI. Divide large features into compatible increments. Keep the trunk releasable by testing each increment and fixing or reverting failures promptly. Integration frequency and production deployment frequency can differ.

**Example.** A sales pipeline is replacing a customer key. Add the new column alongside the old one, populate both, and test uniqueness and null rates. Migrate consumers in later changes. Remove the old field only after the agreed compatibility window and consumer checks. Each step can reach the trunk independently. The trade-off is temporary support for both representations.

For unfinished functionality, a feature flag can separate code integration from exposure. Assign an owner and a removal condition so temporary paths do not become permanent test obligations.

## One production bug, three routes

Suppose version 4.2.0 duplicates imported orders and the next feature is already in development. Include a regression test with the fix.

| Strategy | How to deliver the correction |
| --- | --- |
| Git Flow | Branch from the affected production release on `main`. Merge the hotfix into `main` and tag the patch. Also merge it into `develop`, or into the active release branch that will flow back to `develop`. |
| GitHub Flow | If the default branch can ship, open a focused fix pull request against it, run checks, merge and deploy. If only 4.2.x may change, define a maintenance line and backport policy. |
| Trunk-Based Development | Fix and verify on trunk first when reproducible there. Release from trunk if possible. For a supported release branch, selectively backport the fix and rerun tests on that branch. |

A release branch alone does not imply Git Flow. A trunk-based team can cut one late for stabilization while all new development continues on trunk. For several supported versions, document which lines receive patches, who backports them and how each is tested.

## Choosing and revisiting a strategy

- **One delivery line with review before integration:** start with GitHub Flow. If branches age while waiting for approval, measure review time before adding another permanent branch.
- **Frequent integration with fast feedback:** use trunk-based practices. Keep required reviews short and track how quickly the team restores a failing build.
- **Parallel release stabilization and feature work:** compare a late release branch against full Git Flow. Choose the additional `develop` line when separating upcoming work from the production record justifies ongoing synchronization.

Revisit the choice when release delays, repeated conflicts or missed backports become common. Use [merge strategies](merge-strategies.md) to decide which commit history to retain within the chosen workflow.

## References

- Vincent Driessen, [A successful Git branching model](https://nvie.com/posts/a-successful-git-branching-model/), including the author's 2020 reflection on continuous delivery.
- GitHub Docs, [GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow).
- Paul Hammant, [Trunk-Based Development](https://trunkbaseddevelopment.com/) and [Branch for release](https://trunkbaseddevelopment.com/branch-for-release/).
- DORA, [Trunk-based development](https://dora.dev/capabilities/trunk-based-development/).
