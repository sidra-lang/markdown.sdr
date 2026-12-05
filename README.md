# markdown.sdr

Pure-Sidra, zero-dependency CommonMark + GFM Markdown parser, algebraic AST (`Document`, `Block`, `Inline`), plain-text extractor, and traversal toolkit.

## Features

- **Zero dependencies & target-agnostic**: 100% pure Sidra with no C/FFI or UI dependencies — builds cleanly for `native`, `wasm-gc`, `js`, and `ios`.
- **Orthogonal AST (`markdown.ast`)**:
  - `Document { blocks: List Block }`
  - `Block`: `Heading`, `Paragraph`, `Rule`, `Quote`, `Callout`, `ListBlock`, `Table`, `CodeBlock`, `Custom`
  - `Inline`: `Text`, `Code`, `Emphasis`, `Strong`, `Strike`, `Link`, `Image`, `SoftBreak`, `HardBreak`
  - `Align` (`AlignLeft`, `AlignCenter`, `AlignRight`), `CalloutKind` (`CalloutNote`..`CalloutCaution`), `ListItem`
- **CommonMark + GFM**:
  - ATX headings (`H1`–`H6`), horizontal rules, nested blockquotes, GitHub-style Callouts (`> [!NOTE]`, `TIP`, `IMPORTANT`, `WARNING`, `CAUTION`)
  - Unordered, ordered (arbitrary start index), multi-level nested, and GFM task lists (`[ ]`, `[x]`, `[X]`), including fenced code blocks inside list items
  - GFM pipe tables with column alignments (`:---`, `:---:`, `---:`), escaped pipes, and inline-parsed cells
  - Fenced code blocks (`` ``` `` / `~~~`) preserving both full `info` string and primary `lang` token
  - Inline emphasis (`*`/`_`, `snake_case`-safe, CJK-friendly), strong (`**`/`__`), bold-italic (`***`/`___`), strikethrough (`~~`), single & multi-backtick code spans, links (balanced parens, `<angle urls>`, titles), autolinks, images, backslash escapes, soft/hard line breaks
- **Composable `Options` & Extensions**:
  - Toggle GFM features individually (`withTables`, `withStrikethrough`, `withTaskLists`, `withCallouts`, `commonMarkOptions()`)
  - Opt-in `$$...$$` display math (`withDisplayMath(true)`) without ever colliding with single `$` currency text
  - Custom fenced block classifier (`withCustomFence`) for Mermaid, SVG, math, interactive widgets, etc.
- **Traversal & Extraction (`markdown.text`)**:
  - `plainText`, `blocksPlainText`, `blockPlainText`, `inlinesPlainText`
  - `extractHeadings` (TOC / outline), `extractLinks`
  - `walkBlocks`, `walkInlines`, `mapBlocks`, `mapInlines`
  - URL safety & scheme helpers: `isSafeUrl`, `isWebUrl`
- **SMT-verified scanners**: Low-level byte/indent/backtick/inline scanners carry Z3-verified `requires`/`ensures`/`invariant`/`decreases` contracts (`sidra verify`).

## Installation

Add to `sidra.toml`:

```toml
[deps]
markdown = { git = "github.com/sidra-lang/markdown.sdr", version = "0.1.0" }
```

## Quick Start

```sidra
use std.option.{Some, None}
use std.control.{(|>)}
use markdown.{
    parse, parseWith, parseInline, plainText, extractHeadings, extractLinks,
    defaultOptions, withDisplayMath, withCustomFence
}

// Standard CommonMark + GFM
let doc = parse("# Hello **Sidra**\n\n- [x] Ship `markdown.sdr`\n- Visit [Docs](https://sidra.dev)");
let outline = extractHeadings(doc);
let links = extractLinks(doc);
let text = plainText(doc);

// Custom extensions (display math + custom fences)
let opts = defaultOptions()
    |> withDisplayMath(true)
    |> withCustomFence((lang: String) ->
        if (lang == "mermaid") Some("mermaid") else None
    );
let richDoc = parseWith("$$E = mc^2$$\n\n```mermaid\ngraph LR; A-->B\n```", opts);
```

## Module Map

| Module | Contents |
|---|---|
| `markdown` | Umbrella facade (`parse`, `parseWith`, `parseBlocks`, `parseInline`, plus re-exports) |
| `markdown.ast` | `Document`, `Block`, `Inline`, `Align`, `CalloutKind`, `ListItem`, `Options`, option modifiers |
| `markdown.inline` | `parseInline`, `parseInlineWith`, `hasInlineSyntax` |
| `markdown.block` | `parse`, `parseWith`, `parseBlocks`, `parseBlocksWith` |
| `markdown.text` | `plainText`, `blocksPlainText`, `blockPlainText`, `inlinesPlainText`, `extractHeadings`, `extractLinks`, `walkBlocks`, `walkInlines`, `mapBlocks`, `mapInlines` |
| `markdown.scan` | Verified ASCII, indentation, backtick-run scanners, `isSafeUrl`, `isWebUrl` |

## Verification

```sh
MACOSX_DEPLOYMENT_TARGET=14.0 sidra check
MACOSX_DEPLOYMENT_TARGET=14.0 sidra verify
MACOSX_DEPLOYMENT_TARGET=14.0 sidra doc markdown >/dev/null
MACOSX_DEPLOYMENT_TARGET=14.0 sidra test
MACOSX_DEPLOYMENT_TARGET=14.0 sidra test --release
```
