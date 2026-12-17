---
title: Packages
description: Lima for TypeScript, Python, Rust and Go — one specification, one version, and the same conformance corpus for all four.
urlPath: /packages/
template: doc
type: page
---
Lima's normative specification is written to be implementation-language-agnostic: an independent implementation can follow the spec directly without reading another binding's source. TypeScript is the reference implementation and implements the current specification, checked against the language-neutral [conformance corpus](/conformance/) rather than carrying its own interpretation of edge cases. The Python, Rust and Go packages are ported from it. Each runs every corpus call its API can express, and a differential run feeds each the same generated documents as the reference, through `parse` and `parseCore` in both modes, and compares values, selected errors and ordered warnings.

## History

The table above gives the current versions and figures, measured from the Lima repository at the version this site shows.

Lima 2.0 (2026-12-08) makes Core and References one language, with one version, one [specification](/docs/spec/) and one conformance corpus: `parseCore` reads the YAML part, and `parse` adds the references. Section 12 of the specification shows every reading that changed from Core 1.3 and References 2.1, side by side.

Lima 2.1 (2026-12-09) brings the Python, Rust and Go packages to the same version as the TypeScript one, all four checked by one corpus; Python is published for the first time. Strict mode accepts the same documents with the same values as 2.0. Non-strict mode warns about every recovery, reads wide whitespace, such as a no-break space, as text, as YAML does, and reads three YAML forms that strict mode refuses: a folded block scalar under a key (`>` or `>-`), a date-time such as Jekyll's `2024-01-01 10:00:00 +0100`, and a `key: value` pair in a flow sequence. [Section 12.2](/docs/spec/#12-2-changes-in-2-1) of the specification gives the boundaries.

The packages 2.2 (2026-12-14) leave the language at 2.1. A package carries the major version of the language it implements, so a minor version of the packages can add features without changing the language. Each of the four packages splits a Markdown file at its front matter fences the same way, as the companion specification [Front matter fences](/docs/front-matter-fences/) says, checked by its own cases: `splitFrontMatter` in TypeScript, `split_front_matter` in Python and Rust, `SplitFrontMatter` in Go. The TypeScript package adds `inspectCore` for tools that check front matter, and Bun imports `.lima` files with its plugin.

Lima 2.2 and the packages 2.3 (2026-12-17) add writing. All four packages write the same ordered, typed value as the same canonical Core text, and strict Core reads it back unchanged: `stringifyCore` in TypeScript, `stringify_core` in Python and Rust, `StringifyCore` in Go ([section 13](/docs/spec/#13-canonical-core-writing)). Reading is unchanged, only faster in TypeScript. The editors now flag a float that loses digits, such as `version: 1.10`, and offer to quote it.

Lima Core 1.0 was frozen; corrections shipped only as additive errata revisions (through 1.0.10), driven by the conformance corpus rather than a single implementation's convenience, and never altering the byte-frozen 1.0.0 baseline. Core 1.1 (2026-10-28) was the first change an erratum could not carry: strict mode rejects a content line that belongs to no structure, and Core 1.1 settles cases Core 1.0 left open, such as a sequence at its key's own column. Core 1.2 lets an unquoted key be written in any script, and gendered (`größe`, `題名`, `autor*in`), and states what each kind of line does where it stands in one table. Core 1.3 reads five forms as YAML front matter writes them — among them, a `#` begins a comment only after whitespace, so `C#` and URL anchors keep it, `key: # note` is a bare key, and a tab separates key and value — and strict mode names what to write for the YAML forms it does not read. Lima References 2.0 was final as of 2026-08-12; References 2.1 reaches the keys Core 1.2 admits.

An earlier References 1.0 was published briefly in mid-2026 and superseded almost immediately by References 2.0, which is not syntax-compatible with it. Its [archived specification](/docs/references-1-spec/) and 101-case regression corpus stay in the repository; it is not a current target.

## Why TypeScript first

Lima's own tooling — the site generator this documentation is built with, and the broader author ecosystem it grew out of — is Bun/TypeScript-native, so the reference implementation started there. That's a starting point, not a ceiling: the spec doesn't privilege JavaScript semantics anywhere except one explicitly documented, narrow exception.

**Float text** (§9.3 of the specification): when a reference interpolates a float supplied by a partial, the text follows the ECMAScript `Number::toString` algorithm, its digits and its fixed-vs-exponential thresholds, with the plus sign of a positive exponent removed (`1e21`, where JavaScript writes `1e+21`) — a deliberate trade-off for cross-language output parity. A float written in the document keeps its own spelling. Any other implementation must reproduce those digits and thresholds exactly (using Ryu or Dragonbox internally is fine) — the Python, Rust and Go ports do. This is the one place where the text of a value follows ECMAScript.

## Installing

The supported runtimes and toolchains are in the table above. A package reads the text **between** the front matter's `---` lines. Each package's front matter split (`splitFrontMatter` and its ports) finds that text in a Markdown file, or your Markdown reader does. The examples read this text:

```
title: Field notes
byline: ${title} by $(author)
```

**TypeScript/JavaScript:**

```bash
npm install @limaformat/lima
# or
bun add @limaformat/lima
```

```ts
import { parse } from '@limaformat/lima'

const text = 'title: Field notes\nbyline: ${title} by $(author)'
const page = parse(text, { partials: { author: 'Ada' } })
// page.byline === 'Field notes by Ada'
```

In Bun, `import config from './site.lima'` reads a Lima file as `parse` does, with the package's preload in `bunfig.toml`; the [TypeScript README](https://github.com/limaformat/lima/blob/main/js/README.md#import-lima-files-in-bun) shows the setup.

**Python:**

```bash
pip install limaformat
```

```python
from limaformat import parse

text = 'title: Field notes\nbyline: ${title} by $(author)'
page = parse(text, partials={'author': 'Ada'})
# page['byline'] == 'Field notes by Ada'
```

**Rust:**

```bash
cargo add lima
```

```rust
use lima::{parse, Mapping, ParseMode, ParseOptions, Value};

let text = "title: Field notes\nbyline: ${title} by $(author)";
let partials = Mapping::from([("author".to_owned(), Value::from("Ada"))]);
let mode = ParseMode::References { partials: Some(&partials) };
let page = parse(text, ParseOptions { mode, ..Default::default() })?;
// page.get("byline") is "Field notes by Ada"
```

**Go:**

```bash
go get github.com/limaformat/lima/go/v2@latest
```

```go
import "github.com/limaformat/lima/go/v2"

text := "title: Field notes\nbyline: ${title} by $(author)"
page, err := lima.Parse(text, lima.ParseOptions{Partials: map[string]any{"author": "Ada"}})
// page["byline"] == "Field notes by Ada"
```

See the [Guide](/docs/guide/) for the language, each package's README for its full API ([TypeScript](https://github.com/limaformat/lima/blob/main/js/README.md), [Python](https://github.com/limaformat/lima/blob/main/python/README.md), [Rust](https://github.com/limaformat/lima/blob/main/rust/README.md), [Go](https://github.com/limaformat/lima/blob/main/go/README.md)), and [Migrating from YAML](/docs/migrating-from-yaml/) if you're moving existing frontmatter over.

## Editor support

A VS Code extension — `limaformat.vscode-lima` — adds syntax highlighting for `.lima` files and Markdown/MDX frontmatter, plus live diagnostics run through the bundled TypeScript parser. Published on the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=limaformat.vscode-lima). Any other editor with an LSP client can use the [language server](/editors/).
