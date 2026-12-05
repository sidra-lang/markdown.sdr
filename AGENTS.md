# AGENTS.md — Maintenance & PR Rules (`markdown.sdr`)

Pure-Sidra, zero-dependency CommonMark + GFM Markdown parser, AST, plain-text extractor, and traversal toolkit.

## Invariants

- **Zero external / UI / FFI dependencies**: Keep `sidra.toml` free of `[deps]` and `[target.native]` so `markdown` builds cleanly across `native`, `wasm-gc`, `js`, and `ios`.
- **Sidra Taste**:
  - Use same-name record shorthand (no `Mk*` constructor prefixes).
  - Use `cell` / `@` / `<-` and `std.bytes` (never deprecated `cellNew`/`cellGet`/`cellSet` or `std.buf`).
  - Keep `Block` and `Inline` orthogonal and UI-agnostic (URL policy and styling belong in downstream renderers like `carafe.markdown`).
- **SMT Verification**: Keep low-level byte/index/indent/backtick scanners verified under `sidra verify` with genuine bounds & termination proofs.

## Verification

```sh
MACOSX_DEPLOYMENT_TARGET=14.0 sidra check
MACOSX_DEPLOYMENT_TARGET=14.0 sidra verify
MACOSX_DEPLOYMENT_TARGET=14.0 sidra doc markdown >/dev/null
MACOSX_DEPLOYMENT_TARGET=14.0 sidra test
MACOSX_DEPLOYMENT_TARGET=14.0 sidra test --release
```
