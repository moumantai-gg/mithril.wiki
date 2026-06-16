# Map Auto-Calibration Engine

Architecture reference for Mithril's map auto-calibration ("autocal") subsystem — the headless pipeline that turns a screenshot of the in-game map plus the area's base texture into a saved `WorldToTextureCalibration`. Companion to [Auto-Calibration Sub-Zone Findings](Auto-Calibration-Sub-Zone-Findings) (failure-mode triage notebook) and [Legolas Calibration Findings](Legolas-Calibration-Findings) (the world→texture-pixel transform under a known-correct cal). This page is the **"how does it actually work"** map; the Findings pages are the **"why is this scene broken"** notebooks.

Audience: a developer or agent who has read the project README + `CLAUDE.md` and wants the pipeline shape before grepping. Not a how-to-use guide.

## 1. Why it exists

Autocal replaces the legacy manual wizard. It runs continuously in the background (triggered on zone transition / drift-check) and produces per-area calibrations from a captured screenshot of the in-game map plus the area's CDN-published base texture. The output is a `WorldToTextureCalibration` (origin + scale + rotation, a global isotropic similarity per [Legolas Calibration Findings](Legolas-Calibration-Findings)) saved through `IMapCalibrationService.SaveUserRefinement` — but **only** when the confidence gate accepts. Reject paths keep the prior cal and surface a "preparing map / can't calibrate" reason; nothing wrong ever lands in `refinements.json`.

The engine is fail-soft everywhere: every stage's "couldn't" path safe-degrades (skip the mask, skip the pyramid, return null detection set) so the gate is the single accept point.

## 2. Pipeline layers

```
zone change / drift check
    │
    ▼
┌──────────────────────────────────────────────────────────────────┐
│ AutoCalibrationEngine  (Mithril.MapCalibration.Capture)          │
└─────────┬────────────────────────────────────────────────────────┘
          │ 1. Resolve area + game window + map bbox
          │ 2. BitBlt capture under the blanked overlay
          │ 3. Refine map sub-rect
          │     (ORB primary  →  Sobel-padded-pyramid fallback)
          │     ↳ (tx, ty, scale) of map texture inside the screenshot
          │
          │ 4. Resolve SceneClass via FloorBoundaryMaskCache
          │     (alpha-coverage of base texture → Indoor / Outdoor)
          │ 5. Resolve SceneCalibrationProfile.For(sceneClass)
          │
          │ 6. Build deviation mask
          │     ├─ FloorBoundaryMaskCache.GetOrCompute(areaKey)
          │     │      alpha → edge → dilate by BoundaryDilationPx
          │     └─ FogOfWarDetector.Detect(screenshot)
          │            local-variance + luminance window
          │     → DeviationMaskCombiner.Combine(boundary, fog)
          │
          ▼
┌──────────────────────────────────────────────────────────────────┐
│ MapCalibrationSolveEngine.Solve(DetectionRequest)                │
│   (Mithril.MapCalibration.Detection — BCL-only)                  │
│                                                                  │
│   for orientation in {0°, 180°}:                                 │
│     ┌── DeviationBlobCalibrationDetector ─────────────────────┐  │
│     │  ① LocalNccDeviation.DeviationMap                       │  │
│     │       (per-pixel 1 − NCC, integral images, addedOnly,   │  │
│     │        optional MinLumaForDeviation pre-gate)           │  │
│     │  ② threshold dev ≥ devThr → bool[] fg                   │  │
│     │  ③ rim-mask subtract     (DeviationFloodRimMask)        │  │
│     │  ④ deviation-mask subtract  (boundary ∪ fog)            │  │
│     │  ⑤ morph-open  (radius from profile, default 0)         │  │
│     │  ⑥ morph-close (radius 1)                               │  │
│     │  ⑦ 8-connected components → BlobFeat list               │  │
│     │  ⑧ Classify  → Noise / Icon / Fog / Structure           │  │
│     │  ⑨ peak-luma pre-filter  (Indoor: MinPeakLuma)          │  │
│     │  ⑩ per-blob NCC vs IconTemplateSet → TypedDetection     │  │
│     └──────────────────────────────────────────────────────────┘  │
│                                                                  │
│     TypeAwareRansacSolver.SolveTopK                              │
│       same-type pool, RansacInlierPx, RansacIterations           │
│                                                                  │
│   pick best of {0°, 180°} by synthesis-J (shadow today)          │
└─────────┬────────────────────────────────────────────────────────┘
          │
          ▼
   CalibrationConfidenceGate     (12 px / 4 inliers)
          │
   accept → IMapCalibrationService.SaveUserRefinement
   reject → keep prior cal + surface reason
          │
          ▼
   FilesystemCalibrationAttemptBundleSink (always — success and failure)
```

