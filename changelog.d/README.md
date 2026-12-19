# Changelog Fragments

Per-change release notes for `blast`, managed by [towncrier](https://towncrier.readthedocs.io/) and configured in [`../towncrier.toml`](../towncrier.toml). Fragments live here during development and fold into [`../CHANGELOG.md`](../CHANGELOG.md) on release — never hand-edit `CHANGELOG.md` in a PR.

## Writing a fragment

Add a fragment named `+<slug>.<type>.md` in the same PR as any user-visible, API, behavior, performance, or security change (skip only comment-only, format-only, or purely internal refactors).

```sh
towncrier create +<slug>.<type>.md
# on release:
towncrier build --version x.y.z
```

Allowed `<type>` values (rendered in this order):

- **`note`** — Optional release lede rendered above every category (at most one per release).
- **`added`**, **`changed`**, **`deprecated`**, **`removed`**, **`fixed`**, **`security`** — Standard changelog entries.

## Rules that matter

- **Written for the release page** — Fragments become the GitHub Release body verbatim, and `wrap = false` preserves multi-paragraph Markdown and code blocks as written.
- **No silent typos** — `towncrier.toml` sets an explicit `ignore` list (`.gitkeep`, `README.md`), so any malformed filename fails the build instead of being skipped.
- **No relative links** — Fragments move to `CHANGELOG.md` at the repo root on release, where paths like `../tools/x.py` break. Write repo paths in backticks or use absolute URLs.
