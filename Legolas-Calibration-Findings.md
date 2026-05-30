# Legolas Calibration Findings — the world→map-texture projection

Canonical, "don't-relitigate" findings for projecting a Project Gorgon world coordinate
(ground-plane X/Z, engine units) to a pixel on the in-game area map, and back. Cited from
[`AreaCalibration.cs`](https://github.com/moumantai-gg/mithril/blob/main/src/Mithril.MapCalibration/AreaCalibration.cs)
and [`LandmarkCalibrationSolver.cs`](https://github.com/moumantai-gg/mithril/blob/main/src/Mithril.MapCalibration/LandmarkCalibrationSolver.cs).
Read this before proposing a richer projection model — several "obvious" upgrades are already
eliminated below, with reasons.

## What we are actually reproducing

**Target = the game's own world→map-pixel transform, not the painted art.** The base map is a
hand-painted art asset; the game composites icons (NPCs, telepads, player) on top at runtime using
some deterministic world→pixel rule. *That rule* is what the user sees, and what we must reproduce.
We are **not** trying to make our overlay agree with where features are *painted* — only with where
the game *draws the icons*.

Consequence: **ground truth is a game-drawn icon on an in-game map screenshot**, not a landmark on
the bare base texture. The calibration harness
([harness design](https://github.com/moumantai-gg/mithril/blob/main/docs/superpowers/specs/2026-05-30-map-calibration-harness-design.md))
calibrates on the screenshot-with-icons surface for exactly this reason.

## Settled facts (do not relitigate)

- **k ≈ 1 — engine unit = metre, measured not assumed.** There is no missing unit↔metre constant to
  discover. World coords (`landmarks.json Loc`, `npcs.json Pos`, modelled by `WorldCoord`) are signed
  metres in the area-local frame.
- **World coords are *not* texture pixels.** They relate to the texture only through the calibration's
  pixels-per-unit scale. A world value larger than the texture dimension is just a frame mismatch
  (metres vs px), not an origin-at-corner artifact.
- **The global transform is a true *similarity* (uniform scale), not anisotropic.** See the Eltibule
  capture below: the X and Z pixels-per-unit scales agree to **0.02%**. A non-uniform/affine scale
  would differ by percent. The global linear map is already correct — right scale, right isotropy.
- **Handedness is self-correcting from geometry.** A similarity cannot absorb a reflection, so the
  world-axis → compass handedness is carried explicitly in `AreaCalibration.MirrorNorth`. The solver
  fits under both reflections and keeps the lower-RMS one — never hand-derive it.
- **The game's projection parameters are NOT in the CDN data.** `areas.json` carries only
  `FriendlyName`/`ShortFriendlyName` (verified against CDN v470 — no map bounds, texture size, or
  projection fields). The transform is baked into the game client's map UI, so it must be
  reconstructed empirically from `(world, game-drawn-icon-pixel)` reference pairs. This is why the
  harness exists.
- **In-game map zoom is not machine-readable.** A calibration is valid at the zoom it was solved at;
  `AreaCalibration.CalibrationZoom` records it and projection scales by `currentZoom / CalibrationZoom`.

## Eltibule capture (reference example)

| Quantity | Value |
|---|---|
| Base texture | **2048 × 2033 px** |
| World X span (E→W) | 132 → 2797 = **2665 units** |
| World Z span (N→S) | 279 → 2924 = **2645 units** |
| X scale | 2048 / 2665 = **0.7685 px/unit** |
| Z scale | 2033 / 2645 = **0.7686 px/unit** ← matches X to 0.02% (isotropic) |
| Orientation | world (0,0) → **top-right** of map content; **+X runs West**, **+Z runs South** |

Consistent with the bundled Serbule baseline (`scale: 0.822`) — PG's near-unity (k≈1) projection
renders at **~0.77–0.82 px/metre** (sub-1, area-dependent). The smaller `eltibule.png` (928×934) is
a downscale of the 2048×2033 bundle texture.

## The ±10% ceiling is a property of the *global* model — and is NOT in the linear part

The familiar ~±10% accuracy ceiling is the residual of the **global similarity** model. The isotropy
finding above pins down *where the error is not*: the global scale is correct in both axes and the
handedness is self-correcting, so **the deficiency is not in the global linear map at all.** It is a
*local* phenomenon — interior landmarks that miss their drawn-icon position even when the bounding
corners line up perfectly.

This eliminates an entire class of "richer model" candidates, because they only re-parameterize the
global linear map that the data shows is already right:

| Candidate | Verdict | Why |
|---|---|---|
| **Full affine (6-param)** | **Eliminated** | Adds shear + scale-ratio. Eltibule scale is isotropic to 0.02%, so those DOF are ~0 — affine reduces to the similarity we already ship. |
| **Projective homography (8-param)** | **Eliminated** | Models planar perspective, which a top-down painted map is not; the extra DOF fit the wrong inductive bias and the inverse can blow up near the vanishing line. |
| **Global polynomial (deg 2–3)** | **Eliminated** | Still a *global* warp (doesn't hit refs exactly), no closed-form inverse, and explodes outside the convex hull. |

What remains are **locally-bending interpolants** — and only if the error is genuinely *local
structure* rather than measurement noise:

| Candidate | Status | Notes |
|---|---|---|
| **Global similarity** | **Shipped** | The current model. The floor. |
| **Piecewise-affine over Delaunay + barycentric** | **Lead contender, if needed** | Interpolates refs exactly inside the hull; closed-form per-triangle inverse; serializes as just the refs (recompute triangulation deterministically); bounded extrapolation via global-similarity fallback outside the hull; clean sparse-ref degradation ladder. Only cost: C0 kinks at triangle edges (cosmetically negligible on a map overlay) + deterministic-Delaunay care for degenerate point sets. |
| **Thin-plate spline (TPS)** | **Smoother alternative, if kinks bite** | C∞, native noise regularization (λ). Costs the closed-form inverse (needs a dual pixel→world fit or Newton) and O(N)-per-projection eval. Hold in reserve. |

## The open question: world (A) vs world (B)

"The game performs a transform and draws a consistent map" is true but does **not** establish that the
transform is *global*. Two possibilities, both consistent with what we see:

- **(A) The game uses one global similarity.** Then painted features and drawn icons don't perfectly
  agree *in-game either* — players see the same drift, the game doesn't care. If true, **the ±10% is
  unbeatable** (it's art-vs-icon drift, not our model's fault); ship the similarity and stop.
- **(B) The game interpolates** between its own designer-placed map pins, so icons *do* sit on painted
  features. If true, the game's transform is genuinely non-affine and **piecewise-affine is the
  correct model** — justified as "replicate the game's interpolation," not "fit the art."

### The discriminating experiment (do this before building anything richer)

The Eltibule corner pins **cannot** decide (A) vs (B) — they are the bounding extremes, and a
similarity fit to corner points always looks clean at those points. The ±10% lives in the *interior*.
So:

1. Corner-fit the global similarity (already have it).
2. Drop ~4–6 refs on **interior, mid-radius game-drawn icons** — roughly halfway between the zone
   centre and an edge. (Centre and corners are the fixed points of most smooth warps, so they are the
   *worst* places to measure displacement.)
3. Measure how far those interior icons miss the similarity projection:
   - **Within a few px** → world (A). Done. The ±10% was zoom/click/measurement noise; ship similarity.
   - **Structured, region-correlated miss** (e.g. a whole quadrant pulls inward) → world (B). Build
     piecewise-affine, with the similarity as the outside-hull fallback.

This single measurement — interior-icon residual against a corner-fit similarity — is the harness's
most valuable early output. **The harness should collect interior mid-radius refs first**, not a large
ref set for a model we haven't yet shown we need.

## Guardrails for any richer model (if world (B) is confirmed)

A replacement model must preserve all current properties:

1. **Invertible** — `WindowToWorld` powers click-the-map-to-drop-a-pin; need a usable inverse (exact or
   documented approximation).
2. **Cheap per-frame** — every landmark + the player projects each frame.
3. **Serializable** into `map-calibration-baseline.json` (schema-versioned; prefer storing the refs and
   recomputing, keeping JSON compact + human-diffable).
4. **Graceful degradation** — fall back to the similarity with 2–3 refs; richer model engages only with
   enough well-distributed refs.
5. **Sane extrapolation** — outside the convex hull, fall back to the global similarity (no explosion).
6. **Deterministic** — reproducible under Arda log-replay; no nondeterministic fitting (Delaunay needs a
   fixed tiebreak for degenerate inputs).

### Fallback ladder, keyed on ref count

```
0–1 ref   → no calibration (or bundled default)
2 refs    → global similarity (current solver; keeps handedness self-correction)
3–~7 refs → global similarity, least-squares  (affine adds nothing — scale is isotropic)
~8+ refs  → piecewise-affine + Delaunay, global-similarity fallback outside the hull
            (only if the interior-residual experiment confirmed world (B))
```

### Schema implications (deferred until (B) is confirmed)

- Bump `AreaCalibration.SchemaVersion` and add a `ModelKind { Similarity | PiecewiseAffine }`
  discriminator; keep the existing similarity fields as both the v1 model and the piecewise fallback
  (old JSON deserializes unchanged → backward compatible).
- For piecewise: store the ref list `(worldX, worldZ, texX, texY)`; the refs *are* the model.
- **Residual metric changes meaning.** `ResidualPixels` (RMS-over-refs) is ~0 for any exact
  interpolant. The honest quality signal becomes **leave-one-out cross-validation** (hold out each ref,
  fit on the rest, measure its projection error).
- Lift **zoom to an outer wrapper**: `px = origin + zoomFactor·(model(world) − origin)`, applied after
  the model, so zoom handling is independent of `ModelKind` (the current code folds zoom into `Scale`,
  which only works because the model is a single scalar).

## See also

- [`docs/.../map-calibration-harness-design.md`](https://github.com/moumantai-gg/mithril/blob/main/docs/superpowers/specs/2026-05-30-map-calibration-harness-design.md)
  — the harness that produces `(world, texture)` refs.
- [`docs/legolas-overview.md`](https://github.com/moumantai-gg/mithril/blob/main/docs/legolas-overview.md)
  — Legolas architecture map.
- [Legolas-Renderer-Experiments](Legolas-Renderer-Experiments) — the overlay rendering path (separate concern).
