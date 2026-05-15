# Quests that reference NPCs missing from `npcs.json`

A cross-reference of `quests.json` against `npcs.json` (CDN reference data, version `v470`, snapshot 2026-04-24) finds **259 quests** referencing **49 distinct NPC paths** that don't exist in `npcs.json`.

**This is an upstream Project Gorgon data gap, not a Mithril staleness issue.** Both the bundled snapshot under `Mithril.Shared/Reference/BundledData/` and the live CDN at `https://cdn.projectgorgon.com/v470/data/npcs.json` are missing the same NPCs. Verified by spot-checking `NPC_Lakrea` and `NPC_Pennoc` against the live `find_npcs` API — both quests' giver NPCs are absent from the live `npcs.json`, even though the NPCs are present and active in the live game.

## Why this matters for Mithril

Anything that joins quests to NPCs — current consumers include the Silmarillion reference module ([#207](https://github.com/moumantai-gg/mithril/issues/207)) and any future quest-detail view that links a quest's giver to the NPC's panel — must treat the NPC lookup as **possibly null** and degrade gracefully (e.g. show the raw `Area*/NPC_*` path as a non-clickable label).

Reverse-lookup features ("which quests does this NPC give?") will silently *under*-report for the affected NPCs. There's no general fix Mithril can apply; the missing NPCs would have to be added to the upstream `npcs.json` by Elder Game.

## Methodology

For each quest in `quests.json`, walked the entire object tree and collected any string under the field names `FavorNpc`, `Npc`, or `QuestNpc` matching the shape `Area<Something>/<Something>` (1919 references in scope).

Built the valid-NPC set as `{AreaName}/{key}` from each `npcs.json` entry that has an `AreaName`. (`npcs.json` keys already include the `NPC_` prefix where applicable — `NPC_Amutasa`, not `Amutasa` — so no extra prefixing.)

The `Target` field was excluded: although it appears alongside `Npc`/`FavorNpc` in `Goals`, it also holds non-NPC values (item IDs, ability IDs) and including it would inflate noise.

## Results by category

### Standard NPCs absent from `npcs.json` — 14 NPCs, 240 quest references

These are real, in-game-active NPCs (you can walk up to Lakrea in Rahu, Pennoc in Serbule, etc.) that simply aren't published in `npcs.json`. The four big ones account for 190 of the 259 orphaned quests.

| NPC path | Quest references |
|---|---:|
| `AreaRahu/NPC_Lakrea` | 68 |
| `AreaSerbule/NPC_Pennoc` | 62 |
| `AreaRahuCaves/NPC_Glortok` | 32 |
| `AreaSerbuleCaves/NPC_Chirrra` | 28 |
| `AreaPovus/NPC_Ailred` | 12 |
| `AreaPovus/NPC_StephieBlackhammer` | 12 |
| `AreaPovus/NPC_Lincha` | 9 |
| `AreaPovus/NPC_Umarak` | 9 |
| `AreaRahuCaves/NPC_GoblinDoorGuard` | 2 |
| `AreaSerbule/NPC_Yurra` | 2 |
| `AreaCave1/NPC_Ultashk` | 1 |
| `AreaNewbieIsland/NPC_Riger` | 1 |
| `AreaStatehelm/NPC_Benjy` | 1 |
| `AreaStatehelm/NPC_RatkinBeggar` | 1 |

### Casino dealers — 17 NPCs, 80 quest references

Every minigame dealer in `AreaCasino` (the Red Wing Casino poker tables). Plausibly excluded from the public `npcs.json` because they aren't gift/training/store NPCs in the conventional sense, but they do appear as quest issuers.

| NPC path | Quest references |
|---|---:|
| `AreaCasino/NPC_Raim` | 6 |
| `AreaCasino/NPC_Delia` | 5 |
| `AreaCasino/NPC_Garad` | 5 |
| `AreaCasino/NPC_Jopol` | 5 |
| `AreaCasino/NPC_Kalrod` | 5 |
| `AreaCasino/NPC_Kimoc` | 5 |
| `AreaCasino/NPC_Kinira` | 5 |
| `AreaCasino/NPC_Loche` | 5 |
| `AreaCasino/NPC_Rayar` | 5 |
| `AreaCasino/NPC_Tantai` | 5 |
| `AreaCasino/NPC_Thedar` | 5 |
| `AreaCasino/NPC_Torana` | 5 |
| `AreaCasino/NPC_Verac` | 5 |
| `AreaCasino/NPC_Moxie` | 4 |
| `AreaCasino/NPC_Serrold` | 4 |
| `AreaCasino/NPC_Aceri` | 3 |
| `AreaCasino/NPC_Orom` | 3 |

### Seasonal / event NPCs — 6 NPCs, 22 quest references

Holiday-only NPCs whose absence from a "steady-state" `npcs.json` snapshot is the most defensible miss on this page. Worth re-checking against a CDN snapshot taken during the relevant event window (Halloween, Thanksgiving) to see whether the published data swells when the event is live.

| NPC path | Quest references |
|---|---:|
| `AreaPovus/NPC_Thanksgiving_Ricatu` | 10 |
| `AreaCasino/NPC_Halloween_BrandonMellus` | 7 |
| `AreaCasino/Halloween_BatInTheHat` | 2 |
| `AreaCasino/NPC_Halloween_ChafSpringfield` | 1 |
| `AreaSerbule/NPC_Halloween_Westley` | 1 |
| `AreaSunVale/NPC_Halloween_Deville` | 1 |

### BeeHives — 12 entries, 13 quest references

Interactable hive objects in the Fae Realm, addressed as quest givers but not really NPCs in the gameplay sense.

| NPC path | Quest references |
|---|---:|
| `AreaFaeRealm1/BeeHiveA` | 2 |
| `AreaFaeRealm1/BeeHiveB` | 1 |
| `AreaFaeRealm1/BeeHiveC` | 1 |
| `AreaFaeRealm1/BeeHiveD` | 1 |
| `AreaFaeRealm1/BeeHiveE` | 1 |
| `AreaFaeRealm1/BeeHiveF` | 1 |
| `AreaFaeRealm1/BeeHiveG` | 1 |
| `AreaFaeRealm1/BeeHiveH` | 1 |
| `AreaFaeRealm1/BeeHiveI` | 1 |
| `AreaFaeRealm1/BeeHiveJ` | 1 |
| `AreaFaeRealm1/BeeHiveK` | 1 |
| `AreaFaeRealm1/BeeHiveL` | 1 |

## Reproducing

```python
import json, re
from collections import defaultdict
from pathlib import Path

BASE = Path("path/to/Mithril.Shared/Reference/BundledData")
npcs   = json.loads((BASE / "npcs.json").read_text(encoding="utf-8"))
quests = json.loads((BASE / "quests.json").read_text(encoding="utf-8"))

valid = {f"{n['AreaName']}/{k}" for k, n in npcs.items() if n.get("AreaName")}
NPC_FIELDS = ("FavorNpc", "Npc", "QuestNpc")
REF_RE = re.compile(r"^Area[A-Za-z0-9_]+/[A-Za-z0-9_]+$")

def walk(o, out):
    if isinstance(o, dict):
        for k, v in o.items():
            if k in NPC_FIELDS and isinstance(v, str): out.append(v)
            else: walk(v, out)
    elif isinstance(o, list):
        for x in o: walk(x, out)

missing = defaultdict(int)
for q in quests.values():
    refs = []; walk(q, refs)
    for r in refs:
        if REF_RE.match(r) and r not in valid:
            missing[r] += 1

for ref, n in sorted(missing.items(), key=lambda kv: -kv[1]):
    print(f"{n:>3}  {ref}")
```

## Snapshot fingerprint

- CDN version: `v470`
- Bundled snapshot fetched: 2026-04-24
- `npcs.json` size: 338 entries (with `AreaName`)
- `quests.json` size: 2981 entries
- Live CDN cross-check: 2026-05-15 — confirmed `NPC_Lakrea` (Rahu) and `NPC_Pennoc` (Serbule) absent from live `npcs.json`

If you re-run this against a later CDN version and the counts shift, replace the tables wholesale rather than patching — the underlying JSON is republished as a unit per game patch.
