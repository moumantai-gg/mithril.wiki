# Legolas — User Guide

Legolas is the **Survey** module. It watches Project Gorgon's logs, drops a pin
on a translucent map overlay at the *exact* spot each survey/treasure target is,
and computes a sane walking route between them. A **Motherlode** sub-mode
trilaterates a treasure's location from three distance readings.

> **This guide describes the current model (absolute placement + per-area map
> calibration).** Legolas no longer asks you to click each ping or set an anchor
> by hand — that workflow was retired. If you used Legolas before ~May 2026, the
> steps below are different on purpose; read [§3](#3-first-time-in-an-area-calibrate-the-map)
> in full.

## 1. Get to the panel

Click the **Legolas · Survey** tab (target/crosshair icon) in the shell. The
panel is lazy-loaded — the log-ingest services start the first time you open the
tab and stay running for the rest of the session.

The panel is a **wizard**: it shows one step at a time and tells you what to do
next. The first step asks **"What are you doing?"** — pick **Survey** or
**Motherlode**. You can switch any time with the radio buttons or the bindable
`legolas.mode.survey` / `legolas.mode.motherlode` hotkeys.

## 2. How Survey mode works (the short version)

1. **Calibrate the area once.** The overlay needs to know how the in-game map
   lines up with the world. You do this once per area, guided, using your own
   in-game map pins. It's saved — you never recalibrate that area unless you
   want to.
2. **Use a survey/treasure item in-game.** Legolas reads the target's exact
   world coordinate from the game log and drops a pin at the right place on the
   overlay **automatically**. No clicking to confirm.
3. **Optimize the route** and walk it. Targets are marked collected
   automatically as you pick them up.

You no longer set a player anchor or click each ping. Placement is exact because
the game tells Legolas where each target actually is.

## 3. First time in an area: calibrate the map

The overlay is a HUD laid 1:1 over the in-game map, so Legolas needs a
per-area mapping between *world coordinates* and *overlay pixels*. Until an area
is calibrated the wizard parks you on the **"Calibrate this area"** step and
nothing places. Calibration is **persisted per area** — do it once and the
wizard skips straight past it next time you're there.

### 3a. Line up the overlay

Click the wizard's overlay toggle (or the `legolas.overlay.map.toggle` hotkey)
to show the **Map Overlay** — a transparent, always-on-top, movable/resizable
window. Open your in-game map and size/position the overlay so it sits exactly
over the map area you see. (The overlay is strictly 1:1 with the game map —
there is no internal zoom or pan.)

### 3b. Drop phase — place reference pins

The walkthrough starts in the **Drop** phase. The overlay is click-through, so
your clicks go to the game underneath:

- **Right-click the in-game map to drop ≥3 pins**, spread well apart (corners
  beat a tight cluster). Already have map pins in this area? Those count too —
  you may not need to drop any.
- Legolas only *watches* — it shows a live count of usable pins. It never
  guesses which pin is which.

When you have enough, flip to the next phase with the wizard's **phase button**
(or the `legolas.calibration.phase.toggle` hotkey).

### 3c. Pair phase — tell Legolas which pin is which

Now the overlay **captures your clicks**. Legolas names **one pin at a time**
by its in-game identity — e.g. *"red dot — 'Fire Magic 25'"* — picking the one
that most improves coverage:

- **Left-click that pin's dot** on the game map, through the overlay. That
  records one *(world ↔ pixel)* pair and Legolas immediately names the next
  pin. There is no per-pin confirm key — pairing the next pin *is* the advance.
- **Skip** a pin you can't see, or **Override** to pair a different pin than
  the suggested one.
- After 3 pairs Legolas shows a **live fit error** (residual, in pixels) that
  updates on every pair, drag, or nudge. Nothing is saved yet.

Pairs are draggable: click a placed marker to select it, then drag it or
arrow-key **nudge** it onto the exact dot. Correction only moves the pixel — the
world coordinate comes from the game and is never changed.

### 3d. Confirm

- **Confirm** is enabled once you have ≥3 pairs **and** the fit error is good
  (≤ 12 px by default — tunable as *Good residual (px)* in settings). This
  saves the calibration and the wizard advances.
- **Finish anyway** saves even with a high residual. PG's in-game map is not a
  perfectly linear projection, so ~±10% error is the realistic ceiling in some
  areas — this button means you're never trapped on the calibration step.

### 3e. Recalibrating later

Once an area is calibrated, the **"Use a survey"** step offers **"Recalibrate
this area"**. It's behind a confirm prompt (a misclick can't wipe a good
calibration). Confirming clears the saved calibration and drops you back into
the same guided Drop/Pair walkthrough.