The contract between layers is `DetectionRequest` (screenshot + base texture + aligned crop + per-area references + optional deviation mask + raw BGRA) → `CalibrationSolveResult`. Capture is on one side of that contract, the solver is on the other.

## 3. Key projects + types

| Project | Targets | Carries |
|---|---|---|
| `Mithril.MapCalibration.Detection` | `net10.0-windows`, BCL-only (no `System.Drawing`, no AssetsTools) | The whole detect→solve→gate pipeline as pure functions over `GrayImage` / `float[]` / `bool[]`. `LocalNccDeviation`, `DeviationBlobDetector`, `DeviationBlobCalibrationDetector`, `Internal/FloorBoundaryMaskCache`, `Internal/DeviationMaskCombiner`, `Internal/FogOfWarDetector`, `TypeAwareRansacSolver`, `MapCalibrationSolveEngine`, `SceneClass`, `SceneCalibrationProfile`, `MapCalibrationDetectorOptions`. |
| `Mithril.MapCalibration` | `net10.0`, BCL-only | The shared world↔texture↔overlay coordinate types (`WorldToTextureCalibration`, `MapRect`, `LandmarkReference`, `CanonicalAssetHashes`) and the `IMapCalibrationService` save-side seam. |
| `Mithril.MapCalibration.Capture` | `net10.0-windows`, WPF + Win32 | The capture orchestrator. `AutoCalibrationEngine` (per-attempt driver), `BitBltScreenCapture`, `Win32GameWindowLocator`, `MapCaptureRegionProvider`, `MapBboxDrawController` (the overlay-blank step), `ReferenceDataAreaReferenceProvider`, and the `Diagnostics/FilesystemCalibrationAttemptBundleSink`. |

The decoder-free guarantee for `src/**` (`asset_decoding_out_of_process_sidecar`) is enforced here — base-texture and icon-template pixels come from `IBaseTextureProvider` / `IIconTemplateProvider`, both of which read from an out-of-process sidecar's cache; the Detection project does not link AssetsTools.NET or `System.Drawing`.

## 4. Scene-class profile

