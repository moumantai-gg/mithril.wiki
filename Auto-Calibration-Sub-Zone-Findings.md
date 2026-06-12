# Auto-Calibration Sub-Zone Findings

Observations from triaging auto-calibration behaviour on **sub-zone scenes** — dungeons, basements, interiors where the ORB+RANSAC locate primary (shipped in [mithril#1009](https://github.com/moumantai-gg/mithril/issues/1009)) gets too few Lowe survivors and the [mithril#1061](https://github.com/moumantai-gg/mithril/issues/1061) Sobel-padded-pyramid fallback drives the locate stage. Companion to [Legolas Calibration Findings](Legolas-Calibration-Findings) (which covers the world→texture-pixel transform under a *known-correct* locator); this page covers the locator + downstream behaviour when the input is sub-zone-style sparse.

**Last refreshed:** 2026-06-10, against a multi-zoom Hogan's corpus + outdoor working controls on engine `3.0.0.81+7c4d7623e6` → `3.0.0.82+1c3350381f` (commits straddle [#1124](https://github.com/moumantai-gg/mithril/pull/1124) detector observability + [#1118](https://github.com/moumantai-gg/mithril/pull/1118) synthesis-J observability shipping). Spec + plan landing the Mode-A fix: [mithril#1131](https://github.com/moumantai-gg/mithril/pull/1131) → [mithril#1070](https://github.com/moumantai-gg/mithril/issues/1070). Treat findings as **current best understanding, evolving** — small corpus, single user.

## TL;DR

- A **scale-dependent dense-wall-texture failure mode** is real, reproducible, and **monotonic in `1/scale`**: locator falls back to Sobel-padded-pyramid, recovers an `(origin, scale)` that's in the right basin (mid `fallbackNcc` ≈ 0.6–0.8) but is sub-pixel-to-1-2-px off everywhere. The detector pipeline ([mithril#1124](https://github.com/moumantai-gg/mithril/pull/1124)) registers every wall edge as "added content," they merge into one mega-blob covering most of the map interior, and real icons inside the bbox get classified as `Structure` and dropped. Synthesis-J scores this regime at `J ≈ 3.2` (vs `jMin = 8`).
- This is the regime [mithril#1070](https://github.com/moumantai-gg/mithril/issues/1070) was filed for and that [mithril#1132](https://github.com/moumantai-gg/mithril/pull/1132) shipped a "blur-aware Sobel template" against. **As of 2026-06-11 the blur-mismatch mechanism story is disproven** (see §Mode A — Mechanism, below). The wall-edge-band signature and the monotonicity-in-`1/scale` observation still stand; the *cause* is open and likely unrelated to blur. The constant-pixel translation error story from the spec §1.2 also stands as an observation, but its proposed mechanism (NCC peak flatness from blur mismatch) is unsupported by direct evidence.
- A **second failure mode** — solver-side rejection ("no geometrically-consistent fit") — exists independently of locator precision. The locator can produce a clean enough basin (07b looks reasonable) but the solver still can't find ≥4 inliers, typically because the reference pool for the sub-zone is sparse and cross-scene leaked from the aggregator parent. That track is [mithril#1116](https://github.com/moumantai-gg/mithril/issues/1116) territory, not #1070.
- A **third "basin completely wrong"** mode I initially hypothesised (scale=0.12, NCC<0.23, region ~96×96) turned out to be **log-replay-contaminated data**, not a real sub-zone failure — see §Data contamination. The underlying replay-suppression bug has since been fixed in [mithril#1130](https://github.com/moumantai-gg/mithril/pull/1130); the signature stays documented below as the canonical contamination shape, but new captures on post-#1130 builds shouldn't reproduce it.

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

### Mode A — Scale-dependent wall-edge-band registration error (#1070 regime)

**Two-scene corroboration**, both at high zoom, both showing the same synthesis-J score and the same 07b wall-edge-band signature:

| Bundle | algo | NCC | scale | bbox | inliers | J | 07b signature |
|---|---|---|---|---|---|---|---|
| Map_HogansKeepBasement-20260610-091533-358 | sobel-padded-pyramid | 0.614 | 0.776 | 795×795 | 4 (gateAccepted, residual 6.45 px saved) | **3.25** (verdict reject; gate accept; **disagree**) | dense wall-edge bands → 119,655-px `Structure` mega-blob, ate the 3 NPC pips |
| Map_GoblinDungeon_TopFloor-20260610-095806-692 | sobel-padded-pyramid | 0.669 | 0.660 | 528×528 | 3 (rejected: insufficient) | **3.18** (verdict reject; gate also rejects) | wall-edge bands prominent; `06-aligned-screenshot.png` confirms actual TopFloor dungeon |

**Three-zoom Hogan's monotonicity series** (collected via the manual capture hotkey at zoom-OUT, prior-zoom-IN, and max-zoom-IN — the spec PR's evidence corpus):

| Bundle | recovered `scale` | NCC | dev above-threshold | Icon-class blobs | Structure mega-blob area |
|---|---|---|---|---|---|
| `Map_HogansKeepBasement-…154134` (zoomed OUT) | **0.280** | 0.560 | **32.0%** of frame | **0** | 26,545 (covers everything) |
| `Map_HogansKeepBasement-…091533` (prior) | 0.776 | 0.614 | 22.0% | (4 solver-inliers) | 119,655 |
| `Map_HogansKeepBasement-…154213` (zoomed IN) | **0.940** | 0.761 | **11.2%** | **5** | 102,098 |

**Three points span the locator's scale range; deviation density, NCC, and Icon-class blob survival are all monotonic in `scale` — direction is OPPOSITE to what the [mithril#1070](https://github.com/moumantai-gg/mithril/issues/1070) body predicts.** High zoom is *better*, low zoom is *worse*.

**Mechanism (open as of 2026-06-11).** The locator's pixel-level translation error is approximately **constant in pixels** — that observation stands, and the texture-fraction-scales-as-`1/scale` story explains the wall-edge-band severity monotonicity. But the *cause* of the constant-pixel error is unknown:

- The blur-mismatch mechanism #1070 proposed (NCC peak flatness from template-side INTER_AREA over-blurring) was tested directly via signed autocorrelation-FWHM measurement on the Hogan's corpus and via direct eyeball check of `05-base-texture-resampled.png`. **Both disconfirm it.** The autocorrelation-FWHM measurement is content-confounded (texture is sparse long edges on black background, screenshot has those edges plus dense point-like icons / overlays — their autocorrelations differ in shape regardless of any blur). The texture is not visually fuzzy at any zoom level checked.
- Surviving candidate mechanisms (none verified): sub-pixel locator translation precision in `SobelMagnitudeHelpers.RefineLocationSubPixel`'s parabolic peak fit; scale-precision error in the same parabolic refinement; template-vs-screenshot background mismatch (template renders the map on black, screenshot composites on game world — Sobel response magnitudes at the outer boundary differ); icon / glyph / UI overlays in the screenshot the template doesn't predict; indoor low-feature-density making the Sobel fallback fundamentally coarser than ORB.

[mithril#1132](https://github.com/moumantai-gg/mithril/pull/1132) shipped the blur-aware σ curve from the disproven mechanism; the deployed code is a harmless no-op at moderate zoom (curve clamps to 0) and applies mechanistically-unjustified σ at deep zoom. Not actively wrong, not actively helpful. Follow-ups [#1133](https://github.com/moumantai-gg/mithril/issues/1133) / [#1134](https://github.com/moumantai-gg/mithril/issues/1134) closing not-planned. A fresh brainstorm is investigating real mechanism candidates.

**Verification target.** Dropped pending a real mechanism. The pre-#1132 baseline (Hogan's OUT at scale 0.28, deviation density ~32%) stays as the regression-floor: any future fix must not actively worsen that. The original "drop to ≤ 18%" bar from spec §3 D8 is dropped because the lever (#1132's σ curve) doesn't fix the mechanism.

**Out of scope for #1070** but relevant: raising `FallbackNccFloor` from its default 0.20 wouldn't catch the Hogan's prior-zoom case (NCC 0.614 ≫ 0.20). Synthesis-J's verdict would, but it's in Shadow mode by default — promoting it from `Shadow` to `Enabled` is the #1116 path-1 lever (gated on per-area thresholds because the default `nMin = 8` is unreachable for sub-zones whose entire ref pool is 8–11).

### Mode B — Solver-side rejection on a reasonable locator basin (#1116 territory)

| Bundle | algo | NCC | scale | bbox | outcome |
|---|---|---|---|---|---|
| Map_GoblinDungeon-20260610-095904-227 | sobel-padded-pyramid | 0.626 | 0.580 | 231×594 | rejected-solve — "no geometrically-consistent fit" |

`07b-foreground.png` shows roughly clean per-icon shapes (not wall-edge bands), and `fallbackNcc=0.626` is in the same band as Hogan's. The locator wasn't the problem on this attempt — the solver couldn't find ≥4 inliers from the detection set against the reference pool. This is the cross-scene-portal-leak / sparse-NPC-detection regime [mithril#1116](https://github.com/moumantai-gg/mithril/issues/1116) covers. **#1070's lever (blur-aware template) would not help this mode.**

Synthesis is `verdict = no_winner` because the solver produced no candidate to score.

## Data contamination caveat — log-replay-triggered spurious captures (historical, fixed in [#1130](https://github.com/moumantai-gg/mithril/pull/1130))

The 2026-06-10 corpus surfaced an **auto-calibration trigger bug** that contaminated diagnostic bundles: [`AutoCalibrationTrigger`](https://github.com/moumantai-gg/mithril/blob/main/src/Mithril.MapCalibration.Capture/AutoCalibrationTrigger.cs) subscribed to Arda's `AreaChanged` / `MapAssetChanged` at hosted-service start without gating on [`Arda.Hosting.IReplayProgress.ReplayComplete`](https://github.com/moumantai-gg/mithril/blob/main/src/Arda/Arda.Hosting/IReplayProgress.cs). During Player.log replay catch-up, past scene transitions re-emit through those events. The trigger captured whatever screenshot was currently on screen (typically the live scene the user was actually in) and ran the locator against the **replayed scene's** bundled texture. The screenshot/texture mismatch produced a noisy-local-minimum locator output with a distinctive signature.

**Fix shipped** in [mithril#1130](https://github.com/moumantai-gg/mithril/pull/1130). Post-fix builds gate trigger subscription on `IReplayProgress.ReplayComplete`. New captures collected on a post-#1130 Mithril should not reproduce the signature below; older captures sitting in `%LocalAppData%/Mithril/diagnostics/calibration/` from pre-fix Mithril builds may.

**Diagnostic signature of a replay-contaminated bundle** (kept for triage of historical bundles):

- `algorithm: "sobel-padded-pyramid"`
- `fallbackNcc < 0.30`
- very low `scale` (~0.12–0.14)
- tiny recovered `width`×`height` (e.g. 96×96, 56×143)
- `06-aligned-screenshot.png` shows content **from the wrong scene** (e.g. Eltibule overworld for a Goblin Dungeon-tagged bundle)
- bundles fire in a 0.3-second burst pattern, often seconds before the user's actual intended capture

Cross-session reproducibility (pre-fix): two independent capture sessions produced bundles with **identical** `scale=0.12 / NCC=0.228 / 96×96` numbers under the `GoblinDungeon_TopFloor` tag — same noisy local minimum on the same wrong-scene screenshot input.

**When triaging an older sub-zone bundle, always check `06-aligned-screenshot.png` first** to confirm the input matches the tag before drawing conclusions.

## Open questions / verification owed

| Question | Verification path |
|---|---|
| ~~Does `Map_GoblinDungeon_TopFloor-20260610-095806-692` (the Mode-A twin candidate) actually show TopFloor content in `06-aligned-screenshot.png`, or is it replay-contaminated?~~ | **Confirmed real** (2026-06-10): `06-aligned-screenshot.png` shows the actual TopFloor corridor structure + locked portal icon + circular pip + patterned chamber. Mode A has 2 corroborated data points. |
| ~~Is the Mode-A failure monotonic in zoom level? (Does the wall-edge-band severity scale with recovered scale?)~~ | **Confirmed monotonic** (2026-06-10) — but in the OPPOSITE direction from the #1070 issue body's prediction. Three-zoom Hogan's series at scale 0.28 / 0.78 / 0.94 gives deviation-density 32% / 22% / 11%; NCC 0.560 / 0.614 / 0.761; Icon-class blob count 0 / 4-solver-inliers / 5. High zoom is better; low zoom is worse. See §Mode A for the mechanism (constant-pixel translation error, fractional in `1/scale`). |
| Does Mode-A reproduce on a third dungeon scene with similar texture density? | Capture one of: Khyruleks Crypt, Wolf Cave, Boarded Up Basement. Look for wall-edge-band `07b`. (Goblin Dungeon TopFloor at scale 0.66 corroborates Mode A; this question asks whether another scene with different wall texture characteristics also produces the regime.) |
| ~~What's the precision target for #1070? "Wall-edge bands collapse to per-icon blobs" is qualitative — what's the quantifiable floor?~~ | **Moot as of 2026-06-11** — the spec's lever (blur-aware σ curve) doesn't fix the mechanism. Pre-#1132 baseline (~32% at scale 0.28) is the regression floor; original 18% target dropped. |
| What's the actual mechanism behind Mode A's constant-pixel translation error, now that the blur-mismatch hypothesis is disproven? | Open as of 2026-06-11. Candidate mechanisms in §Mode A above. A fresh brainstorm is investigating. |

## Cross-references

- [mithril#1070](https://github.com/moumantai-gg/mithril/issues/1070) — renderer-blur-aware template (Mode A fix); body hypothesis-direction is corrected by [mithril#1131](https://github.com/moumantai-gg/mithril/pull/1131)
- [mithril#1131](https://github.com/moumantai-gg/mithril/pull/1131) (shipped) — spec + plan for #1070's blur-aware template. The §1.1 corpus is still canonical; the §1.2 mechanism story (blur mismatch) was disproven 2026-06-11 — see §Mode A.
- [mithril#1132](https://github.com/moumantai-gg/mithril/pull/1132) (shipped) — implementation of the blur-aware template. Mechanism story disproven post-merge; code stays as a configuration knob.
- [mithril#1133](https://github.com/moumantai-gg/mithril/issues/1133) (closed) — σ-curve residual gate failure; closed not-planned after methodology disconfirmation.
- [mithril#1134](https://github.com/moumantai-gg/mithril/issues/1134) (closed) — per-attempt online σ estimation; closed not-planned same root reason as #1133.
- [mithril#1130](https://github.com/moumantai-gg/mithril/pull/1130) (shipped) — replay-suppression for `AutoCalibrationTrigger`; closes the §Data contamination signature on new captures
- [mithril#1061](https://github.com/moumantai-gg/mithril/issues/1061) (shipped) — Sobel-padded-pyramid sparse-locate fallback (the cascade Mode A drops into)
- [mithril#1116](https://github.com/moumantai-gg/mithril/issues/1116) — Hogan's Basement cal-quality umbrella; Mode B (solver-side rejection) territory; synthesis-J Shadow → Enabled promotion lever
- [mithril#1117](https://github.com/moumantai-gg/mithril/pull/1118) (shipped) — synthesis-J shadow-mode observability; the `J ≈ 3` reading depends on this surface
- [mithril#1123](https://github.com/moumantai-gg/mithril/pull/1124) (shipped) — detector-pipeline observability; `07b-foreground.png` is its load-bearing artifact
- [mithril#1009](https://github.com/moumantai-gg/mithril/issues/1009) (shipped) — ORB+RANSAC locate primary that fails on sub-zone inputs
- [Legolas Calibration Findings](Legolas-Calibration-Findings) — companion page on the world→texture-pixel transform under a known-correct locator
