# Deploying limaformat.dev

The site is built with hadley and advertises package versions and sizes
that must already be true in the registries. Follow this order.

## Build & serve locally

The site is built with [hadley](https://hadley.sh) ([repository](https://github.com/mkorun/hadley)). From `site/`:

```sh
hadley dev              # build + file watcher at http://localhost:8000
hadley deploy           # the publish build, served locally for a last look
hadley deploy --build   # the publish build only, into .hadley/publish/
hadley clean            # clear all build directories, e.g. after deleting a page
```

Production serves `.hadley/publish/` as hadley's `main` builds it; the maintainer's deploy script uploads it.

After re-exporting the wordmark from Inkscape, run `bash scripts/prep-logos.sh`:
it runs `theme/assets/images/logo-{light,dark}.svg` through svgo and derives
`logo.svg` (a copy of the dark wordmark) for hadley's OG-card generator.

## Pre-deploy checklist

Run from `site/`:

- [ ] **Docs at their commit.** The spec page, the three archived spec pages, the guide, the
      front-matter page and the YAML migration are `docs/` of the Lima repository at the commit `sources` in
      `config.lima` names, read from `~/dev/lima/monorepo`; a change is a commit
      there and a new `ref` here, never an edit here.
- [ ] **Numbers from the Lima repository.** Every version, case count, word
      count, tarball size and ratio on the site comes from `docs/facts.lima`
      of the Lima repository at the same `ref` as the docs (`sources.docs.data`,
      read by the templates as `site.data.lima`); the site states none by hand.
      A new number on a page goes into the theme from `site.data.lima`, and one
      that is missing there is measured by Lima's `scripts/facts.ts` first.
- [ ] **Links.** No internal link points at a removed page (`/docs/` hub,
      `/docs/integrations/`, `/docs/migrating-references-1-to-2/`). External
      registry + GitHub links resolve.
- [ ] **Both themes.** Dark is the default; the toggle still reaches light;
      `theme-color` matches (`#1a1a19` / `#f3f0e6`).
- [ ] **Build clean.** No warnings; the sitemap lists every page but the 404.

## Release order (publish before deploy)

The site must never advertise a version the registries do not have. The
release itself follows the Lima repository's `CONTRIBUTING.md`
("Releasing"); this list is what the site waits for, and what follows.

1. The release commit is on Lima's `main`: the versions, the dated
   changelogs and the numbers that `bun scripts/facts.ts` measured, with
   the gate and CI passing on every platform.
2. Each package's tag is pushed on that commit. Its release workflow
   builds, attests and waits for approval, then publishes: staged on npm
   and approved there, uploaded to PyPI, published on crates.io. The Go
   module proxy serves a Go tag as soon as it is pushed.
3. Verify from outside: npm shows each released package's version as
   `latest`, PyPI and crates.io serve theirs,
   `go list -m github.com/limaformat/lima/go/v2@v<version>` resolves, and
   each GitHub release holds its archives and `SHA256SUMS`.
4. Only now: point `sources.docs.ref` at the release commit of the Lima
   repository — its docs and its `facts.lima` with it. When the release
   includes `@limaformat/cli`, move the action in
   `.github/workflows/lima-check.yml` to its tag `cli/v<version>`.
5. Build with the new `ref` (see "Pre-deploy checklist"), search the built
   pages for the old version, commit this repo, and deploy.
6. Live smoke test: nav version dropdown, the registry cards, the
   changelog + release links, canonical URLs, sitemap, and both themes.

If a release workflow fails before every registry has its version: do not
deploy. A version that did publish is never replaced; fix forward with a
patch release if necessary.
