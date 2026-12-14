# Learning log

Why the code is the way it is, one entry per milestone.

## M0.1 — Scaffold (2026-09-21)

### What we built
A Next.js 15 app (TypeScript, Tailwind v4, ESLint, App Router, `src/`, pnpm) that deploys to Vercel on every push, with a CI job that lints and typechecks every pull request. The Claude Design export (`design/`) is in the repo as the visual spec.

### Key files
- `.github/workflows/ci.yml`: the CI job
- `package.json`: the `typecheck` script and the `packageManager` pin
- `pnpm-lock.yaml`: now also records which pnpm to use
- `pnpm-workspace.yaml`: `allowBuilds` for `unrs-resolver`
- `design/README.md`: entry point to the visual spec

### How it works
There are two independent robots watching the GitHub repo:

1. **GitHub Actions (CI)** answers "is this code healthy?" On every PR and every push to `main`, a fresh Ubuntu machine checks out the code, installs pnpm (the version from `packageManager`) and Node 24, runs `pnpm install --frozen-lockfile`, then `pnpm lint` and `pnpm typecheck`. If any step exits non-zero, the check goes red on the PR.
2. **Vercel's GitHub integration** answers "what does it look like?" The Vercel project `minced/portfolio` is linked to `knp4830/portfolio`. Every push builds a deployment: pushes to `main` go to production, other branches get a preview URL that's posted on the PR.

They don't know about each other. A PR can deploy fine on Vercel and still fail lint in CI, which is why both exist.

### Why this way, and what we rejected
- **`--frozen-lockfile` in CI.** A plain `pnpm install` would quietly update the lockfile if `package.json` and the lockfile disagreed, so CI would test something different from what's committed. Frozen mode fails instead, which is what you want from a check.
- **`typecheck` as its own step, not just `next build`.** `next build` also typechecks, but it's slower and mixes type errors with build errors. `tsc --noEmit` checks types only and writes nothing to disk.
- **Pinning pnpm with `packageManager`.** Without it, CI would pick whatever pnpm version the action defaults to. Pnpm majors change lockfile behavior, so matching local (12.5.1) avoids "works on my machine."
- **Lint + typecheck only; no build or tests yet.** That's the milestone's DoD, and Vercel already runs the build on every push. Tests arrive with the curl math in M2.1.
- **Rejected: deploying with the Vercel CLI.** It would be one more global install, and git-linked deploys give a preview per PR with no extra tooling.

### Gotchas
- **pnpm blocks install scripts by default.** `unrs-resolver` (pulled in by `eslint-config-next`) needs its postinstall, so it's allow-listed in `pnpm-workspace.yaml`. Without that the install aborts.
- **pnpm 12 stores the `packageManager` pin in the lockfile.** Adding the field without re-running `pnpm install` made `--frozen-lockfile` fail in a clean clone. Always re-run install after touching `package.json`.
- **Local success isn't CI success.** Locally, `.next/` and `next-env.d.ts` already exist; CI starts with neither (both are gitignored). Testing in a fresh `git clone` of the branch reproduces what CI sees.
- **Preview URLs are behind a login.** Vercel's default Deployment Protection sends anyone not logged in to your Vercel team to a login page (`302`). (Correction, Sep 22: production is behind it too. `portfolio-minced.vercel.app` also redirects to the login, so the site isn't public until protection is changed or a custom domain is added.)
- **The Vercel connector said the project creation failed, but it had worked.** The project 404'd right afterwards but was linked; the first PR built it. Check the PR's status checks before retrying, or you could end up with a duplicate project.

## M0.2 — Tokens and type (2026-09-21)

### What we built
Every color, font, type role, and grid value from the design now lives in `src/app/globals.css`, in day and night. The five faces (plus Patrick Hand as a fallback) load through `next/font`. A test page at `/tokens` renders all of it in both themes side by side, and `pnpm test` (now in CI) fails if any text pairing drops below WCAG AA.

### Key files
- `src/app/globals.css`: the tokens, the Tailwind mapping, and the type-role utilities
- `src/app/fonts.ts`: the `next/font` setup; `layout.tsx` puts the font variables on `<html>`
- `src/lib/tokens/contrast.ts`: reads the tokens out of the CSS and computes contrast
- `src/lib/tokens/contrast.test.ts`: the checks, run with `pnpm test`
- `src/app/tokens/page.tsx`: the token test page (`noindex`, not linked from the site)

### How it works
**Three layers of variables.**
1. Raw tokens (`--paper`, `--ink`, …) are plain CSS custom properties. They're defined once for day on `:root, [data-theme="day"]` and once for night on `[data-theme="night"]`. Custom properties inherit, so any element with `data-theme` re-themes everything inside it. That's how `/tokens` shows both themes on one page.
2. The system preference: inside `@media (prefers-color-scheme: dark)`, `:root:not([data-theme="day"])` gets the night values. The `:not()` is what lets the toggle (M1.4) override: pinning `data-theme="day"` beats a dark OS setting.
3. Tailwind names: `@theme inline` maps `--color-paper: var(--paper)` etc., so `bg-paper` or `text-ink` exist as utilities. `inline` makes the utility contain `var(--paper)` itself rather than a copy of the value, so it re-resolves per element and follows the theme.

**Tailwind's defaults are removed.** `--color-*: initial` and `--font-*: initial` clear the built-in palette and font stacks. `bg-blue-500` or `font-sans` now generate nothing, which enforces "no colors outside `globals.css`."

**Type roles are one class each.** `@utility type-display` (and heading, body, detail, card, semi, label, caps, pen) sets face, weight, size, leading, and Fraunces' `SOFT`/`WONK`/`opsz` axes together. Sizes come from variables (`--display-size` …) that switch at 1024px, so the classes are responsive without needing `spread:` prefixes.

**Special Elite at 0.88×.** The typewriter face runs wide, so its size is `calc(0.88 × 18px)` ≈ 16px on desktop and `0.88 × 17px` ≈ 15px on mobile. That's the brief's 16/15 and matches the mockup HTML.

**Contrast checks read the real CSS.** The test and the page both parse `globals.css`, so there's no second copy of the palette to fall out of sync. Each pairing is a foreground token on a surface. A surface can be a stack of layers, e.g. `paper + cast` (the lamp's warm glow) or `paper + edge-age @ 7%` (worn paper). The checker blends translucent layers the way the browser does before computing the ratio. Thresholds: 4.5:1 for text, 3:1 for large text (salal) and focus rings.

### Why this way, and what we rejected
- **Rejected: a contrast library or axe for this step.** The WCAG formula is ~15 lines, and adding packages needs approval. axe comes in M3.1 for the real pages.
- **Rejected: Tailwind's `dark:` variant.** Swapping variable values means components never mention the theme. With `dark:`, every component would need two classes per color.
- **Rejected: storing the palette in TS and generating CSS.** CSS is the source of truth the brief asks for, and the design's `tokens.css` pastes straight in.
- **The night block is written twice** (forced and system) because CSS can't share one declaration block between a selector and a media query without a preprocessor. A test asserts the two blocks are identical.
- **Motion and curl constants aren't here yet.** They belong to M2.x and will live next to the curl code.

