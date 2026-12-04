# Gyral feedback from starwars.run

For the Gyral team. Updated 2026-12-04 for 0.3.10 (`swr-3o5`); 0.3.8 was `swr-g9t`, 0.3.7 was `swr-hfr`, and the
official 0.3.1 review was `2137e43` (`swr-7f1.11.7`; feedback review `swr-24u`). The dated
reports below preserve the results from next.6 and next.9; their API names, application shape
and measurements describe those versions.

starwars.run has a page for every Wookieepedia article, about 227,000 of them. Pages are
rendered with Gyral's `html` and `renderPage()` on the server, on request from SQLite
(ADR 0011). Search suggestions hydrate a light-DOM island on every page
(`src/islands/search.ts`). `/explore/` also hydrates a Declarative Shadow DOM island
(`src/islands/explore.ts`) that asks questions in plain words and runs SQL, streaming the
server's steps over server-sent events. Automatic component loading selects their client
modules from rendered tags. We have used Gyral since 0.1, through 0.2 (on Lit), 0.3.0
(its own view layer), the 0.3.1 prereleases and now official 0.3.1.

So this is one team's view: a large multi-page site with two islands. We don't use
`@gyral/router`, stores, forms or `@gyral/http`, and say nothing about them here.

## 0.3.10 results (2026-12-04)

The upgrade from 0.3.8 needed only the three pins and the lockfile. The codemod has no
rewrites for 0.3.9 or 0.3.10, and none were needed. Node 26, Vite 8.4 and Vitest 5.1 moved
in the same change (ADR 0001), so `pnpm check` tested them together: **333 tests in 35 files**
at **80.45% branch coverage** (80.4% on 0.3.8), the API bundle, the **396-page sample** and
Chromium smoke in both themes, including the dev server. One core resolves.

- **`gyral-cd0` is fixed:** `parse()` now runs `on()` parsers in Node. The search island's
  key parser is now `on('keydown', { keys, modifiers: { alt: false, ctrl: false, meta: false } })`,
  so its hand-written modifier check and ESLint directive went (`swr-3f1`). The existing tests,
  which pass their own `keydown` event with modifier flags, passed unchanged. A partial
  `modifiers` record kept Shift free, as before; `'none'` would have refused Shift+ArrowDown.
- **Nothing else in 0.3.9 or 0.3.10 reached this site.** Neither island renders a
  `<noscript>`, no test expected a development hydration mismatch as a `GyralError`, and the
  client is built with Vite.

## 0.3.8 results (2026-10-29)

The upgrade from 0.3.7 needed the three pins, the lockfile, one codemod rewrite and two hand
changes. `pnpm check` passed: **332 tests in 35 files** at **80.4% branch coverage**, the API
bundle, the **396-page sample** and Chromium smoke in both themes, including the dev server.
One core resolves.

- **`gyral()`** replaced the preset in both configs. The codemod left `vitest.config.ts`,
  because the preset also fed our filter of the `gyral:template-locations` plugin. With 0.3.2's
  virtual helper module the filter can go: branch coverage rose from 80.31% to 80.4% without
  it (`swr-d8j`).
- **`gyralDevServer` builds once per server-module version**, so `scripts/dev.ts` lost its
  `WeakMap` of sites: 15 lines of code became 8. An edit to a server module shows on the next
  request, and so does its revert; later requests take about 15 ms. One staleness remains,
  as on 0.3.7: the server keeps rendering an island with its first definition until restart,
  because `define()` records only the first spec per tag. An edit to the search island's
  labels doesn't reach its server-rendered HTML.
- **`gyral/prefer-built-in`** flagged the search parser's modifier check, rightly. But an
  `on()` parser can't be tested with `parse()` in Node yet: `parse()` leaves `target`
  undefined, `on()` reads `target.tagName` and checks `instanceof HTMLInputElement` without
  a guard, and its key filter reads `event.key`, not the `key` handed to `parse()`. That
  parser's tests run in Node, so we keep the check, with a justified directive, until Gyral
  fixes it (`gyral-cd0`).
- **Development checks run in our Node tests:** an `on()` parser reached by a click throws
  G0018 there. With every console warning failing its test, one test logged Gyral's
  hydration warning for `<swr-site-search>`, because that test's assets have no component
  map. 0.3.7 logs the same.