PG ships outdoor zones (Serbule / Eltibule / Kur — fully opaque base texture) and indoor zones (Hogan's basement / GoblinDungeon / Cave* — base texture is mostly transparent with opaque floor regions). Outdoor and indoor are structurally different scenes for the detector: outdoor has high terrain entropy and low-frequency icons; indoor has a flat dark floor with bright high-frequency icons over alpha-zero off-map regions. One universal knob set (`RenderSizePx=16`, `LowNcc=0.5`, `BlobOpts.MaxAspect=2.5`, …) tuned on the outdoor gate-study (mithril#897) admits floor-texture noise as Icon-class blobs indoors and rejects real NPC pips. The engine acknowledges this divergence at the masking + locator layers (the rim mask and the ORB→Sobel fallback) but, pre-mithril#1155, ignored it at the detection-parameter layer.

The fix is a profile axis the dispatcher reads per attempt:

- **`SceneClass`** (`enum { Outdoor=0, Indoor=1 }`) — classification of the scene from its base-texture alpha shape.
- **`FloorBoundaryMaskCache.GetSceneClass(mapAssetKey)`** — resolves the class. Reads alpha through `IBaseTextureProvider.TryGetTextureAlpha`, computes `opaqueFraction = count(alpha ≥ 128) / (w × h)`, and labels the scene `Outdoor` when `opaqueFraction ≥ SceneClassOpaqueFractionThreshold` (default `0.95`) else `Indoor`. Cached alongside the boundary mask itself — the alpha load is one pass that yields both. Fail-soft: when alpha is unavailable the classifier returns `Outdoor` (which carries today's universal constants, so safe-degrade is byte-identical to pre-#1163).
- **`SceneCalibrationProfile.For(sceneClass)`** — dispatcher. Returns a `readonly record struct` bundling the detection knobs that diverge between profiles. Currently `BlobOptions`, `MorphOpenRadiusPx`, and `MinLumaForDeviation`; spec §5.1 and the plan reserve future fields (`RenderSizePx`, `LowNcc`, `TypeFloor`, `RansacInlierPx`, synthesis-J formulas) for later phases — they land alongside their actual divergence, not speculatively.

Outdoor's profile is today's universal constants verbatim. Indoor's profile relaxes `MaxAspect 2.5 → 2.7` and `MinSolidity 0.35 → 0.30` (recovers real Indoor glyphs that fail Outdoor's tighter shape gates), turns on `MinPeakLuma = 0.7` (suppresses the residual floor-noise Icon-class blobs that survive the relaxed shape gates), and turns on `MinLumaForDeviation = 200` (gates dim floor pixels OUT of the NCC computation on the screenshot side only, severing the overlapping deviation halos of near-coincident bright NPC pips). The dispatcher is a 2-arm `switch` with an `_ → Outdoor` fall-through; adding a third class (`Cave`, `Subterranean`, …) requires explicitly adding a `case` per the project memory's [switch-as-registry smell](https://github.com/moumantai-gg/mithril/blob/main/CLAUDE.md) guidance.

## 5. Diagnostic bundle

Every attempt — success **and** failure — writes a per-attempt diagnostic bundle to:

```
%LocalAppData%\Mithril\diagnostics\calibration\<Map_X>-<yyyyMMdd-HHmmss-fff>-<outcome>\
```

`<outcome>` is the engine's verdict (`accepted`, `rejected-solve-insufficient-inliers`, `rejected-gate`, `rejected-locator`, `preparing-assets`, …). The directory is the triager's microscope; the same file inventory exists across success and failure so failures can be compared like-for-like against a known-good baseline.

File inventory (in pipeline order):

| File | Contents |
|---|---|
| `01-attempt.json` | The structured attempt record. Outcome, area key, scene class + opaque fraction, profile used, locator best (algorithm / NCC / scale / bbox), synthesis-J score + verdict, gate decision, list of file refs to everything below. Schema-versioned. |
| `02-screenshot-raw.png` | Raw BGRA capture under the blanked overlay. |
| `03-screenshot-gray.png` | Grayscale conversion fed into the locator + deviation map. |
| `04-maprect.json` | The map sub-rect (origin + size + texture dims) the locator recovered. |
| `05-base-texture-resampled.png` | The area's base texture, resampled to the locator-recovered scale. Diff this against `06`. |
| `06-aligned-screenshot.png` | The screenshot crop, aligned to `05`. Same dimensions. Eyeballing 05 vs 06 is the locator-residual check. |
| `07-deviation.png` | The per-pixel `1 − NCC` deviation map. Bright = "screenshot has structure here that the texture doesn't" (icon candidate). |
| `07a-deviation-mask.png` | The OR-combined boundary + fog mask the engine fed into the detector (`DetectionRequest.DeviationMask`). Bright = masked-out. Omitted when masking was disabled or both sources contributed nothing. |
| `07b-foreground.png` / `07b-r180-foreground.png` | The post-threshold `fg` boolean, per orientation pass. **Clean = isolated per-icon dots on near-black. Wall-edge bands = locator off / mask incomplete.** The canonical Mode-A signature. |
| `07c-rim-mask.png`, `07c-synth-rim-mask.png` (+ r180) | The `DeviationFloodRimMask` for the blob-detection pipeline and the synthesis-J pipeline respectively. |
| `07d-morphed.png` (+ r180) | The `fg` buffer after morph-open + morph-close — the input to connected-components. |
| `07e-blob-classification.png` (+ r180) | False-coloured per-blob `BlobClass` label (Noise / Icon / Fog / Structure). One picture for "did this blob get classified right." |
| `08-detections.png` | The final typed detections projected back onto the screenshot. |
| `09-projection-overlay.png` | The end-to-end visible result: reference landmarks projected to texture pixels through the saved cal. Green crosses on real glyphs = good; green crosses in fog = bad. **This is what the user would see in the overlay.** |
| `10-detections.json` | Final typed detection list — per detection: blob ordinal, type, score, position. |
| `10b-blob-template-scores.json` | Per-blob NCC score against every icon template. The "why did this blob type the way it did" record. |
| `10c-blob-pipeline.json` | Per-stage observability: deviation stats, rim-mask coverage, deviation-mask coverage, morph in/out counts, per-comp classification (every comp, not just Icons). The triage starting point. |
| `recovered-calibration.json` | The transform that would land in `refinements.json` if the gate accepts. |

Bundle writes are wrapped in a top-level `try { … } finally { sink.Write(attempt); }` so the sink receives the partial context even on exception or cancellation — a half-finished attempt is still useful to triage.

## 6. Knob inventory

This is not the spec — it's the cheat-sheet for "what are these called and where do they live." For *why* a knob is set to a given value, follow the link in the right column to the measurement doc.

| Knob | Default | Lives in | Gates |
|---|---|---|---|
| `RenderSizePx` | 16 | `AutoCalibrationEngine` const | The empirical icon render size in screenshot pixels; `BlobOpts` ranges are tuned to it. ([measurement](https://github.com/moumantai-gg/mithril/blob/main/docs/planning/calibration-1155-scene-class-profile/measurements/indoor-render-size.md)) |
| `LowNcc` | 0.5 | `AutoCalibrationEngine` const | `dev ≥ 1 − LowNcc` is the per-pixel "this differs from baseline" threshold. |
| `TypeFloor` | 0.80 | `AutoCalibrationEngine` const | Per-blob template-NCC floor; below it the blob doesn't get a type. |
| `BlobOpts.MinArea` | 12 | `SceneCalibrationProfile.BlobOptions` (both profiles) | Smaller blobs are `Noise`. |
| `BlobOpts.MaxIconArea` | 900 | profile, both | Larger blobs split into `Fog` / `Structure`. |
| `BlobOpts.MinSolidity` | Outdoor 0.35 / Indoor 0.30 | profile | Below-threshold blobs are `Noise`. Indoor relaxes to recover borderline glyphs. ([measurement](https://github.com/moumantai-gg/mithril/blob/main/docs/planning/calibration-1155-scene-class-profile/measurements/indoor-recall-stage-attribution.md)) |
| `BlobOpts.MaxAspect` | Outdoor 2.5 / Indoor 2.7 | profile | Long blobs are `Noise` / `Structure`. Indoor relaxes for the aspect-2.56 PG glyph. ([measurement](https://github.com/moumantai-gg/mithril/blob/main/docs/planning/calibration-1155-scene-class-profile/measurements/indoor-recall-stage-attribution.md)) |
| `BlobOpts.MinPeak` | 0.7 | profile, both | Minimum *deviation* peak (a derived signal). |
| `BlobOpts.MinPeakLuma` | Outdoor `null` / Indoor 0.7 | profile | Minimum *raw BGRA* luma peak in the blob's bbox. Indoor-only post-classification gate that drops floor-noise Icon-class blobs. ([measurement](https://github.com/moumantai-gg/mithril/blob/main/docs/planning/calibration-1155-scene-class-profile/measurements/indoor-peak-luma-threshold.md)) |
| `MorphOpenRadiusPx` | both 0 | profile | Square-element morph-open kernel half-radius. Disabled in v1 (Phase 2.5 sweep found no `(open, close)` combo splits the canonical IconB+C merge). Carrier shipped for future re-enable. ([measurement](https://github.com/moumantai-gg/mithril/blob/main/docs/planning/calibration-1155-scene-class-profile/measurements/indoor-recall-phase-2.5-morph-open.md)) |
| `MinLumaForDeviation` | Outdoor 0 / Indoor 200 | profile | Pre-deviation luma threshold inside `LocalNccDeviation.DeviationMap`. Screenshot pixels below the byte threshold are zeroed before the integral image — severs deviation halos of bright near-coincident icons connected by a dim floor. Screenshot side only; touching the texture side regresses recall to zero. ([measurement](https://github.com/moumantai-gg/mithril/blob/main/docs/planning/calibration-1155-scene-class-profile/measurements/indoor-pre-deviation-luma-threshold.md)) |
| `BoundaryDilationPx` | 8 | `MapCalibrationDetectorOptions` (global) | Radius the alpha-edge band gets dilated to before becoming the boundary mask. Absorbs locator residual + AA edge + fog falloff. |
| `DeviationMaskingEnabled` | `true` | global | Master switch for the boundary + fog mask path. `false` reverts to pre-#1116 unmasked behaviour. |
| `FogOfWarDetectionEnabled` | `true` | global | Master switch for the fog-of-war detector (the screenshot-side residual to the boundary mask). |
| `FogVarianceThreshold` / `FogColorMin` / `FogColorMax` | 30.0 / 110 / 140 | global | Local-variance ceiling + grey colour window for the fog-of-war classifier. |
| `SceneClassOpaqueFractionThreshold` | 0.95 | global | Below = `Indoor`. Spike measured `OpaqueFraction = 1.00` for the 3 sampled Outdoor scenes and `0.07–0.36` for 10 Indoor scenes — wide margin. ([measurement](https://github.com/moumantai-gg/mithril/blob/main/docs/planning/calibration-1155-scene-class-profile/measurements/scene-class-classification.md)) |
| `RansacInlierPx` | 15 | `MapCalibrationSolverOptions` | Solver inlier tolerance. |
| `RansacIterations` | 800 | `MapCalibrationSolverOptions` | Solver iteration budget. |
| `SynthesisJ*` | `Shadow` mode, `jMin=8 / nMin=8` | `MapCalibrationSolverOptions` | Geometric self-consistency score; computed + logged in the bundle but doesn't gate accept/reject in v1. |
| Gate | 12 px residual / ≥ 4 inliers | `CalibrationConfidenceGate` | The single accept point. |

Settings persist to `%LocalAppData%\Mithril\map-calibration-detector.json` (the `MapCalibrationDetectorOptions` knobs) and `map-calibration-locate.json` (the locator knobs) via `AddMithrilVersionedSettings<T>`. Schema-versioned with identity `Migrate` today.

## 7. Pointers

- **Specs (durable design rationale, in code repo).** [`docs/planning/calibration-1155-scene-class-profile/spec.md`](https://github.com/moumantai-gg/mithril/blob/main/docs/planning/calibration-1155-scene-class-profile/spec.md) — the scene-class profile axis, the engine's per-class dispatch shape. [`docs/planning/map-calibration-deviation-mask-1116/spec.md`](https://github.com/moumantai-gg/mithril/blob/main/docs/planning/map-calibration-deviation-mask-1116/spec.md) — the boundary + fog deviation mask. [`docs/planning/INDEX.md`](https://github.com/moumantai-gg/mithril/blob/main/docs/planning/INDEX.md) — the index of every calibration-related slug folder with status.
- **Measurement notebooks** (the "why is this knob set to that value" deep dives) — index at [`docs/planning/calibration-1155-scene-class-profile/measurements/README.md`](https://github.com/moumantai-gg/mithril/blob/main/docs/planning/calibration-1155-scene-class-profile/measurements/README.md). Each `.md` documents one quantitative experiment with verdict + falsification status.
- **Failure-mode notebooks** — [Auto-Calibration Sub-Zone Findings](Auto-Calibration-Sub-Zone-Findings) (sub-zone / interior triage), [Legolas Calibration Findings](Legolas-Calibration-Findings) (world→texture-pixel transform shape under a known-correct cal).
- **Source docstrings** — every load-bearing type carries a substantive `<summary>` explaining its contract. Start from [`SceneCalibrationProfile`](https://github.com/moumantai-gg/mithril/blob/main/src/Mithril.MapCalibration.Detection/SceneCalibrationProfile.cs), [`LocalNccDeviation`](https://github.com/moumantai-gg/mithril/blob/main/src/Mithril.MapCalibration.Detection/LocalNccDeviation.cs), [`DeviationBlobDetector`](https://github.com/moumantai-gg/mithril/blob/main/src/Mithril.MapCalibration.Detection/DeviationBlobDetector.cs), [`FloorBoundaryMaskCache`](https://github.com/moumantai-gg/mithril/blob/main/src/Mithril.MapCalibration.Detection/Internal/FloorBoundaryMaskCache.cs).
- **Telemetry shape contract** — [`docs/perf-trace-schema.md`](https://github.com/moumantai-gg/mithril/blob/main/docs/perf-trace-schema.md). Calibration spans live under `MithrilActivitySources.MapCalibration` (`calibration.capture`, `calibration.refine`, `calibration.solve`, `calibration.detect.mask`); per-attempt counters / histograms on `MithrilMeters.MapCalibration`.
