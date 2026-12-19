# Tools

Standard-library-only Python maintenance and release gates — no build step, run directly with `python3`.

| Tool | Purpose |
| --- | --- |
| [`version_parity.py`](version_parity.py) | Verifies every `x-release-please-version` mirror matches `build.zig.zon`'s `.version` and is listed in `release-please-config.json` |
| [`registry_readme.py`](registry_readme.py) | Rewrites relative `README.md` links into absolute GitHub URLs for PyPI and crates.io, and checks link validity (including `bindings/go/README.md`) |
| [`relock.py`](relock.py) | Re-pins local `path`-dependency versions in `Cargo.lock` to match their `Cargo.toml` files without contacting a registry |
| [`copyright/`](copyright/README.md) | Verifies (and optionally adds) copyright headers across source files while honoring `.copyright.json` exclusions |

## Version parity (`version_parity.py`)

`build.zig.zon`'s `.version` is the single version authority for `blast`. Zig, Rust, and Python read it at build or package time; the remaining publishing manifests carry `x-release-please-version` markers rewritten by the release bot. `version_parity.py` discovers every marked line by walking the tree and fails if any copy drifted or is missing from `release-please-config.json`'s `extra-files`.

Sibling dependencies (`irregex`, `relate`, `gist`) version on their own schedules and are pinned as dependencies, never mirrored here.

```sh
python3 tools/version_parity.py        # CI gate
python3 tools/version_parity.py --json # machine-readable report
```

## Registry READMEs (`registry_readme.py`)

PyPI and crates.io render a package's README away from GitHub, where relative links 404 or point at the wrong path. `registry_readme.py` absolutizes every relative link against the manifest's `repository` URL (`raw` for images, `tree` or `blob` by disk type), lowers GitHub alert blocks, and fails on any missing target.

- **PyPI** — Called at wheel-build time by `bindings/python/hatch_readme.py`.
- **crates.io** — Writes the gitignored `bindings/rust/PROJECT_README.md` right before `cargo package` (leaving it absent otherwise so a stale copy can never ship quietly).
- **pkg.go.dev** — `--check` also validates relative links in `bindings/go/README.md`, which `pkg.go.dev` renders verbatim.

```sh
python3 tools/registry_readme.py --check # CI gate (writes nothing)
python3 tools/registry_readme.py         # mint bindings/rust/PROJECT_README.md
```

## Cargo lock re-pinning (`relock.py`)

Release-please bumps `Cargo.toml` manifests, not `Cargo.lock`, and sibling crates can version independently — causing `cargo publish --locked` to fail at release time. `relock.py` walks local `path` dependencies from a crate directory and rewrites only their `version = "..."` entries in `Cargo.lock`, leaving every third-party pin untouched.

```sh
python3 tools/relock.py bindings/rust         # re-pin in place
python3 tools/relock.py bindings/rust --check # exit 1 if any local pin is behind
```

## Copyright headers (`copyright/`)

Enforces Billy Company copyright headers on tracked and new source files without touching non-source formats or third-party exclusions listed in `.copyright.json`. See [`copyright/README.md`](copyright/README.md) for exclusion syntax and options.

```sh
python3 tools/copyright/check.py
python3 tools/copyright/check.py --fix --year 2026
```
