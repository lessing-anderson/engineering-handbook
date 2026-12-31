# Commit messages

Git recommends a short summary on the first line, followed by a blank line and further detail when needed. It leaves the wording and classification of changes to each project.

**Conventional Commits 1.0.0** is a widely adopted specification that provides a consistent and machine-readable structure for commit messages. It is supported by an established ecosystem of validation, changelog generation, and release automation tools.

I follow this specification in my projects because it promotes consistency, improves the readability of commit history, and facilitates integration with existing development tools.

[Format](#message-format) · [Writing](#writing-conventions) · [Types](#permanent-types) · [Scopes](#choosing-a-scope) · [WIP](#temporary-checkpoints) · [Breaking changes](#breaking-changes-and-releases) · [Template](#install-the-template)

## Message format

```text
<type>[optional scope][optional !]: <description>

[optional body]

[optional footer(s)]
```

For example, `fix(ingestion): prevent duplicate orders on retry` is a complete message. The brackets in the format above mark optional elements.

| Element | Required by the specification? | Purpose |
| --- | --- | --- |
| Type | Yes | Classifies the change. A new feature uses `feat` and a bug fix uses `fix`. Other types are allowed. |
| Scope | No | Names the affected area in parentheses, such as `(ingestion)`. |
| `!` | Only for a breaking change without a breaking change footer | Signals incompatibility immediately before the colon. |
| Description | Yes | Summarizes the change after a colon and a space. |
| Body | No | Explains the motivation, constraints, or implementation decisions. |
| Footers | Optional unless a breaking change lacks `!` | Record structured information such as issue references or migration guidance. |

A blank line separates the subject from the body and the footer block from the preceding section.

## Writing conventions

I follow Git's recommendation for a short subject and use the imperative mood to describe what the change does. The following choices complement the specification.

| Convention | Rationale |
| --- | --- |
| Write in English, with lowercase types and scopes. | A consistent vocabulary makes related changes easier to find. |
| Start the description with a lowercase imperative verb such as `add` or `prevent`. Omit the final period. | The subject reads as a concise answer to “What will this commit do?” |
| Preserve the spelling of acronyms, technologies, and identifiers such as `SQL`, `PySpark`, and `customer_id`. | Exact names are easier to recognize and search for. |
| Aim for 50 characters or fewer, including the prefix. I use 72 as my upper limit. | Short subjects fit compact history views. The extra space allows a meaningful scope or technical name. |
| Wrap body lines around 72 characters when practical. | Short lines remain readable in terminals and quoted patches. |

Neither Git nor Conventional Commits enforces these length limits. I use the subject to describe the result, leaving review activity and development status out of permanent messages.

A commit message should describe a single logical change. Difficulty summarizing a commit in one concise sentence may indicate that it contains unrelated changes and should be split.

## Permanent types

Conventional Commits explicitly defines the semantics of `feat` and `fix` while allowing additional types. A broader set of commit types, influenced by the Angular commit message conventions, has become common in software development.

I adopt the following 11 widely recognized commit types to maintain consistency across projects and compatibility with established development tools.

These types are supported by both Commitlint and Commitizen. They also correspond to the complete set defined by `@commitlint/config-conventional`, a predefined configuration for Commitlint, a tool that validates commit messages against configurable rules.

| Type | Use for | Example |
| --- | --- | --- |
| feat | New functionality | `feat(ga): add tournament selection logic` |
| fix | Correct a defect | `fix(ga): prevent division by zero in fitness` |
| docs | Documentation, including README edits and thesis citations | `docs: add references to the XAI chapter` |
| style | Formatting only, such as running Black | `style: format Python modules with Black` |
| refactor | Restructure without changing behavior | `refactor(model): simplify the training pipeline` |
| perf | Improve performance | `perf(silver): reduce SQL join time` |
| test | Add or correct tests | `test(data): add schema validation tests` |
| build | Build system or dependencies, including requirements.txt | `build: upgrade PySpark` |
| ci | Integration or delivery workflows | `ci: configure deployment in GitHub Actions` |
| chore | Other maintenance | `chore: update .gitignore` |
| revert | Undo an earlier change | `revert: restore the previous retry policy` |

## Choosing a scope

I include a scope when it helps locate related changes. For example, `fix(quality): reject missing customer IDs` distinguishes a validation rule from an ingestion change. In a single-purpose repository, `build: upgrade PySpark` may already be clear enough.

Useful scopes follow stable components or business domains. A separate scope for each function makes history harder to filter. These examples depend on the project's architecture.

| Context | Examples |
| --- | --- |
| Data engineering | ingestion, transformation, quality |
| Lakehouse | bronze, silver, gold |
| Machine learning | model, training, ga, xai, data |
| Backend | api, auth, database |
| Frontend | ui, routing, components |
| Infrastructure | terraform, network, storage |
| DevOps | docker, deployment, monitoring |

## Temporary checkpoints

I reserve `wip` for unfinished work on personal branches, for example when synchronizing across machines before a logical change is complete.

```text
wip: continue ingestion pipeline implementation
```

These checkpoints may be pushed to a personal remote branch. Once a change stands on its own, I give it a meaningful message. I [consolidate temporary commits](merge-strategies.md#interactive-rebase) when needed and keep them off shared integration branches and out of the final history of `main`.

The conventional Commitlint preset excludes `wip`. Validation may need a specific exception for personal branches. Checkpoints must never drive release versions or appear in changelogs.

## Body and footers

The subject identifies the change. A body is useful when the reason for a decision would otherwise disappear from the history.

```text
fix(transformation): prevent duplicate sales records

Retries can deliver the same sale twice. Keep the record with the
latest ingestion timestamp for each business key so that retries
preserve corrections.

Refs: #123
```

Footer syntax, Git parsing, and issue tracking follow different rules.

- **Conventional Commits** defines a footer as a token, a separator (`: ` or ` #`), and a value. Multiword tokens use hyphens, with a special exception for `BREAKING CHANGE`. Values can span lines until another valid footer begins.
- **Git trailers** are structured lines that Git can parse with `git interpret-trailers`. Conventional Commits extends this syntax, so the two parsers may recognize different lines.
- **Issue tracking** depends on the hosting platform. I use `Refs: #123` for context. On GitHub, `Fixes #123` in a commit message can close the issue when the commit reaches the default branch.

## Breaking changes and releases

A change is breaking when existing consumers must adapt to keep using a published interface. Examples include removing a library function, renaming a configuration key, or changing a public API or data contract. An internal database migration that preserves the contract need not affect consumers.

Any type can signal a breaking change. When the subject alone explains the incompatibility, `!` is sufficient.

```text
fix(api)!: reject unsigned requests
```

I include a footer when consumers need migration instructions. The uppercase footer token can be `BREAKING CHANGE:` or `BREAKING-CHANGE:`. With this footer, the subject's `!` is optional.

```text
feat(customers)!: change customer identifier type

BREAKING CHANGE: customer_id is now a string instead of an integer.
Downstream consumers must update their schema definitions.
```

For a stable public API under Semantic Versioning 2.0.0, a typical release policy uses the highest applicable increment.

| Change | Increment | Example from 2.3.4 |
| --- | --- | --- |
| Compatible bug fix (`fix`) | PATCH | 2.3.5 |
| Compatible feature (`feat`) | MINOR | 2.4.0 |
| Breaking change of any type | MAJOR | 3.0.0 |

Projects in initial development (`0.x`) may use a different policy. Version changes and publication require a release process. A commit message alone triggers neither.

## Install the template

The [commit template](../templates/.gitmessage) puts reminders in the editor during an ordinary interactive `git commit`. It provides guidance without validating the message. Using `git commit -m` bypasses the editor.

With the default comment character (`#`) and default cleanup for edited messages (`strip`), Git removes the instructional comments. A custom comment character or a cleanup mode such as `verbatim` can leave them in the message.

### Configuration

Run from the handbook root. Choose one setting. The local command requires a Git checkout and applies only to that repository. The global command points repositories without an override to this same file, so the template needs a stable path.

Bash on Linux or macOS (in Git Bash on Windows, substitute `$(pwd -W)` for `$PWD`):

```bash
git config commit.template "$PWD/git/templates/.gitmessage"
# Alternatively, for your user account:
git config --global commit.template "$PWD/git/templates/.gitmessage"
```

PowerShell on Windows:

```powershell
$template = (Resolve-Path -LiteralPath './git/templates/.gitmessage').Path
git config commit.template "$template"
# Alternatively, for your user account:
git config --global commit.template "$template"
```

### Verification and removal

Inspect the effective value and its source, then check individual scopes as needed.

```bash
git config --show-origin --get commit.template
git config --local --get commit.template
git config --global --get commit.template
```

Remove only the setting you intend to clear. Removing a local override can expose the global value again.

```bash
git config --local --unset commit.template
# Or remove the user setting:
git config --global --unset commit.template
```

## Optional automation

| Tool | Role |
| --- | --- |
| Commitizen | Prompts the author to compose a structured message. |
| Commitlint | Checks messages against configured rules. |
| pre-commit | Can run validation through a `commit-msg` hook. |
| semantic-release | Can determine versions and publish releases. |
| Release Please | Prepares release pull requests with version and changelog updates. |

The type list, length limits, and temporary checkpoint policy need separate configuration where applicable. Using a shared type list does not imply that every preset rule matches these conventions.

## References

- Specifications — [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), [SemVer](https://semver.org/)
- Git — [commit](https://git-scm.com/docs/git-commit), [config](https://git-scm.com/docs/git-config), [interpret-trailers](https://git-scm.com/docs/git-interpret-trailers)
- Writing and issues — [Chris Beams on commit messages](https://cbea.ms/git-commit/), [GitHub issue linking](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)
- Authoring and checks — [Commitlint](https://commitlint.js.org/), [conventional preset](https://raw.githubusercontent.com/conventional-changelog/commitlint/master/@commitlint/config-conventional/src/index.ts), [Commitizen](https://commitizen-tools.github.io/commitizen/), [pre-commit](https://pre-commit.com/)
- Releases — [semantic-release](https://semantic-release.gitbook.io/), [Release Please](https://github.com/googleapis/release-please)
