# liberatingscripture.org — Claude Code Instructions

> **Maintain this file.** It is the orientation doc for every future Claude Code
> session, so keep it accurate to how the repo *actually* works — not a changelog.
> When you change the tech stack, structure, pages, deploy setup, design tokens,
> or external integrations, update the relevant section here in the same change.
> Describe organizing principles and the "why," not one-off edits. If a section
> here contradicts the code, the code wins — fix the doc. Prune anything stale.
>
> **Update `README.md` too when appropriate.** It's the human-facing front door
> (lighter and friendlier; this file is the deep reference). When a change affects
> the overview, setup steps, commands, or high-level structure, update `README.md`
> in the same change, and keep it free of drift-prone specifics.

## Project Overview

The **Liberating Scripture Collective** (LSC) website — the organizational home of
the 501(c)(3) nonprofit behind the LIT Bible. The translation product itself lives
at **litbible.net** (a separate repo); this site is the org's front door: who LSC
is, its projects (podcasts, courses/community, spiritual direction), and ways to
support and get in touch. The site is **live** at liberatingscripture.org.

## Tech Stack

- **Framework**: Astro 7 (static site generator, `output` is static).
  Requires **Node 22.12+** (enforced via `engines` in `package.json`; CI uses Node 22)
- **Language**: TypeScript (strict mode)
- **Styling**: Vanilla CSS — a single design system in `src/styles/global.css`,
  shared visually with litbible.net (no utility framework). **`astro.config.mjs`
  pins `vite.build.cssTarget` — don't remove it**; see "Why cssTarget is pinned"
  below.
- **Fonts**: Self-hosted via `@fontsource`, Latin subsets only (Crimson Text,
  Inter, Fraunces)
- **Deploy**: GitHub Actions → GitHub Pages (see Deployment below)

## Commands

```bash
npm install      # Install dependencies
npm run dev      # Dev server at localhost:4321
npm run build    # Fetch the TWB podcast feed, then production build to
                 #   dist/ (the fetch never fails the build; see The Table
                 #   We're Building below)
npm run preview  # Preview the production build
npm run check    # astro check (type/diagnostics) — also runs in CI on every
                 #   push/PR, before the build
npm test         # node --test over test/ (the podcast feed parser) — also
                 #   runs in CI, before the build
npm run fetch:podcast # Refresh the TWB feed snapshots alone (src/data/)
npm run check:links # Verify every internal href/#fragment in dist/ resolves
                 #   (reads dist/ only, no network — run AFTER build; also runs
                 #   in CI right after the build). See scripts/check-links.mjs
npm run build:brand # Regenerate every raster/SVG form of the LSC dove mark —
                 #   favicons, app icons, og-square, and the two lsc-mark PNGs
                 #   (one-shot; not in the build). Run BEFORE build:og.
npm run build:og # Regenerate the OG cards (one-shot; not in the build)
npm run build:images # Regenerate the right-sized WebP variants of the on-page
                 #   podcast art and the TWB hero photo (one-shot; not in
                 #   the build)
```

The contact-form Worker has its own test suite (`cd workers/contact-form &&
npm test`, vitest in real `workerd`); CI runs it as a separate `worker-tests`
job — see Deployment.

## Structure

```
src/
  components/
    SiteHeader.astro    # Sticky header with mobile menu
    SiteFooter.astro    # Dark footer + the Brevo newsletter form (see Privacy)
    AppsLaunchPopover.astro # LIT Bible app announcement modal (see Popover)
    LscMark.astro       # The LSC dove mark, inline (see The Brand Mark)
    apps/               # /apps, a byte-for-byte MIRROR of litbible's (see Apps
                        #   Page; enforced by apps-mirror.yml): AppsPage (the
                        #   page body), the section components (Hero,
                        #   AboutTranslation, ExamplesSlider, ReaderCallouts,
                        #   ChurchYearCarousel, BigScreens, HumaneByDesign,
                        #   JoinBeta), collections.ts + render.ts, AppIcons +
                        #   PlatformIcon (which live here so the imports match
                        #   litbible's), and litbible's own CLAUDE.md for the
                        #   directory. Edit these on litbible, not here.
  content.config.ts     # Spreads `appsCollections` from components/apps/
                        #   collections.ts (the mirrored schemas); no other
                        #   collections exist here
  content/
    apps-sections/, callouts/, examples/, seasons/ # /apps copy as data: one
                        #   JSON per section, markdown for the rest. Mirrored
                        #   from litbible, where its Apps Page Studio edits them
  lib/
    lsc-mark.mjs        # The dove mark's path data + SVG builders — the single
                        #   source of truth, imported by BOTH LscMark.astro and
                        #   scripts/build-brand-assets.mjs (see The Brand Mark)
    podcast-feed.mjs    # Pure, import-free RSS parser for the TWB page (tested
                        #   by test/; see The Table We're Building)
    twb-show.mjs        # TWB's ids (feed, Apple, Spotify) + the
                        #   hand-entered per-episode Spotify links
    twb-episodes.ts     # Thin shell: parses the snapshots once; exports
                        #   `episodes` and `launched` to the three pages
  data/                 # Committed feed snapshots, written by
                        #   scripts/fetch-podcast-feed.mjs: twb-feed.xml +
                        #   twb-apple-episodes.json. Don't hand-edit
  layouts/
    Layout.astro        # Base HTML shell (SEO/OG, fonts, favicons, header/footer,
                        #   and the one announcement popover)
  pages/                # One .astro per route (static):
    index.astro         #   Homepage
    about.astro         #   About LSC
    lit-bible.astro     #   Landing page for the LIT Bible
    apps.astro          #   The LIT Bible iOS/Android apps (see Apps Page)
    support.astro       #   Donate + get involved (Give Lively embed)
    podcasts.astro      #   Hub for both podcasts
    table-were-building.astro # The Table We're Building's own page: feed-
                        #     driven episode list + Apple/Spotify players. URL
                        #     is fixed by the feed's <link> (see below)
    community.astro     #   Community & Courses
    spiritual-direction.astro #  "Spiritual Companionship" page (URL kept as
                        #     /spiritual-direction/; wording is the umbrella term)
    contact.astro       #   Contact form (posts to the contact Worker)
    contact/thanks.astro #  Native-POST success page (Worker 303s here as a
                        #     fallback when fetch fails/unavailable; noindex)
    unsubscribe.astro   #   Self-serve newsletter opt-out (noindex; hides the
                        #     footer newsletter — see The newsletter submits
                        #     itself). Reached from email footers, not nav.
    privacy.astro       #   Privacy policy (covers this site AND the LIT Bible
                        #     apps; app sections mirror litbible — see Privacy)
    404.astro
  styles/
    global.css          # Full design system (see Design System below)
    pages/
      unsubscribe.css   # /unsubscribe's own stylesheet (ported from litbible)
      apps-bridge.css   # LSC-only half of /apps styling. Imported by
                        #   pages/apps.astro BEFORE apps.css — that order is
                        #   load-bearing (see Apps Page).
      apps.css          # Byte-for-byte MIRROR of litbible's apps.css. Never
                        #   hand-edit here; change it on litbible and copy the
                        #   whole file across. Imported ONLY by pages/apps.astro.
public/                 # Served as-is at the site root:
  assets/images/        # Podcast art, hero images, and both app icons
                        #   (lit-app-icon.svg = Android, *-ios.webp = iOS), plus
                        #   lsc-mark.png / lsc-mark-inverse.png from
                        #   `build:brand` — raster forms of the dove mark, for
                        #   JSON-LD and the OG composite only (pages inline the
                        #   mark instead; see The Brand Mark). The full-res
                        #   twb-cover.png (2000² square show art) stays for
                        #   JSON-LD/crawlers and the OG podcasts card; the
                        #   podcasts page loads twb-cover-480.webp from
                        #   `build:images` (O3). Its ink corner merges into
                        #   the dark card and the OG ink field, so both draw a
                        #   hairline ring around the covers — keep it.
                        #   twb-cover-720.webp and twb-hero-{640,1280,1920}.webp
                        #   are build:images output for /table-were-building/
  assets/screenshots/   # App screenshots for /apps, as WebP — mirrored byte-for-
                        #   byte from litbible, checked by check:mirror (see Apps
                        #   Page)
    carousel/           #   Hebrews 1 in each of the five liturgical seasons,
                        #     for ChurchYearCarousel
  assets/og/            # Open Graph share images: og-default.png (site-wide
                        #   fallback) + per-page cards, all from `build:og` (F5).
                        #   og-square.png is unreferenced in-repo but kept
                        #   intentionally (OW4) as a ready square brand asset
                        #   for possible future use — don't delete it in an
                        #   unused-assets sweep; `build:brand` regenerates it.
  CNAME                 # Custom domain for GitHub Pages
  favicon.svg, favicon.ico, favicon-96x96.png, apple-touch-icon.png,
  web-app-manifest-*.png # All from `build:brand` — don't hand-edit
  site.webmanifest, robots.txt
  llms.txt, llms-full.txt   # LLM-readable site description
  .well-known/
    apple-developer-merchantid-domain-association # Apple Pay domain
                        #   verification for the Give Lively donate widget —
                        #   don't delete
    security.txt        # RFC 9116 vulnerability-disclosure pointer (S16)
scripts/
  build-brand-assets.mjs # One-shot generator (sharp) for every raster/SVG form
                        #   of the dove mark: favicons, app icons, og-square,
                        #   and the two lsc-mark PNGs. Run by hand:
                        #   `npm run build:brand`, BEFORE build:og; NOT part of
                        #   the build. Draws from src/lib/lsc-mark.mjs.
  build-og-images.mjs   # One-shot OG-card generator (sharp + opentype.js). Run
                        #   by hand: `npm run build:og`; NOT part of the build.
                        #   Commits PNGs to public/assets/og/
  build-image-variants.mjs # One-shot WebP resizer (sharp) for the on-page
                        #   podcast art and the TWB hero. Run by hand:
                        #   `npm run build:images`; NOT part of the build.
                        #   Commits WebP to public/assets/images/ (see O3)
  image-sources/        # Sources nothing serves at full size (twb-hero.jpg),
                        #   kept out of public/ so they never ship
  fetch-podcast-feed.mjs # First step of `npm run build`: refreshes src/data/
                        #   from the TWB feed + Apple's lookup. Never fails
  check-links.mjs       # Post-build internal link checker (`npm run check:links`,
                        #   dependency-free, reads dist/ only). Ported from
                        #   litbible; runs in CI after the build (O4)
  check-apps-mirror.mjs # Authoritative list of the /apps files mirrored from
                        #   litbible, + the comparison against litbible's main
                        #   (`npm run check:mirror`; --local <path> compares a
                        #   working copy). See Apps Page
  og/                   # Card source assets: committed fonts (+ OFL) and
                        #   lit-logo.png (copied from litbible, not shipped)
workers/
  contact-form/         # Cloudflare Worker backing /contact/submit — NOT part
                        #   of the site build; deployed separately via wrangler
                        #   (see its README)
    test/index.test.js  #   vitest suite (real workerd via
                        #     @cloudflare/vitest-plugin) + vitest.config.js;
                        #     `npm test` here, and CI's worker-tests job (O5)
.github/
  workflows/
    deploy.yml          # Build + deploy to GitHub Pages on push to main and
                        #   daily (schedule, for new TWB episodes); also runs
                        #   tests, check:links and the worker-tests job on PRs
    apps-mirror.yml     # Fails a PR that edits a mirrored /apps file into a
                        #   state that doesn't match litbible's main. Scoped to
                        #   the PR's own changed files, so being behind litbible
                        #   never reddens an unrelated PR (see Apps Page)
  dependabot.yml        # Scheduled version updates, three streams: root npm,
                        #   workers/contact-form npm, and github-actions.
                        #   Minor+patch grouped per stream; majors ungrouped
                        #   (see Deployment)
test/
  podcast-feed.test.mjs # node:test suite for src/lib/podcast-feed.mjs
docs/
  security-headers.md   # Cloudflare header setup the owner applies (FIXLIST OW1)
DISASTER-RECOVERY.md    # Dashboards/secrets/redeploy path (repo root; not shipped)
SECURITY.md, CONTRIBUTING.md, CODE_OF_CONDUCT.md # Community-health files
                        #   (repo root; GitHub surfaces these automatically)
LICENSE                 # Dual: MIT for the code, all-rights-reserved for the
                        #   org's own written copy and brand/creative assets
                        #   (no CC license, unlike litbible's translation
                        #   content — owner decision; see the file for the
                        #   code/content split, which isn't a clean directory
                        #   split since page prose lives inline in .astro files)
.editorconfig, .gitattributes # Editor/line-ending conventions (repo root)
```