## 4. Survey mode workflow

### 4a. Use a survey or treasure-map item

With the area calibrated, the wizard sits on **"Use a survey"**. Just use a
Survey, Treasure Map, or similar item in-game (Geology / Mining / Treasure
Cartography). Legolas reads the target's **absolute world coordinate** from
`Player.log` and drops a pin at the correct overlay position **automatically** —
you never click to confirm placement. Use as many as you like; each one adds a
pin.

The chat-log `[Status] The <name> is <a>m <dir> and <b>m <dir>` line is still
parsed (it's how the target is *named*), but placement no longer depends on it.

### 4b. "You are here"

The player marker is sourced from the game's own position signal (zone-in /
teleport fixes — there is no per-step feed in the log). It is **freshest right
after you zone in or teleport and goes stale as you walk** — by design. The
overlay header shows when it was last measured and where it came from; it is
never drawn as if it were live.

If the marker is stale and you want an accurate route start, use **"Set my
position"** in the wizard and click your real spot on the overlay once. That
manual fix sticks until the next fresh zone-in/teleport fix replaces it. (This
is optional — most runs don't need it.)

### 4c. Optimize the route

Click **Optimize Route** (or `legolas.route.optimize`). The optimizer is exact
(Held–Karp) for ≤ ~12 stops and nearest-neighbour + 2-opt above that. Pins are
numbered 1, 2, 3…, a route polyline is drawn from your position through them,
and the next-up pin is highlighted as the **active target**. New targets used
after optimizing are still accepted.

### 4d. Collect

Walk the route. Legolas catches `[Status] <name> [xN] collected!` and marks the
matching survey collected automatically; the active-target highlight advances.
If an auto-match misses (rare name mismatch), use **Mark Collected** (or
`legolas.session.mark_collected`) — it marks whichever target is currently
active.

When everything is collected the wizard reaches **"All collected"**. With
**Auto-reset when all collected** on (default), the survey list clears and you
return to **"Use a survey"** — the saved area calibration is kept. A run report
can be shown/shared (toggle in settings; **View last report** is also on the
wizard).

### 4e. Correcting a misplaced pin

Placement is automatic, but if a pin looks wrong: select it in the wizard list
and **drag** it, or arrow-key **nudge** it (three step sizes — default, fast,
fine; all bindable, see §6). A nudged/dragged pin is treated as user-vouched.

## 5. Motherlode mode workflow

For "The treasure is X metres from here" prompts that need three readings to
triangulate:

1. Switch to **Motherlode** mode. A Motherlode group appears.
2. Stand at your first spot in-game, click your map location on the overlay,
   then click **Record Player Position**.
3. Trigger the in-game distance check (auto-parsed and added), or type metres
   into **Distance (m)** and click **Record Distance**.
4. Move, repeat — position then distance — three times total.
5. After the third reading, the treasure's estimated pixel position is solved
   and the slot's **Estimate** field fills in.
6. Add more treasures by recording fresh distances (a new slot opens
   automatically). **Optimize Route** orders them.
7. **Reset** clears positions, slots, and distances.

(Motherlode still uses a manual map click for its position readings — that's
intentional; trilateration needs the spots *you* stood on, not the sparse
auto-position.)

## 6. Inventory overlay (independent of mode)

Click **Inventory Overlay** for a transparent grid you can lay over your in-game
bag. **Inventory Grid Settings** sets Columns, Cell Width/Height, and gaps to
line it up. Click-through and opacity are independent from the map overlay. It's
a purely visual aid — Legolas doesn't read inventory data.

## 7. Hotkeys (all bindable, none bound by default)

Arrow keys collide with in-game movement, so **nothing is bound by default** —
opt in via the shell's Hotkeys settings (the global conflict-detector enforces
uniqueness across modules).

