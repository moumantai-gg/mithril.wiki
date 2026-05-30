# Legolas Calibration Findings — the world→map-texture projection

Canonical, "don't-relitigate" findings for projecting a Project Gorgon world coordinate
(ground-plane X/Z, engine units) to a pixel on the in-game area map, and back. Cited from
[`AreaCalibration.cs`](https://github.com/moumantai-gg/mithril/blob/main/src/Mithril.MapCalibration/AreaCalibration.cs)
and [`LandmarkCalibrationSolver.cs`](https://github.com/moumantai-gg/mithril/blob/main/src/Mithril.MapCalibration/LandmarkCalibrationSolver.cs).

**Bottom line (resolved 2026-05-30):** the game places map icons with a **clean global 2D similarity**
(uniform scale, rotation, X-mirror), reproducible to **sub-pixel**. The shipped
`LandmarkCalibrationSolver` is the correct and final model. The old ±10% ceiling was **operational
error, not a model deficiency** — see below. No richer model is needed.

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
- **The transform is a true *isotropic similarity*.** X and Z pixels-per-unit scales agree to **0.01%**
  (experiment below) — uniform scale, no anisotropy, no shear.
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
renders at **~0.77–0.84 px/metre** (sub-1, frame-dependent). The smaller `eltibule.png` (928×934) is
a downscale of the 2048×2033 bundle texture.

## The ±10% ceiling — diagnosed: operational, not a model deficiency

The familiar ~±10% ceiling is **not** a flaw in the projection model. It was the residual of how the
similarity was historically *measured and applied* in the live Survey pipeline — player-**relative**
pins, projected at an **unknown in-game zoom**, hand-corrected. The 2026-05-30 Eltibule experiment
(below) calibrated against landmark-**absolute** game-drawn icons in a known frame and recovered the
game's transform to **sub-pixel**. The lever was never "a richer model" — it was "calibrate against
game-drawn icons, well spread, at a known zoom." This reconciles with the original PR #449 note
("two corrected pins disagreed ~15% … + manual correction precision").

## Resolved (2026-05-30): world (A) — global similarity, confirmed to sub-pixel

The open question was whether the game places icons with **(A)** one global similarity, or **(B)** a
non-affine interpolation between designer-placed map pins. The experiment settles it as **(A)**.

**Method.** On a 1× in-game Eltibule map screenshot, icon bounding boxes were read for ~12 spread
landmarks; world coords came from `landmarks.json`/`npcs.json`. A transform was fit on the **northern**
fixed icons only, then **southern** icons were held out to test extrapolation. Correspondence (which
detected icon is which landmark) was recovered by projection — a bootstrap transform + nearest
neighbour — which also **caught two mislabelled refs** by their outlier residuals: a telepad label
swap (PlateauCity ↔ Courtyard) and one misidentified icon. The work runs in **screenshot-pixel space**;
the screenshot↔texture relationship is itself an affine, and the affine-vs-non-affine verdict is
invariant to it, so the map-rect is not needed for this experiment.

**Fit** (this screenshot's frame): pure isotropic scale, zero rotation, X-mirror.

```
px = −0.841·X + 2368     scale 0.841 px/unit
py =  0.841·Z − 222       x-scale = z-scale to 0.01%; no rotation; west = left, south = down
```

**Residuals** — fixed icons, northern = in-sample, southern = held out and extrapolated up to ~1400
units past the fit region:

| Region | Icons | Residual |
|---|---|---|
| North (fit) | BFE1, PlateauCity, PlateauAlt, SieAntry, Courtyard | **< 0.3 px** |
| South (held-out) | Travel→Serbule (S edge, Z 2924), MedPillar 4019 (SE), MedPillar 4020, Boarded Up, Employees Only | **≈ 0.3–1.2 px** |
| NPCs | Percy (anchor, ~0), Suspicious Cow, Gretchen | **≤ 0.4 px** (Cow's earlier 11 px was a typo; Gretchen predicted *blind* → 0.3 px) |

**Ten fixed icons** spanning all four quadrants and the **full** N–S extent — to the literal south
edge (Z 632–2924) — land on a single global similarity to **≤ 1.2 px**. A model fit only on the north
predicts the deepest-south icon (Travel→Serbule, extrapolated ~1400 units) to ~1 px, even though the
game **clips** that edge icon. There is **no non-affine warp**.

### Second area: Red Wing Casino (small, indoor) — confirms generalization

To check (A) isn't Eltibule-specific, the same method was run on a structurally opposite area — a tiny
indoor map (world coords ~±100 units). The 3 fixed icons (foyer telepad, meditation pillar, Employee
Exit portal) determine — *without being forced to* — a clean isotropic similarity (X/Z scales equal to
0.05%, zero rotation, scale **1.98 px/unit**, vs Eltibule's 0.84). Handedness is **inverted** from
Eltibule (+Z north, +X east), which the solver's per-area fit + `MirrorNorth` absorbs. Four held-out
NPCs (Riston, Dorimir, Lady Alethina, Mandibles — stationary casino staff, bracketing both X extremes)
then land on that fixed-icon-only fit to **< 0.5 px**. (A) holds across a 2.4× scale difference,
inverted handedness, and a different (indoor) renderer case.

## Every richer model is eliminated

By the experiment above; the first three also by the isotropy argument:

| Candidate | Verdict |
|---|---|
| **Full affine (6-param)** | Eliminated — scale is isotropic to 0.01%; shear / scale-ratio DOF are ~0. |
| **Projective homography (8-param)** | Eliminated — models a planar perspective a painted map doesn't have; unstable inverse. |
| **Global polynomial (deg 2–3)** | Eliminated — global warp, no closed-form inverse, explodes past the hull. |
| **Piecewise-affine / TPS / RBF** | Eliminated — these only help if a *local* warp exists; the experiment shows none (sub-pixel global fit). Not built. |

The (B) design (schema-v2 `ModelKind`, piecewise-affine over Delaunay with a similarity hull-fallback,
leave-one-out residual metric, zoom-as-outer-wrapper) was fully worked out *before* the experiment and
is preserved in this page's **git history** — **not pursued**, since (A) holds. Resurrect only if some
*other* area shows structured interior residual (genuine, not noise or a misID) against a well-spread,
icon-calibrated similarity.

## What this means for the harness / solver

- The **solver is done** — ship the global 2D similarity. No schema bump, no richer model.
- The harness's job is **good-spread `(world, game-drawn-icon)` refs at a known zoom**, plus a
  **misID guard**: flag any ref whose residual is a gross outlier. Outlier residual = a mislabelled
  icon, not warp — that is the canonical failure mode of icon-based calibration (it bit twice here).
- **All references fit to ~1 px — landmarks and NPCs alike.** Every fixed landmark (telepads, portals,
  pillars) *and* every NPC tested (Percy, Suspicious Cow, Gretchen, four Casino vendors) lands on the
  global similarity to ~1 px. Gretchen Salas was projected **blind** — predicted (1399, 853) *before*
  measurement, measured (1399.5, 852.5), 0.3 px — a near-neighbour of the Cow that independently rules
  out any local warp in that region. An apparent 11 px outlier on the Suspicious Cow turned out to be a
  **transcription typo** in the recorded pixel (y 761 vs 751); corrected, it is 0.4 px — there is no
  NPC positional anomaly, and the map's NPC markers match `npcs.json Pos` fine in every case here.
  Landmark `Loc` remains the cleanest reference (it *is* the marker by definition), but NPC `Pos` was
  reliable throughout.
- **Diagnostic — a one-axis outlier is a data error, not physics.** The Cow's bogus residual was ~10 px
  in *y* and ~0 in *x*. A real positional offset (a warp, a wrong marker) misses in *both* axes; an
  error in exactly one coordinate is the signature of a **typo or a single-axis detection slip**.
  Suspect the data before theorising a mechanism — and keep the misID/outlier guard, which catches
  exactly this. (Aside, checked v470: nothing in the `npcs` data flags NPC movement — the Cow's record
  is shape-identical to a stationary vendor, the `ai` source is unlinked monster combat templates — but
  it proved moot.)

## See also

- [`docs/.../map-calibration-harness-design.md`](https://github.com/moumantai-gg/mithril/blob/main/docs/superpowers/specs/2026-05-30-map-calibration-harness-design.md)
  — the harness that produces `(world, texture)` refs.
- [`docs/legolas-overview.md`](https://github.com/moumantai-gg/mithril/blob/main/docs/legolas-overview.md)
  — Legolas architecture map.
- [Legolas-Renderer-Experiments](Legolas-Renderer-Experiments) — the overlay rendering path (separate concern).
