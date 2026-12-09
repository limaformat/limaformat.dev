---
title: Conformance
description: One language-neutral conformance corpus for Lima, Core and References together, checking values and structured diagnostics case by case.
urlPath: /conformance/
template: doc
type: page
---
One of the standing criticisms of YAML is that different implementations routinely disagree with each other on ambiguous edge cases. Lima addresses this directly with a shared, implementation-independent **conformance corpus**, rather than tests written informally by each implementation's own author. Its cases are counted in the table above, from the repository at the version this site shows.

## What's in it

- **One corpus for one language.** Core and References share one version and one specification, and one corpus checks both.
- **Values and structured diagnostics.** A case states the value a reader returns, or the errors and warnings it reports, with their codes and positions. When a document has several faults, conforming readers select the same error at the same position, and the corpus checks that too.
- **The earlier suites stay.** The suites of the specifications before Lima 2.0 stay in the repository, beside the archived [Core](/docs/core-spec/), [References](/docs/references-spec/) and [References 1.0](/docs/references-1-spec/) specifications; they are not counted here.

## Why JSON, not YAML or Lima itself

The corpus format had to avoid two traps: describing tests in YAML would introduce YAML-native type semantics into what's supposed to be a language-neutral contract, and describing them in Lima would be circular — the parser under test would be loading its own test definitions. JSON describes the test contract; the Lima input itself stays verbatim, either inline as a JSON string or, when that would hurt readability, in a `.lima` sidecar file.

## Comparing by code, not by message text

Lima exposes a small, structured error API, and the corpus compares against it — not against full English error strings, which would tie every implementation to the exact wording of a TypeScript-first reference implementation. These are the codes of §10 of the [specification](/docs/spec/):

```text
INVALID_DOCUMENT
RESOURCE_LIMIT
DUPLICATE_KEY
INVALID_INDENTATION
UNRECOGNIZED_LINE
INVALID_FLOW_SYNTAX
UNSUPPORTED_YAML
INVALID_QUOTE
INVALID_ESCAPE
INVALID_NUMBER
INVALID_DATE
INVALID_PARTIAL
UNRESOLVED_REFERENCE
INVALID_INTERPOLATION
INVALID_REFERENCE_SHAPE
INVALID_REFERENCE_SYNTAX
```

A diagnostic case compares the fields that are actually normative — `code`, `line`, and where relevant `column`, `token`, `key`, `partial`, `path` — never the prose message or the wording of a hint.

## Language-neutral values

Host-language values that JSON can't natively express — a UTC instant, `NaN`, `-0`, an intentionally invalid or out-of-range date — are represented as typed corpus values that each runner materializes into its own native representation, where its language has one. This keeps a boundary case reproducible across runners instead of depending on how, say, JavaScript's `Date` and a Rust date crate each happen to parse an arbitrary string.

## One corpus, four packages

A case is run as several calls: strict, non-strict and as written, with the document as text and as bytes. Each package runs them through a small probe program, and each probe first declares which kinds of call its API cannot express, with the reason: the TypeScript API takes a document as a string, not as bytes; a Go or Rust options struct has no getter and no unknown member; an invalid date cannot be a Go `time.Time`. The runner sends every other call and lists the declined ones. They are calls the package's API rules out, not documents it reads differently: a Rust string cannot hold a lone surrogate, and the Python package never had the deprecated `parseReferences` alias. The TypeScript package passes every case.

## Boundary values are generated, not hand-typed

Cases near a resource limit (§7 of the specification) are produced by small, deterministic generators rather than pasted in by hand — a string one code point over its bound, or a partial at the node limit, is exactly the kind of input nobody should be hand-writing into a fixture file. Every generator is documented and reproducible across runners; generator semantics are part of the corpus contract itself.

## Beyond the cases: a differential test

A corpus pins what someone thought of. The gate of the Lima repository also runs differential tests. One compares strict Core with a reference YAML reader on generated and hand-authored documents, and [Migrating from YAML](/docs/migrating-from-yaml/) records a survey of real front matter read by both. Another reads generated documents of the grammar Lima and YAML share in non-strict mode and checks that both give the same value, with exactly the warnings the document's YAML forms owe. A third feeds the Python, Rust and Go packages the same generated documents as the TypeScript reference, through `parse` and `parseCore` in both modes, and compares values, selected errors and ordered warnings.

## Core and References

Core and References are one language, with one version and one specification: `parseCore` reads the YAML part, and `parse` adds the references. A binding may provide `parseCore` alone; a full binding provides both, at the same language version. See [Packages](/packages/) for the status per binding.

The corpus lives in the repository at [`corpus/lima-2/`](https://github.com/limaformat/lima/tree/main/corpus/lima-2), its design rationale in [`docs/corpus-design/`](https://github.com/limaformat/lima/tree/main/docs/corpus-design).