| Category | ID | Action |
|---|---|---|
| Session | `legolas.session.start` | Start / Reset session |
| Session | `legolas.session.mark_collected` | Mark active target collected |
| Session | `legolas.route.optimize` | Run route optimizer |
| Mode | `legolas.mode.survey` / `legolas.mode.motherlode` | Switch mode |
| Overlay | `legolas.overlay.map.toggle` | Show/hide map overlay |
| Overlay | `legolas.overlay.inventory.toggle` | Show/hide inventory overlay |
| Overlay | `legolas.overlay.all.toggle` | Toggle both overlays |
| Overlay | `legolas.overlay.calibration.toggle` | Show/hide the standalone landmark-calibration overlay |
| Overlay | `legolas.overlay.map.clickthrough.toggle` | Map: click-through on/off |
| Overlay | `legolas.overlay.inventory.clickthrough.toggle` | Inventory: click-through on/off |
| Overlay | `legolas.overlay.wedges.toggle` | Show/hide bearing wedges |
| Calibration | `legolas.calibration.phase.toggle` | Flip the guided walkthrough between Drop and Pair |
| Calibration | `legolas.calibration.confirm` | Confirm calibration (≥3 pairs + good fit) |
| Pin Nudge | `legolas.pin.nudge.{up,down,left,right}` | Nudge selected pin/marker (default step) |
| Pin Nudge | `legolas.pin.nudge.{dir}.fast` | …larger step |
| Pin Nudge | `legolas.pin.nudge.{dir}.fine` | …smaller step |

The Calibration hotkeys mirror the wizard-panel buttons for users who don't want
to look away from the game; they only register while a calibration walkthrough
is armed. Nudge keys only register when there's something to nudge (a selected
pin, a selected calibration marker, or a manual player fix). "Finish anyway"
stays panel-only on purpose — a stray keypress shouldn't persist a loose fit.
There are also developer-only diagnostics commands (frame-time logger, perf
harness) visible only with Developer Mode on.

## 8. Persistence

Settings and **per-area map calibration** live under
`%LocalAppData%/Mithril/Legolas/`: window positions/sizes, opacities,
click-through state, dedup/pin radii, the Inventory Grid layout, calibration
marker style, the good-residual threshold, and Auto-Reset.

What is **not** persisted: the survey list and run state — those are
per-game-session by design. (The map calibration *is* persisted now; this
changed when guided calibration shipped.)

## 9. Tips

- **Calibrate once, well.** 4–6 well-spread pairs at a low residual makes every
  later survey in that area land accurately with zero clicks. A tight cluster of
  pins gives a poor fit even at a "good" residual number.
- You **don't** set a player position or click pings any more. If you remember
  doing that, the new flow is calibrate-once → use items → walk. The only manual
  position step left is the optional "Set my position" override for a stale
  route start.
- The **"you are here"** marker is accurate at zone-in and drifts as you walk —
  that's expected. Trust the *pins* (they're exact); treat the player marker as
  "roughly, last measured at …".
- **Dedup radius** (default 5 m): re-reads of the same target within this
  distance update the existing pin instead of stacking. Bump it on dense routes;
  lower it if genuinely distinct nodes get merged.
- **Bearing wedges** draw a direction-uncertainty arc only for *uncorrected*
  pins; harmless to leave on.
- Stuck on the calibration step in a non-rectangular area? Get the residual as
  low as you reasonably can, then **Finish anyway** — PG's map isn't perfectly
  linear and ~±10% is the real ceiling in some zones.
