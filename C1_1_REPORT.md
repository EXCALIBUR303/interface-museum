# C1.1 report — Reflector-pass spike and S1a variant choice (page-only; no source edit)

Scope approved by the owner: **C1.1 only** (`docs/C1_TASK_PLAN.md` rev 2 §5, §6). Not started: C1.2 or anything later. Labels: **[S]** source reading, **[M]** measured, **[A]** arithmetic on measured figures, **[I]** inference, **[E]** estimate. Everything measured ran in headless Chromium 159.0.8154.6 on this Mac (Apple M5, ANGLE/Metal), `next dev` (`museum-dev`, :3030), node v26.11.1; **not a device figure**. The decision is in `shots/C1/s1a-spike/DECISION.md`.

## 1. Result in one screen

1. **Structural verdict (§6.3 ladder): V-B.** The **main pass is bitwise identical** in the new pipeline on **69 / 69** frames; **26 of 69** frames differ, all of them from the **reflection** renders (floor mirror 22 frames, pool 8, both 4).
2. **The primary judge does not show a saving.** Same-page legacy-vs-new A/B on exterior-hero: **−4 % of S at high 1×, −1 % at medium 2×, −2 % at high 2×** (R2 asks ≥ 50 %); on `atrium-hero` S is below the A/A range, so it is judged structurally (it is structurally fine, see 4). V-B (`H` arm) does not reach it either (+0.017 / +0.025 / +0.064 ms, 1–2 % of S, inside the A/A range).
3. **Recommendation to the owner: do not build C1.2 (S1a) as specified;** options (a)–(d) are in DECISION.md §5. Nothing was edited, built or started.
4. GL spy: dome **last among opaque draws in 69 / 69** frames, **0 F10 violations**, **0 opaque draws after the dome**, F9 flags false everywhere, positive controls 0 failures.

## 2. What was built (all under `shots/C1/`, allow-list clean)

| file | what |
|---|---|
| `tools/sky-patch.mjs` | in-page legacy / new pipelines of the sky dome. `new` = `legacy.clone()` with `uniforms` and `defines` pointed back at the original objects, **only** `vertexShader` (one added line `gl_Position.z = gl_Position.w;`) and `depthTest = true` changed, mesh `renderOrder` 1000. `mode("legacy"\|"new"\|"off")`; `verify()` reads the **compiled** dome program back; `hybrid("all"\|"floor"\|"pool")` diagnostic arms (legacy dome in the named non-main renders only, by wrapping `renderer.render`; localises a difference to a pass, **not a design**). Asserts the shader needle matched once and that the two materials differ only in `{_listeners, depthTest, uuid, vertexShader}`. |
| `tools/gl-spy.mjs` | records ONE complete R3F frame: every GL draw with **real state read at the draw** (DEPTH_TEST, DEPTH_WRITEMASK, DEPTH_FUNC, BLEND, DRAW_FRAMEBUFFER_BINDING, CURRENT_PROGRAM, VIEWPORT) and the three.js object/material that issued it (instance-level wrap of `renderBufferDirect`; no `onBeforeRender` touched); passes segmented **per framebuffer** at each depth clear, so the pool pass nested inside the main pass is handled. Frames are delimited by `renderer.info.reset()`. |
| `tools/s1a-spike.mjs` | the matrix runner: C1.0's 69 frames (ATR, EXT, NONE, FLT, RST; same names/queries/viewports, dust points hidden, fresh context per frame), arms `legacy1 → new → legacy2 → hybrid → hybridF → hybridP` in the **same page load**, spy per arm (except `legacy2`), positive controls per arm. |
| `tools/s1a-summary.py`, `tools/s1a-sheets.py` | per-arm pixel diffs against `legacy1`, classification, spy aggregates, heat-maps; zoomed crops and an overview sheet. `tools/frame-diff.py` (C1.0, unchanged) was also run. |
| `tools/s1a-ab.mjs`, `tools/s1a-ab-report.py`, `tools/s1a-ab-diag.py` | the interleaved timing: arms `L`, `N`, `O` (dome hidden), `L2` (A/A), `H`, `F`; order rotated every rep; 12 reps × 2 s; ms per drawn frame (C1.0 protocol). After the matrix and the main run the tools gained arm `G` (new dome, `depthFunc` GREATER: shades only covered pixels, timing only; `sky-patch.mjs` mode `"greater"`, `s1a-ab.mjs --arms=`); the default path is unchanged and `ab.json` / `ab-rst.json` come from the version without it. |
| `s1a-spike/` | `run1/` (the 69-frame matrix: 6 arm dirs, `spy/`, `heat/`, `sheets/`, `summary.txt/json`, `frame-diff-*.txt/json`, `manifest.json`), `timing/` (`ab.json/txt`, `ab-rst.json/txt`, machine state), `logs/`, `pilot/` (the one-frame pilot), `DECISION.md`, `README.md`, `evidence.sha256`. |

