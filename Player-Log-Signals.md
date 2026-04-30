# Player.log signals

Reference notes for what *Project Gorgon* emits to `Player.log` (and where
relevant `ChatLogs/`) for specific in-game systems Mithril parses or
might parse. One section per system. Each entry captures the event
shape, parsing pitfalls, and known unknowns. Anything captured against
"the live client" was sampled in 2026 unless otherwise noted.

Modules that consume these signals today:

- **Saruman** — Words of Power discovery + utterance.
- **Samwise** — gardening (not documented here yet; living in code).
- **Gandalf** *(planned)* — repeatable-quest cooldowns and adjacent
  cooldown sources (see [gandalf-roadmap](https://github.com/arthur-conde/project-gorgon/blob/main/docs/gandalf-roadmap.md)).

Sections:

- [Words of Power](#words-of-power)
- [Static treasure chests](#static-treasure-chests)
- [LootChestN family (modal-rejection chests)](#lootchestn-family-modal-rejection-chests)
- [Defeat-cooldown creatures](#defeat-cooldown-creatures)
- [Scripted-event bosses](#scripted-event-bosses)
- [Quest signals](#quest-signals)

## General patterns

These shapes recur across systems; documented once so per-system sections
can stay short.

- **`ProcessFirstEverInteraction`** is a misnomer — it fires on every
  interaction in observed samples, not just the first ever. Treat it as
  "interaction starting" rather than a true first-time marker.
- **Negative interactor ids** (e.g. `-162` in `ProcessStartInteraction`)
  are stable within a session for fixed-world objects, but the same id
  is reused by other static interactors elsewhere. Don't filter on the
  bare id; key off the entity-name string and use the id only to bracket
  intervening events until the matching `ProcessEndInteraction(<id>)`.
- **Entity-name tokens** like `GoblinStaticChest1` are Unity GameObject /
  prefab names. Trailing digits are part of the asset name, not a
  structured `<Kind><Index>` tuple. Treat them as flat opaque strings.
- **Item shape** in `ProcessAddItem` / `ProcessDeleteItem` is
  `<InternalName>(<instanceId>)`. The instance id correlates events
  across the same in-world item (e.g. a scroll's craft and later read).
- **`\n` in `ProcessBook` bodies** is the literal two characters
  backslash + n, not a real newline — the whole body is one string
  argument on a single log line.

---

## Words of Power

Saruman uses only a slice of these signals today — the discovery
`ProcessBook` and chat-log utterances. The rest is documented here so
future work (tier tagging, scroll-inventory watching, effect expiry
tracking) can start from facts rather than guesswork.

### Discovery book

Every WoP discovery fires a `ProcessBook` line in `Player.log`:

```
[02:02:58] LocalPlayer: ProcessBook(
  "You discovered a word of power!",
  "You've discovered a word of power: <sel>FEAVEG</sel>Speak it out loud for this effect:\n\n
   <b><size=125%>Word of Power: Fast Swimmer</size></b>\n
   Speaking this word makes you swim much faster for five minutes.\n\n
   <i><size=75%>Words of Power can only be spoken once, then they lose their power. ...</size></i>",
  "", "", "", True, False, False, False, False, "")
```

Key properties:

- Title is always exactly `"You discovered a word of power!"` — a reliable
  regex anchor.
- Groups inside the body: `<sel>CODE</sel>`, `<b><size=125%>Word of Power:
  EFFECT</size></b>`, then description on the next `\n`-delimited line.
- Codes are uppercase alpha only, 6–11+ characters observed.

### Craft flows

Two recipe flavours exist for each tier: direct-craft and scroll-craft.

#### Direct-craft

Recipes whose `InternalName` is just `WordOfPower{N}` (`recipe_801`, `811`,
`821`, `831`, `841`, `846`). Crafting these produces the discovery
immediately. Captured at lines 807354–807415 of the April 22 log:

```
[02:02:56] ProcessBook("You discovered a word of power!", "...<sel>ZOCKZECH</sel>...")
[02:02:56] ProcessUpdateItemCode(...)
[02:02:56] ProcessUpdateItemCode(...)
[02:02:56] ProcessAddItem(EmptyBottle(...), -1, True)
[02:02:56] ProcessUpdateRecipe(801, 2)
```

ProcessBook and ProcessUpdateRecipe share a timestamp and are separated by
≤5 bookkeeping lines.

#### Scroll-craft

Recipes whose `InternalName` is `WordOfPower{N}Scroll` (`recipe_802`, `812`,
`822`, `832`, `842`). Crafting these deposits a **scroll item** into the
player's inventory — no ProcessBook fires yet. Captured at line 406739 of
the April 22 log:

```
[14:35:55] ProcessUpdateItemCode(73611376, 463754, True)
[14:35:55] ProcessDeleteItem(91629814)
[14:35:55] ProcessUpdateItemCode(98534875, 201618, True)
[14:35:55] ProcessAddItem(DiscoverWordOfPower1(104675266), -1, True)   ← the scroll
[14:35:55] ProcessUpdateItemCode(104653994, 327681, True)
[14:35:55] ProcessUpdateRecipe(802, 1)
[14:35:55] ProcessUpdateSkill({type=Lore,raw=13,...})
```

The scroll item's `InternalName` is `DiscoverWordOfPower{N}` where `N`
encodes the tier (1 = 2-syllable, 2 = 3-syllable, …, 6 = 7-syllable).

#### Scroll-read

Later (possibly in another session), the player uses the scroll item. The
read fires the ProcessBook *and* a matching ProcessDeleteItem for the same
instance ID. Captured at lines 409034–409036:

```
[14:40:26] ProcessBook("You discovered a word of power!", "...<sel>XXYDMIRR</sel>...Word of Power: Fear of Water...")
[14:40:26] 16516.73: Playing sound SkillBook_Reading
[14:40:26] ProcessDeleteItem(104675266)    ← same instanceId as the earlier AddItem
```

No `ProcessUpdateRecipe` fires on the read. The tier signal for scroll-read
discoveries lives in the scroll item's name observed at craft time, not in
the discovery line itself.

Order within the timestamp: ProcessBook precedes ProcessDeleteItem in the
one sample captured. The game client could plausibly flip this; any
correlation logic should tolerate both orderings.

### Recipe ID ↔ tier map (from recipes.json)

| Recipe ID | InternalName         | Syllables | Tier |
| --------- | -------------------- | --------- | ---- |
| 801       | WordOfPower          | 2         | 1    |
| 802       | WordOfPowerScroll    | 2         | 1    |
| 811       | WordOfPower2         | 3         | 2    |
| 812       | WordOfPower2Scroll   | 3         | 2    |
| 821       | WordOfPower3         | 4         | 3    |
| 822       | WordOfPower3Scroll   | 4         | 3    |
| 831       | WordOfPower4         | 5         | 4    |
| 832       | WordOfPower4Scroll   | 5         | 4    |
| 841       | WordOfPower5         | 6         | 5    |
| 842       | WordOfPower5Scroll   | 6         | 5    |
| 846       | WordOfPower6         | 7         | 6    |

IDs are not a clean range — `846` breaks the `84X` pattern — so any future
code that needs this mapping should build it from
`IReferenceDataService.Recipes` by regex on `InternalName`, not hardcode.

### Recipe use counter

`ProcessUpdateRecipe(recipeId, count)` fires every time the player crafts
that recipe. The `count` is cumulative "times I've run this recipe". Over
the five April 22 discoveries, the recipe-801 counter went 2 → 3 → 4 → 5 →
6. Not directly useful for Saruman today, but a consistent signal.

### Speaking a Word of Power (chat)

Speaking a WoP produces a plain chat-log line like any other utterance:

```
26-04-22 02:39:57	[Nearby] Hikaratu: PRYSGWIMLIK
```

- Format: `YY-MM-DD HH:MM:SS\t[Channel] Speaker: message`.
- The code appears verbatim in the message; there is no server-side event
  distinguishing "said aloud to activate an effect" from "pasted into guild
  chat as trivia." Saruman deliberately accepts any channel, leaving the
  caller to mark a row back to Known if a paste triggers a false positive.
- No `Player.log` event accompanies the speak; the in-game buff indicator
  is the only feedback.

### Effect catalog

Every discovery carries an **effect name** and a description. Effects are
not unique to a code — multiple codes can produce "Anemia", "Fear of
Water", etc. Multi-player sharing: any player who has discovered a given
code can speak it; the mapping code → effect is a shared global fact, so
once a code is heard in chat it's usually game-over for that code across
anyone who learned it.

Known effects observed in captured logs:

- Anemia — attacks cost +5 Power, 5 min
- Fear of Water — breath depletes at 5× rate underwater, 5 min
- Fast Swimmer — swim faster, 5 min
- Increased Inventory — +10 inventory slots, 1 hour
- Cure Bovinity — stop being a cow if you are one
- Weak Max-Power Boost — raises maximum Power
- Hold Your Breath — doubles lung capacity
- Teleport to Serbule Crypt
- Instant Death
- Weak Life Regeneration

This list is not exhaustive — the in-game list is longer. The module
doesn't need a catalog because the game ships the effect text inside the
discovery ProcessBook body itself.

---

## Static treasure chests

Fixed-location, refilling chests scattered through zones — distinct from
monster-drop loot bags. Captured against the live client from a
`GoblinStaticChest1` sample.

> **Module interest — Gandalf / timers.** Static chests carry a fixed
> refill cooldown (3 hours for the Goblin Dungeon sample), surfaced only
> via screen text on a re-loot attempt. This is the same signal shape as
> the [repeatable-quest timers](https://github.com/arthur-conde/project-gorgon/blob/main/docs/gandalf-roadmap.md)
> Gandalf is being extended to handle: a log-derived cooldown clock with
> per-character persistence. If/when a chest-tracking feature ships, it
> belongs in Gandalf's timer feed, not a new module.

### Interaction sequence

Every chest interaction follows the same bracket:

```
[hh:mm:ss] LocalPlayer: ProcessFirstEverInteraction("GoblinStaticChest1:0;false;false;0;0;")
[hh:mm:ss] LocalPlayer: ProcessStartInteraction(-162, 7, 0, False, "GoblinStaticChest1")
   ── if loot delivered ──
[hh:mm:ss] LocalPlayer: ProcessAddItem(<ItemKey>(<instanceId>), -1, True)   × N
[hh:mm:ss] LocalPlayer: ProcessEnableInteractors([], [-162,])
   ── if already looted ──
[hh:mm:ss] LocalPlayer: ProcessScreenText(GeneralInfo, "You've already looted this chest! (It will refill 3 hours after you looted it.)")
[hh:mm:ss] LocalPlayer: ProcessEndInteraction(-162)
```

### Loot bracketing

`ProcessAddItem` lines for chest contents arrive between Start and End,
sharing the same timestamp as Start in observed samples. Items use the
standard `<InternalName>(<instanceId>)` shape — same format as quest
rewards, vendor purchases, and crafted output.

A loot scrape would:

1. On `ProcessStartInteraction(<id>, _, _, _, "<chestName>")` — open a
   collection window keyed by `<id>`.
2. Collect every `ProcessAddItem` until `ProcessEndInteraction(<id>)`.
3. Discard the window if `ProcessScreenText(GeneralInfo, "You've already
   looted...")` fires inside it (no loot to record, but the screen-text
   line is itself the cooldown signal).

### Refill cooldown signal

The only authoritative "this chest is on cooldown" event is the screen
text emitted on a re-loot attempt:

```
ProcessScreenText(GeneralInfo, "You've already looted this chest! (It will refill 3 hours after you looted it.)")
```

The duration is embedded in the message body. **It is not exposed at the
moment of the original loot** — Mithril can only learn the cooldown once
the player tries to open the chest a second time. Implications:

- The cooldown clock can be started from the original-loot timestamp
  *retroactively* once the duration is known from a re-loot attempt on
  any chest of that template.
- Different chest templates may carry different durations; the message
  text is the source of truth. Parse `(\d+)\s*(minute|hour|day)s?` rather
  than hardcoding 3 hours.
- A chest opened once but never re-attempted has unknown duration until
  some chest of the same template emits the screen-text line. Cache
  observed `(<chestName> → duration)` mappings.

### Sample

From a captured session, three interactions on `GoblinStaticChest1`:

| # | Time      | Outcome              | Loot                                   |
| - | --------- | -------------------- | -------------------------------------- |
| 1 | 18:22:02  | Loot                 | `GoblinStompers`, `PowerPotion2`       |
| 2 | 01:31:30  | Loot                 | `HealthPotion2`, `GoblinStaff`         |
| 3 | 01:31:58  | Already looted       | refill screen text — 3 hours           |

#3 lands 28 seconds after #2: the player retried the same chest
immediately and the screen text correctly reflected the cooldown was
still pending.

### What's not signalled

- **Original-open countdown.** No event when the chest enters cooldown,
  no event when it expires. The player learns readiness only by trying
  the chest.
- **Per-instance vs per-template state.** Two different `GoblinStaticChest1`
  spawns presumably have independent cooldowns, but the log payload
  carries the prefab name only — there's no instance id distinguishing
  them. Position-aware tracking would need world-coordinate context the
  log doesn't provide. v1 of any feature should treat "GoblinStaticChest1"
  as a single logical timer per character.
- **Loot rarity / quality.** `ProcessAddItem` carries the InternalName
  and an instance id, but not the rolled enchant or rarity. Those would
  come from `ProcessUpdateItemCode` lines (same pattern as the WoP
  scroll-craft flow), which weren't observed in the chest samples but
  may fire on enchanted drops.

---

## LootChestN family (modal-rejection chests)

A second chest family, distinct from `GoblinStaticChest1`. Captured against
the live client 2026-04-30 in a goblin/spider dungeon area, on
`LootChest1` and `LootChest2` spawns. Same prefab-name caveat as
`GoblinStaticChest1` — the trailing digit is part of the asset name; treat
`LootChest1` and `LootChest2` as different templates that happen to share a
signal shape.

> **Module interest — Gandalf / timers.** Same cooldown-clock shape as the
> Static treasure chests section above. The Loot source ([#64](https://github.com/arthur-conde/project-gorgon/issues/64))
> needs a parser that handles **both** chest families with one regex pass.

### Interaction sequence

```
[hh:mm:ss] LocalPlayer: ProcessStartInteraction(<id>, 7, 0, False, "LootChest1")
   ── if loot delivered ──
[hh:mm:ss] LocalPlayer: ProcessAddItem(<ItemKey>(<instanceId>), -1, True)   × N
   ── if already looted ──
[hh:mm:ss] LocalPlayer: ProcessPreTalkScreen(<id>, PreTalkScreenInfo)
[hh:mm:ss] LocalPlayer: ProcessTalkScreen(<id>, "", "You've already emptied this chest.\n\n[ It refills no more than once per hour per player; will refill in 3597 seconds. ]", "", [], System.String[], 0, Generic)
```

### Differences from `GoblinStaticChest1`

| Aspect | `GoblinStaticChest1` | `LootChestN` |
| --- | --- | --- |
| `ProcessFirstEverInteraction` precedes Start? | Yes (in samples) | No (in samples — verification owed for a fresh-character first-ever interaction) |
| Entity id sign | Negative (`-141`, `-162`, `-163`) | Positive (`11332`, `11759`) |
| Re-loot rejection | `ProcessScreenText(GeneralInfo, "…")` (banner) | `ProcessTalkScreen(<id>, "", "…", …, Generic)` preceded by `ProcessPreTalkScreen` (modal) |
| Cooldown text | "It will refill **3 hours** after you looted it." (coarse) | "will refill in **3597 seconds**" (precise remaining count) |
| `ProcessEndInteraction` after rejection | Observed | Not observed in the captured brackets |

### Refill cooldown signal

The rejection text gives a **precise remaining-cooldown count in seconds**,
not a coarse human-readable duration. This is a strictly better cooldown
anchor than the `GoblinStaticChest1` form: a parser can take "now" minus
"remaining seconds" subtracted from the chest's per-template cooldown to
recover the original loot moment, or just trust the seconds value as
"time until refill."

Suggested regex:

```
ProcessTalkScreen\(\d+, "", "You've already emptied this chest\.\\n\\n\[ It refills no more than once per hour per player; will refill in (\d+) seconds\. \]", .*?, Generic\)
```

The literal `\n` in the body string is two characters (backslash + n), not a
real newline — see the **General patterns** note above. The bracketed
phrase `[ It refills no more than once per hour per player; … ]` is
verbatim in the log.

### Sample

From a captured session, two interactions on each of two different
`LootChestN` templates:

| #   | Time      | Template     | Outcome              | Loot                                                         |
| --- | --------- | ------------ | -------------------- | ------------------------------------------------------------ |
| 1   | 12:20:06  | `LootChest1` | Loot                 | `AmuletOfSlashingMitigation1`, `AmuletOfMaxArmor10`, `MoldyTrancelute` |
| 2   | 12:20:10  | `LootChest1` | Already emptied      | refill modal — 3597 s remaining                              |
| 3   | 12:21:59  | `LootChest2` | Loot                 | `WebEncrustedPants`, `MetalSlab1`, `SpiderWornCoat`          |
| 4   | 12:22:01  | `LootChest2` | Already emptied      | refill modal — 3598 s remaining                              |

#2 lands 4 seconds after #1 on the same physical chest (entity id `11332`);
#4 lands 2 seconds after #3 on a separate chest (entity id `11759`).

### Unified parser shape

Both chest families share the open bracket:

```
ProcessStartInteraction\((-?\d+), [\d.]+, \d+, (?:True|False), "([^"]+)"\)
```

The 5th argument is the chest template name; the 1st argument is the
session-scoped entity id (negative for some prefabs, positive for others —
do not key on the sign). Loot drops in either family flag `ProcessAddItem`
with `True`, distinguishing chest-derived items from the bulk `False`-flagged
session-load `ProcessAddItem` storm at login.

### Display name resolution (strings_all)

`strings_all.json` carries area-namespaced display strings for every chest
prefab observed:

```
npc_AreaTomb1/LootChest1_Name    → "Old Storage Chest"
npc_AreaCave1/LootChest1_Name    → "Goblin Storage Chest"
npc_AreaTomb1/LootChest1_Desc    → "Somebody left their precious possessions in here."
```

> **Prefab names are NOT globally unique.** `LootChest1` exists in
> `AreaCave1` (display name "Goblin Storage Chest") *and* in `AreaTomb1`
> (display name "Old Storage Chest"). The 5th-arg of
> `ProcessStartInteraction` carries only the bare prefab name. **A parser
> that wants to translate to user-friendly text — or that wants
> per-area cooldown state — must track the player's current area and
> key on `<Area>/<Prefab>`, not the prefab alone.**

Some prefab families are global rather than area-scoped (the
`LootBackpack{N}` family — "Adventurer's Pack" — uses keys like
`npc_LootBackpack1_Name` with no area prefix). Those are transient
random-spawn drops with no refill cooldown and so out of scope for the
chest-cooldown signal documented here, but if a future feature needs to
resolve a non-chest prefab, lookup should fall back from
`npc_<Area>/<Prefab>_Name` → `npc_<Prefab>_Name`.

Area is reported in the log via `Teleport_<AreaKey>` `ProcessStartInteraction`
lines on zone entry; the area-load signal at session start is **verification
owed**.

### What's not signalled

- **Per-instance vs per-template state** — same caveat as
  `GoblinStaticChest1`. Two `LootChest1` spawns in the same zone presumably
  carry independent cooldowns, but the log payload doesn't disambiguate
  them. v1 of any feature should treat each `<Area>/<Prefab>` tuple as a
  single logical timer per character. Verification owed: open chest A,
  walk to chest B of the same template in the same area, click — does the
  modal fire (per-template) or does B loot fine (per-instance)?
- **Original-loot timestamp on the rejection.** The "will refill in N
  seconds" form lets a parser recover this by subtraction from a known
  cooldown duration — but the cooldown duration itself is not in the
  message body (the text says "no more than once per hour per player"
  which implies 3600 s). Treat 3600 s as the working assumption for this
  family until a longer remaining-seconds value is observed in the wild.

---

## Defeat-cooldown creatures

Regular world-spawn monsters that carry a per-character "defeat cooldown" —
once you kill one and loot the corpse, the same template won't grant loot
or skill rewards to that character for several hours, even on a fresh
respawn. Distinct from [Scripted-event bosses](#scripted-event-bosses)
below, which use a different signal mechanism (reduced silently rather
than refused outright).

Captured 2026-04-30 against `Megaspider` (pg-data `monster_SpiderBoss0_Name`,
AI key `Spider_Boss0`, directed-goal Id 4100). Two captures: a successful
kill+loot, then a re-kill on a different physical spawn ~10 minutes later
that hit the cooldown.

A second confirmation captured 2026-04-30 against **Olugax The Ever-Pudding**
(see [Scripted-event bosses](#scripted-event-bosses) for the boss-class
notes) — the same `"too recently"` rejection text fired at `14:08:02`,
1 h 17 m 59 s after a successful kill at `12:50:03`. The cooldown lower
bound from this single window is **`> 1h 18m`**. Olugax therefore shares
the defeat-cooldown signal mechanism, even though the original wiki note
treated scripted-event bosses as a distinct class.

> **Module interest — Gandalf / Loot source ([#64](https://github.com/arthur-conde/project-gorgon/issues/64)).**
> Same per-character cooldown-clock shape as static chests and repeatable
> quests. The Loot source's `kind: Chest | Defeat` discriminator separates
> these from chest-derived loot.

### Kill + loot bracket (success path)

```
[hh:mm:ss] LocalPlayer: ProcessUpdateSkill({type=...,xp=N,...}, False, ΔXP, 0, 0)   ← skill XP from kill
[hh:mm:ss] LocalPlayer: ProcessSetAttributes(<charId>, "[CUR_COMBAT_WISDOM], [<value>]")
[hh:mm:ss] LocalPlayer: ProcessScreenText(CombatInfo, "You earned <N> Combat Wisdom: Killed <Display Name>")
[hh:mm:ss] entity_<bossEntityId>: OnAttackHitMe(<finishingAbility>). Evaded = False
[hh:mm:ss] LocalPlayer: ProcessSetAttributes(<charId>, "[CUR_HEALTH, MAX_HEALTH, ...]")   ← post-kill restore
[hh:mm:ss] LocalPlayer: ProcessStartInteraction(<bossEntityId>, 10.5, 0, False, "")        ← arg 5 EMPTY
[hh:mm:ss] LocalPlayer: ProcessScreenText(GeneralInfo, "You searched the corpse and found N coins.")
[hh:mm:ss] LocalPlayer: ProcessAddEffects(<charId>, <charId>, "[60, ]", True)              ← post-kill effect
[hh:mm:ss] LocalPlayer: ProcessTalkScreen(<bossEntityId>, "Search Corpse of <Display Name>", "...", "", [], System.String[], 0, Corpse)
[hh:mm:ss] LocalPlayer: ProcessAddItem(<Item>(<instanceId>), -1, True)
[hh:mm:ss] LocalPlayer: ProcessRemoveLoot(<instanceId>)
   …repeated per item drop…
```

### Cooldown rejection (within-cooldown re-kill)

```
[hh:mm:ss] LocalPlayer: ProcessUpdateSkill(...)                                       ← XP STILL fires
                                                                                      ← no COMBAT_WISDOM bump
                                                                                      ← no CombatInfo "Killed a..." line
                                                                                      ← no [60,] post-kill effect
[hh:mm:ss] LocalPlayer: ProcessStartInteraction(<bossEntityId>, 10.5, 0, False, "")
[hh:mm:ss] LocalPlayer: ProcessScreenText(GeneralInfo, "You have already killed <Display Name> too recently. Strekios, god of Self Improvement, frowns upon your laziness and steals all the good loot.")
[hh:mm:ss] LocalPlayer: ProcessTalkScreen(<bossEntityId>, "Search Corpse of <Display Name>", "...", "", [], System.String[], 0, Corpse)
                                                                                      ← no ProcessAddItem / ProcessRemoveLoot
                                                                                      ← no "found N coins" line
```

### Cooldown-anchor signals (any of these works — same gate)

The full reward bundle fires together on a cooldown-clearing kill and is
suppressed together on a within-cooldown re-kill:

- The successful **loot bracket** itself: `ProcessAddItem` + `ProcessRemoveLoot`.
- The **CombatInfo wisdom line**: `ProcessScreenText(CombatInfo, "You earned <N> Combat Wisdom: Killed <Display Name>")`.
- The **`[CUR_COMBAT_WISDOM]` attribute bump**.
- The **`[60,]` post-kill effect**: `ProcessAddEffects(<charId>, <charId>, "[60, ]", True)`.

Combat Wisdom is **per-kill, not lifetime-once-per-character** — verified
against three Olugax kills (`Player-prev.log` at 15:30:24 and 03:21:43 ~12 hrs
apart, `Player.log` at 12:50:03), all of which emitted "+12 Combat Wisdom".
Its absence on the Megaspider re-kill is the defeat cooldown snatching it,
not a per-character lifetime gate. Either the loot bracket or the wisdom
line can serve as the "this kill counted" anchor.

### Rejection-text parser

The rejection sentence carries the boss's display name in a stable prefix.
Anchor the regex on the prefix only — the trailing flavor sentence
(`<Pantheon>, god of <Domain>, frowns upon your laziness…`) is constant
across servers and characters, but parsing it adds nothing. Suggested:

```
ProcessScreenText\(GeneralInfo, "You have already killed (.+?) too recently\.
```

> **Cooldown duration is NOT in the rejection text** (unlike static
> chests' "refill 3 hours after"). The duration also is **not in the
> bundled data** — verified absent in `strings_all.json`, `directedgoals.json`
> (Id 4100 has no Reuse field), `ai.json` (`Spider_Boss0` has no Reuse
> field), `tsysprofiles.json`, and `quests.json`. The duration lives
> server-side. Mithril's only path is **observation**: record the
> successful loot timestamp, watch for the next successful loot, infer
> the delta. Build up a per-creature table over time.

### Discriminator vs static chests

Both chest families and defeat-cooldown corpses route through
`ProcessStartInteraction` + (optionally) `ProcessAddItem`. The
`kind: Chest | Defeat` switch keys on the 5th arg of `ProcessStartInteraction`:

| Aspect | Chest (`GoblinStaticChest1`, `LootChestN`) | Defeat (corpse) |
|---|---|---|
| `ProcessStartInteraction` arg 5 | non-empty template name | **empty string `""`** |
| `ProcessTalkScreen` follow-up | none | `"Search Corpse of <Name>", …, Corpse` |
| Loot lines | `ProcessAddItem` only | `ProcessAddItem` **+ matched `ProcessRemoveLoot`** for each item |
| Display-name source | the prefab name itself (5th arg) | `ProcessTalkScreen` body (`"Search Corpse of <Name>"`) |
| Cooldown duration in rejection | yes (parseable) | no (must come from observation) |

### Per-template, not per-instance

The two captured kills hit different physical spawns (entity ids
`9061771` and `9066451`) of the same `Megaspider` template. The rejection
fired for both. The 5th arg of `ProcessStartInteraction` is empty for
corpses, so there is no template-name anchor on that line — the display
name comes from the `ProcessTalkScreen` body. The game keys defeat
cooldowns per template-name + per character; Mithril can mirror that
without per-instance state.

### Display-name normalization

Three forms appear in the log for one boss:

| Where it appears                              | Form           |
|-----------------------------------------------|----------------|
| `Selectable(Megaspider, ID…)`                 | `Megaspider`   |
| `ProcessTalkScreen("Search Corpse of …")`     | `Megaspider`   |
| `ProcessScreenText(CombatInfo, "Killed a …")` | `Mega-Spider`  |
| pg-data `monster_SpiderBoss0_Name`            | `Megaspider`   |
| pg-data `directedgoal_4100_Label`             | `Defeat a Megaspider` |

The pg-data canonical form is **`Megaspider`** (hyphenless); the AI key is
**`Spider_Boss0`** with display name resolved via
`monster_<InternalName>_Name` → `strings_all.json`. Parser should
normalize on the hyphenless form and treat `Mega-Spider` as a display
variant emitted only by the CombatInfo wisdom line.

> **Beware sibling bosses with similar names.** `monster_SpiderBoss2_Name`
> = `"Omegaspider"` (`directedgoal_4300_Label = "Defeat an Omegaspider"`)
> is a different boss with its own defeat cooldown. A naive substring
> match on "spider" would conflate them. Match the exact display name from
> the `ProcessTalkScreen` capture.

### Verification owed

- **Loot vs wisdom shared-gate confirmation.** Olugax loot cooldown is
  ~3 hours per playerbase convention; respawn timer is shorter. Killing
  Olugax, waiting ~1 hour, and re-killing on the same character should
  hit the loot cooldown. If wisdom fires while loot is rejected, then
  loot and wisdom are on independent gates and the wisdom signal is not
  safe as a loot-cooldown anchor (the [Scripted-event bosses](#scripted-event-bosses)
  section's existing observation that Olugax wisdom + loot both fire
  within-cooldown points this way for that class — but Megaspider's
  capture clearly suppresses both, so the two boss classes are
  meaningfully different and each needs its own verification).
- **Per-character cooldowns.** Cooldown is keyed per-character; confirm
  by killing on alt 1, then trying on alt 2 within the cooldown.
- **Sibling-boss cooldowns.** Confirm `Megaspider` and `Omegaspider`
  cooldowns are independent (kill Megaspider, immediately try Omegaspider
  — should succeed).

---

## Scripted-event bosses

Public, raid-style bosses that spawn on a fixed schedule and grant a
per-character reward with a cooldown — Olugax The Ever-Pudding is the
captured sample (3 h cooldown, known from out-of-band sources).

> Olugax also emits the same `"too recently"` rejection text used by the
> [Defeat-cooldown creatures](#defeat-cooldown-creatures) class — captured
> 2026-04-30 14:08:02, 1 h 17 m 59 s after the prior kill at 12:50:03.
> Earlier wiki notes treated scripted-event bosses as a distinct class
> that silently delivered reduced rewards on every kill; that hypothesis
> is now contradicted, and a single Loot-source parser can handle both
> classes off the shared rejection text. The 2026-04-23 sample below
> (two full-reward kills 2 h 04 m apart, both inside the assumed 3 h
> cooldown) is an unresolved anomaly — possibly a different character,
> a server reset, or a shorter actual cooldown than the 3 h folklore.

> **Module interest — Gandalf / timers.** Same shape as static chests
> and repeatable quests: a per-character cooldown clock, ideally
> log-driven. See the [gandalf-roadmap](https://github.com/arthur-conde/project-gorgon/blob/main/docs/gandalf-roadmap.md).

### Signals found

- **Boss-up announcement (chat, `[Status]`):**
  ```
  26-04-25 22:15:55	[Status] Olugax The Ever-Pudding is Off-Guard!
  ```
  Fires seconds before the kill window opens. Reliable, terse anchor for
  "boss is currently engageable."
- **Pre-spawn heads-up (chat, `[Global]`, optional):** Player-NPC
  free-text such as `Plockingtonsworth: Come one, come all! ... in 8
  minutes`. Too brittle to parse for automation; useful only as a
  human-readable heads-up.
- **Kill credit (player + chat, identical second):**
  ```
  [15:30:24] LocalPlayer: ProcessScreenText(CombatInfo, "You earned 12 Combat Wisdom: Killed Olugax the Ever-Pudding")
  26-04-29 16:30:24	[Status] You earned 12 Combat Wisdom: Killed Olugax the Ever-Pudding
  ```
- **Corpse open (player):**
  ```
  [15:30:28] LocalPlayer: ProcessTalkScreen(<id>, "Search Corpse of <BossName>",
    "<analytics body — cause of death, killer, per-attacker damage table>",
    "", [], System.String[], 0, Corpse)
  ```
- **Loot autoloot (player):** `ProcessAddItem(<Item>(<id>), -1, True)`
  followed by `ProcessRemoveLoot(<id>)` ~1 s after corpse open. Boss-typed
  drop pool (Olugax sample: ToxicSludge, Peridot/Tsavorite/Malachite/MossAgate,
  AmuletOfMaxArmor30/AmuletOfMaxHealth30, FaeClaw, WindstepShoes).

### Cooldown rejection (within-cooldown re-kill)

Identical signal to the [Defeat-cooldown creatures](#defeat-cooldown-creatures)
class — see that section's `Cooldown rejection` block for the full
suppression pattern. Captured for Olugax on 2026-04-30 at `14:08:02`:

```
[14:08:02] LocalPlayer: ProcessScreenText(GeneralInfo, "You have already killed Olugax The Ever-Pudding too recently. Strekios, god of Self Improvement, frowns upon your laziness and steals all the good loot.")
```

The 2026-04-23 prior observation (two kills 2 h 04 m apart, both with
full Combat Wisdom + loot, no rejection) remains unexplained. Until it's
re-investigated, treat cooldown duration as **observation-driven** — the
rejection text is the authoritative cd-hit signal, but the cd duration
itself is not in the log.

### Refill cooldown signal

A "reduced rewards" log line is known to fire when the cooldown has not
expired but has not yet been captured here. Until that signal is
identified and pinned down, any timer feature must:

1. Use the kill-credit line as the *kill detected* trigger.
2. Start the cooldown locally on first kill, suppress subsequent triggers
   until expiry (duration sourced from the wiki, e.g. 3 h for Olugax).
3. Replace the local suppression with the real "reduced rewards"
   detector once captured. **Verification owed.**

### What's not signalled

- **Per-character reward state at kill time.** No event distinguishes
  "you got the full reward" from "you got the cooldown-reduced reward"
  in any line captured so far — both kills inside the cooldown window
  emitted identical kill-credit and loot lines.
- **Cooldown duration per boss.** No log payload carries the cooldown.
  Wiki/community is the source of truth; treat the duration as
  per-boss config.
- **Spawn timer.** No log event marks the next-spawn time. The
  `is Off-Guard!` status is the only "boss is up now" signal; nothing
  precedes it with a known lead.

---

## Quest signals

Captured 2026-04-30 against the live client. Five quest-related
`Process*Quest` calls observed, plus the companion `ProcessBook` line
that hydrates `ProcessAddQuest`. Names corrected from the original
issue: the login signal is `ProcessLoadQuests` (plural S), not
`ProcessLoadQuest`.

> **Module interest — Gandalf / Quest source ([#63](https://github.com/arthur-conde/project-gorgon/issues/63))
> and repeatable-quest cooldowns ([#12](https://github.com/arthur-conde/project-gorgon/issues/12)).**

### Summary

| Event | Anchor line | Quest ID source |
|---|---|---|
| Journal load (login bulk) | `ProcessLoadQuests(<charId>, TransitionalQuestState[], [<list-A>], [<list-B>])` | Inline; A = WorkOrder quests, B = everything else |
| Quest selected | `ProcessSelectQuest(<questId>)` | Inline arg 1 |
| Quest accepted | `ProcessAddQuest(<charId>, TransitionalQuestState)` | **Opaque payload** — companion `ProcessBook` line carries the ID via `<<<quest_NNNNN_Name>>>` template |
| Quest progressed | `ProcessUpdateQuest(<charId>, TransitionalQuestState)` | **Not in line** — opaque payload |
| Quest completed | `ProcessCompleteQuest(<charId>, <questId>)` | Inline arg 2 — clean for cooldown clock |

### ProcessLoadQuests — bulk on login

```
[hh:mm:ss] LocalPlayer: ProcessLoadQuests(
  <localPlayerEntityId>,
  TransitionalQuestState[],
  [50208, 51252, 51258, ..., 50675],         ← list A: WorkOrder quests
  [3, 4, 5, 6, 7, 8, 9, 21001, 10, ...]      ← list B: everything else
)
```

- arg 1: local player entity id (changes per session).
- arg 2: empty `TransitionalQuestState[]` literal — type marker, no data.
- arg 3 (list A): all entries carry `"Keywords": ["WorkOrder"]` per
  `quests.json` — bulletin-board craft/delivery quests at NPCs like
  Fitz the Boatman.
- arg 4 (list B): regular favor quests (often with `FavorNpc` field),
  kill quests, storyline quests.

Across four login captures the lists were byte-identical, consistent with
both representing "lifetime accepted/completed" rather than active-only
state. Cross-reference IDs against `quests.json` (`Mithril.Shared/Reference/BundledData/quests.json`)
to figure out per-quest semantics.

### ProcessSelectQuest — currently-selected quest

```
[hh:mm:ss] LocalPlayer: ProcessSelectQuest(<questId>)
```

Single integer arg. Fires after `ProcessLoadQuests` on every login (the
most recently selected quest is persisted server-side) and whenever the
player changes their journal selection. Useful for "highlight this quest"
UI surfaces; not load-bearing for cooldowns.

### ProcessAddQuest — quest accepted

```
[hh:mm:ss] LocalPlayer: ProcessAddQuest(<charId>, TransitionalQuestState)
[hh:mm:ss] LocalPlayer: ProcessBook("New Quest: <<<quest_NNNNN_Name>>>", "<<<quest_NNNNN_Preface>>>", "", "", "", False, False, False, False, False, "")
[hh:mm:ss] LocalPlayer: ProcessAddEffects(<charId>, <charId>, "[29, ]", True)   ← post-accept effect
```

The `ProcessAddQuest` payload is **opaque** — just the type literal, no
quest ID. The quest ID is recoverable from the companion `ProcessBook`
line that fires on the same timestamp, via the unresolved
`<<<quest_NNNNN_Name>>>` localization template. Suggested regex:

```
ProcessBook\("New Quest: <<<quest_(\d+)_Name>>>"
```

Pair with the preceding `ProcessAddQuest` line on matching `<charId>` for
the canonical "quest started" event.

### ProcessUpdateQuest — objective progress

```
[hh:mm:ss] LocalPlayer: ProcessUpdateQuest(<charId>, TransitionalQuestState)
```

Same opaque-payload shape as `ProcessAddQuest` — no quest ID, no
discriminator for *which* objective ticked. Captures show it fires when
the player gains an item that satisfies a "collect N of X" objective.

**Limitation:** without an opaque-payload decoder we can't tell which
quest progressed, only that *something* did. Mithril can use it as a
"something changed, re-check journal state" trigger but not as a
standalone per-quest event.

### ProcessCompleteQuest — quest turned in

```
[hh:mm:ss] LocalPlayer: ProcessStartInteraction(<npcEntityId>, …, True, "<NPC_InternalName>")
[hh:mm:ss] LocalPlayer: ProcessCompleteQuest(<charId>, <questId>)
[hh:mm:ss] LocalPlayer: ProcessDeltaFavor(0, "<NPC_InternalName>", <amount>, True)   ← favor reward
[hh:mm:ss] LocalPlayer: ProcessAddItem(<RewardItem>(<id>), -1, True)                 ← item reward(s)
[hh:mm:ss] LocalPlayer: ProcessAddEffects(<charId>, <charId>, "[<effectId>, ]", True) ← optional buff reward
[hh:mm:ss] LocalPlayer: ProcessTalkScreen(<npcEntityId>, "", "<h1>Favor Complete: <<<quest_NNNNN_Name>>></h1>\n\n<<<quest_NNNNN_Success>>>...", "", [<favorDeltaList>], System.String[], 0, Generic)
```

The cleanest signal of the set:

- Quest ID is **arg 2** of `ProcessCompleteQuest`, no Talk-Screen scraping
  needed.
- Both args are simple integers; no opaque payload.
- The line's timestamp is the right cooldown anchor for repeatable
  quests (#12 / `QuestEntry.ReuseTime_Minutes` from `quests.json`).
- The companion `ProcessTalkScreen` body confirms the ID via
  `<<<quest_NNNNN_Name>>>` (sanity-check, not load-bearing).
- Reward bracket adjacent: `ProcessDeltaFavor`, `ProcessAddItem`,
  `ProcessAddEffects` for richer reward tracking.

### Repeatable-quest re-acceptance — no log signal

While a repeatable quest is on cooldown, the **UI hides the accept
option entirely** — there's no rejection dialog or screen text to parse.
For #12, Mithril's signal is the absence of an offer plus the prior
`ProcessCompleteQuest` timestamp + `quest.ReuseTime_Minutes` from
`quests.json`.

### What's not signalled

- **Which objective ticked.** `ProcessUpdateQuest`'s opaque payload hides
  the per-objective delta. Cross-correlating with adjacent `ProcessAddItem`
  lines is the closest workaround.
- **Quest source NPC at completion.** Inferable from the preceding
  `ProcessStartInteraction(<npcEntityId>, …, True, "<NPC_InternalName>")`
  — captured at the start of the conversation. Not in
  `ProcessCompleteQuest` itself.
- **`ProcessSelectQuest(<id>)` ID space.** The `20103` selected on every
  login in our captures doesn't appear in either `ProcessLoadQuests` list.
  Could be a directed-goal ID, a third quest state, or something else.
  **Verification owed.**
- **Multi-stage quest progression boundaries.** When a multi-stage quest
  advances between stages, does `ProcessUpdateQuest` fire on each stage
  boundary? `ProcessCompleteQuest` only on the final stage? Need a
  multi-stage quest capture to confirm. **Verification owed.**
