# project-gorgon wiki

Stable reference content for **Mithril** — the WPF companion app for the MMORPG *Project Gorgon*.

## Project knowledge map

Where things live across our four-tier system:

| If you're looking for… | It's at… |
|---|---|
| **Roadmap & live status** | the [Mithril Roadmap Project](https://github.com/arthur-conde/project-gorgon/projects) (board view, custom fields) |
| **Open work / bugs** | [Issues](https://github.com/arthur-conde/project-gorgon/issues) |
| **Stable reference & user guides** | this wiki (you are here) |
| **Design rationale & agent plans** | [`docs/`](https://github.com/arthur-conde/project-gorgon/tree/main/docs) in the code repo |

## Reference

- [CDN Reference Data](CDN-Reference-Data) — what the Project Gorgon CDN publishes, schemas the app consumes, how to add a new file.
- [Releasing](Releasing) — tag-driven Velopack pipeline, two SKUs, manual publish fallback.
- [Icon Prompts](Icon-Prompts) — Leonardo prompts for the module icon set.
- [Treasure System](Treasure-System) — TSys data flow across `items.json` / `recipes.json` / `tsysprofiles.json` / `tsysclientinfo.json`, eligibility predicate.
- [Words of Power Log Signals](Words-of-Power-Log-Signals) — `Player.log` events around WoP discovery, craft, scroll-read, and chat utterances.

## User Guides

- [Arwen](User-Guide-Arwen) — NPC favor module: gift observation, calibration tiers, hand-editing the rates file.
- [Legolas](User-Guide-Legolas) — Survey module: map overlay, two modes (Survey + Motherlode), route optimizer, hotkeys.

## Where does new content go?

| If you're writing… | Put it… |
|---|---|
| A pending unit of work | A GitHub Issue (use the bug/feature template) |
| Roadmap / prioritisation state | The **Mithril Roadmap** Project (custom fields: Status, Priority, Effort, Target Version, Module) |
| Architecture / process / how-to / user guide | This wiki |
| Design rationale that co-evolves with code | [`docs/`](https://github.com/arthur-conde/project-gorgon/tree/main/docs) in the code repo |
| An implementation spec for a follow-up agent | [`docs/agent-plans/`](https://github.com/arthur-conde/project-gorgon/tree/main/docs/agent-plans) — open with `**Tracked in:** #NN` |
