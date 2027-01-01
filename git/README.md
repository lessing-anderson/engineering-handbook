# Git

This section covers how projects organize work across branches, document changes, and preserve history in Git. The guides distinguish Git behavior from team practices and personal conventions.

## Directory guide

### `best-practices/`

| Topic | Coverage |
| --- | --- |
| Branch naming | Git naming rules, personal conventions, and examples. |
| Commit messages | Conventional Commits, writing conventions, and examples of breaking changes. |
| Personal merge workflow | Squash and Merge, optional history cleanup, and pushing a personal branch. |

### `configuration/`

| Topic | Coverage |
| --- | --- |
| Git configuration | Commit identity, initial branch, VS Code editor, and three-way conflict markers. |

### `templates/`

| Topic | Coverage |
| --- | --- |
| Git configuration template | Commented identity examples and reusable defaults for `main`, `code --wait`, and `diff3`. |
| Commit message template | Prompts for the subject, body, and footers, plus separate lists of permanent and temporary commit types. |

### `tooling/`

| Topic | Coverage |
| --- | --- |
| Git clients | Everyday Git operations, history, blame, and conflict resolution in VS Code, plus interactive rebase in the Git CLI. |
| Commit automation | Manual commit messages, optional Git templates, and when to consider Commitizen or Commitlint. |

### `comparisons/`

These longer guides compare strategies through practical scenarios and explain when the trade-offs justify a change in workflow.

| Topic | Coverage |
| --- | --- |
| Branching strategy comparison | Git Flow, GitHub Flow, and Trunk-Based Development across different release scenarios. |
| Merge strategy comparison | Commit graphs, trade-offs between integration methods, and risks of rewriting published history. |

## References

- [Pro Git](https://git-scm.com/book/en/v2) covers Git concepts and workflows.
- [Git command reference](https://git-scm.com/docs) documents commands, options, and behavior.
- [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) defines the commit message format adopted by the handbook.
