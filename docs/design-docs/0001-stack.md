# ADR 0001 — Stack: TypeScript, Vite, Vitest and Gyral, prerendered

Status: **accepted** (2026-10-05)

## Context

The first starwars.run was a Cycle.js page that searched `api.starwars.run` on every
keystroke. That API is dead, Cycle.js has been mostly inactive for years, and the page had no
tests. The rebuild is a content site: search, a page per record, links between records,
offline support.

The owner builds Gyral, a Model-View-Intent framework for web components that grew out of
Cycle.js. gyral.dev and gyral-shop already use it with the toolchain and conventions this
repo follows.

## Decision

- **Gyral** (`@gyral/core`, `@gyral/ssr`) for rendering. Pages are server-only `html`
  templates, rendered on request with `renderPage()` from `@gyral/ssr` (ADR 0011).
  Interactive parts are islands built with `define()`. Since 0.3.0 Gyral has its own view layer;
  nothing here depends on Lit.
- **TypeScript** in strict mode, with `exactOptionalPropertyTypes` and
  `noUncheckedIndexedAccess`. No Effect.
- **Vite** for the dev server and the client build. **Vitest** for tests.
- **pnpm**, with versions pinned to match gyral.dev. `@gyral/core`, `@gyral/ssr` and
  `@gyral/testing` use 0.3.10 from npm (2026-12-04; the first official npm release was 0.3.1,
  on 2026-10-11). The vendored
  prerelease tarballs and their overrides are removed. The `lit-html` 3.3.0 pin that 0.2
  needed went with Lit.
- **One gate, `pnpm check`:** typecheck, lint, format, tests with coverage, build. A change
  isn't done until it passes.
- **Coverage of at least 80%** on lines, branches, functions and statements, measured over
  `src/`. Below that, `pnpm test` fails, and so does `pnpm check`.
- **CSS:** one stylesheet, written with the `modern-css` skill. Stylelint's floor is Baseline
  _newly_ available; anything newer goes inside `@supports`. No CSS framework.

## Consequences

- Gyral is days old and absent from model training data. Agents must read
  [docs/references/gyral/](../references/gyral/README.md) and the `.d.ts` files in
  `node_modules/@gyral/` rather than guess from Lit or Cycle.js. A gap found here is a Gyral
  issue as well as a bug in this repo.
- Pages work before JavaScript loads. ADR 0011 supersedes the original prerendering
  decision: a Node app renders pages from SQLite, with Cloudflare caching its responses.
- Logic must live in `src/` for coverage to count it. `scripts/` stay thin.

## Gyral 0.2 to 0.3 (`swr-7f1.11`, 2026-10-07)

0.3.0 replaces Lit with Gyral's own view layer. The migration was small: imports
(`serverHtml` → `html` from `@gyral/core`), two `.value=` bindings the template rules now
reject, and tests that read the server's development markers. Measured on the full archive on
the same machine (0.2.0 on 2026-10-06, 0.3.0 on 2026-10-07):

| Measure                           | 0.2.0      | 0.3.0                       |
| --------------------------------- | ---------- | --------------------------- |
| `entry-client.js` (islands), gzip | 61.9 KB    | 18.7 KB, plus 2.8 KB lazily |
| Full build (227,657 pages)        | 7 min 22 s | 2 min 55 s                  |
| Prerendering alone                | 297 s      | 58 s                        |
| Peak memory                       | 10.3 GB    | 10.1 GB                     |

The lazy 2.8 KB is the hydration chunk, fetched only by pages with islands. Prerendering is 5
times faster because 0.3 renders synchronously, with no DOM shim. 0.3 also made a strict style
policy possible: the islands' `<style>` elements are allowed by hash, and `style-src` has no
`'unsafe-inline'` ([0003-hosting.md](0003-hosting.md)).

## Gyral 0.3.1 prerelease (`swr-7f1.11.8`, 2026-10-07)