**No C1.0 tool or evidence file was modified.** Re-verified at the end of C1.1 with C1.0's own command: `shasum -a 256 -c shots/C1/evidence.sha256 | grep -v ': OK$'` printed nothing and all **705 / 705** entries are `OK`; the manifest file still hashes to `31f763b6016a3585804503e05bfd678e87262136ad9e3b5243a9d3f70bf9f786` and `C1_0_REPORT.md` to `bc4186718bcee76740cd799c44723bd86f0a4991750031f4572a56197b9eb490`, as recorded in C1.0. The eight C1.1 tools are new files next to the C1.0 tools; they are not in the C1.0 manifest (it records the C1.0 state) and are in the C1.1 manifest `shots/C1/s1a-spike/evidence.sha256` (every file of `s1a-spike/` except itself and its README, plus the eight tools; the report is left out, as in C1.0, and its SHA-256 is in the hand-off).

## 3. Review points taken from the Advisor before building (condensed record by the executor)

Positive control for the patch (a no-op also gives bitwise identity); clone then re-point uniforms/defines and diff the own properties; one finite `renderOrder` (1000) recorded; state read with `getParameter` at each draw, passes per framebuffer with nesting, dome identified by object identity; a hybrid arm to localise a difference rather than screen masks (bloom can spread a reflection change); watch for far-plane speckle (none seen: main pass identical); interleave `legacy / new / off / aa` in one page; do not edit C1.0 tools; separate manifest. The Advisor's replies are not reproducible from the transcript; this is the executor's record.

## 4. Visual and structural results (matrix: 69 frames × 6 arms, 1600×900 or 390×844, DSF 1)

Commands (sandbox off; server up): `node --no-warnings shots/C1/tools/s1a-spike.mjs --run=run1 --hybrid` → `python3 -I shots/C1/tools/s1a-summary.py shots/C1/s1a-spike/run1` → `python3 -I shots/C1/tools/s1a-sheets.py shots/C1/s1a-spike/run1 --overview EXT/high/exterior-gate,FLT/high/enter-5.5,RST/high/rst-r4-aperture-floor,EXT/high/exterior-3q`; `frame-diff.py` runs recorded in `run1/frame-diff-*.txt`.