### Gotchas
- **Tailwind only emits utilities that some file uses.** After M0.2's first build, none of the new classes were in the CSS, because nothing used them yet. That's expected, not a bug.
- **Node runs `.ts` directly (Node 24), but imports need the `.ts` extension** (`./contrast.ts`). TypeScript only allows that with `allowImportingTsExtensions` (fine because we never emit JS). Keep `contrast.ts` import-free, so the test never has to resolve `@/` paths.
- **`"type": "module"` in package.json** stops Node's "reparsing as ES module" warning on every test run. Next, ESLint, and PostCSS configs are already ESM (`.ts`/`.mjs`), so nothing else changed.
- **Headless Chrome won't shrink a window below ~500px.** A "390px" screenshot is a crop of a wider layout and looks like horizontal overflow. To check mobile, put the page in a 390px `<iframe>`.
- **The starter home page lost its colors** because Tailwind's palette is cleared. It's replaced in M1.2.

## M0.3 — Content pipeline (2026-09-21)

### What we built
All site content from the brief now lives in `content/` as MDX files with typed frontmatter:
- 11 timeline entries (`content/timeline/v0-1.mdx` … `v1-1.mdx`)
- the skills page (`content/skills.mdx`)
- 3 projects (`content/projects/minced.mdx`, `polypaper.mdx`, `world-map-photo-album.mdx`)

A loader reads and validates them. `pnpm build` refuses to build if any file is missing a field, has a misspelled field, or breaks a layout limit.

### Key files
- `src/lib/content/schema.ts`: one zod schema per content type; the TypeScript types are inferred from them
- `src/lib/content/load.ts`: `loadTimeline`, `loadSkills`, `loadProjects`, `checkContent`, and `ContentError`
- `src/lib/content/check.ts`: the build step (`pnpm content:check`, also run by `pnpm build`)
- `src/lib/content/load.test.ts`: proves valid content loads and six kinds of broken content are rejected
- `package.json`: `"build": "node src/lib/content/check.ts && next build"`

### How it works
1. **Read.** The loader lists `content/<type>/*.mdx`. The file name is the slug: `v0-4` is the `/timeline#v0-4` anchor, `minced` is `/projects/minced`.
2. **Compile.** `compileMDX` from `next-mdx-remote/rsc` splits off the YAML frontmatter and compiles the MDX body into a React element. Timeline and skills are frontmatter only; projects keep the body (empty for now) so detail pages can add prose later.
3. **Validate.** zod checks the frontmatter against the schema. `safeParse` either returns typed data or an error listing every problem. `z.prettifyError` turns that into `✖ Invalid input: expected string, received undefined → at dates`, and `ContentError` puts the file path on top.
4. **Cross-file rules** the schema can't see: the file name must match the version (`0.4` → `v0-4.mdx`), entry numbers must run 1…N with no gaps, and no two projects may share an `order`.
5. **Fail the build.** No page uses the loaders until M1.2, so `next build` alone wouldn't notice bad content yet. `pnpm build` (which Vercel runs) therefore starts with `check.ts`, which loads everything and exits 1 on the first problem. Once pages call the loaders at build time, Next would fail on its own too; the check just makes that true from day one.

**Schema is the type.** `type TimelineEntry = z.infer<typeof timelineEntrySchema>` means a field is declared once. Components in M1.2 get exactly the shape the validator guarantees, so there's no second hand-written interface to drift.

**Layout limits live in the schema.** `description` is `.max(125)` because the timeline fits two lines per entry (CLAUDE.md). Copy that would overflow the spread fails the build instead of being discovered visually.

### Why this way, and what we rejected
- **next-mdx-remote + zod** (Kevin chose). **Rejected: `@next/mdx`**, which turns `.mdx` files into imported components. It needs extra remark plugins for frontmatter, and validation would happen per import, so "every file is valid" is hard to guarantee in one place. **Rejected: a hand-written validator**: every field would need its check and its type written separately.
- **Strict objects** (`z.strictObject`). A typo like `date:` for `dates:` is an error. A loose schema would silently drop it and the date would vanish from the page.
- **Details as an ordered `{label, text}` list, not fixed keys.** Labels ("What sets it apart", "Pipeline") are copy and belong in `content/`, and each project has different extras. The four parts every project has (Problem, Role, Key decisions, Result) are enforced by a `refine`; a part with no copy yet says "To be added" rather than being left out.
- **Lineage is structured** (`name`, `note`, `date`) because the design draws it as a version history, not a sentence.
- **No link or screenshot fields yet.** CLAUDE.md says leave the slots empty until Kevin provides them; the schema gets those fields then.
- **Unconfirmed skills** are written `{ name, unconfirmed: true }` so they render as dashed chips; plain strings are confirmed. zod's `transform` normalizes both into `{ name, unconfirmed }`, so components handle one shape.

### Gotchas
- **YAML types are guessed from how a value is written.** `version: 1.0` is the number `1`, not the string `"1.0"`. Every version is quoted, and the schema's regex rejects a bare number (tested).
- **Quote any value with a colon**: `title: "Added dependency: math"`. Unquoted, YAML reads it as a nested key.
- **Node's type stripping needs `.ts` in imports** (`./schema.ts`), same as M0.2. Next's bundler accepts them too. Verified with a throwaway page that called `checkContent()` during `next build` and rendered the data.
- **Windows paths.** `path.join` gives `content\timeline\…` on Windows. Error labels are built with `/` so messages look the same locally and on Vercel.
- **The copy is still draft.** The brief marks the timeline descriptions and skills lists "Kevin to confirm". Editing them means editing the `.mdx` files only.
- **Deleted pages leave stale types in `.next/`.** After removing the throwaway probe page, `tsc` failed with "Cannot find module …/zz-content-probe/page.js" from `.next/types/`. `rm -rf .next && pnpm build` fixes it. CI never sees this because `.next/` isn't committed.

## M1.1 — Page and Notebook (2026-09-21)

### What we built
The empty notebook, matching the design at 1440 and 390 in day and night:
- the walnut desk with its props, the lamp pool, and the vignette
- the leather cover with its shadow, and the page block
- two 630×840 pages with torn, chipped edges, ruled lines, and page-by-page wear (texture, foxing, edge aging, coffee rings, smudges, tears, folds)
- the spine gutter and page numbers
- below 1024px, one page inside an 8px leather strip

`/` now shows the opening spread (pp. 1–2) with no content; M1.2 fills it.

### Key files
- `scripts/bakePaper.mjs` (`pnpm bake:paper`): extracts every page's wear, the desk, and the cover from `design/html/`, renders them with headless Chrome, encodes AVIF with sharp
- `public/textures/*.avif`: 42 baked images (12 desktop pages, 6 mobile pages, 2 desks, 1 cover; × day/night), ~2 MB total, ~170 KB per spread
- `src/lib/paper/pages.ts`: generated; per-page clip polygon, wear level, gutter side, texture paths
- `src/lib/paper/clip.ts`: re-anchors a px polygon to any size (mobile)
- `src/components/notebook/`: `Notebook`, `Page`, `MobilePage`, `Desk`, `LeatherCover`
- `src/app/globals.css`: the `night:` variant, `stage-scale` and `ruled` utilities, vignette/shadow tokens

### How it works
**Bake once, render cheaply.** In the mockups, paper texture is `feTurbulence` + `feDiffuseLighting`, foxing is displaced circles, and stains and edge aging are Gaussian blurs. Live SVG filters like these are expensive to repaint, and the curl (M2) repaints pages every frame. The brief also allows blur only inside baked textures. So `bakePaper.mjs`:
1. finds each page `<section>` in a mockup and takes the SVG layers drawn before its content column (skipping the ruled lines, which stay live)
2. writes them into a bare HTML file with `tokens.css` and the right `data-theme`
3. screenshots it with Chrome at 2× on a transparent background (`--default-background-color=00000000`)
4. crops and encodes it to AVIF with alpha

