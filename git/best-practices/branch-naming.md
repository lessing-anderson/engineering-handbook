# Branch naming

Git defines which branch names are valid but leaves naming conventions to each project. For example, branch names cannot contain spaces, consecutive dots (`..`), or consecutive slashes (`//`). Git requires no particular prefix, capitalization style, or word separator.

Short, descriptive branch names, lowercase letters, hyphen-separated words, and purpose-based prefixes are common industry practices. GitHub recommends short, descriptive names, while Microsoft’s Azure Repos guidance illustrates the use of prefixes to group branches by purpose.

I follow these established practices in my projects to improve readability, consistency, and navigation across repositories.

## Personal convention

My choice of prefixes is inspired by [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) to maintain a consistent vocabulary across development workflows.

```text
<prefix>/<short-description>
```

In `feat/incremental-sales-load`, the prefix groups the branch with other features, while the description identifies the change. I use short prefixes to leave more room for the description, lowercase letters to keep spelling consistent, and hyphens to make individual words easy to read.

## Examples

These examples illustrate how the pattern fits different kinds of work. The choice of prefixes can vary by project.

| Purpose | Branch name |
| --- | --- |
| Add incremental loading to the sales pipeline | `feat/incremental-sales-load` |
| Prevent duplicate orders during retries | `fix/duplicate-orders-on-retry` |
| Document local development setup | `docs/local-setup` |
| Separate feature scaling from model training | `refactor/extract-feature-scaling` |
| Test how the API handles expired tokens | `test/expired-api-tokens` |
| Reduce the runtime of a SQL aggregation | `perf/daily-sales-aggregation` |
| Automate Terraform validation in CI | `ci/terraform-validation` |

The repository provides part of the context. In a repository dedicated to sales, `feat/incremental-load` may be enough. In a repository with several pipelines, keeping `sales` in the name makes the branch easier to identify.

## Checking a name

The following command checks whether a name satisfies Git's syntax rules. It does not enforce project conventions.

```bash
git check-ref-format --branch feat/sales-load
```

## References

- [Git — Reference name rules](https://git-scm.com/docs/git-check-ref-format)
- [GitHub Docs — GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow)
- [Microsoft Learn — Git branching guidance](https://learn.microsoft.com/en-us/azure/devops/repos/git/git-branching-guidance?view=azure-devops)