| comparison | frames bitwise identical |
|---|---|
| `legacy2` vs `legacy1` (A/A inside one page, after the switch to new and back) | **69 / 69** |
| `legacy1` vs the C1.0 captures `baseline/captures/A` | **69 / 69** |
| `hybrid` (new in the main render, legacy in every other render) vs `legacy1` | **69 / 69** → the main pass is clean |
| `hybridF` (legacy only in the floor-mirror render) vs `legacy1` | 61 / 69 (the 8 others are the pool's ≤ 1/255 frames) |
| `hybridP` (legacy only in the pool render) vs `legacy1` | 47 / 69 |
| **`new` vs `legacy1`** | **43 / 69** (ATR 19 / 19 at all tiers; EXT 1/5 high, 1/5 medium, 4/5 low, 4/4 mobile-low; NONE 1/5, 1/5, 4/5; FLT high 2/4, mobile-low 4/4; RST 1/4 and 1/4) |

* **Floor mirror (the dominant source), 22 frames:** largest FLT `enter-5.5` 130,262 px (9.05 %), max 84/255, 61 px > 8/255; RST R4 38.4–38.6 k px, max 38–67/255, 304–305 px > 8/255; exterior-gate 13.9 k px, max 46; exterior-hero 787–796 px, max 33; exterior-entrance 5.3 k px, max 47. Visible as a band of the polished floor's reflection (overview sheet `run1/sheets/overview.png`, crops `run1/sheets/crop-*.png`, heat-maps `run1/heat/`). They occur exactly in frames whose camera is outside the hall (z > 18.6, when the dome joins layer 0 and the floor mirror draws it). The p99 of |Δ| (frame-diff.py) is ≤ 1 in every differing frame.
* **Pool reflector, 8 frames:** 1–26 px each, **max 1/255** (plan §6.2 predicted no change; confirmed to within 1/255 on ≤ 26 px).
* **Outside the C1.0 sky-influence mask:** 55 / 69 frames identical; 14 frames have 1–81 px outside it (4,044 in `enter-5.5`; 4,398 over the matrix). The differences are not strictly confined to the mask.
* **GL spy (state at each draw; 126 dome passes: main 69, pool and floor-mirror renders):** `new`: dome last among opaque in 69 / 69 frames, 0 opaque draws after it, DEPTH_TEST on and depthMask false in 126 / 126, `renderOrder` 1000, compiled `xyww` in 126 / 126; **F10: 0 violations** (every draw before the dome has DEPTH_TEST on and depthMask true); `legacy`: dome first in 69 / 69, DEPTH_TEST off, `renderOrder` −100, 3,574 opaque draws after it; same dome-pass viewport sequence and same total draw count in 69 / 69 frames; no override-material pass drew the dome.
* **Positive controls:** 0 failures over 69 frames × 3–6 arms; the diagnostic arms ran the pipeline each claims in 126 / 126 passes. **F9:** `reversedDepthBuffer === false`, `logarithmicDepthBuffer === false` in every arm of every frame and every timing page (tiers high / medium / low / mobile-low; pixel ratio 1, 1.5, 2). Page errors: 0.
* Not seen: far-plane speckle in the visible sky (the main pass is identical on all 69 frames).

## 5. Performance (same-page interleaved A/B; `timing/ab.txt`, `timing/ab-rst.txt`) [M]

12 reps × 2 s per arm, arm order rotated each rep, ms per drawn frame, vsync and frame limiter off. S = L − O in the same page (C1.0 figure in brackets). Medians; the first rep of every page is a warm-up outlier (`ab.txt` has a without-first-rep table; the medians barely move).

| config, shot | L ms | S ms (C1.0) | N: saving ms, share of S, reps faster | H (V-B) | F | A/A median / range |
|---|---|---|---|---|---|---|
| high 1×, exterior-hero | 5.259 | 1.057 (1.54) | **−0.042, −4 %, 0 / 12** | 0.017 | 0.008 | 0.077 / 0.443 |
| medium 2× (DPR 1.5), exterior-hero | 7.096 | 1.945 (2.17) | **−0.015, −1 %, 5 / 12** | 0.025 | 0.040 | 0.229 / 0.831 |
| high 2×, exterior-hero (extra) | 19.990 | 3.407 (1.73) | **−0.059, −2 %, 3 / 12** | 0.064 | 0.082 | 1.011 / 3.719 |
| high 1×, atrium-hero | 4.900 | 0.138 (−0.02) | +0.105, 11 / 12 | 0.101 | 0.120 | 0.009 / 0.673 |
| medium 2×, atrium-hero | 5.979 | 0.224 (0.26) | +0.153, 10 / 12 | 0.142 | 0.153 | 0.021 / 0.942 |
| high 2×, atrium-hero | 20.232 | 0.387 (0.07) | +0.149, 10 / 12 | 0.114 | 0.343 | 0.173 / 5.274 |
| high 1×, RST R1 pool graze (extra) | 7.950 | 1.295 | +0.085, 7 %, 8 / 12 | 0.063 | 0.060 | 0.115 / 0.742 |
| high 1×, RST R2 pool high (extra) | 9.585 | 2.577 | +0.041, 2 %, 9 / 12 | −0.018 | 0.133 | 0.475 / 1.475 |
| high 1×, RST R4 aperture/floor (extra) | 6.874 | 0.386 | +0.232, 65 %, 11 / 12 | 0.144 | 0.134 | 0.030 / 0.612 |

* **R2's ≥ 50 % target is not met on exterior-hero at either gated configuration (−4 %, −1 %).** At high 1× the new pipeline is slower than legacy in all 11 steady reps by 0.04 ms (0.8 % of the frame), inside the A/A range (0.23 ms without rep 0). C1-3 states that no result that increases rendering cost is acceptable.
* The C1.0 coverage arithmetic [A] allowed a saving of about half of S (cost-weighted covered fraction ≥ 55.9 %); the measurement does not realise it, and a **diagnostic arm** (`timing/ab-diag.txt`, run after the matrix) shows why. Arm `G` = the new dome with `depthFunc` GREATER, so it shades only the pixels geometry covers (timing only, never shown). High 1× exterior-hero, 10 reps: dome hidden O 4.264 ms; `L − O` **1.066**, `N − O` 1.113, `G − O` **1.181** ms; medium 2×: 2.283 / 2.218 / 2.430 ms. Shaded for real, covered pixels cost as much as visible ones, but today's order does not pay for them: **(N − O) + (G − O) = 2.29 ms is 2.15× `L − O`** (4.65 ms, 2.04× at medium 2×). So in today's order (dome first, depth test off, geometry over it) the covered fragments are already not shaded on this GPU **[I]** (consistent with the hidden-surface removal of Apple's tile-based GPUs; not verified with hardware counters). The cost-model hypothesis is contradicted. The S1a saving is therefore **GPU-dependent**: nil here, possibly real on a GPU that pays overdraw (not measured). The atrium saving (0.1–0.15 ms) is a separate small effect, not explained.
* `atrium-hero` and R4: S is below the A/A single-rep range, so the saving there is **structural evidence** (consistent sign, 10–11 / 12 reps), not a gated figure; the absolute amounts are 0.1–0.23 ms.
* Same-session S differs from C1.0 (high 1× 1.06 vs 1.54, high 2× 3.41 vs 1.73; medium 2× close): machine state differs between sessions (the Claude desktop app, WindowServer and a Claude helper were using 22–25 % / 15 % CPU when the timing started, load average 1.6 before and 2.5 after; `timing/uptime-*.txt`), so only the same-page arms are comparable.

## 6. Limitations and things not done

* Headless Chromium on one Apple GPU: relative figures, no device figure; a GPU that pays overdraw may behave differently (DECISION option (b)/(d)); the tile-based-GPU explanation of the nil saving is an inference from the `G` diagnostic, not a counter reading.
* The mechanism of the floor-mirror difference [I] (oblique near-plane clip no longer applies to the dome with `z := w`; blur carries it) is consistent with §6.2 but was not isolated by a separate experiment. The `hybrid*` arms localise it to the floor-mirror and pool renders; they do not explain it.
* One recorded GL frame per arm and shot (as the plan asks), not a long trace. Camera-dependent far-plane behaviour of the `xyww` dome (not clipped at 600) was not exercised: the C1.1 matrix has the dome ≤ ≈ 530 from every camera; SITE cameras are out of the C1.1 matrix.
* The spike measured the sky dome only. `renderer.info` (`__museumStats`): **calls and triangles are identical between `legacy1` and `new` on 69 / 69 frames**; `programs` is +1 (or +2 on frames whose dome is drawn into both the canvas and a render target) in the `new` arm, because the second dome program is compiled next to the legacy one, which stays in the program cache; that is an artefact of switching in one page, not a measure of C1.2's program count. `docs/`, `src/`, `scripts/`, `public/` and `assets-src/` are unchanged (allow-list check: clean). No Tripo call, no asset, the Models exhibition untouched.
* `run1/` is 270 MB (6 arms × 69 PNGs plus the spy JSON); it is evidence, not something that ships.

## 7. State at the stop

`museum-dev` was stopped (`preview_stop`, :3030 is free; the Browser pane was closed at the start). No server is running. `bash shots/C1/tools/allowlist-check.sh` was run last, after every write: **clean** (protected manifest verifies, no unexpected file). C1.0 manifest re-verified (705 / 705, §2). C1.1 manifest: `shots/C1/s1a-spike/evidence.sha256`. Three more tool changes happened after the matrix and the main timing run and are disclosed in §2 (arm `G`). **Stopped here: C1.2 and anything after it need the owner's separate approval.**
