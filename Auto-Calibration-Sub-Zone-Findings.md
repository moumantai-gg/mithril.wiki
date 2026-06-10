# Auto-Calibration Sub-Zone Findings

Observations from triaging auto-calibration behaviour on **sub-zone scenes** — dungeons, basements, interiors where the ORB+RANSAC locate primary (shipped in [mithril#1009](https://github.com/moumantai-gg/mithril/issues/1009)) gets too few Lowe survivors and the [mithril#1061](https://github.com/moumantai-gg/mithril/issues/1061) Sobel-padded-pyramid fallback drives the locate stage. Companion to [Legolas Calibration Findings](Legolas-Calibration-Findings) (which covers the world→texture-pixel transform under a *known-correct* locator); this page covers the locator + downstream behaviour when the input is sub-zone-style sparse.

**Last refreshed:** 2026-06-10, against a 6-bundle corpus on engine `3.0.0.81+7c4d7623e6` → `3.0.0.82+1c3350381f` (commits straddle [#1124](https://github.com/moumantai-gg/mithril/pull/1124) detector observability + [#1118](https://github.com/moumantai-gg/mithril/pull/1118) synthesis-J observability shipping). Treat findings as **current best understanding, evolving** — small corpus, single user.

## TL;DR

- A **high-zoom dense-wall-texture failure mode** is real and reproducible: locator falls back to Sobel-padded-pyramid, recovers an `(origin, scale)` that's in the right basin (mid `fallbackNcc` ≈ 0.6–0.7) but is sub-pixel-to-1-2-px off everywhere. The detector pipeline ([mithril#1124](https://github.com/moumantai-gg/mithril/pull/1124)) registers every wall edge as "added content," they merge into one mega-blob covering most of the map interior, and real icons inside the bbox get classified as `Structure` and dropped. Synthesis-J scores this regime at `J ≈ 3.2` (vs `jMin = 8`).
- This is the regime [mithril#1070](https://github.com/moumantai-gg/mithril/issues/1070) was filed for: renderer-blur-aware template blur to sharpen the NCC peak and tighten registration. The 2026-06-10 corpus reproduces it on Hogan's Basement (J=3.25) and probably on Goblin Dungeon TopFloor (J=3.18) — the second data point needs `06-aligned-screenshot.png` verification (see §Open questions).
- A **second failure mode** — solver-side rejection ("no geometrically-consistent fit") — exists independently of locator precision. The locator can produce a clean enough basin (07b looks reasonable) but the solver still can't find ≥4 inliers, typically because the reference pool for the sub-zone is sparse and cross-scene leaked from the aggregator parent. That track is [mithril#1116](https://github.com/moumantai-gg/mithril/issues/1116) territory, not #1070.
- A **third "basin completely wrong"** mode I initially hypothesised (scale=0.12, NCC<0.23, region ~96×96) turned out to be **log-replay-contaminated data**, not a real sub-zone failure — see §Data contamination.

## Verification surfaces

Per-attempt bundle under `%LocalAppData%/Mithril/diagnostics/calibration/<scene>-<timestamp>-<outcome>/`. The three files that answer "what failed and at which stage":

| File | Tells you |
|---|---|
| `07b-foreground.png` ([mithril#1123](https://github.com/moumantai-gg/mithril/pull/1124)) | The locator stage's per-pixel registration quality. **Clean = isolated per-icon blobs on a near-empty black background. Broken = wall edges traced everywhere as wide bands.** Wall-edge bands are the canonical signature of sub-pixel-to-low-px registration error. |
| `09-projection-overlay.png` | The end-to-end visible result: reference landmarks projected to texture pixels through the saved cal. **Clean = green crosses land on visible icon glyphs. Broken = green crosses in fog-of-war regions or off the map.** This is what the user sees in the overlay. |
| `01-attempt.json.synthesis.j` ([mithril#1117](https://github.com/moumantai-gg/mithril/pull/1118)) | Geometric self-consistency score under the recovered cal. `J ≥ 8` matches outdoor working baselines (Serbule 23.4, Eltibule 16.5). `J ≈ 3` is the wall-edge-band regime. `J = null + verdict = "no_winner"` means the solver couldn't produce a candidate to score at all. |

`01-attempt.json.locatorBest` carries the per-attempt `algorithm` (`orb-lowe` for outdoor success, `sobel-padded-pyramid` for sub-zone fallback), `fallbackNcc` (the fallback's confidence — `null` when ORB primary won), `scale`, and the recovered bbox.

## What "success" looks like

Two outdoor accepted bundles from 2026-06-10 are the **reference baseline** for clean `07b-foreground.png` and `09-projection-overlay.png` shape:

| Scene | Algorithm | inliers | residualPx | synthesis J | `07b-foreground` shape |
|---|---|---|---|---|---|
| Map_AreaSerbule | orb-lowe | 611 / 621 (ratio 0.984) | 0.665 | 23.4 (refsAboveHalf 24) | ~30 discrete small per-icon blobs on near-empty black |
| Map_AreaEltibule | orb-lowe | 266 / 284 (ratio 0.937) | 0.745 | 16.5 (refsAboveHalf 15) | ~30 discrete small per-icon blobs on near-empty black |

In both, ORB primary finds hundreds of features, RANSAC converges to sub-pixel residual, synthesis-J scores well above floor, and the detector's `07b-foreground.png` is dominated by small per-icon dots — not bands.

## Known failure modes (sub-zone)

### Mode A — High-zoom wall-edge-band registration error (#1070 regime)

| Bundle | algo | NCC | scale | bbox | inliers | residualPx | J | 07b signature |
|---|---|---|---|---|---|---|---|---|
| Map_HogansKeepBasement-20260610-091533-358 | sobel-padded-pyramid | 0.614 | 0.776 | 795×795 | 4 (gateAccepted) | 6.45 (saved) | **3.25** (verdict reject; gate accept; **disagree**) | dense wall-edge bands → 119,655-px `Structure` mega-blob, ate the 3 NPC pips |
| Map_GoblinDungeon_TopFloor-20260610-095806-692 | sobel-padded-pyramid | 0.669 | 0.660 | 528×528 | 3 (rejected: insufficient) | n/a | **3.18** (verdict reject; gate also rejects) | wall-edge bands prominent — needs `06-aligned-screenshot.png` confirmation it isn't replay-contaminated |

**Signature.** Both share: high zoom (scale ≥ 0.66), mid-to-decent fallback NCC (0.6–0.7), prominent wall-edge bands in `07b-foreground.png`, synthesis-J ≈ 3 (well below jMin=8). The Hogan's case shows that synthesis-J's `disagree = true` flag flips on attempts where the legacy gate accepts and synth would reject — exactly this regime.

**On-paper fix.** [mithril#1070](https://github.com/moumantai-gg/mithril/issues/1070): model PG's renderer-applied blur kernel as a function of recovered scale, apply matched Gaussian to the template after resize but before final-stage matchTemplate. Sharpens the NCC peak; sub-pixel refinement converges tighter. Verification surface: `07b-foreground.png` should collapse from "every wall edge traced" toward "Serbule-shape" per-icon blobs, and synthesis-J should rise from ~3 toward the working-cal band (≥ 8).

**Out of scope for #1070** but relevant: if the texture-frame cal is structurally noisy beyond what blur modeling fixes, raising `FallbackNccFloor` from its default 0.20 wouldn't catch Hogan's (NCC 0.614 ≫ 0.20). Synthesis-J's verdict would — promoting it from `Shadow` to `Enabled` is the #1116 path-1 lever (gated on per-area thresholds because the default `nMin = 8` is unreachable for sub-zones whose entire ref pool is 8–11).

### Mode B — Solver-side rejection on a reasonable locator basin (#1116 territory)

| Bundle | algo | NCC | scale | bbox | outcome |
|---|---|---|---|---|---|
| Map_GoblinDungeon-20260610-095904-227 | sobel-padded-pyramid | 0.626 | 0.580 | 231×594 | rejected-solve — "no geometrically-consistent fit" |

`07b-foreground.png` shows roughly clean per-icon shapes (not wall-edge bands), and `fallbackNcc=0.626` is in the same band as Hogan's. The locator wasn't the problem on this attempt — the solver couldn't find ≥4 inliers from the detection set against the reference pool. This is the cross-scene-portal-leak / sparse-NPC-detection regime [mithril#1116](https://github.com/moumantai-gg/mithril/issues/1116) covers. **#1070's lever (blur-aware template) would not help this mode.**

Synthesis is `verdict = no_winner` because the solver produced no candidate to score.

## Data contamination caveat — log-replay-triggered spurious captures

The 2026-06-10 corpus surfaced an **auto-calibration trigger bug** that contaminates diagnostic bundles: [`AutoCalibrationTrigger`](https://github.com/moumantai-gg/mithril/blob/main/src/Mithril.MapCalibration.Capture/AutoCalibrationTrigger.cs) subscribes to Arda's `AreaChanged` / `MapAssetChanged` at hosted-service start without gating on [`Arda.Hosting.IReplayProgress.ReplayComplete`](https://github.com/moumantai-gg/mithril/blob/main/src/Arda/Arda.Hosting/IReplayProgress.cs). During Player.log replay catch-up, past scene transitions re-emit through those events. The trigger captures whatever screenshot is currently on screen (typically the live scene the user is actually in) and runs the locator against the **replayed scene's** bundled texture. The screenshot/texture mismatch produces a noisy-local-minimum locator output with a distinctive signature.

**Diagnostic signature of a replay-contaminated bundle:**

- `algorithm: "sobel-padded-pyramid"`
- `fallbackNcc < 0.30`
- very low `scale` (~0.12–0.14)
- tiny recovered `width`×`height` (e.g. 96×96, 56×143)
- `06-aligned-screenshot.png` shows content **from the wrong scene** (e.g. Eltibule overworld for a Goblin Dungeon-tagged bundle)
- bundles fire in a 0.3-second burst pattern, often seconds before the user's actual intended capture

Cross-session reproducibility: two independent capture sessions produced bundles with **identical** `scale=0.12 / NCC=0.228 / 96×96` numbers under the `GoblinDungeon_TopFloor` tag — same noisy local minimum on the same wrong-scene screenshot input.

**When triaging a sub-zone bundle, always check `06-aligned-screenshot.png` first** to confirm the input matches the tag before drawing conclusions. The replay-suppression fix is tracked separately; until it ships, any sub-zone bundle with the signature above should be moved aside, not analysed.

## Open questions / verification owed

| Question | Verification path |
|---|---|
| ~~Does `Map_GoblinDungeon_TopFloor-20260610-095806-692` (the Mode-A twin candidate) actually show TopFloor content in `06-aligned-screenshot.png`, or is it replay-contaminated?~~ | **Confirmed real** (2026-06-10): `06-aligned-screenshot.png` shows the actual TopFloor corridor structure + locked portal icon + circular pip + patterned chamber. Mode A has 2 corroborated data points. |
| Is the Mode-A failure monotonic in zoom level? (Does the wall-edge-band severity scale with recovered scale?) | Capture Hogan's Basement at three different in-game zoom levels (scale ≈ 0.30, 0.55, 0.80). Compare `07b-foreground.png` and synthesis-J `J` across them. |
| Does Mode-A reproduce on a third dungeon scene with similar texture density? | Capture one of: Khyruleks Crypt, Wolf Cave, Boarded Up Basement. Look for wall-edge-band `07b`. |
| What's the precision target for #1070? "Wall-edge bands collapse to per-icon blobs" is qualitative — what's the quantifiable NCC / synthesis-J / `aboveThresholdCount` floor? | Once #1070 ships, re-capture Hogan's and measure. Pre-fix: Hogan's `aboveThresholdCount` ≈ 129,734 / 587,205 ≈ 22%. Post-fix target: closer to Serbule's shape (small per-icon foreground only). |

## Cross-references

- [mithril#1070](https://github.com/moumantai-gg/mithril/issues/1070) — sub-pixel scale precision via renderer-blur-aware template blur (the on-paper fix for Mode A)
- [mithril#1061](https://github.com/moumantai-gg/mithril/issues/1061) (shipped) — Sobel-padded-pyramid sparse-locate fallback (the cascade Mode A drops into)
- [mithril#1116](https://github.com/moumantai-gg/mithril/issues/1116) — Hogan's Basement cal-quality umbrella; Mode B (solver-side rejection) territory
- [mithril#1117](https://github.com/moumantai-gg/mithril/pull/1118) (shipped) — synthesis-J shadow-mode observability; the `J ≈ 3` reading depends on this surface
- [mithril#1123](https://github.com/moumantai-gg/mithril/pull/1124) (shipped) — detector-pipeline observability; `07b-foreground.png` is its load-bearing artifact
- [mithril#1009](https://github.com/moumantai-gg/mithril/issues/1009) (shipped) — ORB+RANSAC locate primary that fails on sub-zone inputs
- [Legolas Calibration Findings](Legolas-Calibration-Findings) — companion page on the world→texture-pixel transform under a known-correct locator