The page's own color stays a token (`bg-paper`), so the baked layer is just the wear on top.

**What stays live DOM:**
- the paper color
- the **clip-path polygon** that makes the torn edge (so text inside stays selectable, and M2's fold clip can combine with it)
- the ruled lines, the gutter shade, the spine rule, the lamp cast, and all text

**Theme swap for images.** Colors follow tokens automatically; baked images can't. Each image element gets `--img-day` and `--img-night` URLs inline and uses `bg-[image:var(--img-day)] night:bg-[image:var(--img-night)]`. `night:` is a custom Tailwind variant that matches both `data-theme="night"` and the OS dark preference (unless pinned to day), mirroring the token selectors. Only the image the current theme uses is downloaded.

**Scaling without scrolling.** The desktop scene is laid out at exactly the design's 1440×952 in px, then scaled by `--stage-scale = min(1, 100vw / 1440px, 100dvh / 952px)`. CSS can't divide a length by a length, so it's written `tan(atan2(100vw, 1440px))`, which equals 100vw ÷ 1440px as a plain number. The notebook never grows past design size: on a 1920 screen you see more desk, as in the design's 1920 scene.

**The desk covers from the center.** The desk image uses `background-size: cover` centered on the window. At 1440×952 (and 1920×1200 for the wide arrangement) it's pixel-for-pixel the design. At other sizes it scales at least as much as the notebook, so props move outward and never under a page.

**Ruled lines** are one `bg-rule` div with a repeating mask: a 1px opaque band at `--rule-offset` in every `--baseline`. A mask with hard stops draws lines, not a visible gradient, and both numbers come from tokens.

**Mobile edges.** A mobile page's height depends on its content, and its width on the phone. `responsiveClip` rewrites the design's polygon so points in the right half measure from the right edge (`calc(100% - 2px)`) and points in the bottom half from the bottom. The chips keep their shape; only the gaps between them stretch. The baked wear is pinned to the top.

### Why this way, and what we rejected
- **Rejected: live SVG filters in production.** They look identical but cost a filter pass per page, per repaint. That's fine for a static mockup and bad under a 60fps curl.
- **Rejected: a random-but-seeded wear generator.** It would be smaller, but the design already has a hand-tuned wear layout for all 12 pages (one coffee ring per spread, tears only on the edges the brief allows). Extracting keeps it exact.
- **Rejected: baking the whole page including paper color and rules.** That would need a new image for every token change, and the rules must stay crisp and on the baseline.
- **Rejected: scaling the desk with the notebook.** Tried first: at 1280×720 the 1440 desk image ended in hard edges. Cover-from-center fixed it.
- **Two desk arrangements** (the design's 1440 and 1920), switched at 1536px, because the 1440 artboard pulls the props in closer than the 1920 scene.
- **`sharp` is loaded through Next's dependencies** (`createRequire` from `next/package.json`) rather than added to `package.json`. It's only used by the bake script, and Next already ships it.

### Gotchas
- **Nested `<section>`s in the mockups.** The skills page has sections inside the page section, so "next `</section>`" grabbed the wrong end. Page sections are now found by aria-label + `position: absolute`, and their end by counting depth. The script also asserts 2 pages per spread and 1 per mobile page.
- **Headless Chrome's minimum window width** (~500px) again. The bake renders mobile pages in a 600px window and crops with sharp.
- **The bake depends on Chrome being installed** (`CHROME_PATH` to override). The output is committed, so neither CI nor Vercel runs the bake.
- **Grab-corner folds are baked in for now.** CLAUDE.md says lifted turn corners are the curl engine's rest state and must share its fold math. When M2 builds them, the bake has to drop those corner layers.
- **Mobile page numbers don't sit on a rule yet.** The page height is `100dvh` for the empty shell; once M1.2 gives pages real content, heights should snap to whole lines.

## M1.2 — Pages and chrome (2026-09-21, combined M1.2–M1.4)

### What we built
All six spreads with their content, desktop and mobile, day and night:
- **opening:** property card, headline, resume, contents with hover
- **timeline:** the two-page trail
- **skills:** chips and the foundations grid
- **projects:** cards, detail, and the mobile sheet
- **contact:** back cover and contact details
- **colophon:** the build notes and Fig. 1

Plus the chrome: the name on the desk, the day/night toggle, the ribbon bookmark, previous/next links, specimens, and handwritten notes. Contact now comes before the colophon (pp. 9–10), so the colophon is the last spread (pp. 11–12).

### Key files
- `src/lib/notebook/spreads.ts`: the running order, routes, page ranges, previous/next (+ tests)
- `content/site.mdx`, `content/pages/*.mdx`: chrome copy and each spread's own copy; schemas in `src/lib/content/schema.ts`
- `src/components/notebook/spreads/*.tsx`: one component per spread; each returns `left`, `right`, and `mobile` content for `Notebook`
- `src/components/notebook/`:
  - `Marginalia`, `HandMark`, `PageHeader`, `StackChip`, `FactsPanel`, `ResumeButton`, `Tape`
  - `ThemeToggle`, `RibbonBookmark`, `TurnLinks`, `ProjectSheet`
- `src/components/notebook/art/`: specimens, icons, and one-off marks, converted from `design/html`
- `src/app/*/page.tsx`: six routes plus `/projects/[slug]` (static params, `dynamicParams = false`)

### How it works
**One order, everything derived.** `SPREADS` lists the spreads in reading order. Page numbers come from the baked page data, and a test asserts that they run 1–12 with no gaps. The contents page's numbers and ranges, the "5 sections · 12 pages" count, and every previous/next link are computed from it. Moving the colophon after contact meant changing one array and re-running the bake.

**Two trees, one shown.** Each spread renders the desktop scene and the mobile merged page. CSS shows one (`hidden spread:block` / `spread:hidden`), and `display: none` removes the other from the accessibility tree and from tab order. Both are static HTML, with no JavaScript needed to pick a layout.

**Handwriting is deterministic.** `Marginalia` splits a note into glyphs and gives each a baseline wobble (a sine plus jitter), a rotation, and uneven spacing. The randomness is seeded by hashing the text (FNV-1a → mulberry32). So the same note looks the same on every render, and the server and browser always agree (no hydration mismatch). Screen readers get the plain text; decorative marks pass `label={null}`.

**Hand marks are the design's strokes.** `HandMark` wraps text in a relative span and stretches one of the design's underline or circle paths to it: `preserveAspectRatio="none"` plus `vector-effect: non-scaling-stroke`, so the line stays 2.2px at any word length.

**Projects selection is a URL.** Cards are links to `/projects/<slug>`. The spread's `selected` prop comes from the route, so selection works without JavaScript, every project is linkable, and back/forward step through selections. The detail's slide-in is a CSS keyframe keyed by slug (`motion-safe:` only). On mobile the same route renders a fixed sheet over the card list:
- **X** is a link back to `/projects#slug`
- **Back** works because opening the sheet was a navigation
- **Swipe down** is a small client component: it only engages when the sheet is scrolled to the top and the finger moves down, so it never blocks scrolling

**Theme toggle without a flash.**
- **Before paint:** an inline script in `<head>` applies a saved choice.
- **Pressed styling:** uses the `night:` variant, so it's correct before hydration.
- **After hydration:** `useSyncExternalStore` watches `data-theme` (MutationObserver) and the OS preference for `aria-pressed`.
- **Storage:** `localStorage` holds the choice, the one allowed use of browser storage.

### Why this way, and what we rejected
- **Rejected: absolute positioning copied from the mockups.** Text uses flow layout on the 28px grid (the mockups' own fixed heights: 28/56/84/112…). Only decorative art and notes are placed absolutely, at the design's page coordinates.
- **Rejected: Framer Motion for the sheet.** CSS keyframes and ~30 lines of touch handling cover it with no new dependency.
- **Rejected: a portal for the sheet.** It would need JavaScript to render; kept inline so `/projects/<slug>` works without it.
- **Rejected: client state for project selection.** A URL is shareable, survives reload, and gets back/forward for free.
- **No "← → turn pages" hint on the desk yet.** It describes the curl (M2), so it would be false today.

### Gotchas
- **The design PNGs were rendered without the web fonts** (Times/serif fallbacks). Fraunces and JetBrains Mono are wider, so a few design positions collided. The 004 strike note moved 14px right, and the skills specimen caption is right-aligned.
- **Flex rows shrink by default.** On projects, the card grid is taller than the column, so flex quietly squeezed the page header by 5px. Page columns now use `*:shrink-0`, as the mockup's `.col > *` did.
- **The design's two rows of project cards run 28px into the footer.** The cards now sit above the page number instead of it printing over them.
- **Pinning mobile wear to the top** left the baked bottom edge-aging band across the middle of tall pages; mobile wear now stretches to the page (`100% 100%`).
- **Animations that fade can leave a dialog see-through** if caught mid-way. The sheet now only slides.
- **Scaling a figure scales its caption.** The colophon's drawing scales to the phone column; its caption sits outside the scaled box.
- **The mockups draw an erased note as text inside the wear layers**, which the bake (SVG only) skipped. It's now a live 24%-opacity `Marginalia`.
- **Correction to M1.1:** the grab-corner turn corners were never baked. They're drawn after the content column in the mockups, so the bake skipped them. M2 adds them fresh.
- **Checked in a real browser, not just screenshots:** a DevTools-protocol script covered routes, no-scroll at 1440×900, selection, keyboard reach, theme persistence, and the sheet's X/swipe/back with emulated touch (25/25).

## Phase 2 — The curl engine (2026-09-21, M2.1–M2.6 built together)

### What we built
Pages turn. On desktop:
- **Keyboard:** ← and → turn pages.
- **Mouse:** clicking or dragging a lifted corner turns the page, and the corner follows the pointer exactly.
- **Wheel and trackpad:** the turn scrubs as you scroll and snaps done or back when you stop.
- **Contents jumps:** a quick riffle of blank pages, then the target spread.
- **Browser back and forward:** replay the turn.

On mobile:
- A horizontal swipe, the lifted corner, or pulling past the bottom of a page peels to the next page.
- Swiping right or pulling past the top brings the previous page back.
- Vertical scrolling is never taken over.

With reduced motion, every turn is a 200ms crossfade and no curl frame is ever drawn.

### Key files
- `src/lib/curl/geometry.ts` (+ tests): fold line, half-plane clip, reflection `matrix()`, corner path, spine hinge, foreshortening
- `src/lib/curl/input.ts` (+ tests): timings, the snap rule, the riffle plan, the wheel state machine
- `src/components/notebook/curl/useTurn.ts`: the shared turn driver (one state, all inputs, navigation, replay)
- `src/components/notebook/curl/PageCurl.tsx`: the desktop renderer, plus corner links, drag, and hover
- `src/components/notebook/curl/MobileCurl.tsx`: the mobile renderer and gestures
- `src/components/notebook/curl/memory.ts`: what survives a route change
- `src/components/notebook/renderNotebook.tsx`: builds a route's spread and its neighbours; spreads now return content instead of a `Notebook`

### How it works
**The fold is a perpendicular bisector.** Fold paper so its corner C lands on the pointer P, and the crease is the set of points equally far from C and P. The page splits along that line:
- The part on P's side stays put, clipped with `clip-path: polygon(…)`. A Sutherland–Hodgman clip of the page rectangle against the half-plane gives the polygon.
- The part on C's side lifts and is reflected across the crease. The reflection is `I − 2nnᵀ` plus an offset: one CSS `matrix()`.

**The flap is the next page, pre-mirrored.** The back of the turning right page *is* the next spread's left page. The flap renders that page at its normal (left) position and applies `reflect(fold) ∘ mirror(spine)`. At a full turn the fold is the spine, so the two mirrors cancel and the page lands exactly where the next route will draw it. That's why finishing a turn and changing the route shows no jump. The flap's clip is the lifted region mapped into the element's own coordinates (`mirror(spine)` of it, because reflections are their own inverse). The next spread's right page lies underneath and shows through the clipped-away part.

**Neighbours are real pages, hidden.** Each route renders its previous and next spreads' pages as replicas (`aria-hidden`, `inert`, visibility-hidden until a turn needs them). Visibility-hidden still loads their textures, so the first turn never shows unloaded paper.

**One state, many inputs.** `useTurn` keeps `{ direction, progress, pointer?, blank }`, and every input writes it:
- **Keys and clicks** animate progress 0→1 (450ms, ease-in-out) along an arc that lifts the corner 55% of the page height mid-turn.
- **The wheel** runs through `wheelStep`: 600px is a full turn; scrolling against a turn reverses it, and through 0 it becomes a turn the other way.
- **A drag** sets `pointer` directly: the corner follows the pointer, held inside the spine hinge. A page can't reach further from the spine's bottom than its width, or from the spine's top than its diagonal.
- **A turn in motion** can be caught near its moving corner and dragged from there.
- **Release, or 150ms of wheel silence:** at 35% or more (or on a flick) the turn completes in 250ms, otherwise it falls back. Nothing stays half-turned.

**Routes and history.** A finished turn calls `router.push`. `memory` (module state, which lives as long as the tab) records that we caused the navigation, so the arriving spread doesn't replay it. When the route changes any other way (browser back or forward), the arriving spread sees where it came from and plays the turn in reverse from a fully turned state.

**One page per gesture.** After a turn completes, the wheel is locked, and every event during the lock extends it. The lock only ends after 350ms of genuine quiet. A fixed 350ms isn't enough: trackpad inertia can run for over a second and would turn a second page.

**Mobile.** The curl works on the part of the page that's on screen, in viewport coordinates. The flap is a fixed `paper-back` shape (the reflected polygon, so no matrix is needed) over a blank page. Going back is the same geometry in reverse: a blank "previous page" is clipped to the flat part and settles back over the current one. Gestures use passive touch listeners and `touch-action: pan-y`, so the browser keeps vertical scrolling. A turn starts only from a horizontal swipe, the lifted corner, or pulling 24px past the page's end.

**Reduced motion.** Drags follow silently (no frames), and completing a turn is a 100ms fade-out, the route change, and a 100ms fade-in. The wheel steps one page per 120px, with the same lock.

### Why this way, and what we rejected
- **Rejected: a page-flip library** (CLAUDE.md), **canvas or screenshots** (text must stay real DOM), and **CSS 3D transforms** (a real page folds along an arbitrary line, not a hinge).
- **Rejected: rendering all six spreads on every route.** Only the neighbours can appear in a single turn; riffles show blank pages and then cut, as the brief allows.
- **Rejected: letting Next's `<Link>` navigate.** A capture-phase click listener stops it first, so the turn plays and then the route changes. Links still work without JavaScript.
- **Rejected: letting React render each frame.** The renderers write `clip-path`, `transform`, and SVG attributes directly from `requestAnimationFrame`; React renders the DOM once.
- **Rest corners come from the same fold math** as the turn (`restCorner` + `foreshorten` at 60%), as CLAUDE.md requires, so grabbing one continues smoothly into a drag.

### Gotchas
- **Full-stage wrappers eat clicks.** Each page sits in an `absolute inset-0` wrapper so the fold clip can use stage coordinates. Empty boxes are still hit targets, so the right page's wrapper blocked links on the left page. The wrappers are `pointer-events: none`, with the pages inside set back to `auto`.
- **Anchors went to hidden copies.** With desktop, mobile, and replica copies of a page, `#contents` matched the first (hidden) one. IDs now live only in the mobile tree, which renders first; desktop doesn't scroll to anchors anyway.
- **A drag ends in a click.** Releasing a dragged corner fires a click on the corner link, which would start a second turn. The next click after a drag is swallowed.
- **`useLayoutEffect` for arrival.** The replay's first frame (fully turned) has to be painted before the browser shows the new route at rest, or the spread flashes before turning back.
- **Tests that pass for the wrong reason.** The DoD script's "is a flap visible" check first matched the mobile fold-line `<svg>`, which is always visible (only its line hides). The old M1.2 checks needed updating too, because pages now sit inside curl wrappers and replicas add inert copies.
- **Page weight.** The replicas roughly double each page's HTML (28–43 KB gzipped). If M3.2 needs it, render them after first paint.

## Polish after local testing (2026-09-21)

### What changed
- **The flicker at the end of a turn.** Frame-by-frame screenshots showed the flap still ~45px short of landing in the last frame before the route swapped: `router.push` ran in the same frame the animation hit 100%, so the fully-landed frame never reached the screen and the page visibly jumped into place. `navigate` now waits two animation frames before pushing, and the landed frame hides the page under the flap (its torn edges differ from the flap's). At 100% the flap's transform is exactly the identity, so the swap is invisible.
- **The ribbon pulls up while a page turns** and drops back once it lands (`[data-ribbon]`, translated by the turn engine; the link clips it so it slides into the book's top edge). After our own turn or a back/forward replay, the new route's ribbon starts pulled up and drops in.
- **Project titles fit.** The detail title's size is estimated from its length (40–56px, one line), the link slots move to their own row when the title is long, and when a project's copy leaves room, each part gets one blank ruled line after it so the page fills without leaving the grid (estimates err toward more lines, so nothing overflows).
- **The "turn the page →" pencil note** moved from the middle of p. 9 to the bottom-right of p. 10, beside the corner that turns to the colophon.
- **Contact wording:** "Product engineering", "Design engineering", "Open to many locations"; "would love to return to New York" removed (Kevin).

### Gotchas
- **Change the route after the last frame paints, not in it.** `requestAnimationFrame` callbacks run before paint, so the frame computed at t = 1 is only shown if nothing replaces the DOM first. Two nested rAFs guarantee one presented frame.
- **Screencast frames only arrive on change.** To find the swap frame, compare frames to each other; don't trust a DOM query made in the event handler (it ran late and read the wrong element).

## The notebook stays mounted (2026-09-21)

### What changed
Kevin still saw a glitch after an arrow-key turn: for a moment the neighbouring page (before or after, by direction) showed through before the new page settled. And on arriving at the projects spread, Minced's detail slid in from the right every time.

**The cause was structural.** Every spread was its own route, and each route rendered its own `Notebook`. When a turn finished and the route changed, Next unmounted the whole notebook and mounted a new one, even though the new page had just been on screen as the flap. In a GPU-rendered browser, the fresh page layers need rasterizing and their textures decoding again. For a frame or two, what was underneath (the neighbour pages) showed through. Headless Chrome rasterizes synchronously, so it never reproduced there.

**The fix: build the notebook once.**
- **Where it lives:** the notebook moved into the `(notebook)` route-group layout. Next keeps a layout mounted while navigating between its routes.
- **Page roles:** all twelve desktop pages are rendered once, and the curl gives each a role every frame: this spread, the back of the turning page, the page beneath, or off. When a turn lands, the roles shift by one spread. The flap page *is* the new left page, so nothing is added, removed, or re-rastered. (Verified: 0 page nodes change during a turn.)
- **Route markers:** each route renders only `<RouteMarker>`, a hidden `data-route` span. A generated stylesheet shows the right spread, project detail, mobile page, and sheet with `body:has([data-route~="…"])`. So first paint is right and the site works without JavaScript; once hydrated, the curl sets roles with inline styles.
- **Projects:** every project's detail and mobile sheet is rendered once, and the marker picks which shows. Card selection (border, pin) is CSS from the marker, and `aria-current` is set by the client. The slide-in is a Web Animations call that runs only when the selected project actually changes.
- **Neighbour textures** are decoded ahead of time (`new Image().decode()` on their background URLs) when a spread comes on screen.

### Why not the placeholder ("Click a project to learn more")
It would hide the symptom but cost every visitor, including a recruiter skimming for 30 seconds, an extra click. The brief asks for the most recent project to be preselected so the page is never empty. The real bug was the animation replaying on mount.

### Trade-off
Every page's HTML now carries the whole notebook: 107 KB gzipped, up from ~35. About 55% of that is Next's serialized RSC payload. In exchange, navigating between spreads fetches only the tiny marker. Candidates for M3.2: slimmer handwriting markup (292 per-glyph spans) and deferring the mobile tree on desktop.

### Gotchas
- **Hidden dialogs still match `[role="dialog"]`.** All project sheets are now in the DOM, so "is a sheet open?" has to check that one is displayed (`dialogOpen()`). The old check disabled every key and swipe.
- **Git Bash rewrites `/timeline` into a Windows path** when it's a command-line argument (`MSYS_NO_PATHCONV=1` stops it). My debug script silently loaded a 404 page and the key "did nothing".
- **`visibility: hidden` elements keep an `offsetParent`.** Tests that meant "the visible page" had to check computed visibility.

## Four fixes after testing the mounted notebook (2026-09-21)

Kevin reported four problems. Each is fixed separately.

### 1. The spine line was gone
**Cause:** the curl gives each page an inline `z-index` so the flap, the current pages, and the page beneath stack correctly. Those z-indexes competed in the stage's stacking context, so the pages painted over the spine rule, the lamp's cast, and the ribbon, which come later in the DOM with no z-index.
**Fix:** the curl root is `isolate`, a new stacking context. The pages' z-indexes now only order pages against each other, and the whole curl paints as one layer under the spine, the cast, and the ribbon.

### 2. The contents jump lagged between pages
**Cause:** riffles still flipped *blank* pages (from the replica era) with a pause between flips, then cut to the target.
**Fix:** every page is mounted now, so a riffle turns the **real spreads** in order (timeline → skills → projects → contact → colophon), one after another. Each flip is `TIMING.riffle` = 220ms. The first eases in (`easeIn`), the middle ones are linear, and the last eases out, so the run reads as one continuous motion. `TurnFrame.from` says which spread is turning, and the route changes once, at the end. Measured: at most 1 frame without a turning page between flips.

### 3. Page 8 was blank while turning toward projects
**Cause:** the project detail showed only when the URL named a project. Turning from p. 6 or back from p. 9, the route wasn't `/projects` yet, so p. 8 had no project to show.
**Fix:** a CSS default. When no `projects:` route marker is present, the first project (Minced) is shown and its card marked selected. So p. 8 already has Minced on it while it's being turned to. The "Click a project to learn more" placeholder wasn't needed.

### 4. Arrow turns flashed
**Cause:** pages not involved in a turn were `visibility: hidden`. A hidden layer isn't rasterized, so when a turn revealed one, the GPU painted it for the first time mid-turn: a flash.
**Fix:** all twelve pages stay visible, stacked under the current spread (`Z = stack < beneath < current < flap`). A turn only reorders them, so every revealed page was painted long before. Measured: 0 DOM changes and 0 hidden frames across four arrow turns.

### Gotchas
- **`elementsFromPoint` skips `pointer-events: none` elements.** The spine line has it, so a hit-test said it was "missing". To test paint order, turn pointer events back on for the check.
- **`z-index` on a positioned child escapes to the nearest stacking context**, not to its parent. `isolation: isolate` is the cheapest way to contain it: no transform, no opacity change.

## Fanned riffle, p. 02 hint, frond scale (2026-09-22)

### What changed
1. **"turn the page →" moved to p. 02** (bottom right, beside the dog-ear). The copy moved from `contact.mdx` (`backCover.erased`) to `opening.mdx` (`contents.erased`), and the schema moved with it.
2. **The frond's scale bar and "frond ≈ 1 m" moved 38–44px toward the spine**, so the note no longer sits among the fern's leaves (`Opening.tsx`).
3. **Contents jumps fan the pages.** Before, a jump turned the pages one after another. Now every page in between turns *at once*, each starting a beat behind the one in front, like flipping a bundle with one thumb. You see the edges of the pages behind the leading one, and they land stacked.

4. **Switching projects fades instead of sliding.** The new detail used to slide in from the page edge (200ms), which read as a quick UI panel, not paper. Now it fades in place over 180ms, opacity only, like ink settling (Kevin, Sep 22: "instant, or a transition that suits the portfolio better"). It's still one Web Animations call in `PageCurl.tsx`, and still only on an actual switch. Rejected: instant (the swap of two dense pages of text is jarring with no transition at all) and a card-drop with rotation (too playful beside the curl, which is the notebook's one big motion).

### How the fan works
- **Still one shared progress.** `TurnFrame.riffle = { from, pages }` replaces `from`, and `frame.progress` is the whole riffle's 0 → 1. `riffleLeaves(progress, pages)` in `src/lib/curl/input.ts` turns that one number into each page's own progress. Page *i* starts `i × TIMING.riffleLag` (18ms) late, and each page eases over `TIMING.riffle` (600ms) with a sine ease-in-out. The total is `riffleDuration(pages)`: 654ms for four pages.
- **Why sine, not the cubic ease of a single turn:** the cubic is steep in the middle (slope 3), so an 18ms lag would open a wide gap mid-turn. The sine's slope tops out at π/2, which keeps the pages within about 0.05 of each other: "a slight edge", not a spread fan.
- **Stacking** (`drawRiffle` in `PageCurl.tsx`): the pages' fronts stack with the leader on top, and their backs (flaps) stack with each follower above the ones ahead of it. That matches a real fan: on the side it's leaving, the most-turned page is highest; on the side it's landing, the least-turned is highest. So the last flap to land is the new spread's left page, exactly the page at rest when the route changes.
- **One turn, one riffle, same math.** `turnPage()` (clip the front along the fold, reflect the back with one matrix) is now shared by single turns and every page of a riffle. It raises the back page only once a fold exists, so a turn at progress 0 never shows an unclipped back page.
- **Mobile** has one page to peel, so during a riffle it follows the fan's last page, which lands as the route changes.

### Rejected
- **Separate animations per page:** it breaks "one shared progress", and a riffle couldn't be reasoned about as a single turn.
- **A wider lag (50ms, then 25ms):** tried and screenshotted. Mid-turn the pages spread like a hand of cards, not a bundle.

### Gotchas
- **Slow time to inspect an animation:** wrap `performance.now` and `requestAnimationFrame`'s timestamp with the same scale (both, or the engine's start and frame times disagree), then screenshot mid-turn.
- **Stopping a background `pnpm start` leaves `next start` running on Windows** (pnpm dies, its Node child doesn't): the next start fails with `EADDRINUSE`. Find it by command line and stop it.

## Wheel, desk contents, and corner hints (2026-09-22)

### What changed
1. **The wheel never moves the page.** The spread is `h-dvh overflow-hidden`, so there was nothing to scroll — but the wheel listener was passive, so macOS still rubber-banded the whole page while you turned. Now the listener is non-passive and the curl calls `preventDefault()` on every wheel event it owns (desktop, spread on screen), and `body` has `overscroll-behavior-y: none`. The page stays put; the wheel only turns pages.
2. **A turn costs less scrolling:** `SCROLL_PER_TURN` 600 → 420px (Kevin: turning was hard work on a trackpad). The idle snap, the 35% threshold, and the inertia lock are unchanged, so one flick still turns exactly one page.
3. **A row of section links on the desk** (`DeskContents.tsx`), beside the day/night switch: Contents · Timeline · Skills · Projects · Contact, as words (Kevin, Sep 22: numbered boxes read as a toolbar, not a notebook; the colophon is one turn past contact and listed on p. 2, so it's left off). Plain `<Link>`s, so a click riffles there like the contents page does and they work without JavaScript; the spread on screen is brighter and underlined from a route-marker CSS rule (right on first paint), and `aria-current="page"` is set alongside the project cards' announcement.
4. **The corner hints say what to do.** "turn the page →" (faint pencil, 24% opacity, `aria-hidden`) became "drag to turn →" in huckleberry ink by p. 2's grab corner, and p. 3 gained "← drag back" by its own corner. They're real notes now, not decoration, so screen readers read them.

### Why
Kevin's point: dragging a corner is the interaction the site is built around, and nothing said so. The old note both named the wrong gesture and was nearly invisible.

### Gotchas
- **A passive wheel listener can't stop the bounce.** `preventDefault()` in a passive listener is ignored (silently, apart from a console warning). The listener has to be registered with `{ passive: false }`.
- **`overscroll-behavior-y` belongs on the scrolling element** — here `body`, since the stage is a full-height child.
- **Tests that scroll a fixed number of pixels encode the turn distance.** Two M2.4 checks failed after the change, not because behaviour regressed but because 180px is 30% of 600 and 43% of 420. They now import `SCROLL_PER_TURN` and scroll in tenths of a turn.

## Content round: timeline, skills, a fourth project (2026-09-28)

### What changed
All of this is content, not engine work. Kevin gave the substance; the drafting followed his notes.

1. **Timeline titles are plain now.** The release-style names ("Hello, world", "Breaking change", "Concurrency") became what actually happened: high school graduation, started NYU as pre-med, changed majors, front end at a startup, part time at a new bakery, studied abroad, balanced jobs with school, added a math minor, learned software engineering, graduated, Now. The version tags (v0.1 → v1.1) stay, so the notebook's "every chapter is a release" premise still reads, but the titles no longer make a recruiter decode a metaphor.
2. **003 and 004 swapped.** Changing majors came before the startup work, so the entries traded places (each kept its own dates, and the struck "~~public health~~ CS + Econ" note moved with the major change to 003).
3. **Descriptions rewritten** for 001 (the hospital volunteering and martial arts moved up from 002, where they didn't belong), 002, 005, 006, 007, 008, 009, 010. MyRecipePal is gone from the timeline and from Minced's lineage.
4. **Skills:** languages gained Java, C, C++, R; frontend gained 21st.dev; Zod left backend; design & tools gained Product development and GitHub (moved out of teamwork). Foundations & practice lost its version tags and the "Under pressure" row, and each row's list is Kevin's.
5. **A fourth project, Blackjack Odds**, drafted from the repo at `C:\Users\Kevin Pham\Blackjack odds` (Electron + React + TypeScript; exact DP engine for per-hand odds, Monte Carlo for bankroll paths; checked against Wizard of Odds figures). Its lineage points back to the Python Spanish 21 simulator from Dec 2025.
6. **Header chips removed:** the projects count ("4 of 9" — it advertised empty slots, Kevin Sep 28), and the version chips (the notebook version already sits on p. 1), and the skills page lost its "draft" chip.

### Layout consequences (the page is fixed; content has to fit)
- Longer titles cost width in the entry rows, which are one nowrap line of number, tag, title, and dates. "Learned software engineering" pushed "Sep 2025 – present" off the page, so the date became "Sep 2025 –" (as entry 011 already reads).
- Entry 004's description wrapped to three lines at its indent, breaking the 4-ruled-line rhythm; it was trimmed to two.
- The struck marginalia sat on the date at 003's indent, so it moved to `left-[336px]` — the gap between title and dates.
- **The projects grid already handled four**: at four cards it switches from three cards plus the licorice fern to a 2×2 of cards. The fern is only on the mobile page now.

### Gotchas
- **Python's `open(path, "w")` rewrites a file with CRLF on Windows.** Sixteen content and source files quietly changed every line, which git saw as a full rewrite. The loader test caught it: its `^title:.*\n` regex no longer matched (there's a `\r` before the `\n`), so "a missing required field fails" stopped failing. Normalized with `perl -pi -e 's/\r\n/\n/'`. Use `newline="\n"` (or the Edit tool) next time.
- **Tests encode content counts.** `load.test.ts` asserts the exact list of project slugs, so a new project is a test change too — deliberately, since it's the check that content and code agree.

### Settled in review (same day)
- **005 keeps "front of house lead"** — it was true, and it is the line that earns "running a store is running people".
- **The colophon's fold diagram reads "420px of scroll = 1 turn"**, matching `SCROLL_PER_TURN`. Worth remembering that the colophon quotes real constants: changing one is a content change too.
- **The Blackjack Odds card is a draft from reading the repo.** Kevin is having Claude inside that repo fill the fields properly (the request is in the chat log): title, cardLine (110 characters or fewer), oneLiner, stack, dates, status, Problem/Role/Key decisions/Result within ~900 characters total, and lineage — plus confirmation that per-hand odds are exact dynamic programming while Monte Carlo covers only the bankroll.

## Taped screenshots and real links (2026-10-09)

### What changed
The Blackjack Odds entry came back from the project's own repo (the request is
`docs/PROJECT-INTAKE.md`), and with it the first real screenshot. Cards gained two optional
content fields:

- **`image: { src, alt }`** — renders through a new `TapedPhoto`: the screenshot inside a paper
  border, tilted 1.2°, with two tape strips down its right side (Kevin's call). A dark app
  screenshot sitting flat in a dashed slot reads as a hole cut in the page; taped to the paper it
  reads as a print someone stuck there, which is what the notebook is pretending to be.
- **`links: { github?, live? }`** — a huckleberry chip linking out, in place of the dashed
  "live · after launch" / "GitHub · later" slot. Both slots keep their old behaviour when a
  project has no links, so three of the four cards are unchanged.

Role lines now say how much of each project Claude wrote: Blackjack Odds is "project manager, not
author" (Kevin set the rules and checked the numbers; Fable wrote the code, and seeing how far it
could go was the point), World Map is "I designed all of it and reviewed every change; Claude
built much of it."

### What the page made us change
A fixed page pushes back on content, every time:

- **The photo costs exactly what the blank slot cost.** 62px of image plus its 8px border is the
  70px the dashed square used, so the spread's cards stay 308px and aligned. Mobile cards are
  full width and stacked, so there the photo gets 150px and the card grows (`min-h` instead of a
  fixed height).
- **The detail page was three lines too long** with the fuller copy. Trimming Key decisions by a
  line and tightening Problem and Result brought it back; `fitDetail`'s estimate said 25 lines
  against 22 available, and the real wrap was 22 — the estimate is conservative, so trust the
  screenshot over the arithmetic.
- **"Working build, not packaged" overflowed the card's footer row**, which is one nowrap line.
  Written as `"Working build; not packaged"` the card shows the stage and the detail page's
  header chip shows the rest — the split the status field was designed for.

### Gotchas
- **The mobile tree renders before the desktop one**, so `document.querySelector('img')` finds the
  hidden mobile copy: zero box, never loaded, looks like a broken image. Filter by `offsetParent`.
- **Lazy images aren't painted when you screenshot right after scrolling.** Twice I thought the
  photo was blank; it just hadn't decoded. Wait, then shoot.
- **Python's `open(path, "w")` writes CRLF on Windows** (again — see Sep 28). Reading with the
  default newline translation and writing with `newline="\n"` keeps the diff honest.

## Cover, ribbon, and a note that points at the right card (2026-10-13)

Four small material changes after seeing the site on its own domain.

- **"shipping this one" points at Minced.** The note and its arrow sat above PolyPaper's column and pointed into the gap between cards. Both moved left and up (note to `top-[60px] left-[258px]`, the baked arrow offset to match), so the arrowhead lands on Minced's top edge.
- **The cover's corners are rounded** (`rounded-[14px]` on `LeatherCover`). The baked texture is a background image, so the radius clips it; the stitching is inset far enough that nothing gets cut.
- **Darker leather and stitching.** `--leather`, `--leather-dark`, `--leather-wear` and `--stitch` all came down a step, day and night.
- **The ribbon is velvet.** Two gradients: a band of sheen across its width (dark edge → body → sheen at 44% → body → dark edge) and the lamp catching its top, fading out by 38% of its length.

### The thing that cost the most time
**The bake reads `design/tokens.css`, not `globals.css`.** I changed the app's tokens, re-baked, and nothing moved — the cover is an AVIF rendered from the design export, which carries its own copy of the palette. The colours have to change in *both* files: `globals.css` for anything drawn at runtime, `design/tokens.css` for anything baked. Worth remembering for any future palette change: `pnpm bake:paper` is only as current as the design tokens.

### A rule bent on purpose
CLAUDE.md bans gradients in UI elements. The ribbon now has two. The ban is about UI chrome that looks machine-made — buttons, panels, bars — and the exceptions already listed (the lamp's falloff, its cast on paper, the notebook's shadow) are all *material* rendering. A velvet ribbon is the same category: it's a physical object in the scene, and flat huckleberry read as a sticker. Noted here and in CLAUDE.md so it doesn't get "fixed" later.

## Nightside Atlas replaces the World Map placeholder (2026-10-23)

### What changed
The photography project shipped, under a name. `content/projects/world-map-photo-album.mdx` —
a placeholder with `d3`, "To be added" and no dates — is gone; `nightside-atlas.mdx` takes its
`order: 3` slot, written from that repo's own `HANDOFF.md` (commit `3358ab8`) and trimmed to
the page. It is the same project: the globe that morphs to a flat map, a room per country,
the Portugal tram and the Switzerland gondola both appear in the old placeholder's copy.

It is also the first card with a **live link** (`photography.kevinpham.page`), so the detail
page now shows one real chip and one dashed slot side by side, which is exactly what that
design was for.

### Two small pieces of plumbing
- **`image.focus`** — the card crops a photo to 207×62 (desktop) or ~300×150 (mobile), and
  where the crop lands matters. It was hard-coded to `72% 22%` for the blackjack screenshot.
  It is now a per-image field defaulting to the middle; blackjack keeps its old value.
- **A guard on `cardLine`.** The schema's limit was 110 characters, written before cards could
  hold photos. A photo costs 70px — about three wrapped lines — so 97 characters pushed this
  card's footer row out from under its own border. The limit is now 92 *when the project has an
  image*, enforced by a `refine` on the whole object rather than on the field, so the build
  fails instead of the layout.

### What the handoff did that was worth copying
It gave the character counts it had already checked, said plainly that the detail text was
twice the guide and refused to cut it ("that is an editorial call, not a factual one"), listed
what is half-built, and told me which numbers *not* to quote because nobody had measured them.
That is the shape the intake template was asking for and did not quite get last time.

### Flagged, not changed
`docs/BRIEF.md` still describes "World Map Photo Album" in the projects section. The brief is
the source spec, so renaming it there is Kevin's call, not mine.

## Resume, skills cleanup, real links (2026-11-03)

- **`public/resume.pdf` exists.** Both Download resume buttons worked all along; the file was
  the missing half. Served as `application/pdf`, 68KB.
- **Skill groups lost their "used in" line.** Every group header carried a right-aligned list
  of projects ("Minced · PolyPaper"). Kevin cut them: a skills page should say what he works
  with, not re-litigate which project used which tool — the project pages already list stacks.
  `usedIn` is gone from the schema too, so the field can't drift back in half-filled.
- **Coursework added** to Computer science (software engineering, agile software development),
  and Teamwork now leads with Scrum, which is what the PolyPaper team actually ran.
- **Minced is live** at `minced.kevinpham.page` (checked: 957 recipes, sign-in present), so its
  detail page has a real link chip.
- **No more placeholder link slots.** The dashed "live · after launch" and "GitHub · later"
  chips are gone; a detail page shows only links that exist, and nothing at all when there are
  none. `fitDetail` now sizes the title against the real chip count (0, 1 or 2) instead of
  always reserving room for two.
- **The projects note stopped crossing its own title.** "shipping this one" and its arrow sat
  far enough left that the arrow's tail cut through the word "Projects". The note moved back
  right and the arrow now descends in the gap past the title's last letter onto Minced's top
  corner.

- **Economics lists its coursework** like Computer science does: all eight of Kevin's courses,
  with the two intros and the two analysis courses paired ("introductory micro and macro",
  "micro and macroeconomic analysis") so the row is four lines instead of six. A one-line
  "B.A. in Economics" looked unfinished beside a Mathematics row that names its courses.
- **Minced has a card photo** — its own live hero (shakshuka, "Narrow it down. Start cooking.",
  the search box), captured from `minced.kevinpham.page` at 1600×1000, 1400px webp, 76KB, with
  `focus: "50% 42%"` so the crop keeps the headline.
- **"start here" reaches the spine.** Its arrow stopped 80px short of the contents, so it read
  as pointing into the gutter. Measured both boxes in the browser rather than guessing: the
  arrowhead now ends at the page's edge, level with row 1. It cannot cross onto the right page
  — the arrow belongs to the left page and turns with it.

### Worth remembering
The placeholder slots came from the design's "empty slots" state, which made sense when no
project had shipped anything. Three of four now have a real URL or a public repo, and an empty
dashed chip beside a real one reads as a missing thing rather than a planned one. Design states
that describe "before launch" are worth re-checking after launch.

### Flagged, not changed
- **The card's own dashed "link" chip** (bottom-right of every project card) is now the last
  placeholder on the spread. It can't be a real link — the whole card is already a link, and
  anchors can't nest — so it is decoration. Kevin's call whether it goes.
- **I could not read the resume PDF's text** from here (no `pdftoppm`, and the text streams are
  compressed), so nobody has checked it against the site's "no phone number anywhere" rule.

## Grammar pass (2026-12-13)

A friend read the timeline and sent notes; this applies them, then lints the rest of the copy.

### What the friend caught (timeline 001–006)
- **"Graduated Kent-Meridian"** — the transitive use reads as informal. Now "Graduated from
  Kent-Meridian High School", and 010 matches ("Graduated from NYU").
- **An ambiguous "it"** in 002: "Chose it because it was the farthest thing from comfortable."
  He read "it" as pediatrics; it meant NYU. Proof that it was ambiguous, so NYU is named:
  "I chose NYU because it put me out of my comfort zone" (Kevin's wording, Dec 13).
- **"pulled me back to engineering and math"** in 003 — "back" says he had been there before,
  and he hadn't; he was pre-med. Now "pivoted me toward".
- **"Built ReuMo's website"** in 004 overstated it: he was on the team. Now "Helped build …
  We won a $20,000 VentureWell award."
- **A fragment and a missing hyphen** in 005: "Front of house lead at a brand-new Paris
  Baguette, part time." Now a full sentence, and "front-of-house" hyphenated as a compound
  modifier.
- **A list with no verb** in 006 ("A semester at NYU Madrid: another culture, …"). Now
  "gave me another culture, …".

Their rewrites ran 130–180 characters against a 125 limit, so each fix was reapplied inside the
limit rather than pasted in. 004 then wrapped to three lines at its indent and broke the
four-ruled-line rhythm; "The team won" → "We won" put it back to two — and reads better, since
being on the team was the point of the correction.

### What the lint found elsewhere
- **Full stops missing** on PolyPaper's `oneLiner`, Role and Pipeline while their neighbours
  had them.
- **Minced's `oneLiner` ran two colons** and trailed off without a stop.
- **A broken parallel** in Minced's Problem: "not everyone knows how to cook, what to cook, or
  has time" — the third item doesn't take "knows". Now "knows how to cook, knows what to cook,
  or has the time".
- **A verb at the end of a list of nouns** in Nightside Atlas's Role: "… photo processing and
  deploy" → "deployment".
- **Typography**: `29x23px` → `29×23px`, and `-0.40%` → `−0.40%` (minus sign, not hyphen).
- **Mixed nouns and gerunds** in the Product foundation; the stray "and" is gone.

### Two more notes from the same read

**"The font for your skills is too messy."** The foundations rows on p. 6 rendered in Special
Elite — a distressed typewriter face the design assigned to *facts values*, meaning short typed
entries like a version tag or a date range. Those rows have since grown into 150-character
sentences, and a display face set as body copy is what "messy" was describing. `FactsPanel` now
takes a `prose` prop; `Skills.tsx` passes it, so the values render in Newsreader (`type-body`),
the same face the project pages use for paragraphs. The colophon keeps the typewriter face,
where its values are still short. Line count is unchanged, so the spread still fits.

This is a narrowing of the `CLAUDE.md` rule "Facts values use Special Elite at 0.88×": it holds
for short typed facts; rows that run to sentences read as body text.

**The contact note.** The friend's rewrite ("My current interests are in full-stack roles… I am
enthusiastic about joining teams") dropped every contraction, while the next line on the same
card is "I'm in Seattle for now" — two voices on one page. Their diagnosis was right, though:
the old ending ("teams where how something feels matters as much as how it works") was clumsy.
Kevin picked the version that expands on user experience, as the friend suggested:

> I'm looking for full-stack roles, and I'm just as drawn to product and design engineering.
> What I care about is how something feels to use: the small decisions that make people come
> back to it.

It runs four lines instead of three on the back cover; the note area has the room (it ends
~220px above the marginalia).

### Still open
- **008 has no reason in it.** "Added a minor in mathematics to my degree" restates its own
  title and says nothing. The friend asked why he added it; only Kevin can answer that.
- **The colophon's first paragraph is still stale** (flagged since M1.2): "Every version is one
  MDX file: the facts page renders from its frontmatter, the story from its body" describes the
  eleven per-entry pages that rev 6 retired.
