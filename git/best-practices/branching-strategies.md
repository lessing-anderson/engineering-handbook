# Branching strategies

Git leaves each project to decide where changes come together and which revision is safe to release. The most useful distinction is whether the team can keep shipping from the latest integrated code while other work continues.

[My approach](#my-approach) · [Strategy overview](#strategy-overview) · [Choosing a strategy](#choosing-a-strategy)

1. [Small team and sequential development](#scenario-1--small-team-and-sequential-development)
2. [Parallel development and coordinated releases](#scenario-2--parallel-development-and-coordinated-releases)
3. [Changing delivery priorities](#scenario-3--changing-delivery-priorities)
4. [Production fixes](#scenario-4--production-fixes)

## My approach

**GitHub Flow is my default for personal projects.** I work on a focused branch and review the complete change in a pull request before integrating it into `main`. For a documentation update or a pipeline change that can ship independently, a second permanent branch would give me another copy to keep in sync without solving a release problem.

My [integration workflow](merge-strategies.md#personal-workflow) covers how I prepare and merge a pull request.

## Strategy overview

| Strategy | Where changes come together | How a release is prepared |
| --- | --- | --- |
| Git Flow | Feature branches merge into `develop`. | A release branch stabilizes a batch of changes before it reaches production on `main`. |
| GitHub Flow | A focused pull request targets the default branch. | A reviewed revision of `main` can be released when checks pass. |
| Trunk-Based Development | Small changes reach one shared branch at least daily, directly or through short-lived branches. | A tested trunk revision can ship directly or become the base of a temporary release branch. |

GitHub Flow and Trunk-Based Development can coexist. A pull request describes how a change is reviewed. The time it takes to reach the shared branch determines the integration cadence. Daily pushes to a personal branch still leave the work isolated.

## Scenario 1 — Small team and sequential development

Two data engineers maintain one production version of a sales pipeline. They finish one feature before starting the next. Their current task is to replace a nightly full load with an incremental load. One engineer implements the change and the other reviews it.

CI runs basic tests on sample orders. Development and acceptance testing share one environment, so the team reserves it for a trial run before deployment. The same acceptance test applies to all three strategies.

**The first trial fails.** A job stops after writing orders but before saving its checkpoint. Retrying the batch duplicates sales. The team fixes the write logic, adds a regression test, and repeats the trial. Approval requires matching the full-load totals even after a retry.

### Git Flow

```mermaid
gitGraph
    commit id: "Full load"
    branch develop
    commit id: "Baseline"
    branch incremental
    commit id: "Load changes"
    checkout develop
    merge incremental id: "Ready"
    branch release
    commit id: "Fix retry"
    checkout main
    merge release id: "Approved"
    checkout develop
    merge release id: "Sync fix"
```

The trial runs from the release branch. The team fixes the duplicate writes there, then carries the correction into both `main` and `develop`. Since no second feature is waiting, the team pays the cost of synchronizing branches without gaining time for parallel development.

### GitHub Flow

```mermaid
gitGraph
    commit id: "Full load"
    branch incremental
    commit id: "Load changes"
    commit id: "Fix retry"
    checkout main
    merge incremental id: "Approved"
```

The trial runs on the pull request build. The reviewer can see the failed test and the correction together. After approval, CI verifies the merged revision before deployment. If the shared environment is busy, the pull request waits, but there is no second line of work to block.

### Trunk-Based Development

```mermaid
gitGraph
    commit id: "Full load"
    commit id: "Add checkpoint"
    commit id: "Trial mode"
    commit id: "Fix retry"
    commit id: "Enable load"
```

The team integrates the checkpoint and incremental loader in small steps. Trial mode writes to a separate table while production continues to run the full load. The team enables incremental processing only after the retry test passes. If trial writes cannot be isolated, a short-lived branch gives the team a safer place to verify the change.

**My choice.** I would use GitHub Flow here. One pull request keeps the implementation, failed trial, fix, and approval together. I would add a separate release branch only if another change needed to move ahead during acceptance.

## Scenario 2 — Parallel development and coordinated releases

An order processing service runs version 4.1 in production. Version 4.2 must pass five days of acceptance testing on a fixed build. Three teams are working in parallel.

| Change | Status at the release cutoff |
| --- | --- |
| **A — Retry protection** | Ready. Prevents duplicate orders when an import retries. |
| **B — Refund export** | Fails reconciliation. Finance can defer it to 4.3. |
| **C — Audit report** | Passes its own tests but reads a table introduced by B. Operations expects it in 4.2. |

**Can the team ship A and C without B?** Only if the table can be delivered and populated independently of the faulty export. Otherwise C must wait with B, or the release date must move. The three strategy diagrams show the original plan with A alone. Two independent scenarios then interrupt that plan. A new feature must ship before A, or a production defect needs an urgent patch.

### Environment comparison

These examples show how each workflow can support the 4.2 release. The team can share environments or provision temporary ones as long as ongoing development stays isolated from the build under acceptance testing.

| Stage | Git Flow | GitHub Flow | Trunk-Based Development |
| --- | --- | --- | --- |
| Individual checks | CI on each feature branch | CI on each pull request | CI on each small change |
| Integration | Temporary builds for dependent features, then checks on `develop` | Combined pull request builds and optional preview environments | Isolated tests on trunk with features enabled and disabled |
| Urgent feature D without A | Separate build from production on `main` | Preview and test a branch from the 4.1 tag | Test a 4.1 backport separately from trunk CI |
| Acceptance testing | Fixed build from `release-4.2` | Fixed build from the `4.2-rc1` tag | Fixed build from a temporary `release-4.2` branch |
| Production | Approved release recorded on `main` | Approved artifact from the tested revision | Approved artifact from the tested revision |

### Git Flow

The classic model uses `main` for production releases and `develop` for upcoming work. Feature branches return to `develop`. A release branch isolates the selected changes while the next version advances.

```mermaid
gitGraph
    commit id: "Live" tag: "4.1"
    branch develop
    commit id: "Base"
    branch retry
    commit id: "A"
    checkout develop
    branch refunds
    commit id: "B"
    checkout develop
    branch audit
    commit id: "C"
    checkout develop
    merge retry id: "A ready"
    branch release-4.2
    commit id: "Candidate"
    checkout refunds
    commit id: "B fixed"
    checkout develop
    merge refunds id: "B ready"
    merge audit id: "C ready"
    checkout main
    merge release-4.2 id: "Ship" tag: "4.2"
    checkout develop
    merge release-4.2 id: "Sync"
```

**The decision comes before the branch is cut.** The release coordinator confirms that A works alone, holds B and C out of `develop`, and records the candidate revision. Once `release-4.2` exists, B and C can enter `develop` for 4.3 without changing the candidate.

**What can go wrong?** If all three have already merged, branching from the tip of `develop` includes all three. Reverting B alone breaks C. The team must remove C before B or select an earlier revision containing A alone, then test the actual candidate. A late discovery can cost another five days.

**Who owns the release?** A dedicated release manager or a rotating team member can coordinate the cutoff. Someone needs authority to defer features, confirm dependencies with their owners, record which build passed, and verify that fixes reach every affected branch. Without that ownership, teams can each approve their own change while nobody verifies the combined release.

#### Where the changes are tested

Git Flow does not require a dedicated test environment for each branch. In this example, CI runs automated checks for each change. The team provisions a temporary environment only when it needs to test interacting features together.

| What to verify | Where and how |
| --- | --- |
| A works without B or C | CI tests the proposed merge of `retry` into `develop` without the refund table. |
| C reads the data produced by B | CI builds a temporary merge of `refunds`, `audit`, and `develop` and runs it against an isolated database. The test compares audit totals with known orders. Once B is fixed and the combined tests pass, B merges into `develop` first, followed by C. |
| The approved scope stays unchanged | A shared acceptance environment runs the pinned 4.2 candidate for five days. Later builds from `develop` go elsewhere. |

If only one shared test environment is available, the team can schedule tests in separate windows and reset the data between runs. Reserving it for 4.2 delays the combined B and C test. Deploying B and C there during acceptance would invalidate the test of the fixed candidate.

### GitHub Flow

Changes start from the default branch and return through reviewed pull requests. When each change can ship on its own, the latest approved revision of `main` is a natural release candidate.

```mermaid
gitGraph
    commit id: "Live" tag: "4.1"
    branch retry
    commit id: "A"
    checkout main
    branch refunds
    commit id: "B"
    checkout main
    branch audit
    commit id: "C"
    checkout main
    merge retry id: "A ready" tag: "4.2-rc1"
    checkout refunds
    commit id: "B fixed"
    checkout main
    merge refunds id: "B ready"
    merge audit id: "C ready"
```

**The candidate and the branch tip diverge.** The team records the build from `4.2-rc1` after A merges. B and C pass review later and reach `main` during the five-day test. Deploying the latest build would now ship two changes absent from the approved build.

**Where it becomes costly.** If the candidate passes unchanged, the team can promote the tested artifact. If it needs a patch, a tag identifies the starting point but cannot isolate new work by itself. The team can branch from the candidate for the fix or restart acceptance on a newer build. Holding every pull request for five days avoids that choice at the cost of blocking unrelated work.

#### Where the changes are tested

In this setup, each pull request gets its own CI run. The team creates a temporary preview environment only when reviewers need to exercise the service.

| What to verify | Where and how |
| --- | --- |
| A works without B or C | CI tests the proposed merge of `retry` into `main` on a clean database. Replaying the same import twice should produce one order. |
| C reads the data produced by B | While both pull requests are open, a temporary build combines `refunds` and `audit` with `main`. After B merges, CI retests C against the updated `main` and checks the report against known refund totals. |
| The approved scope stays unchanged | The acceptance environment runs the artifact built from `4.2-rc1` for five days. Later merges into `main` trigger CI without replacing that artifact or migrating its database. |

If every merge automatically deploys to the only shared test environment, merging B would interrupt acceptance. The team can pause deployments to that environment while CI continues. Any manual review that needs the full service must then wait or use a separate preview environment.

### Trunk-Based Development

Contributors integrate small changes into a shared trunk, typically at least daily, directly or through short-lived branches. Fast automated checks and prompt repairs keep the trunk usable. Production releases can follow a slower schedule.

```mermaid
gitGraph
    commit id: "Live" tag: "4.1"
    commit id: "A ready"
    branch release-4.2
    commit id: "Candidate"
    checkout main
    commit id: "Add table"
    commit id: "Test B"
    commit id: "Test C"
    commit id: "Enable B"
    commit id: "Enable C"
```

**The team separates integration from activation.** A short-lived release branch protects the fixed candidate. On the trunk, developers add the table in a compatible migration, test the export against sample orders, and verify the report against populated data. The export and report remain disabled until reconciliation passes.

**Where it becomes costly.** A feature flag can hide the report while a background job still writes incorrect refunds. If the team cannot isolate those writes, it must stop the job or revert the change. Maintaining safe intermediate states takes engineering effort. Slow tests or a review queue measured in days also undermine daily integration.

Unlike Git Flow, this approach keeps new development on a single trunk. The release branch exists only for stabilization and any agreed support period.

#### Where the changes are tested

Here, CI checks each small change on the trunk. An isolated integration environment exercises the latest combined code under different feature settings.

| What to verify | Where and how |
| --- | --- |
| A works without B or C | Before the team cuts `release-4.2`, CI runs the retry test on `main` without the refund table. The same test runs against the release candidate. |
| C reads the data produced by B | An isolated test run enables both features, exports known refunds, and checks the report totals. A second run disables both and verifies that the background job writes no refund records. |
| The approved scope stays unchanged | The acceptance environment runs a fixed build from `release-4.2` with its own database and configuration. Later migrations and flag changes on the trunk cannot reach it. |

With only one shared environment, automated tests can still run in disposable databases. If the export also needs a shared external service, the team needs a sandbox or a separate test window. Turning off the report alone cannot isolate those external writes.

## Scenario 3 — Changing delivery priorities

Consider a different outcome for the same 4.2 release. A is already in the candidate. B and C are still out. A shipping partner announces that it will reject orders without a new warehouse code starting next Monday. **D adds that code to outbound orders.** Operations cannot activate A until the following week because the retry policy still needs approval.

| Day | What happens |
| --- | --- |
| Monday | A starts its five-day acceptance test. Production still runs 4.1. |
| Tuesday | The team starts D on the current development code, which already includes A. |
| Wednesday | D passes automated tests and the partner's sandbox checks. The test used A's new order mapper, which is missing from 4.1. |
| Thursday | The first attempt to run D on 4.1 fails. The team adapts D to the existing mapper and repeats the partner tests without A. |
| Friday | D can ship first only if the exact build passes the required release checks. A must then be tested with D included so that the next deployment preserves the warehouse code. |

### Can A be present but disabled?

If approval covers **activation**, a build containing both features may be acceptable. The team tests D with A off, verifies that the retry worker stays idle, and checks that the previous order format still works for other partners. This route requires a reliable switch that already isolates A's behavior.

If approval covers **the code in production**, disabling A is insufficient. All three diagrams below use this stricter rule. **First** marks the 4.1 build with D alone. **Later** marks the retested 4.2 build with A and D. The tags show the intended delivery order, conditional on approval.

D needs two implementations because 4.1 and 4.2 use different order mappers. Both must pass the same partner contract tests. A successful test on 4.2 cannot certify the 4.1 build.

### Git Flow — keep production separate

```mermaid
gitGraph
    commit id: "Live" tag: "4.1"
    branch develop
    commit id: "A ready"
    branch release-4.2
    commit id: "Candidate"
    checkout develop
    branch warehouse
    commit id: "D with A"
    checkout main
    branch urgent-D
    commit id: "Adapt D"
    checkout main
    merge urgent-D id: "D only" tag: "First"
    checkout release-4.2
    commit id: "D for 4.2"
    checkout main
    merge release-4.2 id: "A and D" tag: "Later"
    checkout develop
    merge release-4.2 id: "Sync"
```

**Why it works.** Production `main` still points to 4.1. The delivery owner can authorize a separate branch for D without disturbing the candidate while the partner tests run.

**Cost.** Adding a feature to a frozen release is an explicit scope exception. The team applies the reviewed `warehouse` change to `release-4.2`, reconciles the two mappers, and tests the exact combined result before promotion. The final merge back to `develop` keeps D in future releases. Missing that step risks losing D again.

### GitHub Flow — return to the deployed revision

```mermaid
gitGraph
    commit id: "Live" tag: "4.1"
    branch support-4.1
    checkout main
    commit id: "A integrated"
    branch warehouse
    commit id: "D with A"
    checkout support-4.1
    branch urgent-D
    commit id: "Adapt D"
    checkout support-4.1
    merge urgent-D id: "D only" tag: "First"
    checkout main
    merge warehouse id: "A and D" tag: "Later"
```

**Why it works.** Once A reaches `main`, a new branch from its tip inherits A. The team creates `support-4.1` from the deployed tag and targets it with a separate pull request. The diagram places the branch at its starting revision even though the team creates it on Thursday.

**Cost.** The team must be able to deploy an approved artifact from outside `main`. The original pull request still targets `main` and needs any corrections discovered in the 4.1 tests. If other features have since merged, the team also needs a branch from the 4.2 candidate tag to keep them out.

### Trunk-Based Development — verify on trunk and backport

```mermaid
gitGraph
    commit id: "Live" tag: "4.1"
    branch support-4.1
    checkout main
    commit id: "A ready"
    branch release-4.2
    commit id: "Candidate"
    checkout main
    commit id: "D with A"
    checkout support-4.1
    commit id: "Adapt D" tag: "First"
    checkout release-4.2
    commit id: "A and D" tag: "Later"
```

**Why it works.** D reaches the trunk first, but production receives the adapted 4.1 build first. The team applies D separately to the existing 4.2 release branch. The two delivery branches receive only the changes each needs.

**Cost.** The team has three revisions to verify. Trunk tests cover the new mapper, 4.1 tests cover the original mapper, and 4.2 tests cover the exact candidate. Any correction made only on a delivery branch needs a corresponding regression check on trunk.

### Which route would I choose?

| Constraint | My choice | Reason |
| --- | --- | --- |
| A can be present but must remain inactive. | Use one approved build with A disabled if the switch isolates all retry behavior and the build excludes B and C. | One implementation of D avoids maintaining two mappers. This option can work with any of the three strategies. |
| A must be absent and the project normally uses GitHub Flow. | Keep GitHub Flow and add a temporary 4.1 support branch for D. | For a single deadline, two targeted pull requests are simpler than introducing a permanent integration branch. |
| The team already maintains a production branch or supported release branches. | Use the existing Git Flow production line or the trunk-based backport process. | The team can reuse its tested deployment path and ownership rules. |
| D cannot run independently of A by Friday. | Negotiate a partner extension or an approved change in scope. | A different branch cannot supply the missing mapper or replace acceptance testing. |

**What if there is only one acceptance environment?** Replacing A's build on Thursday interrupts its five-day run. A second environment preserves that run, but adding D to the 4.2 candidate still restarts acceptance under the fixed-build policy. If D also requires five full days, Friday is already out of reach. The release owner needs an approved expedited process or a deadline extension from the partner. Branching alone cannot recover the missing test time.

## Scenario 4 — Production fixes

In a separate variation of the original plan, the team discovers during testing that version 4.1 rejects valid orders with leading zeros in their IDs. The same bug affects the 4.2 candidate. The team needs a 4.1 patch without A, and a corrected 4.2 build without B or C.

| Strategy | How the team handles the patch | What to verify |
| --- | --- | --- |
| Git Flow | A hotfix starts from production on `main`. The fix goes to `main` and the active 4.2 release branch, then back to `develop` when the release closes. | If 4.2 is delayed, the team may need to bring the fix into `develop` earlier. |
| GitHub Flow | The team branches from the 4.1 production tag and the 4.2 candidate tag, then ensures the correction also reaches `main`. | A pull request against today's `main` alone cannot produce either isolated patch. Each supported revision needs its own tested build. |
| Trunk-Based Development | The team reproduces the bug on trunk, adds a regression test and fixes it there. It backports the correction to 4.2 and a maintenance branch cut from 4.1. | If the fix depends on the new table, the older versions need an adapted fix and independent tests. |

In all three cases, the patch changes the candidate. The team records a new build and restarts the five-day test. The branching strategy determines which code is included. The acceptance policy determines when it can ship.

## Choosing a strategy

| Decision criterion | My starting point | When I would reconsider |
| --- | --- | --- |
| One feature at a time, one production version | GitHub Flow with a focused pull request. | If reviews take days, shorten the review cycle before adding branches. |
| Frequent conflicts between contributors | Small, daily integrations on trunk, with short pull requests where useful. | Slow or unreliable checks make failures hard to isolate. Improve feedback before increasing integration frequency. |
| Occasional long acceptance test | A fixed artifact or a temporary release branch if fixes are likely. | If every release needs parallel stabilization, review who coordinates scope and backports. |
| Recurring release batches and overlapping versions | Git Flow when a named owner can coordinate releases and track fixes. | If coordination costs outweigh the isolation benefit, keep a single development line and maintain only supported releases. |
| Urgent work must ship ahead of an integrated feature | A verified feature switch if dormant code is allowed, otherwise a branch from the deployed revision. | If the urgent change depends on unreleased code, budget for adaptation and retesting before promising a date. |
| One shared acceptance environment | Reserve the tested build and isolate other checks in CI. | If teams repeatedly queue for the same environment, extra branches alone will not increase testing capacity. |

## References

- Vincent Driessen, [A successful Git branching model](https://nvie.com/posts/a-successful-git-branching-model/), including the author's 2020 reflection on continuous delivery.
- GitHub Docs, [GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow).
- Paul Hammant, [Trunk-Based Development](https://trunkbaseddevelopment.com/) and [Branch for release](https://trunkbaseddevelopment.com/branch-for-release/).
- DORA, [Trunk-based development](https://dora.dev/capabilities/trunk-based-development/).
- GitLab Docs, [Review apps](https://docs.gitlab.com/ci/review_apps/) — optional temporary environments for branches or merge requests.
