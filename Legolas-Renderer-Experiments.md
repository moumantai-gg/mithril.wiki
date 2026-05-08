# Legolas Renderer — what we tried, what we shipped

Captured during the [#142](https://github.com/arthur-conde/project-gorgon/pull/142) rewrite (D2D pin renderer). The renderer area sits at the awkward corner of WPF + transparency + topmost + DirectX-game compositing where folk wisdom and reality diverge often. Future contributors reaching for one of the abandoned approaches deserve a note on why it didn't pan out, instead of relearning it.

## Starting condition

The map overlay used WPF retained-mode for the whole pin layer: `ItemsControl` over `Surveys` with a 3-`Path` `DataTemplate` per pin (halo / outer / centre), separate `ItemsControl` for bearing wedges, two `Polyline`s for the static route + active segment, and a marching-ants `Storyboard` driving `StrokeDashOffset` continuously. The window had `AllowsTransparency="True"` + `WindowStyle="None"` + `Topmost="True"` + `Background="Transparent"` — the canonical WPF "borderless transparent overlay" recipe.

Symptom that triggered the rewrite: 100-pin sessions felt janky with the game running, even though the overlay alone hit ~119 fps. Measured with the perf harness (also added in #142): with-game numbers fell to **67–84 fps mean / p99 27–30 ms / 2–4 stutters per 15 s** at 100 pins. The cost driver wasn't the pins themselves — it was that DWM had to wait for WPF to CPU-render the transparent surface every frame before compositing it with the game's swap chain.

## Approaches considered

### 1. Stay on WPF, optimise inline

Tried first because the diff is smallest. Levers: gate the marching-ants storyboard, swap `DropShadowEffect` for a pre-rendered glow brush, fix the active-pin layout shift bug. Each is real and would help, but **none of them moves AllowsTransparency=True off the software-rendering critical path**, which is what the data showed dominated. Halo vs Glow at 30 pins moved fps by ~10%; what we needed was 50%+.

Verdict: shipped as cheap wins in earlier PRs, but didn't solve the DWM-with-game cost.

### 2. Drop `AllowsTransparency=True`, use DWM glass for transparency

The textbook "transparent borderless WPF window without software rendering" recipe. We tried it in two flavours; both have issues.

**2a. `DwmExtendFrameIntoClientArea(-1, -1, -1, -1)`** — extends the DWM glass frame into the entire client area. Works on windows with a non-empty non-client area. **Doesn't work with `WindowStyle="None"`** because there's no non-client frame to extend from — the window comes up with a solid-white client area painted by the OS through the WPF transparent surface.

**2b. `DwmEnableBlurBehindWindow` with an empty blur region** (`CreateRectRgn(0, 0, 0, 0)` + `DWM_BB_ENABLE | DWM_BB_BLURREGION` + `fEnable = true`). The "fake transparent borderless" technique used by Vista-era overlay tools. **Achieves transparency but produces a white flash on every overlay show**: between `ShowWindow(SW_SHOW)` setting `WS_VISIBLE` and WPF rendering its first transparent frame to the surface, the OS paints the default-window-class background, which is opaque white.

We tried the four canonical mitigations the WPF community recommends:

1. Apply the DWM call on `SourceInitialized` (earliest legal place to mutate the HWND). No effect — race window persists between `SourceInitialized` and first WPF paint.
2. Force HWND creation in the ctor via `WindowInteropHelper.EnsureHandle()` so `Apply` lands before `Show()` is called by the overlay controller. No effect — same race in WPF's render path.
3. Set `Opacity = 0` initially, restore on `ContentRendered`. No effect — `Opacity` is a WPF property, not Win32, and goes through the dispatcher; the OS paint happens before the dispatcher processes the change.
4. Subclass `WM_ERASEBKGND` and return 1 (no-erase). No effect — the OS paints during `WS_VISIBLE`-on, not during `WM_ERASEBKGND`, on modern Windows.

Verdict: visually unacceptable. The flash would appear every time the user toggled the overlay or alt-tabbed back from the game. Reverted in the same PR before merge.

### 3. `D3DImage` hosting Direct2D — shipped

Modern WPF + transparent-window-friendly path. `D3DImage` accepts a Direct3D9 surface in `SetBackBuffer`; D2D 1.1+ requires a D3D11 device. The bridge is a shared-handle texture: create a D3D11 texture with `ResourceOptionFlags.Shared`, take its DXGI shared handle, ask a D3D9Ex device to open the same memory as a D3D9 surface, hand that surface to `D3DImage`. Both devices then point at the same pixels — D2D writes them on D3D11, `D3DImage` reads them on D3D9, no CPU-side copy.

**Crucially, `D3DImage` bypasses the `AllowsTransparency=True` software-rendering penalty for its child surface**, even though the parent window is still `AllowsTransparency=True`. The WPF chrome (header, hint banner, nudge pad, resize grips) keeps software-rendering — but those are static and small, so their cost is invisible. The pin / route / wedge / anchor layer — the part that does volume and animation — runs entirely on the GPU.

Verdict: shipped. With-game 100-pin numbers go to **112–115 fps / p99 16 ms / 0–1 stutters**, comfortably above the acceptance bar. The pre-rewrite DWM-with-game stutter is gone because the GPU surface composes into DWM's surface chain at near-zero cost.

### 4. Other paths considered + ruled out

| Approach | Why not |
|---|---|
| GDI / GDI+ in a Win32 window | No clean `WS_EX_LAYERED` per-pixel-alpha story; airspace conflicts with the WPF chrome we wanted to keep. |
| `WriteableBitmap` (CPU) hosted in WPF | Still software rendering, just on a different framebuffer. Solves nothing. |
| SkiaSharp (CPU or `SKGLElement`) | CPU mode = same problem as `WriteableBitmap`. GL mode = same shared-surface dance as D3DImage but adds a second graphics dependency for no gain. |
| `WindowChrome` extended frame | Variant of approach 2a; `GlassFrameThickness="-1,-1,-1,-1"` brings the glass into the client area properly but only when `WindowStyle != None`, which we needed for the borderless look. |
| Win2D | UWP-flavoured; pulling the dependency for one module felt heavy. Vortice.Direct2D1 covers what we needed at slimmer dependency cost. |
| DirectComposition (`DComp`) | Better story long-term but a bigger rewrite — DComp doesn't compose with WPF without significant interop. The D3DImage path slots into existing WPF MVVM cleanly. |

## Instrumentation lessons

The rewrite produced two instrumentation bugs worth knowing about for future perf work in this codebase:

1. **`CompositionTarget.Rendering` subscriptions are dispatcher-scoped.** Adding the handler from a thread-pool thread (e.g. after `await Task.Delay(...).ConfigureAwait(false)`) silently subscribes to a fresh dispatcher whose `MediaContext` never fires `Rendering`. Marshal subscribe/unsubscribe to `Application.Current.Dispatcher` explicitly. We hit this with the `FrameTimeLogger` and produced four empty CSVs before noticing.
2. **`FrameTimeLogger.Start` no-op-when-running ate phase boundaries.** Earlier behaviour was "if already running, return silently"; the perf harness's first phase Start would no-op when the manual logger was on, and the eventual `Stop` would write the report under the manual label/config. Fix: `Start` flushes any in-progress run first. The mislabelled "manual" reports in early PR-142 data were this bug.
3. **Pin count alone doesn't reveal the cost driver.** Without-game baselines at 100 pins were ~119 fps and looked perfect, leading to a "rewrite isn't justified" plot twist before we re-ran with PG running and got the real story. **Always benchmark with-game and without-game separately** for any future overlay perf change — DWM compositing with the game's swap chain is the cost being measured, and benchmarks without it answer a different question.

## See also

- PR [#142](https://github.com/arthur-conde/project-gorgon/pull/142) — the merged rewrite, with full commit-by-commit history.
- [`docs/legolas-overview.md`](https://github.com/arthur-conde/project-gorgon/blob/main/docs/legolas-overview.md) — current architecture + diagnostics + acceptance floor.
- [`Diagnostics/FrameTimeLogger.cs`](https://github.com/arthur-conde/project-gorgon/blob/main/src/Legolas.Module/Diagnostics/FrameTimeLogger.cs) and [`Diagnostics/SurveyPerfHarness.cs`](https://github.com/arthur-conde/project-gorgon/blob/main/src/Legolas.Module/Diagnostics/SurveyPerfHarness.cs) — the harness any future renderer change should re-run against.
