# Git configuration

## Commit identity

On a new machine, I set the name and email address Git records in my commits. Without explicit values, Git may infer an unintended identity or fail to create a commit. The name is a display name, independent of the account used to sign in to a Git host.

Replace both examples with the identity you want visible in the commit history.

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

## Personal configuration

### Default branch

I use `main` as the initial branch name so new repositories follow the same convention as my existing projects.

```bash
git config --global init.defaultBranch main
```

### Default editor

I use VS Code to edit commit messages and organize commits during interactive rebases. The `--wait` option lets Git resume when I close the file, even if the editor window stays open.

```bash
git config --global core.editor "code --wait"
```

### Conflict visualization

I prefer `diff3` because it shows the common ancestor alongside both versions. That extra context helps me understand what each side changed before I resolve a conflict.

```bash
git config --global merge.conflictStyle diff3
```

For example, the default `merge` style shows two proposed timeouts.

```text
<<<<<<< HEAD
timeout = 30
=======
timeout = 60
>>>>>>> feature
```

With `diff3`, the middle section reveals that both branches increased the timeout from 10 seconds. I can then check which value meets the service requirement.

```text
<<<<<<< HEAD
timeout = 30
||||||| base
timeout = 10
=======
timeout = 60
>>>>>>> feature
```

## References

- [Git commit](https://git-scm.com/docs/git-commit) — author and committer identity.
- [Git init](https://git-scm.com/docs/git-init) — initial branch name.
- [VS Code command line](https://code.visualstudio.com/docs/configure/command-line) — behavior of `--wait`.
- [Git merge](https://git-scm.com/docs/git-merge) — conflict markers and the `diff3` style.
