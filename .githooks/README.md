# Git Hooks

Checked-in Git hooks for `blast`.

- **[`pre-push`](pre-push)** — Lints every Markdown file changed in the commits you are pushing using `markdownlint-cli2` (`npx`). It exports those files and `.markdownlint-cli2.jsonc` from the commit via `git archive`, so it checks the committed bytes being pushed rather than your working tree.

Enable the hooks for this clone:

```sh
git config core.hooksPath .githooks
```
