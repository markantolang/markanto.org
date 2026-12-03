# Deploying markanto.org

The site is built with hadley and states facts about the Markanto language
and the `@markantolang/parser` package that must already be true in
the specification, the reference repository, and on npm. Follow this order.

## Build & serve locally

The site is built with [hadley](https://hadley.sh) ([repository](https://github.com/mkorun/hadley)). From `site/`:

```sh
hadley dev              # build + file watcher at http://localhost:8000
hadley deploy           # the publish build, served locally for a last look
hadley deploy --build   # the publish build only, into .hadley/publish/
hadley clean            # clear all build directories, e.g. after deleting a page
```

Production serves `.hadley/publish/` as hadley's `main` builds it; the maintainer's deploy script uploads it.

## Wordmark

The nav wordmark is a drawn SVG: `theme/assets/images/logo-light.svg` (dark
ink, for the light theme) and `logo-dark.svg` (cream, the default). `logo.svg`
is a copy of `logo-dark.svg` for hadley's OG-card generator. After re-exporting
the wordmark from Inkscape (Object to Path — no live `<text>`), run
`bash scripts/prep-logos.sh`: it svgo-cleans both files and re-derives
`logo.svg`. Favicons: `theme/static/favicon.svg` + `favicon.png` (128×128).

## Pre-deploy checklist

Run from `site/`:

- [ ] **Spec at its tag.** `/spec/` and each `/spec/<version>/` are `spec.md` of
      [markantolang/spec](https://github.com/markantolang/spec) at the tags
      `sources` in `config.lima` names, read from `~/dev/markanto/spec`; a new
      version is a new `ref` there, never an edit here.
- [ ] **Numbers from markanto-js.** The package's version and the corpus, test,
      CommonMark, soak and limit figures come from `docs/facts.lima` of markanto-js at
      the commit `sources.reference.ref` in `config.lima` names, read by the
      templates as `site.data.markanto`; the site states none by hand. For a new
      release: `bun scripts/facts.ts` runs there with the release commit, and
      `ref` is set to the release tag. The language version in those facts is
      the newest specification markanto-js vendors; `sources.spec.ref` names
      the same tag. The reserved wrapper tags (3) are the language's too.
      - `packages.md` — the API surface (`parse` / `format` / `validate` /
        `checkCanonical` / `adoptDocument`) and the CLI (`markanto
        check | format | adopt <file> [--check|--stdout|--strict]`).
- [ ] **npm.** `npm view @markantolang/parser version` is the release that
      `sources.reference.ref` names, and it is the `latest` dist-tag. The install command on the site
      (`npm install @markantolang/parser`) works from a clean directory.
- [ ] **Links.** No internal link points at a removed page. External links
      resolve: the GitHub repo, `/blob/main/...` doc links, npm, releases.
- [ ] **Both themes.** Dark is the default; the toggle still reaches light;
      `theme-color` matches (`#1a1a19` / `#f3f0e6`).
- [ ] **Build clean.** 9 pages, 8 sitemap URLs, no OG / logo warnings.

## Release order (publish before deploy)

A new language version or package release reaches the site only after it is
published:

1. The specification is tagged (`v<version>` of markantolang/spec), and
   markanto-js vendors it (`vendor/spec/<version>/`).
2. markanto-js is released: its gate (`./check.sh`) and CI pass on every
   system, the tag `v<version>` runs its release workflow, and the package is
   on npm as `latest` (see its `CONTRIBUTING.md`, "Releasing").
3. Verify externally: `npm view @markantolang/parser version`, an install
   contains the expected API and CLI, the GitHub release exists.
4. Only now: set `sources.reference.ref` to the package tag and
   `sources.spec.ref` to the specification tag; the previous specification
   gets its own `frozen` source under `/spec/<version>/`. Update the pages
   that name the version (`docs.md`, `packages.md`), commit, and deploy.
5. Live smoke test: nav version dropdown, the package card and link, the spec
   page TOC and scroll-spy, canonical URLs, sitemap, and both themes.

Never advertise a version, count, or size the sources do not already have.
