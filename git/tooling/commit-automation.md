# Commit automation

## Personal approach

I write commit messages manually using Conventional Commits 1.0.0. I use the 11 permanent types from Commitlint's conventional preset as a reference. The format is familiar enough that I can usually write the subject directly, so I currently see little benefit in adding a validator to my workflow.

For example, both messages below can pass a format check. Only the second tells me which failure the change addresses.

```text
fix: update files
fix(ingestion): prevent duplicate orders on retry
```

### When a template helps

For details I rarely include, such as a `BREAKING CHANGE:` footer, I can use Git's built-in template support as a reminder. With changes staged and a copy of `.gitmessage` in the current directory, I can open the editor with the template for a single commit.

```bash
git commit --template .gitmessage
```

Saving a completed message and closing the editor creates the commit. Leaving the template unchanged aborts it. The template provides prompts without enforcing rules or changing Git configuration. Git skips it when I supply the message directly with `git commit -m`.

### When I would add a tool

**Commitizen** would be my choice if I wanted both guided writing and validation in one tool. I could still write messages manually and use `cz check` on demand. Interactive prompts would be optional.

**Commitlint** would be my choice if I needed finer control over validation. I could set individual rules to report warnings or errors. For example, I would lower the conventional preset's maximum header length from 100 to 72 characters and keep 50 as a writing preference. I would also account for temporary `wip` commits on personal branches, since the preset excludes that type.

Both tools work across repositories regardless of the project's programming language. The Python implementation of Commitizen runs on Python, while Commitlint runs on Node.js. I would choose based on the checks I need and the runtime I am willing to maintain.

## References

- [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) — message structure and breaking changes.
- [Git commit](https://git-scm.com/docs/git-commit) — template and editor behavior.
- Commitizen — [interactive commits](https://commitizen-tools.github.io/commitizen/commands/commit/) and [on-demand validation](https://commitizen-tools.github.io/commitizen/commands/check/).
- Commitlint — [rule severity](https://commitlint.js.org/reference/rules-configuration.html) and [conventional preset](https://raw.githubusercontent.com/conventional-changelog/commitlint/master/@commitlint/config-conventional/src/index.ts).
