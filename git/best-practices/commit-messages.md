# Commit messages

Git recommends a short summary on the first line, followed by a blank line and further detail when needed. It leaves the wording and classification of changes to each project.

**Conventional Commits 1.0.0** is a widely adopted specification that provides a consistent and machine-readable structure for commit messages. It is supported by an established ecosystem of validation, changelog generation, and release automation tools.

I follow this specification in my projects because it promotes consistency, improves the readability of commit history, and facilitates integration with existing development tools.

[Format](#message-format) · [Examples](#additional-examples) · [Writing](#writing-conventions) · [Types](#permanent-types) · [Scopes](#choosing-a-scope) · [WIP](#temporary-checkpoints)

## Message format

```text
<type>[optional (scope)][optional !]: <description>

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

### Additional examples

Most commits can be described with a single subject line. A body or footer may provide additional context when necessary.

**Body and issue reference**

```text
fix(transformation): prevent duplicate sales records

Deduplicate records using the business key and ingestion timestamp
to prevent inconsistencies during pipeline reprocessing.

Refs: #123
```

**Breaking change**

```text
feat(customers)!: change customer identifier type

BREAKING CHANGE: customer_id is now a string instead of an integer.
Downstream consumers must update their schema definitions.
```

Breaking changes indicate incompatible modifications to an existing interface or contract and must be identified using `!`, a `BREAKING CHANGE:` footer, or both.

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

These types are supported by both Commitlint and Commitizen, two widely recognized tools in the Conventional Commits ecosystem that support commit message validation. They also correspond to the complete set defined by `@commitlint/config-conventional`, a predefined configuration for Commitlint.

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

## References

- [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) — message structure, commit types, and breaking changes.
- [Git — git commit](https://git-scm.com/docs/git-commit) — subject and body layout.
- [Chris Beams — How to Write a Git Commit Message](https://cbea.ms/git-commit/) — imperative wording and line length recommendations.
- [Commitlint — conventional preset](https://raw.githubusercontent.com/conventional-changelog/commitlint/master/@commitlint/config-conventional/src/index.ts) — the 11 types allowed by the `type-enum` rule.
- [Commitizen — Conventional Commits implementation](https://raw.githubusercontent.com/commitizen-tools/commitizen/master/commitizen/cz/conventional_commits/conventional_commits.py) — types accepted by the message validation pattern.
