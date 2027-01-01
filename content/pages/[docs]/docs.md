---
title: Docs
description: The Markanto 0.6.1 specification, the guide for Markdown writers, the tree, and the reference implementation.
urlPath: /docs/
template: page
type: page
---
Markanto is CommonMark with GitHub's extensions, and constructs of its own
beside them. Every text reads as a typed tree, and is written in one canonical
form. That single property is what makes reformatting idempotent,
keeps diffs minimal, and lets two authors who mean the same thing produce
identical bytes.

## The canonical form

CommonMark standardises the reading of Markdown; Markanto also standardises the
writing. Most Markdown tools are lenient both ways: the same document can be
written many ways and re-serialised many ways. Markanto keeps the lenient input
and removes the lenient output. The parser accepts the loose Markdown people
actually write; the formatter then has exactly one way to write each construct
back out. Three laws hold:

1. Where `format(doc)` gives `ok`, `parse` reads its text back as `doc`; where
  a tree has no such writing, `format` says `differs`.
2. `format` is idempotent — running it twice changes nothing the first run
  didn't.
3. Non-canonical and canonical spellings of the same meaning parse to the
  same AST.

## Specification

- **[Specification — 0.6.1](/spec/)** — the normative document: CommonMark
  0.31.2 with the GFM extensions, the exceptions it names, and Markanto's own
  constructs, with their tree and their canonical writing. A version is
  frozen: its contract never changes, and a later version is a new tag of
  [markantolang/spec](https://github.com/markantolang/spec); the
  [0.6.0](/spec/0.6.0/), [0.3.2](/spec/0.3.2/), [0.3.1](/spec/0.3.1/),
  [0.3.0](/spec/0.3.0/), [0.2.0](/spec/0.2.0/) and [0.1.0](/spec/0.1.0/)
  specifications stay as they were.
- **[Changes from 0.3.2](https://github.com/markantolang/spec/blob/v0.6.0/spec.md#changes-from-032)**
  — what reads differently in 0.6.0.
- **[Markanto for Markdown writers](https://github.com/markantolang/spec/blob/v0.6.1/guide.md)**
  — the guide.
- **[`src/ast.ts`](https://github.com/markantolang/markanto-js/blob/v0.6.1/src/ast.ts)**
  — the shape of the tree: the TypeScript type of every node. Source
  positions are not part of it.

## Implementation

- **Reference implementation:** [`@markantolang/parser`](/packages/) — the
  reader, the canonical writer, the validator, and the `markanto` CLI. Zero
  runtime dependencies.
- **[`README.md`](https://github.com/markantolang/markanto-js/blob/v0.6.1/README.md)**
  — how to use it: results, strict mode, limits, positions.
- **[`CHANGELOG.md`](https://github.com/markantolang/markanto-js/blob/v0.6.1/CHANGELOG.md)**
  — what changed for programs, and the forms to look at before you format
  documents written for 0.5.
