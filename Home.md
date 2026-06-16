# project-gorgon wiki

Stable reference content for **Mithril** — the WPF companion app for the MMORPG *Project Gorgon*.

## Project knowledge map

Where things live across our four-tier system:

| If you're looking for… | It's at… |
|---|---|
| **Roadmap & live status** | the [Mithril Roadmap Project](https://github.com/users/arthur-conde/projects/3) (board view, custom fields) |
| **Open work / bugs** | [Issues](https://github.com/arthur-conde/project-gorgon/issues) |
| **Stable reference & user guides** | this wiki (you are here) |
| **Design rationale** | [`docs/`](https://github.com/arthur-conde/project-gorgon/tree/main/docs) in the code repo |
| **Finalized plans / implementation specs** | the [GitHub Issue](https://github.com/arthur-conde/project-gorgon/issues) body itself (local plan files are scratch, not committed) |

## Reference

- [Mithril Design Principles](Mithril-Design-Principles) — cross-cutting decisions that shape how modules read game state (e.g. "the game is the authoritative gate").
- [Log Service](Log-Service) — how `Player.log` and `ChatLogs/` are tailed, the session-start seek, replay buffer, and the idempotency / dismissal-preservation rules every ingestion service has to follow.
- [CDN Reference Data](CDN-Reference-Data) — what the Project Gorgon CDN publishes, schemas the app consumes, how to add a new file.
- [Releasing](Releasing) — tag-driven Velopack pipeline, two SKUs, manual publish fallback.
- [Icon Prompts](Icon-Prompts) — Leonardo prompts for the module icon set.
- [Treasure System](Treasure-System) — TSys data flow across `items.json` / `recipes.json` / `tsysprofiles.json` / `tsysclientinfo.json`, eligibility predicate.
- [Player.log Signals](Player-Log-Signals) — what `Player.log` emits per game system (Words of Power, static chests, …) and the parsing pitfalls.
- [Legolas Renderer Experiments](Legolas-Renderer-Experiments) — what we tried before the D2D pin renderer shipped (#142), what failed, what was ruled out, and the instrumentation bugs worth knowing about for future overlay perf work.
- [Legolas Calibration Findings](Legolas-Calibration-Findings) — the world→map-texture projection: settled facts (k≈1, isotropic similarity, handedness self-correction), which richer models are eliminated and why, and the interior-residual experiment that decides whether a non-global model is even needed.
- [Map Auto-Calibration Engine](Map-Auto-Calibration-Engine) — architecture reference for the autocal pipeline: capture → mask → detect → solve → gate, the Indoor vs Outdoor `SceneCalibrationProfile` axis, the per-attempt diagnostic bundle file inventory, and a knob inventory.
- [Auto-Calibration Sub-Zone Findings](Auto-Calibration-Sub-Zone-Findings) — sub-zone (dungeon / interior / basement) auto-cal behaviour: known failure modes (high-zoom wall-edge-band #1070 regime, solver-side rejection), verification surfaces (07b-foreground, 09-projection-overlay, synthesis-J), and the log-replay contamination caveat to check for before triaging.
- [Deep Linking](Deep-Linking) — the `mithril://` URI scheme: reference-browser routes, share routes, the preferred vs legacy forms, payload grammars.

## User Guides

- [Arwen](User-Guide-Arwen) — NPC favor module: gift observation, calibration tiers, hand-editing the rates file.
- [Legolas](User-Guide-Legolas) — Survey module: per-area map calibration, automatic absolute pin placement, two modes (Survey + Motherlode), route optimizer, hotkeys.

## Where does new content go?

| If you're writing… | Put it… |
|---|---|
| A pending unit of work | A GitHub Issue (use the bug/feature template) |
| Roadmap / prioritisation state | The **Mithril Roadmap** Project (custom fields: Status, Priority, Effort, Target Version, Module) |
| Architecture / process / how-to / user guide | This wiki |
| Design rationale that co-evolves with code | [`docs/`](https://github.com/arthur-conde/project-gorgon/tree/main/docs) in the code repo |
| An implementation spec / finalized plan for a follow-up agent | The **GitHub Issue body itself** — fold the full spec in so a spawned session is self-contained. GitHub is the only home for finalized plans; local plan files (`docs/agent-plans/`, `.claude/plans/`, temp) are thinking scratch, deleted once the implementation lands. |