> Everything that ships lives in `src/` and `public/`; `scripts/` and the repo
> root hold build-time tooling, config, and docs that don't ship. Favicons,
> `CNAME`, the manifest, and the sitemap all come from `public/` (or are
> generated into `dist/`), not the repo root.

## Deployment

`.github/workflows/deploy.yml` runs on every push to `main`, on pull requests,
via manual dispatch, and **daily on a schedule** (13:37 UTC): the `build` job
`npm ci`s, `npm run check`s, `npm test`s, `npm run build`s (which fetches the
TWB feed first), `npm run check:links` (validates internal links in `dist/`),
uploads `dist/` as a Pages artifact, and then the `deploy` job publishes to
GitHub Pages. A separate `worker-tests` job runs the contact-form Worker's
vitest suite (its own dependency tree, so its own `npm ci` in
`workers/contact-form/`); it gates neither `build` nor `deploy`. The `deploy`
job is skipped on pull requests (`if: github.event_name != 'pull_request'`),
so PRs build, type-check, link-check, and run the Worker tests but never
publish. The schedule exists only so /table-were-building/ picks up new
episodes (and flips from "coming soon" at launch) without a push. It rebuilds
`main` as-is, and `worker-tests` skips it. GitHub disables a schedule after 60
days with no repo activity (merged Dependabot PRs count), so if new episodes
stop appearing, check the Actions tab for that first. The custom domain comes from `public/CNAME` (liberatingscripture.org).
Push to `main` is the site deploy.

Two things in that workflow are load-bearing and easy to "clean up" by mistake:

- **`upload-pages-artifact` must keep `include-hidden-files: true`.** From v4 on,
  that action excludes dotfiles and dot-directories by default, and `dist/`
  contains `.well-known/` — the Apple Pay domain-verification file the Give
  Lively widget depends on, plus `security.txt`. Dropping the input ships a site
  silently missing `/.well-known/`, and **no CI job catches it**: `check:links`
  reads `dist/` *before* the upload, and `deploy` never runs on a PR. The only
  signal is the live site 404ing.
- **Concurrency is workflow-level, with one `pages` queue for `main` and a
  separate group per PR.** The group key is an expression:
  `deploy-pr-<number>` on `pull_request`, `pages` for everything else (push,
  schedule, dispatch). GitHub keeps one running and one pending run per group,
  and a newcomer replaces the pending one. Each half of the key exists because
  the simpler setup broke:
  - **One global group at workflow level** made every PR contend for one slot,
    so PRs opened together cancelled each other's checks before they ran.
    Three of five Dependabot PRs got zero checks that way on 2026-07-28, and
    grouped Dependabot opens PRs in batches by design.
  - **A `pages` group on the `deploy` job only** (the fix for that, until
    2026-11-16) queued deploys in the order their *builds finished*, not merge
    order. Three merges ten seconds apart left the site one commit behind
    `main`: #129's deploy queued first and was replaced ("a higher priority
    waiting request for pages exists") by #128's. Neither `cancel-in-progress`
    value helps there, because both act in arrival order.

  Queueing whole runs on `main` makes arrival order the trigger order, so the
  last merge deploys last. The cost is that a run superseded while pending
  skips its own build and tests, which is fine because the newer run covers a
  superset. **Don't also add a job-level `pages` group**: the run already
  holds it, and GitHub cancels the job as a workflow/job deadlock. To confirm
  the live commit after a burst of merges, compare
  `gh api 'repos/liberatingscripture/liberatingscripture.github.io/deployments?environment=github-pages&per_page=1' --jq '.[0].sha'`
  with `git rev-parse origin/main`.

Dependency updates run on **both** of Dependabot's halves, and the distinction
between them is the thing to keep straight:

- **Security updates** come from GitHub's native toggles (Settings → Code
  security), enabled 2026-07-28 (FIXLIST OW8). Verified live on 2026-07-28:
  alerts on, `automated-security-fixes` reports
  `{"enabled":true,"paused":false}`, and the repo stands at **0 open / 13 fixed**
  advisories.

  Two separate mechanisms decide how these arrive, and conflating them is the
  easy mistake: **`dependabot.yml`'s `groups:` do NOT batch security PRs** —
  those default to `applies-to: version-updates`. What batches them is the
  distinct **"Grouped security updates"** toggle on the same settings page,
  turned on 2026-07-28: one PR per package manager + directory instead of one
  per advisory. That toggle is the actual fix for the day-one pile of eight
  PRs, three of which were all "bump astro". To drive security grouping from
  the yml instead, a group would need an explicit `applies-to: security-updates`
  — none does today, so the toggle governs unopposed.