- **Render skipping** changes nothing: both islands' views read only their state and props.
- **Size**, gzip level 9, measured on both versions the same way: the sample's client JS and CSS
  went from 39,612 to 39,769 bytes (+157, all in the chunk that carries core's runtime), and
  the API bundle from 112,941 to 113,388 (+447).

## 0.3.7 results (2026-10-28)

The upgrade from 0.3.1 needed only the three version pins and the lockfile. `pnpm check`
passed unchanged: **332 tests in 35 files** at **80.31% branch coverage**, the API bundle,
the **396-page sample** and Chromium smoke in both themes, including search suggestions and
Explore. One core resolves. 0.3.7's behaviour changes miss this site: the light-DOM search
island is server-rendered and hydrates its own children in place, neither island starts
commands from `init`, and our templates already passed rules 15 and 16.

0.3.2's move of the template locator's fallback into a virtual module helps us directly.
Our Node tests have filtered out the `gyral:template-locations` plugin since next.1, because
its inline `html.at?.() ?? html` added branches to coverage. With the filter removed on
0.3.7, the suite passes at 80.45% branch coverage, so the workaround can go (`swr-d8j`).

## Official 0.3.1 results (2026-10-11)

The official release removes our largest distribution problem. Core, ssr and testing now
install from npm at exactly 0.3.1. The vendor directory, package overrides and Docker copy
step are gone. We verified package integrity and npm provenance against the
[v0.3.1 release](https://github.com/gyraljs/gyral/releases/tag/v0.3.1), at Gyral commit
`a202a3b`, and refreshed the copied reference docs. Moving from next.9 required no further
application API edits. Publishing future prereleases under `next` would still help, but the
stable-release installation problem is resolved.

The migration's `pnpm check` passed: **332 tests in 35 files**, **80.31% branch coverage**,
the single-file API bundle, the **396-page sample** and Chromium smoke in both themes.
Smoke exercised accessibility, search suggestions, offline use, Explore, Ask with a fake
model, transitions and article previews, including focus inside Explore's shadow root.
A fresh Docker dependency install also passed with the npm packages. The new code-only
images served the existing **227,272-article** data volume; SQL counts, page routes and
browser checks passed under the production CSP. These are local checks; this release was
not evaluated against the live Ask model, and we did not repeat the old full-archive build
timing or isolate framework-only client size.

| Earlier concern                                  | Current result                                                                                                                 |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| Vendored packages (item 1)                       | Resolved for the stable release. Removing the old tarballs from Git history remains a separate repository task.                |
| Theme script order and `HeadMeta.media` (item 3) | Resolved since next.9; `headScripts` precedes stylesheets, and both theme-color media values are expressible.                  |
| Parser context and casts (item 5)                | Resolved by typed `parse()`; Node view rendering still needs helpers.                                                          |
| Payload-free parsers (item 6)                    | Replaced by `Ask: true`, `StartOver: true` and `EditSql: true`.                                                                |
| Manual island wiring                             | Replaced by automatic components, now used with both light and shadow DOM. The server still imports its rendered components.   |
| Custom Node transport                            | Replaced by `toNodeListener()`, `gyralDevServer()` and `assetHandler()`, with application policy and archive caching retained. |

### Remaining framework requests

1. **Coverage-safe template diagnostics.** The official locator still emits
   `html.at?.(...) ?? html`. Repeating the same 332 tests with the full preset gives
   **77.05% branch coverage**, compared with **80.31%** when only
   `gyral:template-locations` is excluded: a **3.26 percentage-point** difference. Every
   test passes in both runs; only the full preset fails the 80% coverage threshold.
   The comparison restored `gyralVitePreset().plugins` in an isolated copy of the current
   Vitest config, leaving source, tests and thresholds unchanged. Keep generated fallback
   branches out of application coverage, or document a coverage-safe preset. We retain the
   exclusion in Node tests and source locations in development.
2. **Build-time hashes for inline component CSS.** `ComponentAssets` lists client modules,
   preloads and stylesheets, but not inline shadow-style hashes. `styleHashes()` still
   needs server component registration. Render-time CSP is supported, but our shared policy
   is generated for Caddy. A build manifest of inline hashes would remove the generator's
   explicit component imports without changing that hosting policy.
3. **An opt-out for managed-head markers.** `PageOptions` still has no option to omit
   `data-gyral-head` from typed metadata. We retain static metadata in `extraHead` because
   this site never calls `setHead()` in the browser. The theme-script ordering workaround
   is gone; this request now concerns only unused markers.
4. **Node view and keyboard test helpers.** `parse()` fixes intent parser calls, but
   `@gyral/testing` still has no `renderView()`, `stripMarkers()` or keyboard input builder.
   Explore's direct Node view calls still cast intent names/context, and page assertions
   strip development comments. Browser mounting covers a different testing need.

### Documentation additions from the implementation

**Production bundles with no client manifest at runtime.** The next.9 packaging workaround
is still needed on 0.3.1: our API bundles `@gyral/ssr/node`, excludes `vite` to prevent the
unused dev helper from emitting extra assets, and embeds component metadata before the
client build's `.vite/` directory is removed. A production recipe covering the single-file
bundle, serialization of `ComponentAssets.modules` as Map entries, and separate deployment
of code and data would save other applications this investigation. The existing Node and
SSR helpers work once this boundary is handled.

**Document-level UI around shadow components.** Article previews use a native popover in the
document for links both in ordinary pages and in Explore. Document-only event delegation
missed focus and pointer transitions between children within Explore's shadow root; an
`aria-describedby` ID also could not refer from its link to the document-level description.
We now listen within the existing SSR shadow roots and assign `ariaDescribedByElements`,
which supports references into a parent DOM ([scope rules](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Reflected_attributes#reflected_element_reference_scope)).
Browser smoke covers those transitions, the description reference, Tab, Escape and the
close button (`swr-3so`). This is a platform integration lesson from our application. A
recipe for external popovers, event retargeting and accessible descriptions would help
users choose between shadow and light DOM; Gyral already provides native popover bindings.

We found no new Gyral runtime regression in the official-package migration. The earlier
single-island size totals remain historical: today's search island changes what each page
loads, so comparing the new application bundle to those totals would mix feature growth
with framework cost.

## Original report — next.6 (2026-10-09)

Written after moving this site from next.1 to next.6 (`swr-6sg`, feedback `swr-nz9`).
At the time, Explore was the only island, loaded through a manual client entry. The
following observations and comparisons describe that version.

### What worked well

**Speed and size.** 0.3.0's own view layer was a large step. Measured on the full archive
(ADR 0001):

| Measure                           | 0.2.0      | 0.3.0                       |
| --------------------------------- | ---------- | --------------------------- |
| `entry-client.js` (islands), gzip | 61.9 KB    | 18.7 KB, plus 2.8 KB lazily |
| Full build (227,657 pages)        | 7 min 22 s | 2 min 55 s                  |
| Prerendering alone                | 297 s      | 58 s                        |

The synchronous server render, with no DOM shim, is what made rendering on request from
SQLite viable. Moving from prerendered files to rendering per request (`4bde807`) needed no
template or island changes.

**Islands without a meta-framework.** The client entry is one import
(`src/entry-client.ts`). Each server-rendered component hydrates in place and fetches its
hydration code lazily, so pages without islands load none of it. Astro gets the same result
with a compiler and `client:*` directives. In Gyral it is plain modules, and lazy hydration
(`idle`, `visible`) is there when we want it.

**One template language on both sides.** The page shell, article templates and the island all
use `html`. Server-only templates never hydrate, so we don't have to mark which parts are
static, as React Server Components and Solid's islands make you do.

**A strict Content Security Policy.** Since 0.3 the policy has no `'unsafe-inline'` in
`style-src`: island styles are allowed by hash through `styleHashes()`, and a test fails when
they drift (ADR 0003). Trusted Types and CSSOM style writes landed in the 0.3.1 prereleases.
Few frameworks make this easy. React, Svelte and Solid apps usually reach for nonces, which
rule out caching HTML at the edge.

**Tests without a DOM.** `step`, `resolve` and `inputsFor` test the island's update logic
in Node, the way Elm and Redux test reducers. Commands are data, so "a newer query cancels the
old one" is an assertion on a value, not a race in a browser.

**Drivers.** `concurrency: 'switch'` gave us cancellation of stale questions and queries for
free (`src/islands/api.ts`). The `emit` option let Ask stream its steps from server-sent
events. Elsewhere this takes RxJS's `switchMap` or TanStack Query's abort signals.

**Template rules enforced twice.** `@gyral/core/eslint` catches template mistakes in the
editor, and the Vite preset fails the build on them. 0.3 rejecting our two `.value=` bindings
(`398870a`) found real problems.

**Upgrades.** 0.1 to 0.2 needed no code changes. 0.2 to 0.3 was small. next.1 to next.6
touched four files (below). The release notes give, for each change, the reason, the fix and
the size cost, and the step list "run `tsc`, fix what it reports" was accurate. We'd like more
projects to write notes like these.

**Error handling (next.6).** We haven't exercised it yet, but the design is good: one
channel, parent boundaries through a cancelable event, a component fallback, and on the server
a failing component no longer truncates the page. That is parity with React's error
boundaries, Solid's `<ErrorBoundary>` and Svelte 5's `<svelte:boundary>`, and better than most
of them on the server. `renderPage({ onError: 'throw' })` is exactly the switch a route needs.

### Rough edges

Each item says what happened, how other frameworks handle it, and what we suggest.

#### 1. Prereleases aren't on npm

**What happened.** Gyral isn't on npm yet, so we vendor tarballs in `vendor/`, commit them,
copy them in the Dockerfile before `pnpm install`, and add a `pnpm.overrides` entry for every
package, because the packages depend on each other at an exact prerelease version (`1cecd1b`,
`swr-7f1.11.1`). Each upgrade adds about 550 KB of binaries to git. We have a deferred
task (`swr-7f1.11.7`) to rewrite history and force-push to remove them. The packaged
`CHANGELOG.md` for next.1 stopped at 0.3.0, so we read changes from the release README.

**Elsewhere.** Svelte, Solid, Astro, Vite and React publish prereleases to npm under a `next`
or `beta` dist-tag (`pnpm add svelte@next`), usually with Changesets' pre mode, which also
keeps every package's changelog current.

**Suggestion.** Publish `0.3.1-next.N` to npm under `next`. One install line replaces the
vendor folder, the overrides, the Dockerfile lines and the history rewrite. If publishing
isn't possible yet, the README's install section could also show pnpm's
`overrides: { "@gyral/core": "$@gyral/core" }`, if that works as it does for npm, to save
writing seven overrides.

**Update, 2026-10-11.** The official 0.3.1 packages are on npm. Core, ssr and testing now
install from npm at that exact version, with no tarballs, overrides or Docker copy step.
The reference docs are refreshed to the release. Removing the old tarballs from Git history
is a separate step in `swr-7f1.11.7`, subject to the owner's final force-push confirmation.

#### 2. Many breaking prereleases in a short time

**What happened.** Seven prereleases, next.0 to next.6, were packed within 42 hours
(2026-10-07 17:00 to 2026-10-09 11:15 UTC), five of them in the last 14. They included a
deliberate API break in next.4 (two-call `define`, the head model, retries and CSRF moved to drivers) and
trimmed exports in next.6. The copied docs changed by about 2,500 lines in this one upgrade.
The break was announced and well documented. For us it cost little because we have one
island. For an app with fifty components, the mechanical part (`define<…>(` to `define<…>()(`)
is a search-and-replace that teams will each write themselves.

**Elsewhere.** Svelte ships `npx sv migrate svelte-5`, Next.js ships `@next/codemod`, and React
publishes codemods for each major version. Angular runs migrations on `ng update`.

**Suggestion.** Ship a codemod with breaking prereleases, even a small `jscodeshift` or
ast-grep script for the two-call `define` and `intents<Msg>()` to `intentsOf<typeof X>()`. And
batch breaks: one breaking prerelease per week is easier to follow than several in a day.

#### 3. The page shell controls head order, and the head model can't express everything

**What happened.** Moving `page({ head })` to `page({ extraHead })` failed our test that the
theme script runs before the stylesheet, which prevents a flash of the wrong theme.
`page()` writes `stylesheets` before `extraHead`, and offers no place before it. We kept the
stylesheet link in `extraHead`, after the script (`src/render/layout.ts`).

We then tried moving our head into the `Head` fields, as the migration guide suggests, and
found two more problems:

- `HeadMeta` takes only `name` or `property` plus `content`. Our two
  `<meta name="theme-color" media="(prefers-color-scheme: dark)">` tags need `media`.
  `HeadLink` already allows any attribute, so the two types differ for no reason we can see.
- Every managed element gets a `data-gyral-head` marker. Our pages never change their head in
  the browser: there is no client router, and navigation is a full page load with view
  transitions. On a site with 227,000 pages, 14 markers per page is dead weight.

So only the title and description go through `Head`; everything else stays in `extraHead`.

**Elsewhere.**

- **Astro, SvelteKit (`app.html`), Qwik (`root.tsx`) and SolidStart (`entry-server.tsx`)** let
  you write the document yourself, so order is yours. Astro's `<script is:inline>` stays
  exactly where you put it.
- **Next.js** models theme colors per scheme directly:
  `viewport.themeColor: [{ media: '(prefers-color-scheme: dark)', color: '#060a13' }]`.
- **React 19** hoists `<title>`, `<meta>` and `<link>` from any component, with any attributes,
  and orders stylesheets by `precedence`.
- **Head libraries that hydrate the head** mark elements too (`@solidjs/meta` writes
  `data-sm`, react-helmet wrote `data-react-helmet`), so the marker itself is normal. What's
  missing is a way to turn it off when nothing will ever read it.

**Suggestion.**

- Give `HeadMeta` the same `[attribute: string]: string` index signature as `HeadLink`.
- Add a place before the stylesheets, for example `page({ headStart })`, or an inline script
  option that Gyral also hashes for the CSP, since it already hashes styles.
- Write `data-gyral-head` only when it can matter: an option such as
  `page({ managedHead: false })`, or omit markers when the client bundle has no `setHead`.
  The build already knows which spec features are used.

#### 4. The template-locations plugin still breaks coverage

**What happened.** On next.1, `gyral:template-locations` rewrote each template tag as
`html.at?.("file:line:col") ?? html`. V8 counts the unused fallback as an uncovered branch in
our code, so branch coverage fell to 77.42% with every test passing
(`docs/lessons-learned.md`, `swr-72v`). We remove the plugin from the preset in
`vitest.config.ts`. On next.6 it is unchanged. With the full preset, branch coverage is 76.09%;
without the plugin it is 80.51%. Our gate is 80%.

**Elsewhere.** Instrumenting plugins either keep generated code out of the source map, or mark
it: Vitest's V8 provider honors `/* v8 ignore next */`, and Istanbul honors
`/* istanbul ignore next */`.

**Suggestion.** Emit `/* v8 ignore next */` (and the Istanbul form) before the fallback, or map
the generated expression to no original position, or emit `html.at(…)` without the optional
call when the plugin knows the development runtime is present. Failing that, skip the plugin
when Vitest runs with coverage, and say so in the testing docs.

#### 5. Testing parsers and views needs casts

**What happened.** We test the island's parsers directly, for example "Ctrl+Enter runs the
query, Enter alone doesn't". `spec.intent` isn't typed for direct calls, so the test casts it,
and since next.6 it also builds the context by hand
(`test/islands/explore.test.ts`):

```ts
const ctx = { props: {}, state: live(), read: readerOf([]) };
const parsers = spec.intent as unknown as Record<string, (i: unknown, c: typeof ctx) => unknown>;
const parse = (input: unknown) => parsers['Run']?.(input, ctx);
```

Rendering a view in Node takes casts too: `spec.view(state, names as never, { props: {} } as never)`.
Server-rendered markup in tests includes development markers (`<!--gyral:ID-->`), which we
strip with a regex in `test/site.test.ts`. `RenderOptions.dev` exists, but our pages render
through the site's own `fetch`, so a test helper would be easier to reach for.

**Elsewhere.** Elm's `Test.Html.Query` queries a view's output without a DOM. Testing Library
(React, Solid, Svelte, Preact) drives the real DOM, with `user-event` building realistic
events. Redux tests call reducers and action creators directly, fully typed.

**Suggestion.** In `@gyral/testing`:

- `parse(Component, 'Run', input, { state, props })`, typed by the component's intent names and
  messages, with a default context.
- Input builders such as `keydown('Enter', { ctrlKey: true })` and `submit()` that produce a
  valid `IntentInput`.
- `renderView(Component, state)` that returns markup without development markers, or a
  `stripMarkers(html)` export.

#### 6. Intents: boilerplate and loose event types

**What happened.** Three of the island's eight parsers only forward a message with no payload:
`Ask: () => ({ _tag: 'Ask' })`, `StartOver: () => ({ _tag: 'StartOver' })` and `EditSql`. The
others mostly turn `value` into a field (`Number(value)`, `value ?? ''`). The
keyboard parser has to cast: `(event as KeyboardEvent).ctrlKey`, because `IntentInput.event` is
an `Event`, though the element says `data-intent-on="keydown"`.

**Elsewhere.** Elm writes `onClick Ask`. React and Solid type each handler by its event
(`onKeyDown` receives a `KeyboardEvent`). Svelte types `onkeydown` the same way.

**Suggestion.** A shorthand for payload-free messages, for example `intent: { Ask: true }` or a
`same('Ask', 'StartOver')` helper. And a typed parser, for example
`Run: on('keydown', ({ event }) => …)`, where `event` is a `KeyboardEvent`. ESLint could check
that the template's `data-intent-on` agrees.

#### 7. CSP hashes depend on what has been imported

**What happened.** `styleHashes()` from `@gyral/core/server` knows only the components that
have registered. `scripts/caddyfile.ts` imports each island for its side effect before asking,
and a new island that someone forgets to import there gets no hash. Its styles would then be
blocked in production. A test catches drift for the islands we list, not for one we forget.

**Elsewhere.** SvelteKit's `kit.csp` with `mode: 'hash'` computes hashes for everything it
writes. Astro's CSP support also computes hashes at build time.

**Suggestion.** Have the Vite preset write the style hashes of every component in the client
build to a manifest. Then a server can read the manifest instead of depending on import order.

#### 8. Size creeps up with features we don't use

**What happened.** The island's entry chunk grew from 17.52 KB to 18.45 KB gzip between next.1
and next.6 (+0.93 KB); the hydration chunk went from 2.84 to 2.88 KB. The release notes put
error handling at about +0.65–0.8 KB per app. We use neither `error` nor `Errored`.

**Elsewhere.** Svelte 5 and Solid compile away what a component doesn't use. Gyral already
does this for view transitions, frames and custom states.

**Suggestion.** The pay-for-what-you-use pass for `spec.error` and `Errored` that the notes
mention. We'd take it over new features.

#### 9. Smaller things

- **Exporting drivers only for tests.** `src/islands/api.ts` exports a `drivers` object only
  so tests can call `inputsFor(commands, drivers.query)`. Matching by driver name
  (`inputsFor(commands, 'query')`) would remove the export.
- **The `Hydrated` message.** Before next.6 a test needed
  `{ _tag: 'Hydrated' } as unknown as Msg`. next.6 types it, with a required `serverRendered`
  field. An `@gyral/testing` constant such as `hydrated` (the name is taken by the SSR helper)
  would make the common case shorter.

### How the pieces compare

| Concern                     | Gyral (next.6)                                       | Closest elsewhere                                                       |
| --------------------------- | ---------------------------------------------------- | ----------------------------------------------------------------------- |
| Islands                     | Import the component; hydration chunk loads lazily   | Astro `client:*`, Fresh islands; Qwik resumes instead                   |
| Server render               | Synchronous, streamed in chunks; load data first     | React and Solid stream async with Suspense; Astro awaits in frontmatter |
| Head                        | `Head` model with markers, plus `extraHead`          | Astro and SvelteKit: write it; Next.js Metadata; React 19 hoisting      |
| Effects                     | Commands as data, drivers with concurrency policies  | Elm commands; RxJS operators; TanStack Query                            |
| Unit tests of logic         | `step`, `resolve`, `inputsFor` in Node               | Elm and Redux reducer tests                                             |
| Component and view tests    | `renderOnServer`, `mountSsr`; casts for direct calls | Testing Library; Elm `Test.Html.Query`                                  |
| Errors                      | One channel, boundaries, server isolation            | React error boundaries, Solid `<ErrorBoundary>`, `<svelte:boundary>`    |
| Strict CSP                  | Style hashes, Trusted Types, CSSOM style writes      | SvelteKit `kit.csp` hashes; most others use nonces                      |
| Template checks             | ESLint rule plus build-time compiler                 | Svelte compiler warnings; Angular strict templates                      |
| Prerelease distribution     | Tarballs, vendored                                   | npm `next` dist-tag everywhere                                          |
| Migrations between versions | Excellent notes; `tsc` finds every change            | Codemods (Svelte, Next.js, React), `ng update`                          |

### What next.1 to next.6 took

For scale, the whole migration on this site:

- `src/islands/explore.ts`: `define<State, Msg>('swr-explore', …)` became
  `define<State, Msg>()('swr-explore', …)`.
- `src/render/layout.ts`: `head` became `extraHead`, with the stylesheet kept in it (item 3).
- `test/islands/explore.test.ts`: parsers called with a context; the `Hydrated` cast replaced by
  the typed message.
- `test/site.test.ts`: the description regex allows the new `data-gyral-head` attribute.

`pnpm check` passed afterwards: 263 tests, and the browser smoke test over 393 pages in both
themes, search, offline, Explore and the dev server.

## Appendix — next.9 assessment (2026-10-10)

We assessed 0.3.1-next.9 against starwars.run at `79a0a94`, which still uses next.6. The release
was packed from Gyral's clean checkout at `78052c4`; every checksum in its `SHA256SUMS`
passed. We read the release's `STARWARS-RUN.md`, the packaged type declarations, and Gyral's
skill and SSR/testing references at that commit. This is an assessment in a scratch checkout,
not a shipped upgrade (`swr-qlk`). The original feedback above records next.6; this appendix
updates what we know.

### The minimum migration passed the full gate

The team's migration note correctly identified the seven source/test files that need edits:

| Files                                                  | Change                                                                                                                                       |
| ------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `scripts/caddyfile.ts`, `test/hosting/headers.test.ts` | Import `styleHashes` from `@gyral/ssr`; `@gyral/core/server` is internal.                                                                    |
| `scripts/lib/assets.ts`                                | Replace `clientEntryFromManifest()` with `clientAssetsFromManifest(...).entry`.                                                              |
| `src/render/layout.ts`, `src/render/site.ts`           | Return `PageOptions` from `layout()` and use `renderPage()` instead of `page()` and `renderToStream()`; read `.text()` for the 404 document. |
| `test/islands/explore.test.ts`                         | Use `parse()` instead of `readerOf` and the parser casts.                                                                                    |
| `src/render/search.ts`                                 | Change `selected=${…}` to `?selected=${…}`.                                                                                                  |

After replacing the three tarballs, their dependency/override paths and provenance files, and
applying those edits, **`pnpm check` passed**: 281 tests in 28 files, all coverage thresholds,
the one-file API bundle, the sample build and Chromium smoke tests over 393 pages plus the 404. Smoke checked both themes, accessibility, search, offline behavior, Explore, Ask,
transitions, the continuity filter and the dev server. Ask used the smoke suite's fake model;
we did not run the live-model evaluation, a full archive build or a Docker deployment.

**Rule 14 caught a real bug.** In Chromium, the current search page has `selected` on all 14
section options. The browser selects `other`, both with no section requested and with
`?section=planets`. The corrected boolean binding selects the all-sections option for the
first request and `planets` for the second. Making this a template error is valuable: the
existing result-filter tests passed while the form displayed the wrong section.

### What now answers the earlier feedback

| Earlier concern                                  | Finding in next.9                                                                                                                                                                  |
| ------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Head order and `theme-color` attributes (item 3) | `headScripts` precedes stylesheets, and `HeadMeta.media` can express both color schemes. The managed-head marker concern remains.                                                  |
| Parser casts (item 5)                            | `parse(Explore, 'Run', input, { state })` removes the casts and hand-built context. Verified in the passing migration.                                                             |
| Payload-free intent boilerplate (item 6)         | `Ask: true`, `StartOver: true` and `EditSql: true` can replace the forwarding parsers. We inspected the API; these optional edits were not part of the tested migration.           |
| Client island wiring                             | Automatic components can replace the client entry and per-page island flags. A separate browser prototype worked; production integration remains our responsibility.               |
| Unused error handling (item 8)                   | The feature scan now selects error support more narrowly, including avoiding state fields merely named `error`. The measured migration's total JS size is nearly unchanged, below. |

### Server helpers can remove code that has caused bugs here

`toNodeListener()` now covers the Node-to-fetch conversion duplicated in `scripts/api.ts`
and `scripts/lib/api.ts`: forwarding headers, reading bodies lazily, cancellation when a
visitor leaves, response backpressure and HEAD. Our own adapters have already caused dropped
request crashes and lost `If-None-Match` headers ([lessons learned](lessons-learned.md)). This
is a useful addition even without adopting automatic components.

`gyralDevServer()` can replace much of `scripts/dev.ts`, including Vite middleware, module
loading and response streaming. We currently buffer page responses with `response.text()`.
One detail matters at our size: the helper calls its app factory for every request. We must
retain the existing cache of `createSite()` by module version, or we would rebuild roughly
227,000 routes per request. The archive must also stay loaded once across reloads, and the
generated-directory watch exclusions still matter.

`assetHandler()` can replace the preview server's byte-range/file plumbing. Its immutable
cache default suits hashed assets; our icons, service worker and other public files have
different policies. We also need the special `application/speculationrules+json` MIME type.
These are application wrappers around the helper, not missing framework features. We have
reviewed these server APIs but have not migrated or measured the reduction in our server code.

### Automatic components work, with a deployment boundary to document

We built a separate prototype with `gyralVitePreset({ components: true })`, removed the manual
island entry from that build, and supplied `componentsFromManifest()` to `renderPage()`.
Explore hydrated under our existing strict CSP, with no console or page errors. A page
without components received no module script. The site's independent every-page script
still has its own purpose: theme controls, keyboard shortcuts and service worker registration.

The remaining integration is specific to our two code-only images. Caddy carries the client
assets; the Node image carries only `api.mjs`. Both `scripts/build.ts` and
`scripts/build-image.ts` delete `.vite` before publishing the assets. We therefore need to
read and embed the component metadata in the API bundle before that deletion, rather than
read a manifest at runtime. `ComponentAssets.modules` is a `Map`, so a JSON representation
must reconstruct it. Code and data deploy separately, so old `pages.sqlite` metadata must
continue to work too.

**Suggestion:** add a documented example for embedding component metadata into a server
bundle when the server cannot read the client build at runtime. Also distinguish client
discovery from server registration: the server still imports the components it renders.

### What remains unresolved

**Coverage distortion (item 4) is unchanged.** We ran the same 281 tests twice on next.9:

| Template-location plugin           | Tests      | Branch coverage | Coverage gate       |
| ---------------------------------- | ---------- | --------------- | ------------------- |
| Excluded, as in our current config | 281 passed | 80.88%          | Passed              |
| Included with the full preset      | 281 passed | 76.59%          | Failed: minimum 80% |

The locator still emits `html.at?.(...) ?? html`. We must keep filtering it out of Node
tests. The earlier suggestions still apply: keep generated fallback branches out of
application coverage, or provide a documented coverage-safe preset.

**Head markers (item 3) still have no opt-out.** Moving all static metadata into `Head`
would add `data-gyral-head` attributes that our multi-page site never reads. `headScripts`
lets us remove the script/stylesheet ordering workaround while keeping static metadata in
`extraHead`. An option to omit managed markers when there is no client head update would
let us use the typed head without that cost.

**Automatic components do not settle the CSP hash-manifest request (item 7).** Their manifest
contains chunk URLs, preloads and CSS filenames, not hashes of the inline shadow-root styles.
`styleHashes()` still depends on registered components. We still need the explicit imports in
our CSP generator, or a deliberate move to render-time CSP. That move also needs changes in
our code: `createPagesApp()` currently rebuilds the response with its own headers, and Caddy
sets the production CSP. A CSP produced by `renderPage()` alone would not reach visitors.
The build-time inline-style hash manifest remains useful for this hosting shape.

**Node view tests and keyboard inputs (items 5 and 6) remain partly manual.** `parse()` fixes
the parser context, but there is still no `renderView()` or `stripMarkers()` helper. Our Node
view tests still cast intent names and context, and strip development comments. `mount()`
offers a browser testing path; it is not a replacement for those Node calls. Typed keyboard
parsers/input builders and a fixture for the common `Hydrated` message would still help.

**Driver access (item 9) is partly application-specific.** Assertions can match a driver by
a `{ name: 'query' }` object, although not by the proposed string shorthand. Our tests also
call the real drivers' `run()` and `toError()` methods, so changing command matching alone
would not let us remove the `drivers` export.

The release remains vendored; our prerelease-distribution feedback still applies to this
bundle. We did not check npm publication status as part of this assessment. Generated
`.gyral/elements.d.ts` also needs an explicit project choice: use the typings with the
appropriate tsconfig/ignore entries, or disable generation with `types: false`.

### Client size: little change for the minimum upgrade

We summed the emitted JavaScript files after compressing each with gzip level 9. These are
build-output totals, including lazy chunks, not measured transfers for one page; CSS and
fonts are excluded. The application source is the same apart from the required migration
edits; the prototype changes only the client loading setup.

| Build                                      | Emitted JS, gzip bytes | Change from manual next.6 |
| ------------------------------------------ | ---------------------: | ------------------------: |
| next.6, manual island entry                |                 22,742 |                         — |
| next.9, minimum migration and manual entry |                 22,846 |                      +104 |
| next.9, automatic-components prototype     |                 23,632 |                      +890 |

Automatic loading adds 786 bytes over the manual next.9 build. With one island, it offers a
maintenance benefit rather than a size saving. We have no evidence here about the cost in
a larger component tree or about the individual savings from conditional error support.

Our recommendation is to adopt next.9 for the checked migration, then use `headScripts` and
the server adapters where they replace our plumbing. Automatic loading is useful but needs
the deployment integration above. Explore's API/SSE drivers and `Static`/`Live` hydration
state express application behavior; the new subscriptions, stores, forms and router APIs
do not require rewriting them. For the framework, coverage-safe diagnostics and build-time
CSP hashes remain our most valuable unresolved requests, followed by the head-marker
opt-out and the remaining test helpers.

## Appendix — next.9 implementation follow-up (2026-10-10)

The repository now uses next.9 under epic `swr-17s`. This follow-up updates the earlier
scratch assessment: the minimum migration and the applicable cleanup are implemented here.
The original feedback and assessment remain above as records of the versions we tested.

### What we adopted

- `renderPage()`, `clientAssetsFromManifest()`, the public SSR `styleHashes()` and Node
  parser tests through `parse()`. The three vendored packages, lockfile, provenance and copied
  docs are refreshed; the tarball checksums pass.
- `headScripts: THEME_SCRIPT` and `stylesheets`, replacing raw script markup and the
  stylesheet-order workaround. The existing CSP hash still allows the exact theme script.
  Static metadata remains in `extraHead`; only the description carries a managed-head marker.
- `Ask: true`, `StartOver: true` and `EditSql: true`, replacing payload-free parsers.
- `toNodeListener()` for production and preview, `gyralDevServer()` for development, and
  `assetHandler()` for preview files and byte ranges. The custom range helper and duplicate
  Node request buffering, abort controllers and stream plumbing are gone. The application
  still supplies its cache/security policy and HTML, XML and speculation-rules MIME types.
- Automatic components in development, builds and the code-only API image. The manual
  client entry and `PageMeta.islands` flag are gone. The server's Explore import remains:
  discovery supplies client loading; it does not register server components.
- Generated element typings, refreshed before typechecking and included in TypeScript.
  `.gyral/` is ignored by Git, ESLint and Prettier.

The boolean-attribute rule fixed the search dropdown. A server regression test checks the
selected attributes; Chromium checks the actual selection with and without JavaScript.
The earlier tests checked the results but missed the misleading form state.

### Deployment and development checks

The component Map is stored as JSON entries by `src/render/assets.ts` and restored by the
renderer. The API build embeds it before the image build removes `.vite/`. A standalone
copy of `api.mjs`, with only DuckDB available externally, served next.6 `pages.sqlite` data
using next.9 assets. HTTP POST, HEAD and ETag/304 checks passed. With the client manifest
removed, Explore still hydrated under the production CSP without browser errors; the home
page loaded no component script. Tests also preserve the old data's manual entry when the
API has no asset override. Code and data can continue to deploy separately.

A development reload check confirmed one archive load, one route-table construction across
repeated requests, and one new route table after a source edit. The WeakMap and generated-file
watch exclusions remain necessary around `gyralDevServer()`, whose factory runs per request.
Browser smoke now checks automatic Explore loading in development and after an offline
revisit through the service worker.

`pnpm check` passes with **288 tests in 29 files**, **80.86% branch coverage**, the single-file
API build, the 393-page sample build and Chromium smoke in both themes. Smoke covers search,
offline behavior, Explore, Ask with its fake model, transitions and continuity filtering.
The standalone image-layout and reload checks above supplement the gate; this upgrade has
not been deployed or evaluated against a live model.

### A new packaging rough edge

Importing `toNodeListener` from `@gyral/ssr/node` made our API build emit
`assets/node-*.js` beside `api.mjs`, despite `codeSplitting: false`. That entry also re-exports
`gyralDevServer`, which dynamically imports Vite. Our `ssr.noExternal: true` caused Vite to
resolve its own package and emit assets before tree-shaking removed the unused helper. The
one-file guard caught this; the image would otherwise have copied an incomplete build.

Marking `vite` external in this build fixes it. The unused dev helper is removed and the
finished API has no runtime Vite import. **Suggestion:** document this production-bundling
case, or provide a Node transport entry that avoids resolving the development helper. The
component-metadata embedding example requested above would also help code-only deployments.

### Cost and remaining requests

The final client build emits **23,621 gzip bytes** of JavaScript across its six hashed chunks,
compared with **22,742 bytes** across five chunks on next.6: **+879 bytes**. These are sums of
individually gzipped Vite asset files, excluding the service worker, CSS and fonts; they are
not one-page transfer measurements. Automatic loading is a maintenance improvement for our
single island, with a small size cost.

The useful next.9 additions replaced real application plumbing and exposed a missed bug.
The remaining framework requests are unchanged: coverage-safe template diagnostics,
build-time hashes for inline component CSS, an opt-out for unused managed-head markers,
and Node view/keyboard test helpers. We retain the coverage-plugin exclusion, explicit CSP
component imports and the single-file bundle guard. Explore's API/SSE drivers and
`Static`/`Live` hydration state continue to express application behavior.
