---
title: Packages
description: The Markanto reference implementation — a tolerant parser, a canonical formatter, an AST validator, and the markanto CLI, published for TypeScript and JavaScript.
urlPath: /packages/
template: page
type: page
---
Markanto's specification is written to be implementation-language-agnostic.
TypeScript is the reference implementation: it defines the tree and the
canonical writing that any other implementation would be checked against. A Rust port is a deliberately kept-open option, not a current
commitment.

## Install

```bash
npm install @markantolang/parser
```

Zero runtime dependencies. An ES module with type declarations, for Node.js
&ge; 24.18.0 and Bun. The `markanto` command-line tool is bundled.

## Quickstart

```ts
import { format, parse } from '@markantolang/parser'

const read = parse('Title\n=====\n\nWater is H~2~O.\n')
if (read.status !== 'ok') throw new Error(read.message) // a limit ran out

for (const { code, message, range } of read.warnings) {
  console.warn(`${range.start.line}:${range.start.column} ${code}: ${message}`)
}

const written = format(read.document)
if (written.status === 'ok') written.source // '# Title\n\nWater is H~2~O.\n'
```

Every text reads: there are no syntax errors. A part that is likely a mistake
gives a warning with its code and its place in the source.

## API

- **`parse(source, options?)`** — the reader. It gives the `document`, its
  `annotations` (the positions of nodes, destinations and attribute values)
  and its `warnings`. In strict mode, `parse(source, { strict: true })`, it
  also gives the `canonical` text.
- **`format(document, budget?)`** — the canonical writer. `ok` gives the
  `source`; `differs` names the block whose canonical text would not read
  back as the tree.
- **`validate(document, budget?)`** — whether a tree that you built or
  changed is sound; `invalid` lists each problem with its `path`.
- **`definitions(document)`** — finds the definition that a label binds to.

Every result has a `status`: `ok`, or `resource` when a limit ran out, and
`invalid` or `differs` from `format` and `validate`. Positions stand beside the
tree, not in it. The tree is plain data, described in
[`src/ast.ts`](https://github.com/markantolang/markanto-js/blob/v0.6.0/src/ast.ts)
and exported as TypeScript types. It is not safe HTML: raw HTML stands in it as
`htmlBlock` and `htmlInline`, and a `url` can be any address.

## CLI

```bash
markanto check <file>...            # print each warning
markanto check --strict <file>...   # also say where a file is not canonical
markanto format <file>...           # write the canonical form into each file
markanto format --check <file>...   # write nothing, and say where a file would change
markanto format --stdout <file>     # print the canonical form instead
```

The exit status is 0 for files in order, 1 for a finding and 2 when the command
could not do its work. Front matter at the start of a file stays as it is.

## Status

- **Specification — 0.6.0, frozen.** A version never changes; a later one is a
  new tag. [0.3.2](/spec/0.3.2/), [0.3.1](/spec/0.3.1/),
  [0.3.0](/spec/0.3.0/), [0.2.0](/spec/0.2.0/) and [0.1.0](/spec/0.1.0/)
  stay as they were.
- **TypeScript reference implementation** — the reader is a port of
  commonmark.js, and its GitHub extensions follow cmark-gfm. It is checked
  against the examples of the specification, against what cmark-gfm and
  commonmark.js read for the CommonMark and GFM suites, and against realistic
  documents.

What to change in a program written for 0.5 is in the
[changelog](https://github.com/markantolang/markanto-js/blob/v0.6.0/CHANGELOG.md).
The implementation is in
[github.com/markantolang/markanto-js](https://github.com/markantolang/markanto-js).