- **Scheduled version updates** come from `.github/dependabot.yml`, added
  2026-07-28. Three streams: root npm and `workers/contact-form` npm (weekly),
  and github-actions (monthly). All three run at **10:25 UTC** (Mondays for
  npm, the 1st of the month for actions) so they land alongside litbible's
  (owner's choice, 2026-11-16). The time comes from this file's
  `schedule.time`. litbible sets no `time:`, so its slot is one GitHub
  assigned that repo, observed in its job history and steady in UTC across
  the DST change. If it drifts, compare the two repos'
  `gh run list --workflow "Dependabot Updates"` and follow litbible.

  **A release has to be 3 days old before a version update proposes it.** That
  cooldown is GitHub's default. `dependabot.yml` doesn't set it, and it doesn't
  apply to security updates. So a new version that `npm outdated` lists with no
  PR is usually waiting, not starved: look for "Filtered out N versions due to
  cooldown" in the run's log before suspecting the config. All three
  `@fontsource` 6.x majors, published 2026-12-25, sat out the 12-28 run that way.

The config **reverses** the earlier decision recorded in FIXLIST S15/OW8 to
follow litbible's precedent of toggles-only and no committed yml. That
precedent was adopted to avoid weekly PR overhead — but the day-one behavior
disproved the premise it rested on. UI defaults are not low-volume: they open
one PR per dependency and watch only the repo root, which is what produced a
scattered pile of four single-package PRs, all stale within the hour when the
Astro 7 upgrade swept the same versions in. Grouping minor+patch into one PR
per stream is strictly *fewer* PRs than the default, not more.

Two things the config buys that the toggles could not:

- **`workers/contact-form/` is now watched at all.** It has its own
  `package.json` and lockfile that the root `npm ci` never touches, so
  root-only UI defaults saw none of it — wrangler, vitest, and
  `@cloudflare/vitest-plugin` included.

  **But watched is not the same as current: Dependabot cannot follow a
  package rename.** `@cloudflare/vitest-pool-workers` froze at 0.22.0 on
  2026-08-18 and continued as **`@cloudflare/vitest-plugin`** 1.0.0 on
  2026-08-20 (workers-sdk #15074). The old name was never marked deprecated on
  npm, so Dependabot saw "0.22.0 is latest" and proposed nothing for six weeks,
  while the new name shipped 28 releases. Those releases included the fix for
  every open advisory in this tree. The migration landed 2026-09-29 (the
  package name in `package.json` plus one import in `vitest.config.js`; API
  unchanged). The general lesson: when an upstream package goes quiet while
  its siblings keep releasing, check its repo for a rename. Below, PR numbers
  from before 2026-09-29 concern the package under its old name,
  "pool-workers".
- **Majors are deliberately ungrouped** in every stream, so each arrives in its
  own PR. Anything outside a group's `update-types` falls out on its own. The
  Astro 6 → 7 bump is the standing argument for this: it silently rewrote every
  CSS breakpoint into range syntax and needed `vite.build.cssTarget` pinned (see
  "Why `cssTarget` is pinned"). That is not something to discover inside a
  bundle of patch bumps.
- **0.x dependencies are `exclude-patterns`'d out of both npm groups, because
  the ungrouped-majors rule above does not otherwise reach them.** Under npm
  caret rules a 0.x minor *is* breaking — `^0.19.0` means `>=0.19.0 <0.20.0`,
  so 0.19 → 0.20 rewrites the range — but Dependabot's semver classifier grades
  it `minor`, it matches `update-types`, and it rides into the group. Today that
  means `@astrojs/check` + `sharp` (root); **keep the list in step with the 0.x
  entries in each `package.json`.** The worker stream still excludes
  `@cloudflare/vitest-plugin`, but no longer for this reason — it is 1.x now.
  It stays out because every release of it, patches included, pins a new
  miniflare exactly, the same one the matching wrangler pins, i.e. swaps the
  test runtime and, through that wrangler, the deploy CLI.
  The proof was PR #41 on 2026-08-03: pool-workers 0.19.0 →
  0.20.1 arrived as a grouped "minor" carrying release notes headed *"Breaking
  change"*, an **alpha** miniflare 5, and a transitive zod 3 → 4 — in the one
  package that boots the workerd runtime the Worker tests run inside. It was
  closed rather than merged, because checking its lockfile showed it left
  `undici` on the vulnerable 7.28.0 anyway, so it bought no security fix for
  that risk. The exclusion has kept doing its job three times since, each time
  surfacing a pool-workers bump as its own reviewable PR rather than burying it
  in the group: 0.20.3 on 2026-08-10 (#46, held), 0.21.3 on 2026-08-17
  (#52, **merged** — see "The worker tree's miniflare" below), and 0.22.0
  on 2026-08-24 (#57, **merged**). All three carried patched `undici`, which is
  what made them a different call from #41's. Note what the exclusion bought:
  the decision to boot the test suite on an alpha runtime got made deliberately,
  in its own PR, rather than riding in unread under a "minor" label. It was
  re-made with every vitest-plugin bump until miniflare 5 went stable (#141,
  2026-12-14), and every bump still swaps the runtime.

Three details in that file were settled on 2026-07-28/29 after watching its first
real runs, and each is a trap worth not re-entering:

- **`commit-message.prefix` is bare `chore`, never `chore(deps)`.**
  `include: scope` makes Dependabot append the scope itself (`(deps)` /
  `(deps-dev)`), so writing it into the prefix too emits
  `chore(deps)(deps): bump …`. Set one or the other. The actions stream does the
  opposite — prefix `chore(actions)` with **no** `include: scope`.
- **`open-pull-requests-limit` must exceed the number of things in the stream.**
  The actions stream sat at 3 against four actions in `deploy.yml`; with majors
  ungrouped, checkout/deploy-pages/upload-pages-artifact took every slot and
  `setup-node` got no PR at all. A starved stream fails silently — nothing
  reports the suppressed update. The npm limits were raised (root 5 → 8 against
  9 deps, worker 3 → 5 against 4) when the 0.x `exclude-patterns` landed: every
  exclusion moves a package out of the shared group PR and into one of its own,
  so anything that raises the exclusion count has to re-check these. The worker
  went to 6 when it gained a second group (`worker-runtime`, see "`wrangler`
  and vitest-plugin pin the same miniflare"): two group PRs plus a possible major for
  each of its 4 deps.
- **A failing TypeScript 7 PR is expected, and there is deliberately NO `ignore`
  entry for it.** `@astrojs/check` (0.9.12, its latest as of 2026-12-28) peers on
  `typescript@"^5.0.0 || ^6.0.0"`, so TS 7 fails `npm ci` with ERESOLVE — that
  was PR #32, closed 2026-07-28. An `ignore` was briefly added and then removed
  the same day, because suppressing the PR suppresses the only thing that would
  ever tell you the block had lifted: **the PR turning green IS the
  notification.** Hidden, it degrades to a code comment nobody re-reads. An
  `ignore` also applies to **security updates**, so it would mute a real
  typescript advisory whose only remedy is 7.x.

  Do not "fix" the red by re-adding one. Leave the PR open or close it —
  closing suppresses that specific version, and a new one arrives only when a
  new stable 7.x ships. #147 (7.1.2) was closed that way on 2026-12-21, so no
  TS 7 PR is open until the next stable 7.x. The cost of closing: if
  `@astrojs/check` widens its range in the meantime, nothing announces it, so
  each Dependabot audit runs the check below. To check whether it is finally mergeable:
  `npm view @astrojs/check peerDependencies`. When that range admits `^7`, merge
  it. **litbible.net's repo made the same call independently — keep the two in
  agreement.**
- **A failing vitest 5 PR was the same shape for the same reason, and the
  no-`ignore` call paid off.** Through 1.3.x, `@cloudflare/vitest-plugin`
  peered on `vitest: "^4.1.0"`, as its predecessor pool-workers did, so vitest 5
  died in `npm ci` with ERESOLVE and reddened the `worker-tests` job. That was
  PR #77 (5.0.1, closed 2026-09-21), #87 (5.0.2, closed 2026-09-29), and #100
  (5.0.3). Each new stable 5.x re-proposed it, which was the notification doing
  its job, not noise to suppress. **vitest-plugin 1.4.0 (2026-10-08) widened
  the peer to `^4.1.0 || ^5.0.0`.** The 2026-10-12 audit spotted it with
  `npm view @cloudflare/vitest-plugin peerDependencies`, landed 1.4.0 on its
  own (still on vitest 4), then `@dependabot rebase`d #100 so the vitest major
  is reviewed in its own PR. **The event to watch for was a vitest-plugin
  release, not a vitest one**: the block lifts in lockstep with the exact pin
  described below, which is also why a vitest major and a vitest-plugin major
  cannot be reviewed independently of each other. The same reasoning applies
  to the next vitest major.

With grouped security updates on, Dependabot now does most of that batching
itself. The manual technique still matters when the real remedy is a major
upgrade the grouped PR can't reach on its own: resolve the batch in one branch
rather than merging PRs individually, since several advisories usually share a
root (three of the first eight were all "bump astro") and a single
`npm audit fix` plus one deliberate major closed all eight, where merging each
PR would have meant eight lockfile conflicts. Close any superseded Dependabot
PRs afterward — `@dependabot close` as a comment is unreliable, so verify with
`gh pr list --author "app/dependabot" --state open` and fall back to
`gh pr close <n> --delete-branch`. That fallback is also the one to reach for in
a worktree, where `--delete-branch` skips the *local* branch but still deletes
the remote one correctly.

**Closing a superseded *ungrouped* PR suppresses that version everywhere,
including files the manual change didn't touch.** Dependabot treats a closed
single-dependency PR as "don't propose this version again". PR #28 (checkout
4 → 7) was closed when the action majors landed by hand on 2026-07-28, so when
`apps-mirror.yml` arrived on 08-02 pinned to `checkout@v6`, Dependabot never
proposed v7 for it. The pin sat stale until the 2026-10-05 audit bumped it by
hand. After landing a major by hand, grep the *whole* tree for the old version
(`grep -rn '<pkg>@' .github/`) rather than trusting Dependabot to catch
stragglers. Closing a *grouped* PR suppresses nothing, so this applies only to
ungrouped ones, i.e. majors.

**The 2026-10-05 audit is a second data point for "run `npm audit` too".**
The alerts API reported 0 open, and no security PR came, while root
`npm audit` found `devalue` (high, six advisories), `http-cache-semantics`
(high) and `fast-uri` (moderate). All were in-range transitive bumps, fixed by
`npm update devalue http-cache-semantics fast-uri --package-lock-only`.

**The 2026-10-12 audit is a third.** At the start, the alerts API reported 0
open, while `npm audit` found **2 high in the root tree and 5 high in the
worker**. The API caught up during the audit itself. Alerts #45–#47 appeared,
and a root-only `source-map-js` security PR (#104) followed. Both came days
after the advisories were published, and only after the hand fix was already
on a branch. Two advisories caused all seven: `sharp` < 0.35.5
(librsvg, GHSA-wq5f-xc86-pv6w) and `source-map-js` < 1.2.2 (GHSA-68fv-2mgg-jv7q).
Root `sharp` arrived as an ordinary version-update PR (#101). The worker's copy
came in through the plugin's pinned miniflare, so it needed vitest-plugin 1.4.0.
`source-map-js` had no PR in either tree, and
`npm update source-map-js --package-lock-only` fixed both.

**The 2026-12-14 audit is a fourth, and the first with nothing to take.** The
alerts API reported 0 open, while root `npm audit` found 4 moderate, all one
chain: `css-what` ← `css-select` ← `svgo` ← `astro`, from three advisories
published four days earlier. The fix (`css-what` 8.1.0) lies outside the range
`svgo`'s latest release declares, so it is tracked as FIXLIST S18 rather than
forced with an `overrides` pin.

**The 2026-12-21 audit is a fifth.** The alerts API listed only that root
`css-what` chain (#67–#69, which it had caught up on since 12-14), while
`npm audit` in the worker found a moderate `semver` advisory
(GHSA-rfgr-cjwv-66j6, a ReDoS published 2026-12-15) that no alert and no PR
mentioned. The worker's 7.8.5 came in through miniflare → `sharp`, whose
`^7.8.5` range already admitted 7.8.6, so `npm update semver
--package-lock-only` fixed it in three lockfile lines. The root tree already
had 7.8.6. That week's runtime PR (#146) carried the same 7.8.5, and was
merged with the worker audit at 1 rather than 0: the bar below asks that a
runtime bump introduce nothing, not that it fix what `main` already had.

**The 2026-12-28 audit is a sixth.** `domutils`, another package in the S18
chain (`css-select` ← `svgo` ← `astro`), picked up six advisories on 2026-12-22,
two of them high. Root `npm audit` listed all six, while the alerts API listed
only two until just after that day's merges, then all six (#71–#76). Like
`css-what`, it has no in-range fix, and Dependabot's security job logs "No
update possible" for both. Six audits in a row now: treat `npm audit` as the
primary signal and the alerts page as a lagging secondary.

### `wrangler` and vitest-plugin pin the same miniflare

**Since vitest-plugin 1.9.0 (2026-11-20), the plugin no longer depends on
`wrangler` at all.** What ties the pair together now is `miniflare`: each
release of *either* package pins it at an **exact** 5.x version, and they
release minutes apart pinning the same one (wrangler 4.176.2 and plugin 1.13.2
both pin `5.20261217.1`; checked across every pair from wrangler 4.166.0 /
plugin 1.9.0 through those, including the move from beta to stable at
wrangler 4.172.0 / plugin 1.11.0). A wrangler release can also ship alone:
4.177.0 has no plugin twin, but it kept 4.176.2's pin, so it still matches
plugin 1.13.2. `workerd` follows from miniflare. The worker's own `package.json`
asks for both by caret range, so a matched pair
dedupes onto **one flat miniflare**. That is the healthy state, and it is what
makes `npm run deploy`/`check` and `npm test` run on one runtime. Note the
consequence: since wrangler 4.165 the **deploy CLI itself** carries that pinned
miniflare (used for local simulation, not for what `deploy` uploads), so a
runtime bump moves the deploy CLI as well as the test harness.

**A mismatched pair splits the tree**, now one level down. npm installs a
second, nested miniflare (and workerd) under whichever package's pin lost:

```
node_modules/miniflare                                  -> one pin
node_modules/wrangler/node_modules/miniflare            -> the other
  (or node_modules/@cloudflare/vitest-plugin/node_modules/miniflare)
```

Not a correctness bug, but a divergence with no upside, and it blows up the
lockfile diff.

**Before 1.9.0 the plugin pinned `wrangler` itself**, so the split was a nested
`vitest-plugin/node_modules/wrangler`. **That split PR was declined six times**
(#50, #55, #64, #71, #76, #85, August through September 2026): each time the
general worker group raised the `wrangler` range while the plugin sat in a PR
of its own, or, for six weeks, sat frozen at 0.22.0 under its dead name (see
the rename note above). Some of them (#71, #76) were motivated by a real audit
finding, and none could have fixed it, because the nested copies stay on the
plugin's pinned versions regardless.

**The structural fix, since 2026-09-29: `wrangler` and the plugin share one
Dependabot group** (`worker-runtime` in `dependabot.yml`). It survived the
change of glue unchanged: a PR that bumps both lands them on the same miniflare
and stays flat. If a split appears anyway:

- **Grep the PR's lockfile rather than judging by diff size:**
  `gh pr diff <n> | grep -E '^\+.*node_modules/[^"]+/node_modules/(miniflare|wrangler)"'`.
  A hit means split. After `npm ci`, confirm locally that
  `ls node_modules/*/node_modules/miniflare node_modules/@cloudflare/*/node_modules/miniflare`
  finds nothing.
- **The likely cause is a pair that straddles the 3-day cooldown.** The two
  publish minutes apart, so if they went out around 10:25 UTC on the Friday
  before a Monday run, one can be old enough to propose while the other isn't.
  This hasn't been seen yet, and a later run or `@dependabot recreate` should
  resolve it. Releases from Monday morning itself are *not* the risk, though
  this file used to say so: on 2026-12-07 plugin 1.10.4 and wrangler 4.171.1
  came out minutes before the run, the cooldown skipped both, and #135 got the
  previous matched pair. If a split persists across runs, the
  lockstep has broken: compare
  `npm view @cloudflare/vitest-plugin dependencies.miniflare` with
  `npm view wrangler dependencies.miniflare`.
- **Closing a grouped PR suppresses nothing** (Dependabot says so itself), and
  **do not reach for an `ignore`** (see the standing argument above).
- **If a declined group PR carried something genuinely useful, take it by
  hand:** `npm update <pkg> --package-lock-only` in `workers/contact-form/`,
  then edit that one range in `package.json` to match, or Dependabot will
  re-propose it next week. That is how `vitest` 4.1.11 landed on 2026-08-31
  after #64 was closed. Afterward, check that no nested
  `node_modules/*/node_modules/miniflare` (or `wrangler`) key appears in the
  lockfile. Expect a lockfile diff larger than the bump implies, since `vitest`
  drags `vite` and `rolldown` platform binaries with it.

### The worker tree's miniflare — every bump is a runtime swap

**Since #141 (2026-12-14) the worker tree runs a stable miniflare 5**
(as of #152 on 2026-12-28, `5.20261217.1`, via vitest-plugin 1.13.2 and
wrangler 4.177.0). miniflare's
first stable 5.x, `5.20261207.0`, shipped on 2026-12-08. For the four months
before that, from #52 on 2026-08-17, the tree deliberately ran a prerelease:
alpha through vitest-plugin 1.4.0, beta from 1.4.4. It was taken to clear
advisories no other route could reach, and most of this section is what that
period taught.

Stable does not change the working rule. The pin is still **exact**, both
packages still release almost daily, and each release moves the workerd the
tests boot inside and the miniflare inside the deploy CLI. **Treat every
vitest-plugin/wrangler bump as a runtime swap and verify it as below**, not
as a version-number change. `npm audit` in `workers/contact-form/` reports
**0 vulnerabilities** (2026-12-28).

**How the advisories in this tree got fixed is worth remembering**, because
for weeks at a time none of the available tools pointed at the fix:

- **Dependabot offered no fix, and its silence was not an all-clear.** Alert
  #30 (`sharp`, libheif) and a batch of `undici` alerts (#37–#40, #43, #44)
  stayed open through September 2026. Dependabot's security job logged "No
  update possible" for both packages, because the vulnerable copies came only
  through the harness's exact `miniflare` pin.
- **The routes that *were* offered made things worse.** Raising the top-level
  `wrangler` range split the tree and left the nested, vulnerable copies in
  place (#71, #76, #85). `npm audit fix --force` offered to downgrade the
  harness to 0.8.30.
- **The real fix was a rename nothing reported** (see "`workers/contact-form/`
  is now watched at all" above). The harness had frozen under its old name,
  while the new name had already shipped the patched miniflare. vitest-plugin
  1.3.3 closed all seven on 2026-09-29. The **root** tree's copy of the same
  `undici` batch (8.10.0, via astro → unifont) was fixed the same day by PR
  #88.
- **Read the PR's own lockfile, not its title**, on any bump justified by an
  advisory. #41 (2026-08-03) was refused because its lockfile left `undici`
  on the vulnerable 7.28.0: it took the prerelease risk and bought nothing.
  #52 was merged because its lockfile resolved `undici` to 7.29.0.
- **Read miniflare's version list, never its `latest` tag.** `latest` has
  pointed at a 5.x alpha (August 2026), back at stable 4.x (November) and at
  stable 5.x (December), so it has misreported the 5.x line in both
  directions. `npm view miniflare versions --json` is the source of truth.

**What to verify before merging a runtime bump.** Green CI is not sufficient,
since the risk is a runtime swap rather than a code change. In a scratch
worktree at the PR's exact head, in `workers/contact-form/`:

- `npm ci`, then confirm the tree is flat (no nested
  `node_modules/*/node_modules/miniflare`) and `npm audit` reports 0, or
  nothing `main`'s tree doesn't already report;
- `npm test` → **28/28 passing in real workerd**;
- `npm run check` (a `wrangler deploy --dry-run` into `.wrangler-check/`) →
  clean, with all three bindings (`CONTACT_EMAIL`, `RATE_LIMITER`,
  `FROM_EMAIL`) intact;
- compare that dry-run bundle against `main`'s, because the bump also moves
  the **deploy** CLI. Expect `index.js` byte-identical; only the timestamp in
  `.wrangler-check/README.md` differs.

The bundle came out byte-identical at the vitest-plugin migration
(2026-09-29), at 1.4.0 (2026-10-12), at 1.10.3 (#135), at 1.11.3 (#141,
the move onto stable miniflare 5), at 1.13.0 (#146) and at 1.13.2 (#152).

**The 1.10.3 bump (2026-12-07, #135) is the case this bar exists for.** It
cleared a high `ws` advisory (GHSA-37g9-w4hg-h9qr) that the alerts page never
showed, but it reddened `worker-tests` with 7 failures. The cause was not a
Worker bug. miniflare `5.20261201` changed how an outbound `EmailMessage`
exposes its MIME: the old namespaced string `"EmailMessage::raw"` became the
public `.raw`, a `ReadableStream` (the documented type). Only the test helper
`rawOf` read that private property. It now awaits either shape, which is why
it is async. The Worker itself uses only the public constructor, and the
deployed bundle came out byte-identical to `main`'s. **When a runtime bump
fails tests, first check whether the tests read workerd internals** before
suspecting the Worker.

**Why a verified runtime swap is safe to merge.** The blast radius is
dev-only in *both* directions: miniflare and everything it pulls in
(`undici`, `sharp`, `ws`) reach only the local simulator and test harness.
The deployed Worker runs on Cloudflare's runtime and bundles none of it, and
the site build never touches this tree. So the advisories here were never a
shipped-code risk, and neither was the prerelease. A regression fails loudly
in the `worker-tests` job; it cannot quietly ship anything bad. That
asymmetry (loud failure, no production exposure) is what made the prerelease
worth taking in August, and what made the earlier refusals defensible too.
Neither call was wrong on its facts.

**Rolling the harness back is not a free fix.** An older release reopens
whatever its miniflare carried: the `ws` advisory below vitest-plugin 1.10.3,
the librsvg `sharp` one below 1.4.0, September's seven below 1.3.3. That is
the trade, not a regression to fix sideways.

Three things about auditing this tree stay true regardless, and each is a way
to make it worse:

- **An `overrides` pin is still the wrong tool.** Forcing a patched `undici`
  (or `sharp`) would override a vendor's *exact* pin, and a stale override is
  the classic way to silently hold a package back long after the advisory is
  moot.
- **`npm audit fix --force` follows whatever the current tree suggests, which
  has flip-flopped.** It once proposed *downgrading* the harness (then
  pool-workers) to 0.8.71
  (years of test-harness regression); later it proposed upgrading. Read its
  current output rather than trusting any description of it, including this one.
- **Plain `npm audit fix` — no `--force` — overreaches in this tree.** It bumps
  top-level `wrangler` out of step with the lockfile and leaves a *duplicated
  nested* miniflare (before plugin 1.9.0, a nested wrangler) — the same split
  described in "`wrangler` and vitest-plugin pin the same miniflare" above, reached by a
  different route. Any change that raises the top-level `wrangler` range does
  this, whoever proposes it. For a transitive fix here, scope it
  (`npm update <package> --package-lock-only`) and read the diff.

**`npm audit` and GitHub's alerts page disagree in both directions — run both.**
On 2026-08-03 the alerts API reported 0 open while `npm audit` reported the
undici findings. On 2026-08-10 it reported all five but was simultaneously
silent on two **high** advisories `npm audit` did find (`js-yaml` in the root
tree, `nanoid` in both). On 2026-08-17 the two finally agreed, before and after
the fix. On 2026-09-29 the API also *lagged*: the worker's `undici` alerts
appeared hours after `npm audit` reported them, while the root tree's alerts
for the same advisories were already up. Neither tool is a superset of the other, and a token lacking
`security_events` would make the API look falsely clean on top of that. Run
`npm audit` in **both** trees, and do not treat a green alerts page as proof of
anything.

One nuance: the domain's DNS is on **Cloudflare with the proxy enabled**, so
Cloudflare sits in front of GitHub Pages. That's what lets the contact-form
Worker (`workers/contact-form/`) own the `/contact/submit` path at the edge —
it deploys separately via `wrangler` (owner-run, see its README), not with the
site. Security response headers (HSTS, CSP, etc.) are also Cloudflare edge
config, not in the repo — the setup checklist is `docs/security-headers.md`.

**Merging a Worker change does not deploy it, and nothing reports the gap.**
CI tests the Worker on every push but never deploys it, so the live Worker
trails `main` until someone runs `npm run deploy`. That is how a user-facing
copy fix from 2026-07-19 (FIXLIST S9, the native-POST error page) stayed off
Cloudflare until 2026-12-14. Before saying a Worker change has shipped, check
for drift. These steps are read-only and need `wrangler login`; run them in
`workers/contact-form/`:

- `npx wrangler deployments list`: find the newest entry whose Source is not
  `Secret Change`. A secret change makes a new version with the old code.
  Don't match on a particular label for code deploys, because wrangler has
  used both `Upload` and `Unknown (deployment)`.
- Compare that date with the last change to what the Worker ships:
  `git log -1 --format='%h %ad' -- src wrangler.toml`, plus any change to
  `mimetext`, its one runtime dependency, in `package-lock.json`.
- If the source is newer, read
  `git diff <commit at that deploy> HEAD -- src wrangler.toml`. Deploy if
  anything beyond comments changed.

A dev-dependency bump alone (wrangler, vitest-plugin, vitest) needs no deploy
when its dry-run bundle is byte-identical to `main`'s (see "What to verify
before merging a runtime bump"). After a deploy, check three things.
`npx wrangler deployments status` should show the new version at 100%.
`npx wrangler secret list` should still name `TURNSTILE_SECRET`,
`DEST_EMAIL` and `DISPLAY_TO`. A plain GET to `/contact/submit` on both
hostnames should return **405**, which only the Worker sends (GitHub Pages
would 404). A real submission is the only end-to-end proof, and it sends a
real email, so leave that to the owner.

For the full picture of what lives only in third-party dashboards — every
account, secret (by name), and the from-zero redeploy path — see
`DISASTER-RECOVERY.md` in the repo root. Keep it current when a dashboard,
secret, or integration changes.

## Design System

A single source of truth in `src/styles/global.css`. **Do not change existing
token values** — they're shared with litbible.net for visual consistency. New
*semantic* tokens that flip with the theme are fine to add (litbible's own
precedent is add-tokens, not change-tokens); several below were added that way.

Colors:
- `--cream: #E1DFD9` — page background
- `--green: #209D50` — brand primary
- `--green-deep: #0F6B33` — deep green (shared with litbible): the green that
  light text passes on. Green hero surfaces use it so cream text reaches
  WCAG AA (5.0:1); plain `--green` never carries cream/white text (2.6:1 /
  3.5:1). Theme-invariant — never redefined in the dark-mode blocks.
- `--ink: #1D231C` — text / dark CTA background
- `--white: #FFFFFF` — raised surface
- `--black: #000000` — strong text

Text/semantic tokens that flip with the theme (light → dark):
- `--green-text: #0F6B33` → `#3abf6a` — **green as a TEXT color on light
  surfaces.** Plain `--green` fails WCAG AA as body text (2.6:1 cream / 3.5:1
  white); `--green-text` clears it (4.97:1 cream, 6.62:1 white; 5.5:1 on the
  dark raised surface). `--link` points at it. **Rule: `--green` never colors
  text on a light surface — use `--green-text`.** Plain `--green` is still
  right for green-on-ink pairings (skip link, button hover labels, the ink
  footer) and for fills/borders/large hero display.
- `--on-green-fill: #ffffff` → `#1d231c` — foreground paired with a
  `--green-text` fill (e.g. the theme-toggle hover).
- `--text-muted: #5c5b57` → `#b3b1ab` — secondary/label gray. Replaced the
  hardcoded `#5c5b57` that was dark-on-dark before. Dark value is `#b3b1ab`
  (not a darker gray) specifically so it clears 4.5:1 even on the lightened
  `--badge-bg` surface (4.75:1 there, ~6:1 on plain dark surfaces).
- `--badge-bg: rgba(29,35,28,0.07)` → `rgba(255,255,255,0.08)` — the faint
  pill background behind `.project-card__badge` / `.coming-soon-badge`, which
  vanished on dark before.
- `--focus-ring: var(--green-text)` (both themes) — **the keyboard focus
  ring.** A focus indicator needs 3:1 against the surface it sits on; plain
  `--green` is only 2.63:1 on cream and 3.5:1 on white. Via `--green-text` it
  measures 4.97:1 cream / 6.62:1 white, and dark `#3abf6a` 7.1:1 on the page /
  5.48:1 raised. **Rule: never write `outline: … var(--green)` for focus —
  use `var(--focus-ring)`.** The global `:focus-visible` rule, the contact
  fields, the unsubscribe submit and the footer newsletter submit all do.
  Fixed-color surfaces pin their own value — see "Fixed surfaces pin the focus
  ring" below. The theme tray's segment focus uses `--text` on purpose and is
  not routed through it.
- `--notice-success-fg: #085229` → `#7ed6a0` — success text on the faint 10%
  green tint (`.form-status--success`, `.topic-hint` on `/contact`). The old
  `#166b39` measured 4.49:1 over the tint on cream; this is 6.38:1 (dark
  8.54:1). Same `#085229` the newsletter's success panel already used.

### Fixed surfaces pin the focus ring

Same logic as the dove mark's "Fixed-darkness surfaces pin their own pair"
(see The Brand Mark): the outline is drawn *outside* the element, on its
parent's surface, so a surface that never flips with the theme must pin a ring
that contrasts with *it*. Put the pin in the same rule that sets the
background:

| Surface | Pin | Ratio |
|---|---|---|
| Ink (`--ink`) | `--focus-ring: var(--green)` | 4.58:1 |
| Green-deep (`--green-deep`) | `--focus-ring: var(--cream)` | 4.97:1 (plain `--green` is 1.89:1) |

Pinned today — ink: `.site-footer`, `.support-strip` (index), `.support-hero`,
`.community-hero`, and `.twb-hero` (a photo under an ink scrim) +
`.twb-listen` on /table-were-building/; green-deep: `.hero` (index), `.about-hero`, `.lit-hero`,
`.podcasts-hero`, `.notfound` (404). **A new ink or green-deep band must add
the pin**, or the default deep-green ring vanishes on it in light mode. `/apps`
needs no pin of its own — see Apps Page.

Fonts: Crimson Text (headings) · Inter (body) · Fraunces (display / pull quotes)

### Text columns use `--ch`, never the `ch` unit

**Never write `max-width: 64ch` in this repo.** Write
`max-width: calc(64 * var(--ch))`. It still reads as "64 characters," and the
built CSS is checked for stragglers by eye, not by CI — so this is a rule you
have to keep yourself.

`ch` resolves against **whichever font is currently painting**. Our
`@fontsource` faces load with `font-display: swap`, so a column was one width
under the fallback and another once the webfont landed — resizing and, being
margin-auto, re-centring the whole block mid-load. Measured on `/privacy`:
621px → 726.75px, x −52.9px, **0.0198 CLS from the swap alone**, now
**0.0082** (the residue is vertical text reflow, which no width token can fix).
The tokens are constants, so a column is settled from the first frame.

`ch` is per-element, so **one token can't be right for every face.** Four
values, all measured, all theme-invariant (never redefine them in the dark
blocks):

| Token | Value | Face |
|---|---|---|
| `--ch` | `0.63086em` | Inter 400 — body text and every plain container |
| `--ch-display` | `0.6485em` | Fraunces 400 |
| `--ch-strong` | `0.65967em` | Inter 600 |
| `--ch-serif` | `0.50391em` | Crimson Text 400 |

**Call sites always read plain `var(--ch)`.** What varies is where `--ch` is
*re-pointed*: because custom properties inherit, pinning `--ch: var(--ch-…)` in
the same rule that declares the face makes the override travel with the font,
exactly as the real `ch` unit did. Four rules do it — `.lede` and `.eyebrow`
(global.css, so every page inherits them), `.podcast-card__tagline`, and
`.lit-example__greek`. **If you set a non-Inter face on something a `ch`-sized
rule can match, pin `--ch` in the same rule.** The failure is silent and easy
to miss: a single `p` selector routinely covers three faces at once —
`.podcast-card p` matches Inter 400, Inter 600 and Fraunces — and forgetting
the pin just quietly changes that one element's measure. `.lit-example__greek`
was found exactly that way, 158.84px off, only because verification walked
*every* matched element rather than the first.

**Verify by measuring, not by looking.** The invariant is that every column
keeps exactly the width its old `Nch` gave it. At runtime, compare each
element's computed `max-width` against `N ×` its own real `ch` (measure with a
`width: 1000ch` probe — and set `letter-spacing: normal` on it, or tracked text
like `.eyebrow` reads ~27% wide and you'll "fix" a bug that isn't there).

**`/apps` is excluded, deliberately.** Its 8 `ch` values live in mirrored files
(see Apps Page); converting them here would break the mirror. litbible hasn't
converted its own copies either. `--ch` is defined site-wide, so it's *visible*
on `/apps` — nothing there consumes it.

Ported from litbible.net, which fixed the same defect (0.25 CLS on its
scripture pages). Its default matches ours because both set body text in Inter;
its per-mode `--ch` overrides are for a `data-font` accessibility switcher this
site doesn't have. Keep `--ch` in step if the body face ever changes.

### Buttons must use the CTA tokens, never raw `--ink`

`--ink` is theme-invariant, and the dark page background (`#1a1e1a`) sits
almost exactly on top of it. Anything painted directly onto `var(--ink)` —
a fill, a border, or text — **disappears in dark mode**. That's what made the
site's buttons invisible there: `.btn` and `.btn--outline` hardcoded
`--ink`/`--green`, and the header CTA did the same with `!important`.

Four semantic tokens carry the flip; consume these rather than the raw colors:

| Token | Light | Dark |
|-------|-------|------|
| `--cta-bg` / `--cta-text` | `--ink` / `--green` | `#d4d2cc` / `#1a1e1a` |
| `--btn-outline-fg` | `--ink` | `--text` |
| `--btn-outline-fg-hover` | `--green` | `--page-bg` |

Because the flip lives in tokens rather than in `@media` blocks that re-declare
properties, per-page overrides keep working on specificity alone — the footer,
the index and support heroes, and 404 all set their own button colors for the
colored surfaces they sit on, and those still win. Add new button variants the
same way.

Two known-soft spots, both pre-existing and left as-is pending an owner
decision: the footer's solid "Support the Work" CTA is an ink pill on the ink
footer in **light** mode (edge 1:1 — reads as green text, no visible shape;
in dark mode `--cta-bg` flips and the edge is 10.61:1), and hero `.btn--green`
on a `--green-deep` hero has 1.89:1 edge contrast. Text contrast passes in both
cases; only the button outline is faint. The proposed fix for the footer is
`btn--green` (4.58:1 edge), with the caveat that its ink hover curtain would
re-erase the shape on hover — tracked in FIXLIST.md (OW11).

### Theme: system default, with an explicit toggle

The site follows the OS `prefers-color-scheme` by default, and users can
override it. Two cooperating pieces (ported from litbible):

- **Pre-paint script** in `Layout.astro`'s `<head>` reads `localStorage`
  key **`lsc-theme`** and, only for `light`/`dark`, stamps `data-theme` +
  `style.colorScheme` on `<html>` before first paint. Absence of the key (or
  value `system`) = follow the OS; no attribute is set and CSS falls through to
  `prefers-color-scheme`. This is why every dark rule in the CSS comes in two
  forms: `@media (prefers-color-scheme: dark) :root:not([data-theme="light"])`
  **and** `:root[data-theme="dark"]` — the first lets a forced-light user opt
  out on a dark OS, the second forces dark on any OS.
- **The control** is a mini tray (`#themeTray`, a `role="dialog"` with a
  System/Light/Dark segmented radio group, `name="lsc-theme"`) in
  `SiteHeader.astro`. Two openers share `.site-header__theme-toggle`: a desktop
  one as the last `<li>` in `.site-nav__list` and a mobile one in
  `.site-header__actions` — each is shown/hidden purely by its container's
  existing 900px responsive rules, so there's no extra breakpoint to maintain.
  The tray's script re-parents it to `<body>` (to escape the sticky header's
  stacking context) and writes/clears `lsc-theme` exactly as the pre-paint
  script reads it. If the popover's or any component's storage changes, update
  `/privacy`'s "Cookies and browser storage" paragraph too. It names
  `lsc_apps_launch_v1`, `lsc_pv`, and this `lsc-theme` key.

### Why `cssTarget` is pinned in `astro.config.mjs`

Astro 7 bundles Vite 8, which minifies CSS with **Lightning CSS**. Left at its
default, Lightning CSS assumes a modern baseline and rewrites every width
breakpoint into Media Queries Level 4 **range syntax** — `@media (max-width:
640px)` becomes `@media (width<=640px)`. Browsers older than Safari 16.4 /
Chrome 104 / Firefox 102 don't parse that, so they ignore the rule *entirely*:
all 24 of the site's breakpoints would silently drop and a phone on an older
iOS would render the desktop layout. Astro 6's minifier never did this, so the
regression arrives purely from the upgrade, invisible unless you diff the
built CSS or test on an old browser.

`vite.build.cssTarget` pins an older baseline, which keeps the legacy
`(max-width: …)` form. Verified by building both ways and counting: 24
range-syntax queries unpinned, 0 pinned.

One visible side effect, and it's benign: at that target Lightning CSS also
expands `system-ui` into an explicit fallback chain
(`BlinkMacSystemFont, "Segoe UI", Roboto, …`). `system-ui` stays first, so
modern browsers resolve identically and old ones get a better fallback than
bare `sans-serif`. It is the *only* computed-style difference between the
Astro 6 and Astro 7 builds — confirmed by diffing `getComputedStyle` for
every element across 13 pages × light/dark × 390px/1280px, which is otherwise
byte-identical once CSS transitions are disabled (sample mid-animation and the
popover close button and `/apps` carousel control produce third-decimal noise
that is not a real difference).

### Critical inline CSS (anti-FOUC)

`Layout.astro` emits a small inline `<style>` (the `criticalCSS` const) in
`<head>` **before** the external stylesheets: html/body reset, body
background+color for light and both dark selector forms, and the 68px header /
`50svh` main min-heights. It stops the light-flash for dark-mode users and the
margin/CLS jump before `global.css` loads. It intentionally mirrors the
dual-selector dark pattern so the pre-paint `data-theme` wins on first paint.
`/apps` sets its own body background (apps.css), so it shows the critical
bg for a beat before repainting — both values are near-identical darks/creams,
so it's imperceptible and page-local.

## The Brand Mark

The LSC mark is a monochrome dove. It is drawn **once**, in
`src/lib/lsc-mark.mjs` (path data + SVG builders), and everything else derives
from that module — `components/LscMark.astro` inlines it for the page, and
`scripts/build-brand-assets.mjs` rasterizes it for every favicon, app icon and
OG source. There is no hand-made logo file anywhere in the tree; if the art
changes, edit the module and re-run `npm run build:brand && npm run build:og`.

**The treatment is an inverted coin.** The dove sits on a filled disc whose
color *opposes the surface*, and the dove opposes the disc. Two tokens carry it,
flipped in `:root` and both dark blocks of `global.css`:

| Token | Light | Dark |
|---|---|---|
| `--lsc-mark-disc` | `#1D231C` | `#E4E2DC` |
| `--lsc-mark-bird` | `#FAFAF8` | `#1D231C` |

**Fixed-darkness surfaces pin their own pair**, because "opposes the surface" is
wrong for a surface that never flips. Two do it today, and any new one must:

- `.site-footer` — the ink band is dark in *both* themes → cream disc, ink dove.
- `.hero` on `index.astro` — `--green-deep` is theme-invariant → ink disc, cream
  dove. (Ink on green-deep is ~2.7:1 at the rim — soft, but exactly the edge
  contrast the old gold tile had there, and the dove inside is high contrast.)

Get this wrong and the mark vanishes into its own background in one theme only,
which is easy to miss if you only look at the theme you're developing in.

**The focus ring pins alongside it.** Every fixed ink or green-deep surface
also sets `--focus-ring` (ink → `--green`, green-deep → `--cream`) in the same
rule. That is a wider set than the two surfaces carrying the mark, so see
"Fixed surfaces pin the focus ring" under Design System for the full list.

**Inline SVG, never `<img src>`.** An externally-referenced SVG is its own
document and can't read the page's custom properties, so an `<img>` can't
follow the theme at all. That is the whole reason the component exists.

**Coin vs. tile.** `markSvg()` takes a `shape`. The favicon SVG, the OG
composite and every on-page use are `"coin"` (disc, transparent outside).
`apple-touch-icon` and the `web-app-manifest-*` icons are `"tile"` (full-bleed
square) because `site.webmanifest` declares them `purpose: maskable` — the
platform applies its own crop, and a circle on transparency gets clipped into a
lens. `favicon.ico` is the tile too; a coin's rim turns to mush at 16px.

**Two things depend on the disc-opposes-surface rule outside the CSS:**

- `build-og-images.mjs` paints an ink field, so its cards composite
  `lsc-mark-inverse.png` (cream disc, ink dove). The plain coin would be an ink
  disc on an ink field.
- `public/favicon.svg` carries its own `prefers-color-scheme` block, so the
  favicon follows the *browser's* scheme. Generated, not hand-written.

**Mirrored in litbible.net**, which renders the LSC mark on
`/liberating-scripture-collective`, `/support`, and the home page's fourth
question card. That repo gets a copy of `lsc-mark.mjs` + `LscMark.astro` and its
own `--lsc-mark-*` tokens (dark disc `#F0F0F0`, matching its `--text`); it
generates nothing, since only this repo owns the favicons and OG cards. Its
`.questions-block` is a fixed `--green` band and pins its pair the same way the
hero here does. Keep the two component copies in step.

## External Integrations

These are configured in-page; update the IDs/keys here if they ever change:

- **Contact form Worker** — the form posts to `/contact/submit`, a Cloudflare
  Worker in `workers/contact-form/` (Turnstile verified server-side, per-IP
  rate limit, delivery via Email Routing from `contact@liberatingscripture.org`).
  Native POSTs (the form's fallback when `fetch` is unavailable or fails) land
  on `/contact/thanks/` — Turnstile still requires JS to render, so this isn't
  a true no-JS path. Replaced Formspree (`xdkqvlkj`, retired).
- **Cloudflare Turnstile** — bot protection on the contact form. Sitekey
  `0x4AAAAAACJ446flkL7Rwf8i` in `src/pages/contact.astro`; the matching
  secret key lives in the Worker's `TURNSTILE_SECRET` secret. The footer
  newsletter renders a **second**, separate Turnstile widget of our own,
  dedicated to this domain (`0x4AAAAAAD6VVgt-e5g_YNul`) — which is why
  `/contact/` carries two. Two consequences, both already handled: the
  footer's loader skips injecting `turnstile/v0/api.js` when the page already
  has it, and `contact.astro` resets its widget by container
  (`turnstile.reset("#contact-turnstile")`) rather than with a bare `reset()`,
  which is ambiguous with two widgets.
- **Brevo** — two forms, both posting to **LSC's own list**, in the same Brevo
  account as litbible.net but a dedicated list (not litbible's
  translation-update list): the footer newsletter (`SiteFooter.astro`) and the
  opt-out on `/unsubscribe` (`pages/unsubscribe.astro`). They are separate
  Brevo forms with **separate `action` tokens**, and litbible's tokens are not
  interchangeable with these — a litbible token would act on litbible's list.
  **We do not load Brevo's `main.js`** for either — see "The newsletter submits
  itself" below. Turnstile is lazy-loaded on first hover/focus of the subscribe
  form (the unsubscribe form has no captcha — Brevo's unsubscription form
  carries none); both POSTs are our own `fetch`.
  **The enforced CSP's `form-action` must list `sibforms.com`** or the POST is
  silently blocked; see `docs/security-headers.md`.
- **Give Lively** — donations (live; slug `liberating-scripture-collective`).
  Widget embedded in `src/pages/support.astro`.
- **The Table We're Building** — hosted on Spotify for Creators (formerly
  Anchor), feed `https://anchor.fm/s/1073d93a4/podcast/rss`; Apple Podcasts ID
  `6817089730`; Spotify show `2HRCvjrMHmJyIPjhAxAWUT`. All of these live in
  `src/lib/twb-show.mjs` and nowhere else.
- **Apple Podcasts** — Found in Translation podcast ID `1586737797`.
- **Spotify** — Found in Translation podcast ID `6S2wWaM5oqknwncPfOEyZ6`.
- **YouTube** — `@foundintranslationpodcast`.
- **App Store** — LIT Bible app ID `6772577879`.
- **Google Play** — LIT Bible package `com.litbible.app`.

The store URLs appear in three places, mirroring litbible.net's own apps.astro
exactly: `apps.astro`'s `IOS_URL`/`ANDROID_URL` consts (used only by its
JSON-LD) and hardcoded literally inside `components/apps/Hero.astro` and
`components/apps/JoinBeta.astro` (the actual store buttons). Update all three
if a store URL ever changes. The apps themselves are built and shipped from
the litbible side; this site only links to them.

## Apps Page & Announcement Popover

`/apps` tells the LIT Bible app's story on this site, and
`AppsLaunchPopover.astro` announces it. **litbible is upstream**: `/apps` is a
byte-for-byte mirror of litbible.net/apps and should render identically except
for LSC's own header/footer. Change these files **on litbible**, then copy them
here — never the other way round.

- **The mirror is enforced, not just documented.** `scripts/check-apps-mirror.mjs`
  holds the authoritative file list and compares each one against litbible's
  `main`; `npm run check:mirror` runs it locally, and
  `.github/workflows/apps-mirror.yml` runs it on any PR touching those paths.
  The CI check is scoped to the PR's **own changed files**, so this repo simply
  being behind litbible never reddens an unrelated PR — what it catches is a
  mirrored file edited *here*. The reverse signal comes from litbible:
  its `apps-mirror-notify.yml` opens (or comments on) an issue here, labelled
  `apps-mirror`, whenever it publishes a change worth carrying across. To fix
  drift, copy litbible's file wholesale (the check prints the exact `curl`
  commands); don't hand-patch.
  **No open issue is not proof of sync.** From 2026-09-23 to 09-30 that
  notifier silently skipped every multi-commit push, so 8 mirrored files and
  five privacy changes drifted with every run green and no issue here (fixed
  in litbible's notifier, which now diffs each push's whole range and fails
  loudly otherwise). `npm run check:mirror` reads litbible's `main` directly,
  so it is the check to trust. Run it before saying the two are in step.
- **The page is data.** Since 2026-10, litbible's templates hold no copy: each
  section's words, links, pictures, `background`, `order` and `hidden` live in
  `src/content/apps-sections/<id>.json`, and `AppsPage.astro` draws them. Our
  `content.config.ts` spreads the mirrored `appsCollections`, and our
  `apps.astro` renders `<AppsPage />` inside LSC's Layout. A new section file
  or `collections.ts` field arrives as one more mirror issue; add any new
  file to `MIRRORED` in `check-apps-mirror.mjs` (and its folder to
  `apps-mirror.yml`'s paths) when it does.
- **Two things are deliberately NOT mirrored.** `src/pages/apps.astro` — two
  sites can't share a canonical URL, so its Layout props and JSON-LD head stay
  LSC's own. The section list is *not* part of the fork: both sites render the
  mirrored `<AppsPage />`, so a reorder or new section never touches this repo's
  `apps.astro`. And
  `src/styles/pages/apps-bridge.css` — LSC-only, and the reason `apps.css` can
  be a pure mirror.
- **The screenshots are mirrored too, compared as raw bytes.** They used to be
  a third exception (this repo shipped full-resolution originals); it now
  ships litbible's ~2x-display-size copies, so every file under
  `public/assets/screenshots/` is byte-identical to litbible's and listed in
  `MIRRORED`. The script compares anything matching its `BINARY` pattern
  byte for byte, because its text path folds CRLF, which would mangle an
  image. They were unchecked until #120. Before that, litbible's #403 re-cut
  `iphone-john-1.webp` and changed its size in `hero.json`, and #119 carried
  the JSON across but not the image. **CI alone still wouldn't catch that
  case**: it checks only a PR's own changed files, so a PR that copies just
  the JSON never looks at the image. Run the full `npm run check:mirror`
  before calling a mirror PR done. A new screenshot on litbible needs adding
  to `MIRRORED`. litbible also carries three screenshots nothing on either
  site references (`android-matthew-5`, `iphone-glossary`,
  `iphone-matthew-5`); leave them out. The full-resolution originals are archived in litbible's
  `_source-images/screenshots/`, not here. Filenames are lowercase-kebab with no
  spaces on both sides precisely so the components can carry identical `src`
  strings.
  litbible's `ExampleSideBySide.astro` is absent here on purpose — it's unused
  dead code even in litbible's own repo, so mirroring it would add a file with
  no rendering effect.
- **`AppIcons.astro` and `PlatformIcon.astro` live under `components/apps/`**,
  not at the top level, so `Hero.astro` and `JoinBeta.astro` can use the same
  relative import string litbible uses. Their two consumers outside `/apps`
  (`AppsLaunchPopover.astro`, `pages/lit-bible.astro`) reach into that folder.
  Both files are mirrored — don't edit them here.
- **`apps-bridge.css` carries everything LSC-specific, and is imported BEFORE
  `apps.css`. That order matters.** litbible's `apps.css` intentionally
  inherits several tokens (`--serif`, `--text`, `--text-strong`,
  `--surface-raised`, `--green`, `--green-text`) from litbible's *own*
  `global.css` rather than redefining them. LSC's `global.css` either doesn't
  define those tokens at all or defines different values for the same names,
  so the bridge redeclares litbible's actual values, scoped inside `.apps`
  only — **this never changes an LSC global token** (see Design System: "do
  not change token values"); every page outside `/apps` is unaffected. The
  bridge also resets the handful of properties LSC's site-wide `.btn` class
  would otherwise leak into these promo buttons (litbible has no global
  `.btn` to cancel), and reproduces one line from litbible's global
  `.container` (`padding-bottom: 80px`) that genuinely is part of
  litbible.net's rendering. The bridge's `.btn` reset **must stay physically
  before** litbible's `.btn-primary`/`.btn-secondary` rules, which is why
  `apps.astro` imports `apps-bridge.css` first: both selectors are the same
  specificity (two classes), so the later rule wins ties on shared properties.
  Bridge-first lets litbible's own rules (later, in `apps.css`) win back what
  they actually set — background, border, hover colors — while the bridge's
  resets only stick where litbible is silent (LSC's uppercase text, its
  swipe-fill `::before`, the `position`/`overflow`/`isolation` trick behind
  it, `nowrap`). Getting this backwards is a real, easy-to-miss bug: it
  silently produced a transparent primary button and a borderless secondary
  button here, caught only by diffing computed styles against the live
  litbible.net page in both themes — a visual glance didn't catch it. If you
  touch the bridge, re-verify computed styles (`getComputedStyle`, not just
  eyeballing) against litbible.net before trusting a change.
- **Both sites define `--focus-ring` the same way** (`var(--green-text)`,
  litbible since its #210), so `/apps` needs no bridge token for it: the
  inherited LSC value resolves to exactly what litbible.net renders. If either
  site ever changes the token's value, the bridge is where to hold `/apps` to
  litbible's — as it briefly did before litbible adopted the token.
- **The body background is set by `apps-bridge.css`, not a Layout prop.**
  litbible's `apps.astro` passes `Layout bg="white"`, which litbible's
  `global.css` resolves to `body { background: var(--surface-raised) }`
  (`#FAFAF8` light / `#1d1d1f` dark). LSC's `Layout.astro` has no such prop, so
  the bridge (imported *only* by `apps.astro`) sets a literal `body` background
  instead — page-scoped by construction, since Astro only ships a page's
  imported CSS to that page. Don't import either stylesheet elsewhere, or this leaks
  site-wide.
- **The season colors live in `apps.css` now**, ported verbatim with the rest
  of the file — they're litbible's own liturgical palette
  (`--season-advent`, etc.), not LSC design tokens. Keep the two in agreement
  if litbible's palette changes. Auto-advance is gated four ways: it doesn't
  start at all under `prefers-reduced-motion`, and otherwise runs only while
  the card is unhovered, intersecting the viewport (`IntersectionObserver`,
  100px margin; absent the API it behaves as always), and the tab is visible.
  Each tick crossfades two full-height screenshots and transitions a
  `color-mix()` background across the card, so an ungated cycle repaints every
  3.8s for the life of the page — on the phones this page is pitching an app
  to. Keep the gating if you touch the component.
- **The popover is the site's single announcement slot.** `Layout.astro`
  renders exactly one. It shows once per visitor (cookie `lsc_apps_launch_v1`,
  365 days, matching litbible's since its #424; `/privacy` states the
  lifetime, so change both together) and only from the **2nd pageview of a session**, never on a session
  entrance — a modal on a search-landing page is what Google's
  intrusive-interstitial penalty targets. It's also suppressed on `/apps` (its
  own CTA destination), `/lit-bible` (which carries the announcement in-page),
  `/privacy`, and `/contact/thanks`.

### The two app icons

The platforms ship **different art**, and both are shown wherever the app is
announced (popover, the `/lit-bible` band, the `/apps` closing CTA, and the OG
card) — `AppIcons.astro` renders the pair at a given `size`:

- **iOS** — `lit-app-icon-ios.webp`, the full leather-book artwork. Pulled from
  the App Store listing's artwork CDN (via the public iTunes lookup for id
  `6772577879`) at 1024px and re-encoded to 512px WebP. It carries its own
  background, so it only needs the corner radius. If the store icon is ever
  redesigned, re-pull it from the same place.
- **Android** — `lit-app-icon.svg`, the bare gradient mark on transparency. Its
  lime end washes out on light surfaces, so it wears an ink tile (`#1b2318`)
  that's fixed rather than tokenised, so it can't invert in dark mode.

Two traps, both already handled inside `AppIcons.astro` — reproduce them if you
ever render an icon outside it:

- **Padding must be fixed, not a percentage.** Percentage padding resolves
  against the *containing block*, not the icon, so `padding: 9%` inside the
  full-width `/lit-bible` band became 88px and collapsed the mark to nothing.
- **The Android tile needs lifting on the OG card.** `#1b2318` is all but
  identical to the card's `INK` field, so the tile vanishes and the mark looks
  like it floats next to a properly-tiled iOS icon. `build-og-images.mjs` uses
  `#2A3227` there for that reason only.

## The newsletter submits itself — don't reintroduce Brevo's `main.js`

The footer newsletter in `SiteFooter.astro` **and the opt-out form on
`/unsubscribe`** post with their **own `fetch`**, not with
`https://sibforms.com/forms/end-form/build/main.js`. This is deliberate and was
arrived at by debugging a silent failure, so don't "restore" the script.

**Why.** Brevo's `main.js` binds to the structural markup its generated snippet
ships with: `.sib-form`, `#sib-form-container`, `#sib-container`,
`.form__entry.entry_block` / `.entry__field` wrappers, `.sib-form-block__button`
on the button, and `id="EMAIL"` on the input. Restyling the form into this
site's design system drops all of it. The script then loads **without any
error**, never attaches a submit handler, and pressing Subscribe does
*nothing* — no request, no message, no console output. It was verified live in
2026-07-21 on both this site and litbible.net (which carries the same ported
markup and fails identically) by instrumenting the page and confirming zero XHR
or fetch on submit.

**And the replacement is proven, not just assumed.** Both directions were
live-tested end-to-end on the deployed site 2026-07-21: a real subscribe
through the footer form (Turnstile render → token → POST → contact appears in
the LSC Brevo list) and a real unsubscribe through `/unsubscribe` (contact
removed). So the `fetch` approach is confirmed working server-side as well as
client-side — there is no open question that reintroducing `main.js` would
answer.

**What replaced it.** The submit handler validates the email, reads the
Turnstile token from the hidden `cf-turnstile-response` input the widget
injects, and POSTs `EMAIL` + `email_address_check` (honeypot, empty) + `locale`
+ `cf-turnstile-response` as form-urlencoded. The sibforms endpoint supports
CORS and returns a readable status, so success/failure drive the two status
panels. On failure the widget is reset — Turnstile tokens are single-use.

Consequences worth knowing:

- **The button no longer ships `disabled`.** It used to be disabled until
  `main.js` loaded and re-enabled it, which meant a JS failure left a dead
  button. Now it's live immediately for JS visitors.
- **With JS off, the form is hidden rather than left to fall through to a
  native POST.** A token-less POST to sibforms returns HTTP 200
  `{"success":true}` to the client but is silently dropped server-side —
  verified live (no contact appears in the Brevo list, no confirmation
  email sends). Turnstile can't render without JS, and every fallback
  (Brevo's hosted page, `/contact`) gates on Turnstile too, so no fallback
  can make no-JS subscription actually work. A `<noscript>` block in
  `SiteFooter.astro` hides `.footer-newsletter__form` and shows one honest
  line, "Subscribing requires JavaScript," instead of a route that can't
  work. Inert when JS is on. Ported from litbible's equivalent fix.
- **The fixed Brevo ids no longer matter functionally.** `sib-form`,
  `sib-captcha`, `error-message`, `success-message` are kept for continuity
  with litbible, but nothing external depends on them now.
- **Keep the honeypot and `locale` hidden fields** — Brevo still expects both
  in the POST body.

### `/unsubscribe` and the `hideFooterNewsletter` prop

Brevo's markup pins a handful of ids (`sib-form`, `error-message`,
`success-message`), and both LSC forms inherit them — so the two **collide on
any page carrying both**. `Layout.astro` therefore takes
`hideFooterNewsletter`, which it forwards to `SiteFooter.astro` as
`hideNewsletter`; that guard omits **both** the newsletter markup and its
inline submit script (leave the script guarded — unguarded, it binds
`#sib-form` and would hijack the unsubscribe form's submit). `/unsubscribe`
is the only page that sets it. Same mechanism as litbible's.

Two deliberate divergences from litbible's `unsubscribe.css`, both because
LSC's page background flips with the theme and litbible's flat values don't
survive it — don't "restore" them to match litbible:

- The submit's **hover** uses `--cta-bg`/`--cta-text`, not raw `--ink`/`--green`
  (see "Buttons must use the CTA tokens": an ink pill on the `#1a1e1a` dark page
  is invisible). Resolves identically to litbible in light mode.
- `.unsub-form__field-error` reads a page-scoped `--unsub-error-fg` token,
  flipped in the same three blocks `global.css` uses. litbible's flat `#661d1d`
  measures ~1.3:1 on the dark page; the token gives 8.96:1 light / 8.31:1 dark.
  The status *panels* keep litbible's flat colors — those pin a background too,
  so they're legible either way.

Live-tested end-to-end 2026-07-21: a real submit removes the contact from the
LSC list (see "And the replacement is proven" above).

The page is `noindex` and excluded from the sitemap (`astro.config.mjs`), and
`AppsLaunchPopover` suppresses itself there — nobody should be pitched an app
mid-opt-out. It's linked from `/privacy`, and otherwise reached from email
footers; it is deliberately not in the nav.

## The Table We're Building (`/table-were-building/`)

The show's own page is driven by its RSS feed, on the pattern litbible.net uses
for Found in Translation. It departs from litbible only where this show differs.

- **The URL is not ours to change.** The feed's channel `<link>` (set in
  Spotify for Creators) is `https://liberatingscripture.org/table-were-building/`.
  Moving the page means changing the feed too.
- **Build-time snapshots, never a live fetch.** `scripts/fetch-podcast-feed.mjs`
  runs first in `npm run build` and writes two committed snapshots to
  `src/data/`: the RSS feed, and Apple's episode list from the public iTunes
  lookup. On any failure it warns and keeps the last snapshot, so a host outage
  can't fail a deploy. Commit whatever it changes along with your work. The
  Apple list is *merged* across runs and never pruned, because Apple's lookup
  is occasionally partial and an episode URL never changes once issued.
- **Apple links are automatic; Spotify's are not.** Apple reports each
  episode's RSS guid, so `parseFeed` joins on it, and the Apple player shows
  the newest episode Apple has listed. Nothing public maps a feed episode to
  its `open.spotify.com` URL, so per-episode Spotify links are hand-entered
  in `EPISODE_LINKS` in `src/lib/twb-show.mjs`. An episode without one just
  shows Apple. The Spotify *player* is show-level, so it never needs one.
- **The Apple player is an episode embed, not the show embed.** Apple's show
  embed now renders only the trailer, litbible's hard-won lesson (see
  `toAppleEmbedUrl`). The show embed is only the fallback for before Apple
  has listed anything.
- **Trailers are kept**, unlike litbible's parser, which drops them. A new
  show's trailer is its first and, for a while, only episode.
- **"Coming soon" is derived, not written.** `launched` in
  `src/lib/twb-episodes.ts` turns true once the feed carries anything but a
  trailer. Until then the page, the /podcasts/ card and the homepage card say
  "coming soon" and point at the trailer. The first real episode flips all
  three on the next build (at the latest, the daily scheduled one) with no
  edits. Don't hard-code launch copy anywhere; read `launched`.
- **Feed text is never rendered as HTML.** Show notes reach the page only as
  plain text (`htmlToParagraphs`/`summarize`). The feed is a third-party
  document, and `set:html` would trust it with the page.
- **Episode `#id`s are assigned oldest-first**, so a later episode reusing a
  title gets the `-2` and existing deep links don't move.
- **No YouTube, by design.** Unlike Found in Translation, the show has no
  YouTube channel and won't (owner, 2026-09-30), so the page carries no video
  player or link, and the parser knows only Apple and Spotify.
- **The players are third-party embeds**, disclosed in `/privacy` and listed
  in `frame-src` in `docs/security-headers.md`. Keep both in step with the
  page.
- **Design.** The hero is a full-bleed photo (`twb-hero-*.webp`, from
  `scripts/image-sources/`) under an ink scrim, with the cover overlapping
  its lower edge: litbible's FIT layout in this site's tokens. The players sit
  on an **ink** band, not green-deep. The owner found deep green fought the
  cover's blueprint blue and the photo's warm wood, and ink is the cover's own
  corner color.

## Privacy Policy (`/privacy`)

The policy covers **this site and the LIT Bible apps**, and is deliberately
kept in step with `litbible.net/privacy`. Like `/apps`, treat it as mirrored
content: **when either site's policy changes, change both.**

- **The app sections are shared text.** *Your reading data*, *Content updates*,
  *The home screen widget*, *Sharing*, and *Third-party software* are the same
  copy on both sites, byte for byte: take litbible's section HTML verbatim
  rather than retyping it (that is how its curly-quote sweep came across).
  *Children* is shared in substance but names each site's own forms (LSC's
  contact form; litbible's contact and app-support forms), so it differs on
  purpose. litbible.net/privacy is the **policy of
  record** — it's the URL the App Store and Play listings point at — and the
  Scope section says so, so the two can't silently contradict each other.
- **A link in shared text to a section only litbible has** (today
  `#privacy-accounts`, from the reading-data paragraph and the "App" line)
  becomes an absolute link to that section on `litbible.net/privacy/`,
  opening in a new tab. That is the one change shared text takes on the way
  across: a bare fragment would point at nothing here, and `check:links`
  fails on it. Accounts and sync are litbible's to describe; this page only
  points there.
- **Cloudflare's record of requests is disclosed under "Hosting and
  infrastructure,"** and the opening of "What we collect" points at it.
  litbible's owner confirmed on 2026-12-17 that the zone's Security Analytics
  shows each sampled request's IP, country, network, browser and path for
  about 30 days, on the Free plan (litbible's legal research 20). The owner
  confirmed the same on this domain's Security Analytics on 2026-12-21.
  Don't restore the old "we don't have access to those logs": it was true of
  our own code and short of what the dashboard shows.
- **The site sections are not shared, and shouldn't be.** Each site describes
  its own data flows: LSC *embeds* the Give Lively widget on `/support/` (a
  first-party flow needing a real disclosure), where litbible only links out.
  LSC has one contact form; litbible has contact + app-support. Don't flatten
  these toward litbible's wording.
- **Storage must match the code.** The "Cookies and browser storage"
  paragraph names `lsc_apps_launch_v1` and the `lsc_pv` session counter
  (`AppsLaunchPopover.astro`), and the `lsc-theme` local-storage key the theme
  switch writes (`SiteHeader.astro`; System removes it). If any of those
  changes, or a component starts storing anything new, update that paragraph
  in the same change — a privacy policy that
  under-reports storage is worse than one that says nothing.
- **Third-party embeds must match the code too.** "What we don't do" names
  each one (Give Lively on /support/, the Apple and Spotify players on
  /table-were-building/). Adding or removing an embed means changing that
  paragraph, plus `frame-src` in `docs/security-headers.md`.
- Bump the effective date **and** the JSON-LD `dateModified` together.

## AI & Crawler Policy (`public/robots.txt`)

The site's stance is **allow AI search & citation, disallow AI training** — we
want the LIT discoverable and citable by AI systems, but not used as training
data. AI vendors expose separate user-agents for these two purposes, so
`robots.txt` treats them separately rather than blanket-allowing a vendor:

- **Allowed (search/citation):** `OAI-SearchBot`, `ChatGPT-User`,
  `Claude-SearchBot`, `Claude-User`, `PerplexityBot`, plus regular `Googlebot`
  via the `User-agent: *` group.
- **Disallowed (training):** `GPTBot`, `ClaudeBot`, `anthropic-ai`, `CCBot`.
- **Disallowed (low-value):** `Bytespider`, `PetalBot`.
- **`Google-Extended` is allowed on purpose.** It governs Google's Gemini AI use,
  and Google does *not* separate citation from training in it — it's one toggle.
  We keep it allowed to preserve AI citation, accepting that it also permits some
  Gemini training. Don't "fix" this to `Disallow` without that tradeoff in mind.

This is mirrored by a `Content-Signal: search=yes, ai-input=yes, ai-train=no`
directive (contentsignals.org) in the same file. **Keep the per-bot rules and the
Content-Signal line in agreement** — if one changes, change the other. Note these
are all advisory; they bind only crawlers that choose to honor robots.txt.

Why not the rest of the "agent readiness" checklist (Link headers, DNS-AID,
markdown content negotiation, API catalog, OAuth/MCP discovery, WebMCP)? This is
a **static site with no APIs or auth** — those items would advertise endpoints
that don't exist. (Cloudflare does proxy the domain — that's how the contact
Worker runs — so edge headers are *possible*; there's just nothing API-shaped
to advertise. litbible.net is the repo with a real public API.) `llms.txt` / `llms-full.txt`
are the right agent-discovery surface for a content site like this.

## Open Items

Tracked work lives in **`FIXLIST.md`** (repo root) — a living checklist from
the 2026-07-18 comprehensive audit, organized by which model should execute
each item (Sonnet / Opus / Fable / Owner), in the same format as litbible's.
Work from it, mark items done there, and add new audit findings to it rather
than to this section.

## Key Relationships

- **litbible.net** — the LIT Bible product site (separate repo, Astro, same
  design system). This site's `lit-bible.astro` links there; litbible.net's
  `/liberating-scripture-collective` page links back here.
- This repo is the **organizational** site; litbible.net is the **product**.
