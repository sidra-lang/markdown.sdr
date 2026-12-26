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

## 纯 Sidra 工程铁律

- **纯 Sidra 铁律**：本仓库业务逻辑一律用纯 Sidra（`.sdr`）编写，只允许最小平台宿主胶水（如系统/Web/Metal/Audio API 桥接）；严禁绕道用 TS/JS/Swift/Python 等写业务逻辑。若 Sidra 语言或标准库对目标平台支持不足，优先补齐 Sidra 自身能力而非在下游绕道。
- **Verify 规范**：可判定不变量优先用 `sidra verify`（`verified def`）覆盖并接入热路径单一事实来源；严禁手写脱离生产迁移函数的独立纸面 `*_protocol.sdr` 模型。
