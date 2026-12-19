# Public C ABI (`libblast`)

The C header non-Zig hosts compile against to call `libblast` in-process: [`blast.h`](blast.h). Its implementation lives in [`../src/surface/ffi/`](../src/surface/ffi/).

`blast.h` builds directly on `<irgx.h>` rather than inventing parallel types — `gist_run`, `relate_run`, and `blast_run` all take the same warm engine (`irgx_engine`), cancellation token (`irgx_cancel`), status codes, and row cursor (`irgx_rows *`). Link **`libblast`** and **`libirgx`**.

## Surface

- **`blast_run(engine, op, params, cancel, out)`** — Runs a composed verb (`BLAST_OP_CONTEXT`, `BLAST_OP_FAMILY`, `BLAST_OP_PROVENANCE`, or `BLAST_OP_BLAST`) and writes an `irgx_rows *` cursor to `*out`. Walk it with `irgx_rows_next`, `irgx_rows_next_batch`, and `irgx_rows_stats`, and free it with `irgx_rows_close`.
- **`blast_compose_params` & `BLAST_AN_*` flags** — Carries the input text, pattern list, thresholds, `budget`, and `top` cap. Set `struct_size = sizeof(blast_compose_params)` and set the `BLAST_AN_*` presence bits when passing `max_distance` or `min_echo` (so `0.0` stays distinct from unset).
- **Fail-closed fallback** — Returns `IRGX_OK` on success, `IRGX_INVALID` on mismatched or wrongly sized parameters, or `IRGX_STALE` when the in-process tier declines and the caller should fall back to the CLI subprocess.
