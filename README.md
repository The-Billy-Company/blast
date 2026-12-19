# Blast

Blast is a live blast-radius and snippet-provenance tool for coding agents and engineers editing unfamiliar code. It is designed around two goals:

- **Live bytes, no project graph**: Every edge is derived on demand from the files on disk right now using parser-free byte-shape heuristics. There is no build step, no language server, and no graph to rebuild — a file saved a second ago is already in the answer, across polyglot trees.
- **Separate channels, bounded output**: Exact byte matches (line numbers, `def`/`use`/`str` tags) and statistical compression signals (twin distance) stay in separate fields and are never fused into one opaque score. Authored code is ranked above generated code (`gen`) *before* output caps and `--budget` trimming run, and anything trimmed is counted in `stats.omitted`.

An agent about to change a symbol has one question, and it is not "where does this string appear?" — it is "what breaks?". `blast SYMBOL` answers that question in one bounded report. Its second verb, `blast provenance TEXT`, answers where a pasted snippet came from and whether the live tree still contains it.

Reach for [gist](https://github.com/The-Billy-Company/gist) when you know the pattern and want matching lines, [relate](https://github.com/The-Billy-Company/relate) when you want similarity or repetition rather than a symbol's footprint, and a language server when you have one, the tree is one language, and the project builds.

| Folder / File | Contents |
| --- | --- |
| [`src/surface/face/blast/`](src/surface/face/blast/README.md) | The `blast` CLI face (`main.zig`, `blast.zig`, `provenance.zig`, `repertoire.zig`) |
| [`src/surface/ffi/`](src/surface/ffi/README.md) & [`include/blast.h`](include/blast.h) | The `libblast` C-ABI library (`blast_run`) and public header |
| [`bindings/`](bindings/python/README.md) | [Python](bindings/python/README.md) (`blast-search`), [Rust](bindings/rust/README.md) (`blast-search`), and [Go](bindings/go/README.md) bindings over the CLI |
| [`contract/compose.toml`](contract/compose.toml) | Composition contract: verb shapes, ranking rules, and retired-verb coaching |
| [`charter.zone`](charter.zone) | Machine-checked import topology (max 2 hops, no cross-directory cycles) |
| [`tools/`](tools/README.md) | Version parity, copyright checks, and the registry README rewriter |

## Overview

Blast is a thin composition face over two sibling Zig packages: [irregex](https://github.com/The-Billy-Company/irregex) (exact search, corpus loading, span lexing, and the FM-index codex shelf) and [relate](https://github.com/The-Billy-Company/relate) (LZ78 compression kinship, Ziv–Merhav cross-parsing, and the pure composition kernels).

```text
blast CLI (src/surface/face/blast/)  ──  C ABI (libblast / include/blast.h)
  │
  ├── blast SYMBOL          ── live corpus bytes → exact word scan + span lexer + LZ78 twins
  └── blast provenance TEXT ── codex shelf (Ziv–Merhav parse) → live file byte verification
          │
          └── powered by sibling engines: irregex (exact) + relate (compression & compose)
```

Everything is split cleanly between pure, I/O-free kernels and this thin CLI/FFI surface. The kernels never hide heuristic uncertainty: every signal wears its label, and exact matches never get blended with statistical distance.

## Highlights

### Live blast radius (`blast SYMBOL`)

A report has six sections, ordered by how likely you are to edit them:

- **Seed** — Where the symbol is declared, strongest declaration first, plus a byte-shape kind guess (`function`, `type`, `value`, `unknown`). Only source files can declare a symbol; prose definitions and config keys stay mentions.
- **Direct dependents** — Every reference to the symbol with file, line, enclosing function (when inside one), and a tag: `use`, `def` (redeclaration), or `str` (wired by string in reflection, SQL, or route tables). File-scope references — registries, export lists, dispatch tables — always count.
- **Direct dependencies** — Identifiers the seed's own body leans on, resolved conservatively (excluding parameters, locals, and ambient package names; resolving `head.member` inside the module `head` names). Only functions report dependencies.
- **Comments** — Comments mentioning the symbol: the stale-doc and TODO surface your edit is about to falsify. One parser-free span lexer classifies code, strings, and comments together so sections never disagree.
- **Tangential twins & ripple** — Statistical co-edit signals, clearly labeled. **Twins** are files with low compression distance (`dist=`) to the seed's file (forks, near-duplicates, parallel implementations). **Ripple** is the second hop (`hops=2`): files calling the seed's dependents, naming the bridging dependent (`via`) so you can judge or dismiss it in one read.
- **Authored over generated** — Codegen files (recognized by generated-by headers and filename conventions) are tagged `gen` and sorted last rather than deleted. Because sorting runs *before* section caps and `--budget N`, six authored call sites will never be crowded out by four hundred generated stubs.

### Live snippet provenance (`blast provenance TEXT`)

`blast provenance TEXT` checks where a pasted snippet came from and whether the live tree still holds it.

- **Attribution + live verification** — `relate`'s Ziv–Merhav cross-parse attributes each maximal verbatim phrase (default `>=12` bytes via `--min-phrase`) to an exemplar file on the codex shelf (`relate index --shelf`). Blast then re-reads that file's *current* bytes on disk and re-finds the phrase exactly.
- **Never a stale line** — If the file changed since the shelf was built and no longer holds the phrase, blast reports `(drift)` instead of pointing at a deleted line. Use `-C N` to adjust context lines and `--json` for NDJSON output (one object per phrase; `blast SYMBOL --json` emits one JSON report object).

### CLI contracts

- **Streams & exit codes** — Results go to stdout and diagnostics go to stderr, always, whether piped or interactive. Exit codes follow ripgrep: `0` means the verb ran (even with zero rows), `2` means a usage, parse, or missing-shelf error.
- **Machine-readable schema** — Run `blast --schema` for the versioned JSON contract of every verb, flag, default, and exit code.
- **Loud retirements** — Former narrowing verbs (`blast context` and `blast family`) moved onto `relate` as the `--matching` modifier (`relate pack --matching`, `relate echoes --matching`). Invoking them prints the exact replacement command and exits `2` rather than drifting silently.

## Getting Started

### Install

Install the Python package to get both the Python bindings and the native `blast` CLI:

```sh
pip install blast-search
```

Or build the standalone binary from source with Zig 0.16.0+:

```sh
zig build            # blast → zig-out/bin/blast
```

On Windows, `.\install.ps1` builds `blast.exe`, installs it to a per-user directory, and adds it to your user `PATH` without elevation. `blast SYMBOL` is standalone; `blast provenance` additionally reads the codex shelf written by `relate index --shelf`.

Language bindings drive the same binary (the Python wheel bundles it; Rust and Go use a CLI build). Because the bare name `blast` was already taken on PyPI and crates.io, those packages publish as `blast-search` while the import identifier stays `blast`:

| Language | Install | Import |
| --- | --- | --- |
| Python | `pip install blast-search` | `import blast` |
| Rust | `cargo add blast-search` | `use blast::…` |
| Go | `go get github.com/The-Billy-Company/blast/bindings/go` | `import ".../bindings/go/compose"` |

### Common usage

```sh
# What moves if I rename or change a symbol?
blast runBlast

# Narrow scope to specific subtrees (default is the whole CWD corpus)
blast Session services/backend clients/web

# Structured JSON for agents, or cap output to an approximate token budget
blast Session --json
blast Session --budget 800

# Verify where a pasted snippet came from against live bytes on disk
blast provenance 'const fd = std.posix.openat(std.posix.AT.FDCWD, path'

# Inspect the machine-readable CLI contract
blast --schema
```

## Build & Test

Requires Zig 0.16.0+ (development uses sibling checkouts wired via [`build.zig.zon`](build.zig.zon); releases pin URLs and hashes):

```sh
zig build          # ReleaseFast blast binary + libblast → zig-out/
zig build test     # Unit tests (face + FFI dispatch, Debug mode)
zig build check    # Compile-only check
```

Pass `-Dcli-optimize=Debug` to build a debug CLI binary. The unit suite here is intentionally small — this package is a thin composition face over `irregex` and `relate`, where the underlying engines carry their own larger suites.

## Ideas & Prior Art

Blast builds on information-theoretic search, classic exact string matching, and pragmatic parser-free code navigation:

- **Compression kinship & quotation attribution**: Raff & Nicholas's LZJD (Lempel–Ziv Jaccard Distance over LZ78 phrase sketches) for `twins` co-edit risk; Ziv & Merhav's (1993) cross-parsing for maximal verbatim phrase attribution in `provenance`; and Ferragina & Manzini's FM-index (backed by Ilya Grebnov's `libsais` suffix sort) for the codex shelf.
- **Exact search & CLI ergonomics**: `irregex`'s matching floor (Aho–Corasick multi-pattern matching, Hyperscan-style SIMD prefiltering, PCRE2, and Cox-style trigram indexing) and ripgrep's exit-code, stdout/stderr, and ignore-file conventions.
- **Parser-free code intelligence**: Lightweight byte-shape lexing and enclosing-function extraction so blast radius works across mixed-language trees without a compiler front end, paired with explicit evidence tags (`def`, `use`, `str`, `gen`) rather than hiding heuristic uncertainty.
- **Provenance**: Extracted from a private monorepo at `ce430bbaab` (briefly named `irregex` before that name moved to the underlying engine).

File report bugs in this repository (include the symbol and `--json` output), matching bugs in [irregex](https://github.com/The-Billy-Company/irregex), and similarity/attribution bugs in [relate](https://github.com/The-Billy-Company/relate). Report security issues via [SECURITY.md](SECURITY.md).

## License

Licensed under the [Apache License, Version 2.0](LICENSE). See [`NOTICE`](NOTICE) for attribution details; third-party notices for bundled engine components live in the sibling `irregex` and `relate` repositories.