Core, ssr and testing use 0.3.1-next.1 from the release bundle at commit `bd2acc9`.
The site's templates and APIs need no migration; the obsolete
`useDefineForClassFields: false` setting was removed. The Vite preset keeps hydration
enabled because pages are prerendered. The copied docs include the
[0.3.0 to 0.3.1 upgrade guide](https://github.com/gyraljs/gyral/blob/v0.3.8/docs/references/migrating-0.3.0-to-0.3.1.md).
Node tests omit the new template-location plugin because its generated fallback branches
distort V8 coverage; the dev server keeps it ([lessons learned](../lessons-learned.md)).

## Gyral 0.3.1-next.6 (`swr-6sg`, 2026-10-09)

Core, ssr and testing moved to 0.3.1-next.6 (commit `209304e`). This took in next.4's one-time
API break and next.6's error channel:

- Explore uses the two-call `define<State, Msg>()(…)`.
- `page({ head })` became `page({ extraHead })`. The site's head stays out of Gyral's managed
  head (`Head` fields) on purpose. No page changes its head in the browser, so the managed
  `data-gyral-head` markers would be dead bytes on every page. The theme script must also run
  before the stylesheet, and `page({ stylesheets })` writes stylesheets first. Only the title
  and description go through `Head`.
- Tests that call a parser directly pass its context (`{ props, state, read }`).

The copied Gyral docs now come from gyral.dev at `b6e422d`, which adds
[error-handling.md](../references/gyral/error-handling.md). What we learned using Gyral, for
its authors, is in [gyral-feedback.md](../gyral-feedback.md).

## Gyral 0.3.1-next.9 (`swr-17s`, 2026-10-10)

Core, ssr and testing use next.9, packed from the clean `78052c4` checkout. The copied docs
come from gyral.dev at `8f5a247`. `renderPage()` replaces the page/stream pair;
`clientAssetsFromManifest()` and the public SSR `styleHashes()` replace removed imports.
Node parser tests use `parse()` and payload-free intents use `true`.

`headScripts` runs the theme pick before `stylesheets`, so their ordering no longer needs
raw script markup. Static metadata stays in `extraHead` to avoid unused managed-head
markers; the title and description still use the typed head. The template rule for boolean
attributes caught the search form's `selected="false"` bug, now fixed with `?selected`.

The client build discovers components with `gyralVitePreset({ components: true })`.
`renderPage()` selects loading from rendered tags; there is no manual client entry or
per-page island flag. Component metadata is serialized into the code-only API image before
`.vite/` is removed, then restored to a Map by the renderer. Old `pages.sqlite` files still
work, including their manual Explore entry when no image asset override is supplied.
Generated `.gyral/elements.d.ts` is ignored by Git, ESLint and Prettier, included in TypeScript,
and refreshed by `gyral-types` before every typecheck.

`toNodeListener()` owns streaming bodies, headers and disconnects in the API and preview.
`gyralDevServer()` owns development transport and reloads; the archive stays loaded once,
and the route table is still cached per module version. Preview uses `assetHandler()` for
files and ranges, with the site's cache/security headers and document MIME types applied
around it. The obsolete range helper is gone.

The strict CSP and its explicit component-style imports remain. Node tests still omit the
template-location plugin because its generated fallback branches distort coverage. The
API bundle still disables code splitting and refuses output beyond `api.mjs`.

## Official Gyral 0.3.1 (`swr-7f1.11.7`, 2026-10-11)

Core, ssr and testing are pinned to 0.3.1 from npm. Their published provenance points to
Gyral's tagged release commit `a202a3b`; the tarball integrity matches the registry metadata.
The dependencies no longer need local tarballs, pnpm overrides or a Docker copy step.
The copied reference docs come from gyral.dev at `6ac30c2`, which uses this release.

## Gyral 0.3.7 (`swr-hfr`, 2026-10-28)

Core, ssr and testing moved from 0.3.1 to exactly 0.3.7 from npm, and one copy of core
resolves. No source or configuration change was needed. 0.3.7 changes three behaviours, and
none reaches this site. The search island renders in light DOM, but the server renders it
and hydration keeps its children; only a browser-rendered light component now replaces the
page's children. Neither island starts work from `init`, so the move of `init`'s commands
to after the first render changes nothing. No template trips the new rule 16 or 0.3.5's
rule 15, and no prop uses a newly reserved name. Neither config lists Gyral packages to
pre-bundle, and nothing imports the removed `@gyral/ssr/hydrate`.

The copied reference docs still come from `6ac30c2` and describe 0.3.1; refreshing them is
`swr-qpd`. 0.3.2 moved the template locator's fallback out of application code, so the
Node tests' plugin filter is no longer needed for coverage (`swr-d8j`).

## Gyral 0.3.8 (`swr-g9t`, 2026-10-29)

Core, ssr and testing moved from 0.3.7 to exactly 0.3.8 from npm. Core is now the other two's
peer, and one copy resolves. `npx @gyral/codemod@0.3.8 0.3.8` rewrote `vite.config.ts` to
`plugins: [gyral({ components: true })]`. It left `vitest.config.ts`, whose preset also fed
the template-locations filter. That file now uses `plugins: [gyral()]` with no filter
(`swr-d8j`), and branch coverage is 80.4% (80.31% on 0.3.7 with the filter).

`gyralDevServer` now builds the app once per server-module version, so `scripts/dev.ts` no
longer keeps its own per-module cache of sites. An edit to a server module shows on the next
request, and so does its revert.

0.3.8 renders a component only when its state, a declared prop or a declared store changes.
Both islands' views read only their state and props, so nothing moved. `gyral/prefer-built-in`
flags the search island's hand-written modifier check. Its replacement, `on()`, can't run
under `@gyral/testing`'s `parse()` without a DOM yet (Gyral `gyral-cd0`), and that parser's
tests run in Node, so the check stays, with a justified ESLint directive.

The copied reference docs now come from gyral.dev at `69aaea3`, the 0.3.8 docs (`swr-qpd`).

## Dependencies, Node 26 and Gyral 0.3.10 (`swr-3o5`, 2026-12-04)

Every dependency, the pnpm pin and both Docker base images moved to their latest releases,
except TypeScript. What each move needed:

- **Node 26**, the active LTS, replaces Node 24: `engines`, `@types/node`, both Dockerfile
  stages (`node:26-slim`), the API bundle's `node26` target and the local CI workflow. Node 25
  and later ship without corepack, so the Dockerfile installs the pnpm that `packageManager`
  names with npm.
- **pnpm 12** reads its settings from `pnpm-workspace.yaml`, not `package.json` or `.npmrc`,
  and fails an install when a dependency with an install script isn't listed in `allowBuilds`.
  esbuild is listed as `false`: pnpm 10 skipped its postinstall too. The Dockerfile copies the
  file before `pnpm install`.
- **TypeScript stays at 6.0.3.** 7.0 is out, but `typescript-eslint` 8.74 accepts only
  TypeScript below 6.1.
- **DuckDB 2.0** (`@duckdb/node-api` 2.0.1-r.1) opens the archives and question logs 1.5 wrote,
  and keeps their storage version when it writes to them. A file it creates uses storage
  version 69, which 1.5 can't open. So an `archive.duckdb` built from this commit on needs an
  API image from this commit on: deploy the image before the data ([deploy.md](../deploy.md)).
  2.0 also changes some SQL that visitors and Ask can write: `x -> x + 1` lambdas are off by
  default, `~` matches part of a string, and integer division by zero is an error. The
  server's own queries use none of these.
- **wikiparser-node 2** builds list items by default, in a new last parse stage (`list-range`)
  that nests each item's nodes. The ingest's walks didn't read it: every test passed, yet
  2,727 leads lost their lists ([lessons learned](../lessons-learned.md)). The upgrade first
  parsed without that stage, which matched the 1.48 build exactly. `swr-ehw` then read it. A
  lead's `*` and `#` lines are lists (`LeadList` in `src/domain/article.ts`), rendered as
  `<ul>` and `<ol>`: 2,699 articles have one. A template on a list line is the infobox only
  when it spans lines, so citations no longer are: 8 articles, and two era overviews move from
  `/galaxy/` to `/other/`. `SNAPSHOT_VERSION` is 4, so the next `pnpm build` ingests the dump
  again.
- **Vite 8.4** deprecates `build.rollupOptions`. `vite.config.ts`, `scripts/build-api.ts` and
  `scripts/build-sw.ts` use `rolldownOptions`.
- **stylelint 18 with stylelint-plugin-use-baseline 1.5**, whose data counts anchor
  positioning, `position-anchor: auto` included, as Baseline newly available. The link
  preview's `@supports` guard went. A browser without anchor positioning still gets no
  preview, because `src/previews.ts` checks `CSS.supports('position-anchor', 'auto')` before
  it opens one.
- **Gyral 0.3.10** needed only the three pins: no codemod and no code change. The copied
  reference docs now come from gyral.dev at `f9dd994`, the 0.3.10 docs. 0.3.9 fixed
  `gyral-cd0`, so the search island's key parser now uses `on()` with a key filter and no
  ESLint directive (`swr-3f1`).
- **`pnpm docker:build` pulls** (`docker build --pull`), so every build takes the latest patch
  release of `node:26-slim` and `caddy:2-alpine`.
