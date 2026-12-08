---
title: Editors
description: Editor integrations for Lima — a published VS Code extension, and a language server for any editor that speaks LSP.
urlPath: /editors/
template: doc
type: page
---

Lima's editor support comes in two parts. The [VS Code extension](https://marketplace.visualstudio.com/items?itemName=limaformat.vscode-lima) is a published, self-contained integration — syntax highlighting, live diagnostics and reference navigation, no other install step. Any other editor with a [Language Server Protocol](https://microsoft.github.io/language-server-protocol/) client can use `@limaformat/lima-language-server`.

## Status

- VS Code extension — published on the Marketplace as `limaformat.vscode-lima`. It highlights `.lima` files and the front matter block of Markdown and MDX files, runs the Lima parser as you type, and reports the specification's own diagnostics, each with its code. Checking is strict by default.
- Language server — published as `@limaformat/lima-language-server` on [npm](https://www.npmjs.com/package/@limaformat/lima-language-server). It speaks the Language Server Protocol, so any editor with an LSP client can use it; it is tested with VS Code. Its source is in [`editors/lsp/`](https://github.com/limaformat/lima/tree/main/editors/lsp).
- Hover and go-to-definition — in VS Code, they work for `${key}` document references, which resolve entirely within the current document. `$(key)` partial references get an explanatory hover only, never a jump target: the spec leaves where a partial lives entirely up to the caller's own code, so no editor can generically resolve one.
