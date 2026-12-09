# INTERFACE MUSEUM — project conventions

A browser-based immersive 3D museum with exactly two exhibitions: **Experimental Studio** (a **2D editorial exhibition of the owner's documented
projects**, `docs/PHASE3_PLAN.md`) and **3D Generated Models** (sculpture gallery). The atrium is a
navigation space, not a third exhibition. Do not invent extra categories.

## Run / verify
- Dev server: `preview_start` name `museum-dev` (port 3030). Production smoke: stop dev, `npm run build`, `preview_start` name `museum-prod` (port 3031;
  `next start`), run suites with `MUSEUM_URL=http://localhost:3031`, then stop it and restart dev. Both entries live in this project's
  `.claude/launch.json` (the preview tool reads that file, not the workspace one). Never start a server from sandboxed Bash (port bind is blocked).
- Install: `NODE_OPTIONS=--no-network-family-autoselection npm install --cache $TMPDIR/npmc` (npm's global cache is root-owned).
- Checks: `npm run check` (= typecheck + lint + `check:motion`, the motion-token guard). Run it before every milestone capture.
- **Screenshots (required for every visual milestone):** `npm run shoot -- <shot-id…> [--ui] [--mobile] [--q=low|medium|high] [--route=/studio] [--extra=k=v]`
  writes `shots/*.png` (mobile adds `-mobile`, `--ui` adds `-ui`; `enter@<t>` parks the ENTER flight t seconds in). Headless Chromium cannot launch
  inside the Bash sandbox (Mach-port denial), so run the harness and every playwright script with the sandbox disabled. The in-app Browser pane
  throttles rAF when hidden — do not trust it for WebGL timing.
  Shots are deterministic (`?shot=<id>&q=<tier>&ui=0`; `window.__museum.goto(id)` also works) **except** the shaft dust motes (`Shaft.tsx`; only `?enter=` freezes them),
  which drift on the wall clock, so a frame depends on how long the page has been up (the cascade itself is frozen under `?shot=`). They show in the atrium frames and through the exterior aperture (hero, entrance, gate; not the 3q):
  mask them before claiming a bit-identical result (`scripts/dust-mask.mjs` + `dust-mask-analyze.py` build the dust footprint and prove a pixel-identical interior with the dust hidden).
  **Phones get the `low` tier** (no composer), so mobile review frames are `--mobile --q=low`.
- **Test scripts** (all need the sandbox off; see their headers): `scripts/enter-test.mjs` (flight behaviour + timing, 34 checks per config),
  `scripts/enter-resize.mjs` (aspect-class changes), `scripts/f-tests.mjs` (path clearance, keyboard-only journey, reduced-motion route cuts, museum masthead fit at 390–1600 px),
  `scripts/enter-scrub.mjs` + `enter-scrub-analyze.py` (parked-clock frames, pop A/B pairs), `scripts/band-probe.mjs` / `probe-boxes.mjs` /
  `ext-baseline.py` (exterior probes), `scripts/interior-diff.py` (pixel regression against `shots/baseline-2C`), `scripts/sign-measure.mjs` +
  `sign-stats.py` (inscription contrast), `scripts/dust-mask.mjs` + `dust-mask-analyze.py` (interior regression with the dust masked), and `scripts/final-matrix.sh` (everything above in one run), and `scripts/studio-tests.mjs` (the Studio: A content integrity · B filters · C keyboard · D render modes · E reduced motion · F previews · G responsive · H quality; `node --no-warnings scripts/studio-tests.mjs [--only=A,B…]`, `MUSEUM_URL=…` for the production build; design and measured figures in `docs/STUDIO.md`). Evidence lives under `shots/2d*/` and `shots/p3*/`.

- **Environment looks (Phase 2):** `src/world/exterior/proto.ts` — the shipped default is the realistic `tree`, `sky`, `mountain` and `water` looks; `?proto=none` is the approved 2D-F look
  (use it for A/B baselines and regression diffs; `?proto=none,<key>` adds only the listed layer for a single-layer A/B), `?proto=ground|all` adds the deferred ground. Evidence and Advisor rounds: `docs/ENVIRONMENT_PROTOTYPES.md`. Tools: `scripts/scene-tris.mjs` (per-mesh
  triangles), `scripts/p2-capture.sh`, `scripts/ab-sheet.py` / `ab-crops.py`, `scripts/motion-shimmer.mjs` (+ `-analyze.py`), `scripts/water-live.mjs`. Parked/`?shot=` frames and `prefers-reduced-motion` freeze the water clock. Reference sets: `shots/p2-final` = the shipped exterior look; `shots/next-16.4.6` (with `?proto=none`) = the approved 2D-F look.

## Stack (pinned, mirrors the working sibling project `vizion`)
Next 16.4.6 (security patch of 16.4.3, see `docs/DEPENDENCIES.md`) · React 19.3.1 (R3F requires `<19.4`) · three 0.187 · @react-three/fiber 9.8.2 · drei 10.7.9 ·
@react-three/postprocessing 3.2.2 · motion 14.14 (DOM UI) · gsap 3.15 (pinned, currently unused: ENTER runs on the CameraDirector clock) · zustand 5 · Playwright.
Fonts are self-hosted via `@fontsource-variable/*` (Jost UI, Cormorant display). **No runtime/CDN fetches**: no drei
`Environment` presets, no `<Text>` default font, no `next/font/google`.

## Architecture rules
1. **One persistent `<Canvas>`** mounted in `src/app/layout.tsx` via `MuseumShell`. Never use `template.tsx`; never add a second Canvas.
2. **The URL is the source of truth.** `/`, `/studio`, `/studio/[id]`, `/sculptures`, `/sculptures/[id]`. `MuseumShell` maps pathname → render **mode**
   (`museum` | `studio2d` | `models3d`) and, in `museum` mode, → zustand `zone` → camera `shot`. Museum routes render DOM overlays over the canvas; 2D routes render
   complete pages and mount no canvas until a museum route is visited. `MuseumShell` itself must stay three-free (it is in the root layout): everything that imports
   `three`/drei lives behind the dynamic `MuseumWorld` boundary.
3. **One camera authority per camera:** `CameraDirector` (drei `CameraControls`) is the only thing that writes the *museum* camera (a future `ModelViewer` owns its own camera and never touches this one). The ENTER flight is a pure function
   (`sampleEnter(t, aspect)` in `src/world/enterPath.ts`) advanced by ONE clock inside `CameraDirector` (`enterDirector.ts`) — no GSAP, no second writer.
   Anything else (GSAP, motion) may only *call* it; never tween `camera.position` directly. Design, numbers and limits: `docs/MOTION.md`.
4. **One continuous world** (Exterior → Atrium); the Museum group mounts on the first museum route and is reused, never rebuilt; cull everything not in/near the current zone.
5. Shots live in `src/world/shots.ts`. Add a shot there, never position the camera ad hoc.
6. DOM for all readable/functional UI (HTML/CSS/React). 3D only for the world. No iframes inside the 3D scene; **project previews are DOM iframes inside 2D pages**
   (click-to-load, sandboxed, truthfully labelled). In a 2D mode the canvas is `frameloop="never"` (or not mounted); it resumes without clock/uniform jumps (`worldTime`).
7. Quality tiers (`src/lib/quality.ts`) gate shadows, post-processing, AO, reflective floor and instance density. `?q=` overrides.
8. No transmission materials (extra render passes); fake glass with roughness/opacity/env. Shadows: one directional light only.
9. Exhibit data is typed and data-driven (`src/content/`); layout slots are separate from content. **Only show metadata that exists**
   (see `docs/ASSETS.md`); never fabricate tools, dates or provenance. Procedural pieces are labelled "Procedural — Three.js".
10. Accessibility: every 3D hotspot has a DOM twin (TopBar / overlays), full keyboard nav, `prefers-reduced-motion` ⇒ snap cuts, WebGL-less fallback (`NoWebGL`).
    Focus follows the experience: Enter → Skip → first door; a route change that unmounts the focused link hands focus to the new page's container
    (`FocusOnArrival`) or back to the first door; the skip link is visible on focus. `scripts/f-tests.mjs` (B, C) guards all of this.
    2D pages (the Studio) keep every DOM guarantee: landmarks, one `h1`, keyboard-first controls, reduced motion, and they render fully without WebGL (`scripts/studio-tests.mjs`).

## Design system
Tokens in `src/app/globals.css`. Stone/limestone neutrals, one accent (champagne `#d2b27a`), wide-tracked caps for labels, Cormorant for
display. Motion tokens follow the `motion-system` skill (named durations/easings; reduced-motion zeroes durations at `:root`).
**Contrast rule:** overlays sit on a scene that is mostly light, so use scrims/dark glass; keep the 3D tonal range moody (dark
umber shadows, bright champagne light) rather than flat beige.

## Model orchestration (honest record)
- **Opus 5.5 — advisor / creative+technical director.** Consulted via the native `advisor` tool (full transcript forwarded; no effort
  control is exposed, so "Max" cannot be claimed). Required before: architecture, signature installation, major visual decisions,
  each milestone approval, and after repeated failures.
- **Sonnet 5.5 — primary executor** (this session). **Haiku 5.5 — small isolated tasks** (docs, inventories) via `Agent` with `model: haiku`
  and an explicit `effort`. Never two agents editing the same files.
- Visual approval requires real screenshots from `npm run shoot`, reviewed by Opus — not Sonnet's own judgement.
- Tripo and external 3D assets (owner correction, 2026-12-04; **replaces** the blanket B–H suspension of 2026-12-03; full text `docs/POST_B_ROADMAP_R2.md` §16):
  **Environmental 3D assets** (trees and other vegetation, shrubs, rocks and landforms, ground/terrain detail, exterior landscaping, suitable props) **may be generated with Tripo
  (credits permitted for approved environmental work), or downloaded (licence and provenance verified), optimised and imported — but only inside an owner-approved C2 task plan.**
  **C1 is generation-free** (no Tripo call, credits, download, import or placeholder model). A 3D asset is not automatically better than procedural geometry — show why.
  Façade/architecture: material and surface work goes through the approved C2 façade and environment stages; any substantial generated architectural addition, structural redesign
  or interior prop needs its own proposal and approval. **The 3D Generated Models exhibition stays genuinely empty throughout B–H** until the owner provides or approves actual
  exhibition content: no generated, downloaded, sample or placeholder models; no fake catalogue entries or cards or synthetic metadata; nothing auto-registered in the Models
  catalogue; environmental assets are never exhibition entries and stay separate in code, asset folders, metadata and rendering. **Human characters belong to the later HF programme**
  (own task plan and owner approval; none generated or integrated before). Every asset is ledgered in `docs/ASSETS.md` before and after (fields: R2 §16.3); keep the unchanged original
  beside the optimised runtime copy; originals in `assets-src/tripo/originals/` are read-only; validate one representative asset before any batch; record estimated and actual credits;
  no credit purchases or subscriptions; procedural geometry first when it can do the job.

## Skills actually used
See `docs/SKILLS.md`. (`motion`/`motion-system` for tokens & reduced motion, `webapp-testing` pattern for the harness,
`tripo-studio-mcp` for asset-spec/credit rules, `design-taste-frontend` for DOM UI restraint.)

## Don'ts
No git commits/deploys without authorization · no secrets from `.env*` · don't edit other projects · no TODO-stubbed critical features.
