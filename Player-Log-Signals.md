# Player.log signals

Reference notes for what *Project Gorgon* emits to `Player.log` (and where
relevant `ChatLogs/`) for specific in-game systems Mithril parses or
might parse. One section per system. Each entry captures the event
shape, parsing pitfalls, and known unknowns. Anything captured against
"the live client" was sampled in 2026 unless otherwise noted.

Modules that consume these signals today:

- **Saruman** — Words of Power discovery + utterance.
- **Samwise** — gardening (not documented here yet; living in code).
- **Smaug** *(in flight)* — vendor pricing & purse calibration; consumes
  the [Vendor interactions](#vendor-interactions) verbs.
- **Gandalf** *(planned)* — repeatable-quest cooldowns and adjacent
  cooldown sources (see [gandalf-roadmap](https://github.com/arthur-conde/project-gorgon/blob/main/docs/gandalf-roadmap.md)).

Sections:

- [Words of Power](#words-of-power)
- [Gardening almanac](#gardening-almanac)
- [Static treasure chests](#static-treasure-chests)
- [LootChestN family (modal-rejection chests)](#lootchestn-family-modal-rejection-chests)
- [Wild gathering cooldowns (cows, trees)](#wild-gathering-cooldowns-cows-trees)
- [Defeat-cooldown creatures](#defeat-cooldown-creatures)
- [Scripted-event bosses](#scripted-event-bosses)
- [Quest signals](#quest-signals)
- [Weather (Vampirism sun-damage)](#weather-vampirism-sun-damage)
- [Inventory mutations](#inventory-mutations)
- [Vendor interactions](#vendor-interactions)
- [Motherlode maps (Mining survey)](#motherlode-maps-mining-survey)
- [Mineral / Geology surveys (directional)](#mineral--geology-surveys-directional)
- [Map asset loads (per-scene map textures)](#map-asset-loads-per-scene-map-textures)
- [World map UI (open / close / pan / zoom)](#world-map-ui-open--close--pan--zoom)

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
  Full grammar (the trailing `bool` distinguishing fresh allocation from
  re-emit, `ProcessUpdateItemCode`'s packed code, vault transfer pairing,
  the chat-side `[Status]` complement) lives in
  [Inventory mutations](#inventory-mutations).
- **`\n` in `ProcessBook` bodies** is the literal two characters
  backslash + n, not a real newline — the whole body is one string
  argument on a single log line.

---

## Cross-source timestamp contract

A load-bearing invariant every consumer needs to know up-front:
**`Player.log` timestamps are UTC; `ChatLogs/*.log` timestamps are
host-local.** The asymmetry is the root cause of
[mithril#183](https://github.com/moumantai-gg/mithril/issues/183) and
the design driver behind `PlayerLogClock` / `ChatLogClock` in
`src/Mithril.Shared/Logging/`.

The contract is **self-witnessing** on both sides:

- Every Player.log login banner carries both the bracketed time and
  the absolute UTC for that instant in the same line:
  ```
  [20:01:14] Logged in as character Emraell. Time UTC=05/19/2026 20:01:14. Timezone Offset 01:00:00
  ```
  The `Time UTC=…` value matches the `[HH:MM:SS]` bracket byte-for-byte
  on every login banner observed, in every timezone.
- The chat-side mirror of the same login banner carries the local
  timestamp and the originating timezone offset:
  ```
  26-05-19 21:01:14    ... Logged In As Emraell. Server Laeth. Timezone Offset 01:00:00.
  ```
  `local − offset = Player.log UTC`, exactly.

### Cross-machine corroboration (two-TZ proof)

Verified against two independent machines on opposite-sign timezones
(2026-05-19 captures):

| Machine | Player.log UTC | Chat local | Offset | Reconstructed UTC |
|---|---|---|---|---|
| Arthur (UTC+1, 2026-05-19) | `[20:01:14]` | `26-05-19 21:01:14` | `+01:00:00` | `20:01:14 UTC` ✓ |
| Arthur (UTC+1, 2026-05-19) | `[23:08:03]` | `26-05-20 00:08:03` | `+01:00:00` | `23:08:03 UTC` ✓ |
| Alt (UTC−7, 2026-05-19) | `[16:36:04]` | `26-05-19 09:36:04` | `-07:00:00` | `16:36:04 UTC` ✓ |

Opposite-sign offsets reproduce the same contract — the asymmetry is
universal, not a machine-local quirk.

### Chat-log files rotate by *local* date, not UTC date

The Arthur 23:08:03 UTC login crosses local midnight (00:08:03 +01:00
on May 20). The chat-side login banner for that event lands in
`Chat-26-05-20.log` — a different file from the same session's earlier
20:01:14 UTC events, which are in `Chat-26-05-19.log`. So a session
that crosses local-midnight is split across two chat files in the same
directory.

Practical consequence: any "today's chat" lookup that wants to be
timezone-correct has to glob the chat dir by *local* date, not derive
the filename from a UTC stamp.

### Consumer guidance

- A `DateTime` from `Player.log` is UTC. Lift to `DateTimeOffset` with
  `TimeSpan.Zero` (or use `PlayerLogClock` and let it emit a typed
  value already).
- A `DateTime` from a chat line is host-local. Lift to
  `DateTimeOffset` with the **originating** machine's offset — for
  live consumption the running machine's TZ is correct; for replay of
  another machine's logs use the offset from the login banner
  (`Timezone Offset HH:MM:SS`), not `TimeZoneInfo.Local`.
- **Parsing the `Time UTC=` banner: it is invariant-culture
  `MM/dd/yyyy HH:mm:ss` — month-first, slash-separated, zero-padded —
  *not* ISO `yyyy-MM-dd`.** The game writes it via .NET's invariant
  `DateTime.ToString()`, so the separator is always `/` and the order is
  always month-first regardless of the host locale. A parser that expects
  dashes silently rejects the banner and falls back to file-mtime date
  derivation, which can land a full day off and surface as a steady
  ~24 h pipeline "drift"
  ([mithril#942](https://github.com/moumantai-gg/mithril/issues/942)).
  Parse the fixed-width 19-char datetime prefix; the trailing
  `. Timezone Offset HH:MM:SS` belongs to the chat-local clock and is
  irrelevant to the UTC anchor (`Time UTC=` is already UTC).
- The two clocks already handle this internally; the contract is
  documented here for direct log readers (debug tooling, MCP queries,
  hand-investigation) that bypass the clock layer.

---

## Session boundaries

Every `Player.log` has four seams: process start, character-session
start, character-session end, process end. The grammar is consistent
across all observed captures, and there are clear discriminators that
tell apart clean exits, app-quit-from-world, and (TBD) crashes.

Verified against the `mithril-logs/ingest/` corpus — seven captures
covering single login, same-character relog, cross-character relog,
char-select-only, and fresh-file vs. rotation header cases.

### Start of log (process start)

`Player.log` line 1 is always:

```
Input System module state changed to: Initialized.
```

…immediately followed (within ~5 lines) by:

```
Initialize engine version: 6000.3.11f1 (3000ef702840)
```

The first **timestamped** line arrives at ~line 136 with a panel-load
event (`ClearCursor(SelectionController)`). The first usable
"client is ready for login" marker is:

```
[HH:MM:SS] Factories are initialized! Version: 0.5.18
EVENT(Ok): factoriesInitialized
```

The pre-timestamp boot block contains stack-trace dumps with raw
pointer addresses; these are ASLR-randomized and not stable across
runs.

#### Fresh-file vs. rotation — both produce identical first lines

When the game launches:

- If `Player.log` does not exist, a new one is created.
- If `Player.log` exists, it is **renamed to `Player-prev.log`** (any
  pre-existing `Player-prev.log` is overwritten), then a new
  `Player.log` is created.

**Both cases produce the same line 1 with no in-file rotation
marker.** A parser cannot tell from log content alone whether
rotation happened on this launch. The only rotation evidence is on
the filesystem.

Verified by diffing `ingest/just-startup.log` (deleted-file case)
against `ingest/2-startup-no-file-delete.log` (rotation case) —
only structural deltas were ASLR pointer addresses, timestamps,
sequential Steam ticket numbers, and crash-residue upload timing.

**Free secondary signal:** `Player-prev.log`'s presence — and
whether its tail line is `Input System module state changed to:
Shutdown.` — is a *"did the previous session end cleanly?"* check
that requires no in-process tracking.

### Start of character session

The seam is a tight 5-line burst. Line 2 carries the canonical
identity (and is the same line cited as the cross-source timestamp
witness above):

```
[HH:MM:SS] Vivox - LoginAsync(<CharName>)
[HH:MM:SS] Logged in as character <CharName>. Time UTC=MM/DD/YYYY HH:MM:SS. Timezone Offset HH:MM:SS
EVENT(Ok): loginCharacter, numChars=N
[HH:MM:SS] New Network State: PickingCharacter -> JoinedArea)
[HH:MM:SS] LOADING LEVEL Area<Zone>
```

The world is fully ready for in-game events at:

```
[HH:MM:SS] New Network State: JoinedArea -> InitializedArea)
```

…typically ~3–5 seconds after `LOADING LEVEL Area<Zone>`.

**Anchor for per-character identity:** the `Logged in as character`
line. Unambiguous, carries the character name, pins UTC ↔ local
offset inside the same log stream (see [Cross-source timestamp
contract](#cross-source-timestamp-contract)).

**Anchor for per-process identity (NOT per character):**
`Steam auth succeeded. We are using ticket #N` in the pre-character
boot block. The ticket is held for the *entire process lifetime* and
does **not** cycle when the player Logs out and back in (as the same
character or a different one). Confirmed by
`ingest/startup-login-logout-login-logout-quit-2-chars.log` where
ticket #16 spans Emraell → Logout → Haniel → Logout → Quit.

#### Per-connect handshake (before character pick)

Between `factoriesInitialized` and the character-pick burst above,
the connect handshake unfolds:

```
[HH:MM:SS] New Network State: Unconnected -> Connecting)
Connecting to s4.projectgorgon.com port 9002
[HH:MM:SS] Connect succeeded!
EVENT(Ok): connected, url=s4.projectgorgon.com, port=9002
[HH:MM:SS] New Network State: ConnectedButNotLoggedIn -> LoggingIn)
[HH:MM:SS] New Network State: Connecting -> ConnectedButNotLoggedIn)
[HH:MM:SS] New Network State: LoggingIn -> LoggedInButNoCharacters)
[HH:MM:SS] New Network State: LoggedInButNoCharacters -> GotCharacters)
[HH:MM:SS] LOADING LEVEL ChooseCharacter
```

⚠️ The `Connecting -> ConnectedButNotLoggedIn` transition is logged
*after* `ConnectedButNotLoggedIn -> LoggingIn`. Consumers cannot
rely on strict state-machine ordering of these lines.

### End of character session

`New Network State: InitializedArea -> Unconnected)` always fires on
a clean character-session end. The next ~2 lines discriminate the
flavour:

| Sequence after `InitializedArea -> Unconnected` | Interpretation |
|---|---|
| `LOADING LEVEL ` *(empty payload)* + `Logged out of Vivox successfully!` + `SetPanel(WaitScreen)` → `SetPanel(ServerSelect)` | Clean in-game **Logout** — returns to char-select. |
| `LOADING LEVEL ReconnectToServer`, preceded by `Cancelling Steam Auth Session Ticket #N` + `Shutting down cleanly.` | **App quit from in-world** — character session was active when shutdown fired. |
| *(no `InitializedArea -> Unconnected` at all, just shutdown)* | App quit from char-select or login screen — no character session was active. |

The blank `LOADING LEVEL ` is **not** a level load — it's the
in-game-Logout marker. Likewise `LOADING LEVEL ReconnectToServer` is
**not** a real level — it's the abrupt-termination flag for sessions
that were still in-world when shutdown began.

### End of log (process end)

A clean exit always finishes with three lines:

```
Input System module state changed to: ShutdownInProgress.
Input System polling thread exited.
Input System module state changed to: Shutdown.
```

…with `Shutdown.` being the absolute last line. Immediately before
the input-system shutdown block, on a user-initiated quit:

```
Cancelling Steam Auth Session Ticket #N
Shutting down cleanly.
```

**Truncation signal (provisional):** absence of the
`Input System module state changed to: Shutdown.` tail implies the
process was killed before clean shutdown — crash, force-close, power
loss, BSOD. Confirmation requires the still-outstanding crash/kill
capture below.

### Crash / involuntary disconnect — captures TBD

Two unhappy paths not yet covered by the corpus:

- **Crash / kill** — terminate the game process mid-session (Task
  Manager force-close or simulated crash). Open questions: does the
  file truncate at the last fully-flushed line, or mid-line? Is
  there a unique "session crashed" marker emitted just before the
  truncation, or is the only signal the missing `Shutdown.` tail?
- **Network disconnect** — pull the network mid-session and let the
  client time out. Open questions: does
  `InitializedArea -> Unconnected` fire as on a voluntary logout, or
  is there a distinct transition (e.g.
  `InitializedArea -> Reconnecting`)? Does the client retry visibly
  in the log?

These are required before any consumer (replay tools, gap-detection
logic, session-bracketing parsers) can claim full coverage of the
session-boundary grammar.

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

## Gardening almanac

The in-game **Gardening Almanac** is opened via a
`ProcessStartInteraction` against an almanac entity in the world (the
specific entity name / negative-id signature is **verification owed** —
see open questions below). When opened, PG emits a single `ProcessBook`
line carrying the current and upcoming seasonal-bonus events. This is
the only known signal that surfaces the seasonal-bonus calendar to log
consumers — the schedule is otherwise invisible outside the in-game UI.

Mithril does not consume this today (no `GardenSeasonStateService` or
similar). Samwise treats gardening events line-by-line and is unaware
of seasonal bonuses.

### Event shape

```
[23:08:30] LocalPlayer: ProcessBook(
  "Gardening Almanac",
  "<h1>Current Gardening Events:</h1>
   <indent=20><h2>Squash Season in Rahu</h2></indent>
   <indent=20>Squashes grown in the Rahu area will yield an extra squash at harvest.</indent>
   <indent=20><i>Ends in 4 hours 51 minutes</i></indent>


   <h1>Upcoming Gardening Events:</h1>
   <indent=20><h2>Green Pepper Season in Serbule</h2></indent>
   <indent=20>Green peppers grown in the Serbule area will yield an extra green pepper at harvest.</indent>
   <indent=20><i>Starts in 4 hours 51 minutes</i></indent>

   <indent=20><h2>Desert Rose Season in Eltibule</h2></indent>
   <indent=20>Desert roses grown in the Eltibule area will yield an extra desert rose at harvest.</indent>
   <indent=20><i>Starts in 1 day 4 hours</i></indent>",
  "GardeningAlmanac",
  "", "", False, False, False, False, False, "")
```

Same 11-argument `ProcessBook(title, body, kind, "", "", bool×5, "")`
shape as the [Words of Power](#words-of-power) discovery book — sibling
parsers, different `kind` discriminator (`"GardeningAlmanac"` vs the WoP
discovery's).

### Body grammar

The body is one string argument that decomposes into two `<h1>` blocks:

- `<h1>Current Gardening Events:</h1>` — active bonuses.
- `<h1>Upcoming Gardening Events:</h1>` — scheduled bonuses.

Each block contains zero or more event groups. Per group, three
indented lines:

| Element | Format |
|---|---|
| Heading | `<indent=20><h2><Crop> Season in <Area></h2></indent>` |
| Description | `<indent=20><Crops> grown in the <Area> area will yield an extra <crop> at harvest.</indent>` |
| Time delta | `<indent=20><i>(Ends\|Starts) in <duration></i></indent>` |

Duration grammar (from the sample): `<N> hours <M> minutes` /
`<N> day <M> hours`. Plural/singular agreement on the units is
**verification owed** (does "1 hours" appear, or "1 hour"?).

### Decoded sample (2026-05-23 capture)

| State | Crop | Area | Time remaining |
|---|---|---|---|
| Active | Squash | Rahu | Ends in 4h 51m |
| Upcoming | Green Pepper | Serbule | Starts in 4h 51m |
| Upcoming | Desert Rose | Eltibule | Starts in 1d 4h |

The Squash-ends and Green-Pepper-starts deltas match to the minute,
implying back-to-back rotation (one event ends as the next begins —
the bonus calendar is a continuous schedule, not interleaved gaps).

### Interaction bracket

Opening the almanac in-game produces a tight ~1-second bracket:

```
[hh:mm:ss] LocalPlayer: ProcessFirstEverInteraction("AlmanacGardening:0;false;false;0;0;")
[hh:mm:ss] LocalPlayer: ProcessStartInteraction(-163, 5, 0, False, "AlmanacGardening")
[hh:mm:ss] LocalPlayer: ProcessDoDelayLoop(1, Read, "Reading Almanac...", 0, AbortIfAttacked, IsInteractorDelayLoop)
[hh:mm:ss] <engine sound noise — SkillBook_Reading>
[hh:mm:ss+1] LocalPlayer: ProcessBook("Gardening Almanac", "<body>", "GardeningAlmanac", "", "", False, False, False, False, False, "")
[hh:mm:ss+1] ShowBook("Gardening Almanac", "GardeningAlmanac"). Current book is null
[hh:mm:ss+1] LocalPlayer: ProcessEndInteraction(-163)
```

Stable structural facts:

- **Entity name token:** `"AlmanacGardening"` (Unity GameObject /
  prefab name). **Stable across zones** — verified against captures
  from two different maps; both use the bare `"AlmanacGardening"`
  token with no zone suffix.
- **Negative interactor id:** `-163` and `-219` observed across two
  different almanacs in different zones. Per the [General
  patterns](#general-patterns) note, negative ids are stable within a
  session for fixed-world objects but reused by other interactors
  elsewhere. Don't key off the bare id; the `"AlmanacGardening"` name
  string is the anchor — id only brackets the matching
  `ProcessEndInteraction`.
- **Delay loop:** `Read` action, "Reading Almanac…", 1 second. The
  `ProcessBook` line lands at the *end* of the delay, so the bracket
  is ~1 s long even on a no-op open.
- **Bracket close:** `ProcessEndInteraction(<same id>)` immediately
  after `ShowBook`.

`ProcessFirstEverInteraction("AlmanacGardening:0;false;false;0;0;")`
follows the standard packed-descriptor shape — same `:0;false;false;0;0;`
trailer seen on the [Static treasure chests](#static-treasure-chests)
ProcessFirstEverInteraction. Treat as informational only; the
`ProcessStartInteraction` line is the authoritative interaction marker.

### Trigger semantics — pull-on-UI-open

This is a **pull** signal, not a push. The `ProcessBook` line fires
only when the player physically interacts with an in-world almanac
entity; there is no auto-emit on event-boundary transitions or
periodic refresh (verification owed for the latter; an
across-boundary capture would confirm).

A consumer that wants seasonal-bonus data has to either:

1. Prompt the user to open the almanac at boot / periodically, then
   parse on the next `ProcessBook` observation.
2. Cache the most recent observation and treat it as stale after some
   TTL — but then "stale" needs to compare against the embedded
   `Ends in / Starts in` deltas, which are *relative to the moment
   PG emitted the line*, so the cache has to record the observation's
   wall-clock UTC and compute current state from there.

### Decoded samples

Three captures across two zones (2026-05-23):

**Capture 1 — `[23:08:30]`, Almanac id `-163`:**

| State | Crop | Area | Time remaining |
|---|---|---|---|
| Active | Squash | Rahu | Ends in 4 hours 51 minutes |
| Upcoming | Green Pepper | Serbule | Starts in 4 hours 51 minutes |
| Upcoming | Desert Rose | Eltibule | Starts in 1 day 4 hours |

**Capture 2 — `[02:08:09]`, same almanac id `-163`:**

| State | Crop | Area | Time remaining |
|---|---|---|---|
| Active | Escarole | Serbule | Ends in 1 hour 51 minutes |
| Upcoming | Potato | Gazluk | Starts in 1 hour 51 minutes |
| Upcoming | Violet | Eltibule | Starts in 1 day 1 hour |

**Capture 3 — `[02:16:33]`, different almanac (id `-219`) in a
different zone, ~8 minutes after Capture 2:**

| State | Crop | Area | Time remaining |
|---|---|---|---|
| Active | Escarole | Serbule | Ends in 1 hour 43 minutes |
| Upcoming | Potato | Gazluk | Starts in 1 hour 43 minutes |
| Upcoming | Violet | Eltibule | Starts in 1 day 1 hour |

Observations across the set:

- **Calendar depth ≫ 3.** Capture 2's crop set (Escarole / Potato /
  Violet) is entirely disjoint from Capture 1's (Squash / Green Pepper
  / Desert Rose). The 3-event visible window is a rolling slice, not
  the full rotation.
- **Back-to-back rotation confirmed across crops.** All three captures
  show the active-event-ends and next-event-starts deltas matching to
  the minute. No idle gaps between events.
- **Calendar is per-server, not per-almanac.** Captures 2 and 3 came
  from two different almanacs in two different zones, ~8 minutes apart,
  and returned the same crop set with the deltas decremented by exactly
  the elapsed wall-clock minutes. A consumer only needs to track one
  calendar state — every almanac in the world returns the same data.
- **Deltas are emission-time relative, minute-resolution.** Between
  Capture 2 and Capture 3 the active-event remaining ticked from
  `1 hour 51 minutes` to `1 hour 43 minutes` — matching the 8m 24s of
  elapsed wall-clock. The "Violet starts in 1 day 1 hour" line stayed
  identical across the two — confirming the longer-duration rounding
  doesn't tick visibly at this granularity.

### Duration grammar

Confirmed from Capture 2's `Ends in 1 hour 51 minutes` and
`Starts in 1 day 1 hour`:

- Singular `hour` / `day` when N = 1.
- Plural `hours` / `days` when N > 1.
- Two-part format: `<N> <unit1> <M> <unit2>` (e.g. `4 hours 51 minutes`,
  `1 day 4 hours`). Whether single-unit forms ever appear (e.g.
  `5 minutes` alone, or `1 day` alone) is **verification owed** — a
  capture inside the last minute / first minute of an event would
  show this.

### What's not signalled

- **Bonus magnitude.** The body's prose says "an extra squash" — is
  every bonus exactly +1 of the crop, or do other events use different
  multipliers / different bonus mechanics (rare-yield boost, growth-
  speed boost, water-cooldown reduction)? Needs sampling across more
  event types.
- **Plot vs. seed area.** "Squashes grown in the Rahu area" — does the
  game key the bonus by the *plot's* zone (where the planter is) or by
  some "seed origin" attribute? Matters for Samwise's plot-tracking
  model.
- **Event-boundary transitions.** Does anything fire when the active
  event ends and the next begins, or is the only way to notice a
  transition to re-open the almanac?
- **Empty-calendar state.** Does the body emit with empty `<h1>` blocks
  when no events are active / upcoming, or does PG omit the block
  entirely? (Unlikely to occur given the observed back-to-back rotation,
  but worth confirming.)
- **Single-unit duration forms.** Does PG drop the second unit when
  the second component is 0 — i.e. exactly on the hour, does it say
  `Ends in 4 hours` instead of `Ends in 4 hours 0 minutes`?

### Verification owed

- **Multiplier shape** — does a bonus other than `+1 <crop>` exist?
  Needs sampling across more event types.
- **Empty-calendar body** — does the line emit when no events are
  active?
- **Single-unit duration forms** — see "What's not signalled."

Once filled in, this section should pair with a Mithril issue for a
`GardenSeasonStateService` (sibling of the celestial moon-phase
producer, #490) that consumes the parsed body and exposes
`Active` / `Upcoming` event lists to Samwise.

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

## Wild gathering cooldowns (cows, trees)

A third class of cooldown-bearing world entity, distinct from the two
chest families above. Captured 2026-05-10 against `Cow_Bessie` and
several `AppleTree` instances in Serbule.

> **Module interest — Gandalf.** Cows fit the chest-cooldown model
> (one entity per name, single per-character cooldown) and as of #177
> are tracked via the same bracket → AddItem → cache path as static
> chests. Trees do **not** fit — see [Why trees can't be tracked
> per-name](#why-trees-cant-be-tracked-per-name) below.

### Cows — uniquely-named per individual

Each milkable cow has its own internal name (`Cow_Bessie`,
`Cow_Moolanda`, …) — name *is* identity, same as
`EltibuleSecretChest`.

#### Successful milking bracket

```
[23:29:46] LocalPlayer: ProcessStartInteraction(5298, 7, 0, False, "Cow_Bessie")
[23:29:46] LocalPlayer: ProcessUpdateItemCode(124320276, 524289, True)        ← consume Empty Bottle
[23:29:46] LocalPlayer: ProcessAddItem(BottleOfMilk(125046910), -1, True)     ← gain Bottle of Milk
                                                                              ← no close signal, no harvest verb
```

Three lines fire in the same log second. No `ProcessDoDelayLoop` (so
the existing harvest-verb filter doesn't suppress it), no
`ProcessWaitInteraction`, no `ProcessEnableInteractors` close. The
bracket commits as a chest row via the standard AddItem path.

The `ProcessUpdateItemCode` immediately before `ProcessAddItem` is the
"consume bottle, produce milk" transaction signature — same shape that
fires for `WaterWell` and (probably) druid summons. Real chests don't
emit `ProcessUpdateItemCode` because they don't consume from the
player's inventory.

#### Cooldown rejection — `ProcessScreenText(ErrorMessage, ...)`

```
[23:39:45] LocalPlayer: ProcessStartInteraction(5298, 7, 0, False, "Cow_Bessie")
[23:39:45] LocalPlayer: ProcessScreenText(ErrorMessage, "You've already milked Bessie in the past hour.")
```

Critical differences from the chest rejection grammar:

| | Chest | Cow |
|---|---|---|
| Channel | `GeneralInfo` | `ErrorMessage` |
| Verb | `looted` | `milked` |
| Subject | `this chest` | `Bessie` (cow's *friendly* name, not `Cow_Bessie`) |
| Tense | Forward-looking (`will refill N hours after you looted it`) | Relative-past (`in the past hour`) |
| Anchor info | Tells us the cooldown explicitly | Tells us only the cooldown bound; nothing about *when* you milked her |

The cow rejection text says nothing about *when* you milked Bessie — only that it was within the cooldown window. To compute the unlock
time, a tracker correlates this against the cached
`LearnedChest.LastObservedAt` (the most recent successful milking
bracket): `LastObservedAt + 1 hour = unlock time`.

The existing `ChestRejectionParser` does not match this grammar. A
sibling parser (or a generalised rejection regex) would be needed to
auto-learn cow cooldowns from rejections.

Verification owed: does the text always say `"in the past hour"`, or
does it vary (`"in the past 30 minutes"` if milked very recently)?
Affects whether the parser needs to extract the duration or can hardcode
1 hour for cows.

### Trees — shared name, per-instance per-action cooldowns

Wild fruit/lumber trees in Serbule. Multiple instances share the same
internal name (`AppleTree`); each instance has independent cooldowns
for **two distinct activities**, distinguished by verb in the rejection
text.

#### Successful interaction brackets

```
[23:40:14] LocalPlayer: ProcessStartInteraction(17136942, 7, 0, False, "AppleTree")
[23:40:14] LocalPlayer: ProcessDoDelayLoop(3, Gather, "Collecting Fruit...", 0, AbortIfAttacked, IsInteractorDelayLoop)

[23:40:18] LocalPlayer: ProcessStartInteraction(17136942, 7, 0, False, "AppleTree")
[23:40:18] LocalPlayer: ProcessDoDelayLoop(3, ChopLumber, "Collecting Lumber...", 0, AbortIfAttacked, IsInteractorDelayLoop)
```

Both fire `ProcessDoDelayLoop` with `IsInteractorDelayLoop` — same
shape as `LemonTree` fruit gather captured under #91. Verbs differ
(`Gather` for fruit, `ChopLumber` for wood) and so do the body strings,
but both are interactor-bound delay loops and both are correctly
suppressed by the bracket tracker's harvest-verb filter today.

#### Cooldown rejections — `ProcessTalkScreen(...)`

Each activity has its own rejection grammar, riding on
`ProcessTalkScreen` (a third channel beyond `ProcessScreenText(GeneralInfo)`
for chests and `ProcessScreenText(ErrorMessage)` for cows):

**Lumber chop on cooldown:**

```
[23:40:22] LocalPlayer: ProcessStartInteraction(17136942, 7, 0, False, "AppleTree")
[23:40:22] LocalPlayer: ProcessPreTalkScreen(17136942, PreTalkScreenInfo)
[23:40:22] LocalPlayer: ProcessTalkScreen(17136942, "",
            "You've already chopped the dead wood from this tree.\n\n
             <i>[You can use this tree again in 3 minutes 59 seconds.]</i>",
            "", [], System.String[], 0, Generic)
```

**Fruit gather on cooldown:**

```
[23:42:16] LocalPlayer: ProcessStartInteraction(17292570, 7, 0, False, "AppleTree")
[23:42:16] LocalPlayer: ProcessPreTalkScreen(17292570, PreTalkScreenInfo)
[23:42:16] LocalPlayer: ProcessTalkScreen(17292570, "",
            "You've already picked the ripe apples from this tree.\n\n
             <i>[You can harvest more apples in 5 minutes.]</i>",
            "", [], System.String[], 0, Generic)
```

Body grammar (parameterised by activity + tree species):

| Activity | Body grammar |
|---|---|
| Lumber chop | `"You've already chopped the dead wood from this tree. [You can use this tree again in M minutes N seconds.]"` |
| Fruit gather | `"You've already picked the ripe <fruit> from this tree. [You can harvest more <fruit> in M minutes.]"` |

The fruit grammar would say `"picked the ripe lemons / oranges /
bananas"` for `LemonTree` / `OrangeTree` / `BananaTree`. Lumber grammar
appears uniform across tree species (always `"dead wood"`).

Captured cooldowns: lumber chop ≈ 4 min, fruit gather ≈ 5 min.

#### Why trees can't be tracked per-name

Three trees captured 2026-05-10 in close succession:

| Tree | Interactor id | Activities triggered |
|---|---|---|
| #1 | `17136942` | Gather, ChopLumber, ChopLumber-rejection |
| #2 | `17259851` | Gather, ChopLumber, ChopLumber-rejection |
| #3 | `17292570` | Gather, Gather-rejection |

All three named `AppleTree`. At 23:42 the player effectively had **six
live cooldowns** (3 trees × 2 actions) keyed under a single internal
name. The chest cache literally cannot represent that.

(name, interactor_id) keying doesn't survive sessions either — positive
interactor ids are runtime-assigned and won't match across server
restarts or zone reloads. Samwise gets away with player-planted crops
because each crop has a server-anchored *planting-event* id; world-
spawned trees have no such anchor.

So trees fall outside both:

- **Gandalf chest model** — assumes name = identity, breaks for shared-name entities.
- **Samwise gardening model** — assumes player planted the entity with a server-issued id; wild trees have no such id.

The harvest-verb filter at
[LootBracketTracker.cs](https://github.com/arthur-conde/project-gorgon/blob/main/src/Gandalf.Module/Services/LootBracketTracker.cs)
correctly suppresses tree commits today; the rejection-text also gets
silently swallowed by the same dialog-discard branch that handles
storage chests (`ProcessTalkScreen` → `ResetIdle`). Net result: trees
never produce chest rows. This is the right behaviour given the
modelling break.

### Summary — three rejection grammars

| Class | Channel | Grammar |
|---|---|---|
| Chest | `ProcessScreenText(GeneralInfo, ...)` | `"You've already looted this chest! (It will refill N <unit>s after you looted it.)"` |
| Cow | `ProcessScreenText(ErrorMessage, ...)` | `"You've already milked <Name> in the past <unit>."` |
| Tree | `ProcessTalkScreen(id, "", ..., ...)` body | `"You've already <verbed> the <thing> from this tree. [You can <action> in M minutes [N seconds].]"` |

Each grammar requires its own parser. The chest one is implemented as
[`ChestRejectionParser`](https://github.com/arthur-conde/project-gorgon/blob/main/src/Gandalf.Module/Parsing/ChestRejectionParser.cs);
cow + tree are not.

### What's not signalled

- **Per-action cooldown anchor on trees.** The rejection text gives
  remaining time with seconds precision, but the bracket tracker only
  knows when the *interaction* started, not when the previous action
  succeeded (which may have been a different Mithril session). Tree
  cooldowns are thus only knowable forward-from-rejection, not
  retroactively from the AddItem.
- **Cow milking exact timestamp recovery.** Same issue — the rejection
  is relative-past with bound granularity, doesn't encode the exact
  prior milking time.
- **Druid summon harvest brackets** — captured *check on growing* shape
  shows only `ProcessUpdateDescription`; the *ripe-harvest* bracket
  shape is unverified. Likely follows tree harvest pattern
  (delay-loop-with-verb) given the gardening domain alignment.

---

## Defeat-cooldown creatures

Mobs that carry a per-character "defeat cooldown" — once you kill one
and loot the corpse, the same template won't grant loot or skill rewards
to that character for several hours, even on a fresh respawn. Covers
both **regular world-spawn cooldown bosses** (Megaspider, Gruzark, …)
and **scripted-event bosses** (Olugax The Ever-Pudding) — the
[Scripted-event bosses](#scripted-event-bosses) section below catalogues
their *spawn-cycle* signals (Off-Guard, pre-spawn chatter), but their
cooldown gate runs through this section's signal mechanism.

Captured 2026-04-30 against `Megaspider` (pg-data `monster_SpiderBoss0_Name`,
AI key `Spider_Boss0`, directed-goal Id 4100). Two captures: a successful
kill+loot, then a re-kill on a different physical spawn ~10 minutes later
that hit the cooldown.

A second confirmation captured 2026-04-30 against **Olugax The Ever-Pudding** —
the same `"too recently"` rejection text fired at `14:08:02`, 1 h 17 m 59 s
after a successful kill at `12:50:03`. The cooldown lower bound from this
single window is **`> 1h 18m`**. Olugax therefore shares the same signal
mechanism as Megaspider, even though earlier wiki notes treated
scripted-event bosses as a distinct class with silent reduced rewards;
that hypothesis is contradicted, so a single Loot-source parser handles
both.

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
- The **CombatInfo wisdom line**: `ProcessScreenText(CombatInfo, "You earned <N> Combat Wisdom: Killed <Display Name>")`. **Mithril uses this as the canonical anchor + auto-discovery signal** — Combat Wisdom is awarded only on defeat-cooldown-class kills, so the line's existence is itself proof "this NPC is a boss." No hand-curated catalog needed; the parser strips a leading `a / an / the` article and passes the remaining display name to the Loot source.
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

- **Per-character cooldowns.** Cooldown is keyed per-character; confirm
  by killing on alt 1, then trying on alt 2 within the cooldown.
- **Sibling-boss cooldowns.** Confirm `Megaspider` and `Omegaspider`
  cooldowns are independent (kill Megaspider, immediately try Omegaspider
  — should succeed).

---

## Scripted-event bosses

Public, raid-style bosses that spawn on a fixed schedule and grant a
per-character reward with a cooldown — Olugax The Ever-Pudding is the
captured sample (3 h cooldown, known from out-of-band sources). Their
cooldown gate runs through the
[Defeat-cooldown creatures](#defeat-cooldown-creatures) signal mechanism
(corpse-search positive + `"too recently"` rejection); the section below
documents the *spawn-cycle* signals that are unique to this sub-class.

> **Module interest — Gandalf / timers.** Same shape as static chests
> and repeatable quests: a per-character cooldown clock, ideally
> log-driven. See the [gandalf-roadmap](https://github.com/arthur-conde/project-gorgon/blob/main/docs/gandalf-roadmap.md).

### Spawn-cycle signals (Olugax-specific)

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
  *Note the case difference:* the CombatInfo line uses lowercase `the`,
  while the corpse-search positive signal (the cooldown anchor) uses
  capital `The`. The Loot-source parser anchors on the corpse-search
  form.
- **Loot autoloot (player):** `ProcessAddItem(<Item>(<id>), -1, True)`
  followed by `ProcessRemoveLoot(<id>)` ~1 s after corpse open. Boss-typed
  drop pool (Olugax sample: ToxicSludge, Peridot/Tsavorite/Malachite/MossAgate,
  AmuletOfMaxArmor30/AmuletOfMaxHealth30, FaeClaw, WindstepShoes).

The corpse-open signal shape and rejection text are common to both
sub-classes — see [Defeat-cooldown creatures](#defeat-cooldown-creatures)
for the canonical capture and parser regex.

### Earlier-anomaly resolution

A 2026-04-23 sample of two full-reward Olugax kills was previously
flagged as anomalous on the assumption they were 2 h 04 m apart (inside
the 3 h cooldown). Re-checking the chat-log timestamps —
`12:51:10` and `15:55:41` — the actual delta is **3 h 04 m 31 s**, just
past the cooldown. Both kills were legitimately post-cooldown; there's
no anomaly. The original arithmetic was wrong.

### What's not signalled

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

---

## Weather (Vampirism sun-damage)

PG's **Vampirism** skill makes the player take damage in sunlight. The
ambient weather condition gates whether that is happening, so weather is
a real game-mechanic input — not cosmetic — for a Vampirism-safety
feature.

> **Module interest — Mithril.GameState + a future consumer.** A
> deliberately *dumb* `Mithril.GameState.Weather` producer is shipped
> (parser → `IPlayerWeatherTracker`, area-scoped tracker, Palantir
> *World State → WEATHER* debug surface). It surfaces the raw condition
> string + the opaque flag and does **no** sun-damage classification —
> see *Why the producer must stay dumb* below. The Vampirism consumer
> that owns the `(family, tier) → takes-damage` map is future work.

### Event shape

```
[hh:mm:ss] LocalPlayer: ProcessSetWeather("<condition>", <bool>)
```

Single verb. Arg 1 is a quoted condition string; arg 2 is an opaque
boolean. Captured samples: `ProcessSetWeather("Foggy", True)`,
`ProcessSetWeather("Cloudy 1", …)`, `ProcessSetWeather("Cloudy 3", …)`.

### Condition strings are tiered

Conditions are **not** flat names — they carry an intensity tier:
`"<Family> <N>"` (e.g. `Cloudy 1`, `Cloudy 3`). The lone `"Foggy"`
sample suggested flat names; the `Cloudy N` captures disprove that. The
full family list and tier range are unverified.

### Weather is per-map

Owner-confirmed: weather belongs to the map and does **not** carry from
one map to the next. Mithril's tracker drops it on a map change and
reads "unknown" until the new map emits its own `ProcessSetWeather`, so
a foggy/sunny value never bleeds across a zone (the Vampirism-relevant
failure mode). Whether PG re-emits weather on zone entry (a replay
burst, like map pins) or only on genuine transitions is **Verification
owed**.

### Empirical Vampirism sun-damage map

The damage outcome is decided by the **tier number, not the family
name** — verified in-game 2026-05-18:

| Condition  | Takes sun damage? |
|------------|-------------------|
| `Cloudy 1` | **yes**           |
| `Cloudy 3` | **no**            |

Within a family the relationship is monotonic so far (higher tier = more
cloud cover = shaded/safe). The full `(family, tier) → takes-damage` map
and the `Cloudy 2` boundary are not yet captured.

### Why the producer must stay dumb

A naive name-based rule (`condition contains "Cloudy"` ⇒ safe) is
**wrong for half the observed tiers** — the player takes sun damage in
`Cloudy 1`. Any classification baked into the GameState producer would
already be incorrect, which is why it surfaces the raw string verbatim
and leaves `(family, tier) → damage` to the consumer. Treat the
condition+tier as an opaque key against an empirically-built table, not
a parseable predicate.

### Verification owed

- **The opaque `Flag` bool.** Meaning unknown from samples (plausibly a
  crossfade-vs-instant flag, or a login-resync vs. live-change flag).
  Does a `False` form occur, and when?
- **Zone-entry replay.** Does PG re-emit the current map's weather on
  login / zone entry (replay burst), or only on a genuine change? The
  tracker is idempotent + drop-on-map-change, which is correct under
  either, but the catalog entry depends on knowing.
- **Full condition vocabulary.** Families beyond `Cloudy`/`Foggy`
  (`Clear`? rain/snow?), the tier range per family, and the `Cloudy 2`
  damage boundary.
- **Promotion to `log-patterns.json`.** Held back deliberately until the
  grammar above is corpus-verified — the catalog is the settled
  cross-tool contract; an unverified pattern must not cement a guess.

## Inventory mutations

The full grammar of how PG announces inventory changes across both
`Player.log` and `ChatLogs/`. Mithril's `IInventoryService`
([`Mithril.GameState.Inventory`](https://github.com/moumantai-gg/mithril/blob/main/src/Mithril.GameState/Inventory/InventoryService.cs))
consumes everything below to maintain the live `instanceId →
(InternalName, StackSize, Confirmed)` map.

### `ProcessAddItem(<InternalName>(<instanceId>), <slot>, <bool>)`

The "an inventory item now exists at this id" announcement. Fires for
loot, harvests, vault withdrawals, craft outputs, stack splits, and the
session-replay flush at login / zone-change. Carries **no size field**.

- `<InternalName>` — the same string used as `items.json`'s
  `InternalName` (e.g. `MagicTooth`, not `Magic Tooth`).
- `<instanceId>` — global monotonic counter; opaque, stable across
  splits/merges/sessions, used as the key by `ProcessDeleteItem`,
  `ProcessUpdateItemCode`, `ProcessRemoveFromStorageVault`. Empirically
  shown to **not** bit-pack the stack size — multiple `x2` MagicTooth
  ids share no common bits beyond the counter prefix.
- `<slot>` — bag slot index, or `-1` for "auto-place." Observed values
  are `-1` or small non-negative ints (`126`, `127`).
- `<bool>` — **the fresh-vs-re-emit discriminator.** See below.

#### The trailing `bool` (arg3) — fresh allocation vs re-emission

Empirical contract from a 13 MB live `Player.log` sample:

| arg3 | Meaning | Chat `[Status]` follows? |
|---|---|---|
| `True` | Fresh server-side allocation (loot, harvest, split-off, vault withdrawal — anything entering inventory from outside) | Yes |
| `False` | Re-emission of an existing entity (zone change, login session-replay) | **No** |

Distribution in the sample:

```
$ grep -E '^\[[0-9:]+\].*ProcessAddItem.*, False\)$' Player.log \
    | awk -F'[][]' '{print $2}' | sort | uniq -c | sort -rn

    128 21:38:49     ← zone change
    127 21:12:34     ← zone change
    127 21:04:50     ← zone change
    127 20:01:18     ← login session-replay flush
```

All 509 `arg3=False` AddItems in the entire file land in exactly four
single-second bursts — each ~127 items, i.e. the player's full
inventory snapshot. Zero `False` values scattered across normal play.
Same character had `arg3=True` on every loot/harvest/split/vault
withdrawal during the session, and two specific ids appear as both:

```
[21:30:09] ProcessAddItem(MagicTooth(102484434), 126, True)    ← fresh vault withdrawal
[21:38:49] ProcessAddItem(MagicTooth(102484434), -1, False)    ← re-emit in zone-change burst
```

Operational consequence: `arg3=False` ⇒ no `[Status]` chat partner is
coming for this AddItem (a stranded queue slot under naive correlation).
Mithril issue [#526](https://github.com/moumantai-gg/mithril/issues/526)
tracks the `IInventoryService` fix.

### `ProcessDeleteItem(<instanceId>)`

The item at this id is gone. Fires when:

- A stack is consumed entirely (eaten, planted, used up by a recipe).
- A stack is absorbed by a merge into another bag stack (the absorbed
  id dies, the survivor takes an `UpdateItemCode` for its new size).
- A stack is deposited to vault (bag-side id deleted; vault-side
  re-emerges on next withdrawal as a fresh AddItem with a new id).

Carries no size or name — consumers must have already mapped the id
via an earlier `ProcessAddItem` to know what was deleted.

### `ProcessUpdateItemCode(<instanceId>, <code>, <bool>)`

Authoritative for in-place stack-size mutations: splits (survivor side),
merges (survivor side), consume-from-stack, recipe-decrements.

`<code>` is a packed 32-bit value:

| Bits | Field | Recovery |
|---|---|---|
| 31–16 (high 16) | `stackSize − 1` | `(code >> 16) + 1` |
| 15–0 (low 16) | Per-item type code | `code & 0xFFFF` |

The `-1` offset on the size half is because size 0 is meaningless, so
the engine maps the encoded zero to size 1, buying one more
representable value (max 65 536, far beyond any real cap).

The low 16 bits are **not** the same TypeID used as the `items.json`
key — for MagicTooth (items.json key `item_1114`) the encoded value is
`0x041A = 1050`. Some other type-identifying integer the engine
maintains. Reproducible per item type (same low-16 across all
`UpdateItemCode` events for any MagicTooth id), so it's stable, just
not the TypeID-as-known-by-reference-data. The high 16 bits are the
load-bearing half; the low 16 is informationally redundant for size
tracking (the InternalName from the paired AddItem already identifies
the type).

The trailing `bool` (arg3) is unidentified empirically — both `True`
and `False` observed for size-increase and size-decrease mutations
alike. Synthetic test fixtures use `True`; live real-world captures of
splits and merges both showed `False`. Possibly a "first-UpdateCode
after AddItem" flag, but unconfirmed.

### `ProcessRemoveFromStorageVault(<vault-arg1>, <vault-arg2>, <instanceId>, <stackSize>)`

Fires on vault-to-bag transfers. Carries the literal post-withdrawal
stack size, authoritative when present.

The `<instanceId>` is either:

- The **bag-side** id (when withdrawing to an empty slot — paired with
  a fresh `ProcessAddItem` for the same id, same timestamp).
- The **vault-side** id (when merging into an existing bag stack — the
  bag survivor takes an `UpdateItemCode`, the vault-side id is dropped
  without ever being added to bag state).

`IInventoryService` filters by "is this id already in `_map`?" to keep
only the bag-side case.

`<vault-arg1>` / `<vault-arg2>` are observed as `-37` / `-1` in
withdrawal samples. Meaning not decoded — likely vault metadata
(vault-instance id, container slot?). Bag-side correlation doesn't
need them.

### Chat `[Status]` complement (`ChatLogs/`)

The `[Status]` channel carries the **count** for inventory additions —
the one slice not encoded anywhere in `Player.log`. Two forms:

```
[Status] <DisplayName> added to inventory.            ← count = 1
[Status] <DisplayName> x<N> added to inventory.       ← count = N
```

`<DisplayName>` is the player-facing item name (e.g. `Magic Tooth`),
**not** the InternalName from `ProcessAddItem` (`MagicTooth`).
Consumers must resolve via `items.json`'s `Name` field.

When `[Status]` fires (and when it doesn't):

| Action | Chat `[Status]` fires? |
|---|---|
| Loot / harvest pickup (fresh new bag entry) | ✓ |
| Vault withdrawal into empty slot (fresh bag-side id) | ✓ |
| Vault withdrawal merged into existing bag stack | ✓ (no fresh AddItem; just `UpdateItemCode` on survivor) |
| Stack split (fresh split-off id) | ✓ |
| Intra-bag merge (both sides already in inventory) | ✗ |
| Intra-bag consume (`UpdateCode` shrink, no AddItem) | ✗ |

Cleanly: chat `[Status]` fires whenever items enter your inventory
from outside it, regardless of whether the destination is a fresh
slot or a merge into an existing stack. It does not fire for purely
intra-bag reorganization.

### Replay asymmetry — load-bearing

`IPlayerLogStream` replays the entire session backlog in-order ahead
of any live line, no opt-out. `IChatLogStream` is **live-only** — no
replay. Consequence: at cold start, every replayed `ProcessAddItem`
flows through with no chat partner possible. For carryover stacks
(in inventory before the current session) the initial size is
unknowable from logs alone — only an items-export reconcile fills
that gap.

This asymmetry combined with chat-correlation by `InternalName` FIFO
inside a 5 s window means cold-start mis-correlation between a
carryover id and a live chat status is reachable; the arg3-driven
fix in #526 closes that window for re-emit AddItems.

### Decoded sample — stack splits across a 4-minute window

Six rapid splits of a single MagicTooth source stack (id 109953434,
10 → 1 across the sequence), with each split-off announced as a
`[Status] Magic Tooth xN` chat line:

```
Player.log (UTC)                                                  Chat (local +1h)
[21:30:11] ProcessAddItem(MagicTooth(109953434), 127, True)         22:30:11  x4   ← vault withdrawal
           ProcessRemoveFromStorageVault(-37, -1, 109953434, 4)
[21:31:31] ProcessUpdateItemCode(109953434, 525402, False)          22:31:31  x1   ← split off 1, survivor → 9
           ProcessAddItem(MagicTooth(135107823), -1, True)
[21:32:36] ProcessUpdateItemCode(109953434, 394330, False)          22:32:36  x2   ← split off 2, survivor → 7
           ProcessAddItem(MagicTooth(135108467), -1, True)
[21:32:40] ProcessUpdateItemCode(109953434, 263258, False)          22:32:40  x2   ← split off 2, survivor → 5
           ProcessAddItem(MagicTooth(135108493), -1, True)
[21:32:43] ProcessUpdateItemCode(109953434, 197722, False)          22:32:43  x1   ← split off 1, survivor → 4
           ProcessAddItem(MagicTooth(135108510), -1, True)
[21:33:59] ProcessUpdateItemCode(109953434, 1114, False)            22:33:59  x3   ← split off 3, survivor → 1
           ProcessAddItem(MagicTooth(135109150), -1, True)
```

Note: `ChatLogs` timestamps are **local time**; `Player.log` is
**UTC**. See the
[Cross-source timestamp contract](#cross-source-timestamp-contract)
section above for the full invariant, two-machine corroboration, and
the local-vs-UTC chat-file rotation rule (#183 root cause).

### Verification owed

- **`ProcessUpdateItemCode` arg3 semantics.** Real-world captures of
  both splits and merges show `False`; synthetic tests use `True`.
  Whether the flag carries any signal (first-UpdateCode-after-AddItem?
  client-vs-server-initiated?) is unconfirmed.
- **The low 16 bits of `code`.** Stable per item type but **not**
  matching the `items.json` `item_<NNNN>` key. What table the engine
  is keying off is unknown — likely an internal TypeID distinct from
  the export-facing one.
- **`ProcessRemoveFromStorageVault` arg1 / arg2.** Observed `-37` /
  `-1`; meaning not decoded.

## Effects

Three Player.log verbs cover the live effect lifecycle on the local
player. Mithril's `IPlayerEffectsStateService`
([`Mithril.GameState.Effects`](https://github.com/moumantai-gg/mithril/blob/main/src/Mithril.GameState/Effects/PlayerEffectsStateService.cs))
consumes all three to maintain the live `catalogId → EffectState` map
keyed by effect-catalog id. Sample density across 4 captures from
`mithril-logs/sessions/2026-05/Player-2026-05-20-0002.log`: 252
`ProcessAddEffects`, 478 combined `ProcessRemoveEffects` /
`ProcessUpdateEffectName`.

### `ProcessAddEffects(<targetCharId>, <sourceCharId>, "[<catalogId1>, <catalogId2>, ...]", <bool>)`

Adds one or more effects to a character. The local-player line is
prefixed `LocalPlayer:`; non-player targets fire under their own
`<actor>:` prefix and are out of scope for the
local-only `IPlayerEffectsStateService`.

- `<targetCharId>` — character receiving the effects.
- `<sourceCharId>` — character that applied them. `0` is the
  "system / login-replay" sentinel (observed exclusively on
  `arg4 == False` bursts); a value equal to `<targetCharId>` is the
  "self-applied" tell for live applications.
- The bracketed list contains **catalog ids** — the small ints from
  `effects.json` (e.g. `302` = Performance Appreciation base,
  `13303` = Metal Armor Suit Bonus). The list arrives as a quoted
  string and commonly ends with a trailing comma (e.g. `"[15361, ]"`).
- `<bool>` — the **fresh-vs-re-emit discriminator** (loosely parallels
  `ProcessAddItem` arg3, see [§Inventory mutations](#inventory-mutations)):

| arg4 | Meaning |
|---|---|
| `True` | Active application — covers genuine live applications (user actions) AND passive equipment-bonus re-applies fired by the gear-equip system at zone-load. Same shape; the service cannot distinguish them from the log alone. |
| `False` | Login / zone-replay snapshot of *persistent* effects (food buffs, status conditions). `<sourceCharId>` is `0`. **NOT a complete snapshot of currently-active effects** — equipment-derived effects re-emit immediately afterwards as separate `True` adds. |

Captured shape:

```
[20:01:17] LocalPlayer: ProcessAddEffects(25042203, 0, "[26015, 39006008, 53122008, 39532004, ...]", False)
[20:01:19] LocalPlayer: ProcessAddEffects(25042203, 25042203, "[13303, ]", True)
[20:08:06] LocalPlayer: ProcessAddEffects(25042203, 25026486, "[15361, ]", True)
[21:39:35] LocalPlayer: ProcessAddEffects(25098977, 25098977, "[302, ]", True)
```

### `ProcessRemoveEffects(<targetCharId>, [<instanceId1>, <instanceId2>, ...])`

Removes one or more effects from a character by **per-application
instance id** (large ints, e.g. `259278`). The instance-id space is
**distinct** from the catalog-id space used by Add. The bracketed
list is **unquoted** (not a string literal).

```
[20:08:17] LocalPlayer: ProcessRemoveEffects(25042203, [259278,])
[21:39:49] LocalPlayer: ProcessRemoveEffects(25098977, [259320,])
```

The catalog-id / instance-id bridge is exposed **only** via
`ProcessUpdateEffectName` (below). Consumers cannot correlate a
Remove back to its originating Add without one — the catalog-id-only
majority (equipment bonuses, character traits) is therefore
unremovable by id from the live-set's perspective. See
`IPlayerEffectsStateService`'s "lingering-by-design" semantics for
unnamed entries (issue #590 "Known unknowns").

### `ProcessUpdateEffectName(<targetCharId>, <effectInstanceId>, "<displayName>")`

Assigns a runtime-generated display name to a specific effect
instance. Typically follows a same-timestamp `ProcessAddEffects` for
effects that encode dynamic state in their label (level-tagged
effects, named food buffs):

```
[21:39:35] LocalPlayer: ProcessAddEffects(25098977, 25098977, "[302, ]", True)
[21:39:35] LocalPlayer: ProcessUpdateEffectName(25098977, 259320, "Performance Appreciation, Level 0")
```

Captures show Adds and Updates interleave 1:1 by emission order
(e.g. `[302]` Add → Update `259320` → `[303]` Add → Update `259321`
at the same instant), so under the live service's
single-instance-per-catalog-id assumption the correlation is
unambiguous: the Update names the most-recently-added un-named
entry. **NOT emitted for every Add** — only for effects PG decides to
name dynamically.

### Verification owed

- **Single-instance-per-catalog-id.** Captures don't show two
  concurrent entries of the same catalog id on the player at the
  same time, but the game's actual constraint is unconfirmed. The
  service designs for single-instance (re-apply = timestamp refresh,
  no duplicate Added); if duplicates ever surface, the store grows
  to `Dictionary<int, List<EffectState>>`.
- **`sourceCharId == 0`.** Observed only on `arg4 == False` snapshot
  bursts. Hypothesis: "system / no applier on replay." Live
  applications always carry a non-zero applier in captures. Worth
  corroborating with a larger capture before treating `0` as a
  stable sentinel.
- **Effect expiration.** No `ProcessExpireEffects` verb observed.
  Timed effects must expire silently; whether PG re-emits a snapshot
  after expiration or simply omits expired entries on the next
  zone-replay is uncaptured.
- **`arg4 == True` conflation.** Genuine user-action applications
  and passive equipment-bonus re-applies fired at zone-load share
  the same shape. Consumers that need to distinguish (e.g. Pippin
  Gourmand: was this Add a player ate-something event, or just a
  zone-load re-emit?) must rely on a co-signal (e.g.
  `IInventoryService.Deleted` on the same timestamp) rather than the
  bool alone.
- **`ProcessUpdateEffectName` ordering.** The "most-recently-added
  un-named entry at the same char-id" correlation assumes Update
  follows Add within the same instant. Verified in every captured
  pair but not formally guaranteed by PG.
- **Promotion to `log-patterns.json`.** Held back until the grammar
  above is corpus-verified on a wider sample — the catalog is the
  settled cross-tool contract; an unverified pattern must not cement
  a guess.

## Vendor interactions

Three Player.log verbs cover the NPC-vendor lifecycle: opening the
screen, selling an item, and the vendor's resulting gold update. The
buy direction is **not yet captured** in a sample scrape — see
[Known unknowns](#vendor-known-unknowns).

Consumed by **Smaug** ([smaug-roadmap](https://github.com/moumantai-gg/mithril/blob/main/docs/smaug-roadmap.md));
canonical parser at
[`src/Smaug.Module/Parsing/VendorLogParser.cs`](https://github.com/moumantai-gg/mithril/blob/main/src/Smaug.Module/Parsing/VendorLogParser.cs).

### `ProcessVendorScreen` — vendor window opens

```
[hh:mm:ss] LocalPlayer: ProcessVendorScreen(
    <entityId:int>,
    <favorTier:enum>,
    <vendorGoldCurrent:long>,
    <goldResetAt:long>,
    <vendorGoldCap:long>,
    "<greeting>",
    VendorInfo[],          # forSale
    VendorInfo[],          # buyback / specials (TBD)
    VendorInfo[],          # specials / training (TBD)
    VendorPurchaseCap[],
    [<categoryIds:int,…>], # negative ids, e.g. -1201, -1601, …
    System.String[],
    <activeCategory:int>   # e.g. -1601
)
```

Field meanings (decoded against a live `Player.log`, 2026-05-19, UTC):

| Pos | Field | Notes |
|---|---|---|
| 1 | `entityId` | World-instance id of the NPC, not an `npcs.json` key. **Same value** also appears as arg-1 of the immediately-preceding `ProcessTalkScreen(<entityId>, …)` and the earlier `ProcessStartInteraction(<entityId>, _, _, _, "NPC_<key>")`. The Start line is the **only** carrier of the stable NPC key — bind `entityId → NPC_<key>` there and stash it. |
| 2 | `favorTier` | Bare enum token — `Despised`, `Disliked`, `Neutral`, `Tolerated`, `Liked`, `LikeFamily`, `SoulMates`, etc. Same vocabulary as elsewhere in the log. |
| 3 | `vendorGoldCurrent` | Vendor's current purse, in copper. Decreases as the player sells. |
| 4 | `goldResetAt` | **Unix epoch ms.** Stable per-vendor refresh anchor — the same value appears unchanged in every subsequent `ProcessVendorUpdateAvailableGold` line for the same vendor instance during the same refresh cycle. `0` means the vendor is at cap and has nothing pending (in that case `current == cap`). |
| 5 | `vendorGoldCap` | Vendor's max purse, in copper. Per-NPC. |
| 6 | `greeting` | Vendor flavour line — empty string `""` on revisits. Identifies the vendor template when an `entityId → NPC_<key>` binding has been lost (no preceding Start observed). |
| 7-9 | `VendorInfo[]` | Three lists, all printed as the bare type token — the engine's `ToString` doesn't dump items inline. **Unrecoverable from the log.** If vendor stock content is needed, scrape it from a different surface (chat-side `ProcessShopMessage`, screen scraping, or static reference data). |
| 10 | `VendorPurchaseCap[]` | Bare type token in the log, but the data **is recoverable** from `npcs.json` — see [Vendor purchase caps](#vendor-purchase-caps-recoverable-from-npcsjson). |
| 11 | category-id list | Negative ints in `[…]` brackets. Stable per-vendor (e.g. armour vendors carry `-1201`, `-1101`, `-1301`, `-1401`). Meaning not decoded — likely category / item-class filters. |
| 12 | `System.String[]` | Bare token; contents not surfaced. |
| 13 | `activeCategory` | Negative int matching one of the entries in field 11. The category-tab the vendor screen opens to. |

### `ProcessVendorAddItem` — player sold one item

```
[hh:mm:ss] LocalPlayer: ProcessVendorAddItem(<price:long>, <InternalName>(<instanceId:long>), <bool>)
```

Fires once per item sold. The `<instanceId>` matches the inventory
item's instance id and pairs with a `ProcessDeleteItem(<instanceId>)`
line emitted **on the same timestamp** (typically the immediately-preceding
line). The price is the exact copper the vendor paid.

The trailing `bool` is `False` in observed sell samples; its meaning is
unconfirmed (possibly `wasFreshlyAdded` / `isBuyback` / similar).

### `ProcessVendorUpdateAvailableGold` — vendor purse refresh

```
[hh:mm:ss] LocalPlayer: ProcessVendorUpdateAvailableGold(<vendorGoldCurrent:long>, <goldResetAt:long>, <vendorGoldCap:long>)
```

Fires after **each** sell transaction. Fields match positions 3 / 4 / 5
of `ProcessVendorScreen` exactly:

- `vendorGoldCurrent` — the vendor's purse *after* paying for the sold item.
- `goldResetAt` — unchanged from the opening `ProcessVendorScreen` (this is the binding key between the opened screen and its updates).
- `vendorGoldCap` — unchanged.

### Observed sell-flow bracket

End-to-end shape, single sell (Player.log line numbers from a real session, NPC entity id `14165`, item `TrophyWolfSkin`, sale price `750`):

```
[03:46:34] LocalPlayer: ProcessTalkScreen(14165, "", "Hey again! Need something?", "", […], System.String[], 0, Generic)
[03:46:37] LocalPlayer: ProcessVendorScreen(14165, SoulMates, 3880, 1779831592324, 4000, "", VendorInfo[], VendorInfo[], VendorInfo[], VendorPurchaseCap[], [-1201,-1601,-1101,-1301,-1801,-1701,], System.String[], -1601)
[03:46:43] LocalPlayer: ProcessDeleteItem(128544120)
[03:46:43] LocalPlayer: ProcessVendorAddItem(750, TrophyWolfSkin(128544120), False)
[03:46:43] LocalPlayer: ProcessVendorUpdateAvailableGold(3130, 1779831592324, 4000)
```

Notes from the trace:

- Vendor purse went `3880 → 3130` (Δ −750), matching the sale price exactly. So vendor gold accounting is byte-accurate against the price field — no rounding, no hidden fee.
- `goldResetAt = 1779831592324` (= 2026-05-27 17:53:12 UTC, ~7 days out) is **identical** in the screen-open line and the post-sell update line. Treat it as the per-refresh-cycle key, **not** a per-transaction value.
- The `ProcessDeleteItem` carries the same instance id (`128544120`) as the `ProcessVendorAddItem` — the sold item moves from the player's inventory directly into the vendor's buyback inventory on the same instance id. (Same as the chest-loot bracket; see [Inventory mutations](#inventory-mutations).)

### Resolving entityId → NPC key

`ProcessVendorScreen` doesn't carry the NPC key; only the world-instance
`entityId`. The same `entityId` appears as arg-1 of:

- `ProcessStartInteraction(<entityId>, <uid>, <favor>, <bool>, "NPC_<key>")` — earliest in the bracket; **only** line that carries the stable `"NPC_<key>"` string token.
- `ProcessTalkScreen(<entityId>, …)` — fires immediately before the vendor screen.

A consumer should bind `entityId → NPC_<key>` on `ProcessStartInteraction`,
keep it for the open-vendor session, and discard on `ProcessEndInteraction(<entityId>)`.

The `"NPC_<key>"` string is **literally** the dictionary key in
`npcs.json` (e.g. `NPC_Joe` → Joeh, the Serbule armour vendor) — no
prefix stripping needed.

### Vendor purchase caps (recoverable from `npcs.json`)

Although `VendorPurchaseCap[]` in the log is unrecoverable, the caps
themselves live in **`npcs.json` → `Services[].CapIncreases[]`** for any
Service entry with `Type: "Store"`. Each entry is a colon-delimited
triple `<favorTier>:<copperCap>:<categoryKeywords,…>`.

Example from `NPC_Joe` (= entity `12307` in the sample log):

```json
{
  "CapIncreases": [
    "Despised:5000:Armor,Weapon",
    "Friends:10000:Armor,Weapon",
    "CloseFriends:20000:Armor,Weapon",
    "BestFriends:40000:Armor,Weapon",
    "LikeFamily:50000:Armor,Weapon",
    "SoulMates:60000:Armor,Weapon"
  ],
  "Favor": "Despised",
  "Type": "Store"
}
```

Cross-check against the live log: `ProcessVendorScreen(12307, LikeFamily, 48637, ..., 50000, ...)`
→ favor tier `LikeFamily`, cap `50000` — exactly the `LikeFamily:50000:Armor,Weapon`
entry. The `vendorGoldCap` field (arg 5) in `ProcessVendorScreen` is the
**effective** value for the player's current favor tier; `npcs.json` is
the table the engine looks it up in.

Caveat: some NPCs carry **multiple** Services entries each with their
own `CapIncreases` (different category keywords). The category-id list
(field 11 of `ProcessVendorScreen`) is the only log-side signal of which
category slice the open vendor screen is showing — see [Known unknowns](#vendor-known-unknowns)
for the decoding gap.

<a name="vendor-known-unknowns"></a>
### Known unknowns

- **Buy flow.** No `ProcessVendorBuy…` or analogous purchase verb has been
  observed in the sample log. The bracket for the player **buying** from
  a vendor is uncaptured. (Hypothesis: `ProcessAddItem` on the player
  side + a `ProcessVendorRemoveItem` on the vendor side, mirroring the
  sell flow, but **unverified**.)
- **`VendorInfo[]` is unrecoverable** *(not a TBD — a verdict).* All
  three slots print as the bare type token; the engine's `ToString`
  doesn't surface contents. The for-sale stock, buyback list, and
  specials/training catalogue all have to come from a non-log surface
  (chat-side message, screen scrape, or static reference data) if a
  consumer needs them.
- **Trailing `bool` on `ProcessVendorAddItem`.** Always `False` in sell
  samples.
- **Negative category-id list (field 11).** `-1201`, `-1601`, `-1101`,
  `-1301`, `-1401`, `-1801`, `-1701`, `-2001`, `-2301`, `-1501` observed
  across five vendor templates. Stable per-vendor; meaning not decoded.
  These look like the log-side handle for the category-slice / Services
  entry, but the mapping to `npcs.json` `Services[].CapIncreases[]`
  category keywords (`Armor`, `Weapon`, …) is not established.
- **`activeCategory` (last arg).** `-1601` in every observed open;
  whether it varies by vendor or by player state is unknown.

## Motherlode maps (Mining survey)

A **Mining** survey item ("… Motherlode Map") that range-locates a buried
metal node. Distinct from the directional Geology/Treasure-Cartography
surveys (which emit a named `<a>m <dir> and <b>m <dir>` line **and** a
`ProcessMapFx((X,Y,Z),…)` absolute coordinate) and from the
[[Treasure-System]] page's TSys augmentation / Treasure-Cartography skill
— PG overloads "treasure"; these are unrelated systems. Decoded against a
live capture (Kur Mountains; verified across a real farming session,
2026-05-19) for Legolas Motherlode mode.

> **Module interest — Legolas.** This is the sole signal source for
> Motherlode triangulation. The grammar below is *load-bearing*: it
> establishes there is **no per-map identity** in the log, which forces
> the order-based read→treasure binding and the create-on-use model
> (mithril#521; session lifecycle mithril#519).

### Interaction sequence

**Measuring read** (map *not* consumed — reusable until the dig):

```
[22:09:20] LocalPlayer: ProcessDoDelayLoop(1, Unset, "Using Kur Mountains Simple Metal Motherlode Map", 5305, AbortIfAttacked)
[22:09:22] LocalPlayer: ProcessScreenText(ImportantInfo, "The treasure is 1285 meters from here.")
```

**Completing dig** (player standing on the node — consumes the map):

```
[15:48:28] LocalPlayer: ProcessDoDelayLoop(1, Unset, "Using Kur Mountains Simple Metal Motherlode Map", 5305, AbortIfAttacked)
[15:48:29] LocalPlayer: ProcessDeleteItem(134820164)
[15:48:29] LocalPlayer: ProcessUpdateSkill({type=Mining,raw=33,bonus=1,xp=265,tnl=1000,max=50}, True, 255, 0, 0)
[15:48:29] LoadAssetAsync: miningnodesilvernophysics. …
[15:48:29] Completed miningnodesilvernophysics. Status=Succeeded. … (part of MiningNodeSilverNoPhysics)
```

Use-line shape: `ProcessDoDelayLoop(<delaySec>, <verb>, "Using
<ItemDisplayName>", <iconId>, AbortIfAttacked[, IsInteractorDelayLoop])`.
The quoted text is `"Using " + item *display* name` (not the
`InternalName`); the display name is **area + quality tier**
("Kur Mountains Simple Metal Motherlode Map"; pg-data v470 has ~9
variants across Kur/Ilmari/Gazluk × Simple…Superb). `<iconId>` = 5305
for the metal family.

### Source — Player.log is canonical; the chat mirror is redundant

Both streams carry the distance:

```
[20:08:57] LocalPlayer: ProcessDoDelayLoop(1, Unset, "Using Kur Mountains Simple Metal Motherlode Map", 5305, AbortIfAttacked)
[20:08:58] LocalPlayer: ProcessScreenText(ImportantInfo, "The treasure is 1105 meters from here.")
```

and the chat side:

```
26-05-19 20:08:58	[Status] The treasure is 1105 meters from here.
```

The Player.log `ProcessScreenText(ImportantInfo, …)` is canonical; the chat `[Status]` line is a redundant mirror of the same datum. Consumers should subscribe to the Player.log line — **chat-side correlation is not required** for this signal. Reading both events from a single source (Player.log) means the use → distance pairing is bounded within one stream's monotonic order; there is no cross-source poll-skew, no second-resolution tie across two independently-tailed files, and no need for a `IChatLogStream` dependency on the consumer. Verified empirically across a four-use motherlode batch (Kur Mountains, 2026-05-19, 20:08:57–20:09:11): every `ProcessDoDelayLoop("Using …")` is followed by exactly one `ProcessScreenText(ImportantInfo, "The treasure is N meters from here.")` ~1 s later, in Player.log only — the chat mirror adds no information.

`ProcessScreenText` more generally is the in-game banner channel. The three observed namespaces on this page are:

| Namespace | Channel | Captured example |
|---|---|---|
| `GeneralInfo` | Re-loot banner (chest cooldown rejection) | `"You've already looted this chest! …"` |
| `ErrorMessage` | Cooldown error (cow cooldown rejection) | `"You've already milked Bessie in the past hour."` |
| `ImportantInfo` | Status banner — motherlode distance (and similar player-facing readouts) | `"The treasure is N meters from here."` |

### Measuring vs completing — the discriminator

- Use **→ `ProcessScreenText("The treasure is N meters from here.")`**
  (~1 s later; mirrored to ChatLogs as `[Status] The treasure is N
  meters from here.`) = a **measuring read**. Distance only — no
  direction, no name, no coordinate. There is **no `ProcessMapFx`**, so
  no absolute target coordinate exists; the location is solvable only by
  range-only multilateration across ≥3 read positions.
- Use **→ `ProcessDeleteItem(<instanceId>)` within ~1 s with NO distance
  line** = the **completing dig**. Also fires `ProcessUpdateSkill(
  {type=Mining,…})` — **absent at skill cap**, so not a reliable anchor
  — and spawns a node (`LoadAssetAsync: miningnode…` /
  `MiningNode…NoPhysics`).

### Loot is decoupled — items-found is a data ceiling

The dig does **not** deliver loot; it *spawns a mining node*. The
ore/slab/pyrite/gold comes from **mining that node afterward**, an
arbitrary time later, as ordinary Mining `ProcessAddItem` output with
**no log link** back to the motherlode. "Items found from a motherlode"
is therefore **not derivable from any log signal** (`IInventoryService`
or otherwise). The only sound session summary is **maps dug** (count of
motherlode-map `ProcessDeleteItem`) **+ elapsed time**.

### What's not signalled

- **Per-map identity.** A stack of same-type maps emits byte-identical
  use lines; the inventory `slot` is not in the line (and isn't the grid
  the player arranges by). Read→treasure binding must be order-based
  (declared-order / serial), not log-derived.
- **The treasure coordinate.** Range only; no `ProcessMapFx`.
- **The loot yield.** Decoupled via the spawned node (above).
- **Per-read live position.** `LocalPlayer: ProcessNewPosition` is rare
  (~7 in a 34 MB session) — the per-read fix must come from a feeder
  (the `@me`/character-named pin, mithril#497, is the high-accuracy one),
  not a position verb.

### Verification owed

- **Use-line verb token.** Live capture shows `Unset`; older synthetic
  test fixtures used `UseItem`. Confirm the real vocabulary and whether
  it varies by item/skill.
- **Map-type vocabulary.** The ~9 names are pg-data v470 (metal family);
  whether non-metal motherlode types or other areas exist is unconfirmed.
- **Log rotation.** Live `Player.log` rotates mid-session (→
  `Player-prev.log`); empirical decoding must scan rotations or the dig
  data reads as "missing."
- **`log-patterns.json` promotion.** These are **Player.log** signals;
  the catalog covers **chat** parsers only (catalog-parity convention).
  The catalogable line, if a chat parser is added, is the mirror
  `[Status] The treasure is N meters from here.` — not the
  `ProcessDoDelayLoop`/`ProcessDeleteItem` Player.log lines.

## Mineral / Geology surveys (directional)

A **Surveying** skill action that awards a single-use **survey item**;
opening the result populates the map with directional pins via
`ProcessMapFx`; later **using** a placed survey invokes the **Geology**
skill to dig up the named mineral and (often) a speed-bonus item.
Distinct from [Motherlode maps](#motherlode-maps-mining-survey)
(range-only, Mining skill, no per-map identity) and from the
[Treasure System](Treasure-System) (TSys augmentation /
Treasure-Cartography). Decoded against a live capture (Serbule,
2026-05-20; 7 surveys placed → 18 dig-collects across two skill windows).

> **Module interest — Legolas.** Today's `LogIngestionService`
> consumes the chat mirror of these signals. The Player.log capture
> below shows the canonical source — `ProcessMapFx` for placement (with
> the directional readout *inline*) and `ProcessScreenText(ImportantInfo, …)`
> for collect — plus `ProcessDeleteItem(<surveyItemId>)`, the keyed
> "which specific survey was used" reference the chat side cannot
> carry. Chat-side migration tracked in
> [mithril#531](https://github.com/moumantai-gg/mithril/issues/531).
> The relative-offset projection model the chat directional line was
> historically read for is **retired** ([mithril#454](https://github.com/moumantai-gg/mithril/issues/454))
> in favour of `ProcessMapFx`'s absolute `(X, Y, Z)`.

### Interaction sequence

**Phase 1 — Surveying skill awards a survey item** (`Surveying` XP fires):

```
[01:01:52] LocalPlayer: ProcessDoDelayLoop(5, UseTeleportationCircle, "Surveying", 5305, AbortIfAttacked)
[01:01:57] LocalPlayer: ProcessAddItem(GeologySurveySerbule0(135276699), -1, True)
[01:01:57] LocalPlayer: ProcessUpdateItemCode(<chargeId>, <code>, True)
[01:01:57] LocalPlayer: ProcessUpdateRecipe(21000, 2)
[01:01:57] LocalPlayer: ProcessUpdateSkill({type=Surveying,raw=44,bonus=3,xp=246,tnl=2000,max=50}, True, 25, 0, 0)
```

Survey-item `InternalName` shape: `GeologySurvey<Area><Tier>` (e.g.
`GeologySurveySerbule0`). Structured — the chat mirror
`[Status] Serbule Rubywall Mineral Survey added to inventory.` fuses
area + mineral + tier into a display string.

**Phase 2 — Opening survey results places directional pins**:

```
[01:57:43] LocalPlayer: ProcessMapFx((1800.00, 41.99, 1752.00), 25, 1, "Rubywall Crystal is here", ImportantInfo, "The Rubywall Crystal is 108m east and 558m north.")
[01:57:45] LocalPlayer: ProcessMapFx((2248.00, 41.99, 1654.00), 25, 1, "Rubywall Crystal is here", ImportantInfo, "The Rubywall Crystal is 556m east and 460m north.")
[01:57:47] LocalPlayer: ProcessMapFx((1601.00, 41.99, 1196.00), 25, 1, "Rubywall Crystal is here", ImportantInfo, "The Rubywall Crystal is 90m west and 2m north.")
…
```

`ProcessMapFx` carries **both** the absolute world coordinate and the
chat-mirrored directional readout as its **trailing string argument**.
`PlayerLogIngestionService` already consumes the absolute `(X, Y, Z)`
for pin placement; the directional string is right there in the same
line if a consumer needs it. Shape:

```
ProcessMapFx(
    (<X>, <Y>, <Z>),           # absolute world coord
    <iconId>,                  # 25 for Geology survey pin
    <bool>,                    # 1 in samples — meaning unconfirmed
    "<tooltip>",               # e.g. "Rubywall Crystal is here"
    ImportantInfo,             # screen-text channel (same value as ProcessScreenText)
    "<directional readout>"    # chat-mirror — "The X is Nm DIR and Mm DIR."
)
```

The chat mirror `[Status] The Rubywall Crystal is 108m east and
558m north.` is **byte-identical** to the trailing string (minus the
`[Status] ` prefix). Same "Player.log canonical, chat is a redundant
mirror" framing as [Motherlode maps](#motherlode-maps-mining-survey),
but the canonical line is `ProcessMapFx` rather than a standalone
`ProcessScreenText`.

**Phase 3 — Geology skill consumes the survey, awards the mineral**:

```
[01:59:38] LocalPlayer: ProcessDoDelayLoop(0.5, Unset, "Using Serbule Rubywall Mineral Survey", 5305, AbortIfAttacked)
[01:59:39] LocalPlayer: ProcessUpdateItemCode(90774137, 525290, True)         # stack bump on existing Rubywall stack
[01:59:39] LocalPlayer: ProcessDeleteItem(135276835)                          # survey item consumed
[01:59:39] LocalPlayer: ProcessScreenText(ImportantInfo, "Rubywall Crystal collected!")
[01:59:39] LocalPlayer: ProcessUpdateSkill({type=Geology,raw=24,bonus=3,xp=425,tnl=800,max=50}, True, 25, 0, 0)
```

With speed-bonus loot:

```
[02:00:24] LocalPlayer: ProcessUpdateItemCode(90774137, 656362, True)
[02:00:24] LocalPlayer: ProcessDeleteItem(135277132)
[02:00:24] LocalPlayer: ProcessAddItem(Azurite(135327554), -1, True)
[02:00:24] LocalPlayer: ProcessScreenText(ImportantInfo, "Rubywall Crystal collected! Also found Azurite x2 (speed bonus!)")
[02:00:24] LocalPlayer: ProcessUpdateSkill({type=Geology,…}, True, 25, 0, 0)
```

The `ProcessScreenText` payload is **byte-identical** to the chat
`[Status]` line minus the `[Status] ` prefix, including the optional
`Also found Y x<N> (speed bonus!)` tail.

### Source — Player.log is canonical; chat is a redundant mirror

| Chat `[Status]` line | Player.log equivalent |
|---|---|
| `<Survey item> added to inventory.` | `ProcessAddItem(<SurveyInternalName>(id), -1, True)` |
| `The <Mineral> is <N>m DIR and <M>m DIR.` | **Trailing string arg of `ProcessMapFx`** (same line that carries `(X, Y, Z)`) |
| `<Mineral> x<N> added to inventory.` | `ProcessAddItem(<MineralInternalName>(id), …)` *(fresh)* or `ProcessUpdateItemCode(id, code, True)` *(stack bump on existing inventory)* |
| `<Mineral> collected!` | `ProcessScreenText(ImportantInfo, "<Mineral> collected!")` |
| `<Mineral> collected! Also found <Bonus> x<N> (speed bonus!)` | same string, embedded in `ProcessScreenText(ImportantInfo, …)` |
| `You earned <N> XP in Surveying / Geology.` | `ProcessUpdateSkill({type=Surveying\|Geology, …}, …)` |
| *(no chat equivalent)* | `ProcessDeleteItem(<surveyInstanceId>)` ← keyed "which survey was used" |

Single-stream `Sequence` ordering means the place → use → delete →
collect flow is deterministically ordered within Player.log's monotonic
order; no cross-source tiebreaker is needed.

### Two skills, one item

`ProcessUpdateSkill` `type=` discriminates which phase is firing:

- `type=Surveying` → Phase 1, spot found, fresh survey item awarded.
- `type=Geology`  → Phase 3, survey item consumed, mineral(s) gained.

The `GeologySurvey…` `InternalName` reflects that the survey-item
domain is Geology-skill-bound — Surveying *places* them, Geology
*opens* them.

### What's not signalled

- **Phase 2 has no `ProcessDeleteItem`.** The survey item is *not*
  consumed when results are opened and pins are placed — only Phase 3's
  dig consumes it. So `ProcessMapFx` placement and `ProcessDeleteItem`
  arrive on different timestamps for the same survey item id.
- **Phase 2 emits a re-emit pulse on zone refresh.** The same 7
  `ProcessMapFx` lines re-fired ~1 minute later in the sample capture
  (presumed area-change replay); consumers must deduplicate by
  coordinate or by survey-item id rather than treating each emission
  as a fresh placement.
- **Higher-tier survey areas.** `GeologySurveySerbule0` observed;
  whether `…Serbule1`/area-tier variants follow the same pattern is
  pg-data-suggested but unconfirmed in live capture.

### Verification owed

- **Tier digit semantics.** The `0` in `GeologySurveySerbule0` is
  assumed area-tier but unconfirmed against a higher-tier sample.
- **`ProcessUpdateRecipe(21000, N)` meaning.** Fires on each Surveying
  result with a monotonically-increasing `N`; presumed a surveying
  counter. Recipe key not cross-referenced to pg-data here.
- **`ProcessMapFx` arg-2 (`iconId = 25`) and arg-3 (`bool = 1`)** —
  shape verified, semantics inferred. The `25` value differs from the
  `5305` icon-id seen on motherlode `ProcessDoDelayLoop` lines, which
  suggests `ProcessMapFx`'s icon-id namespace is its own (probably the
  map-pin icon, not the use-item icon).

---

## Map asset loads (per-scene map textures)

Whenever PG fetches the map texture for the area the player just entered
(or opens the M map for the first time in a session), the asset loader
emits a pair of unbracketed lines that name **both** the friendly
gameplay-area and the underlying Unity scene/asset. The pair is the
authoritative source for *which map texture is currently being shown*,
and is load-bearing for any consumer that pins per-scene state to the
displayed map (map calibration, the cold-start calibration engine in
[Mithril.MapCalibration](https://github.com/moumantai-gg/mithril/tree/main/src/Mithril.MapCalibration),
overlay region selection).

> **Consumer interest — Mithril.MapCalibration.** The
> [`IMapCalibrationService`](https://github.com/moumantai-gg/mithril/blob/main/src/Mithril.MapCalibration/IMapCalibrationService.cs)
> contract today keys on a single `areaKey` (e.g. `"AreaEltibule"`).
> Multiple distinct Unity scenes can route through the same `AreaX`
> registry entry (see [The `AreaCave1` quirk](#the-areacave1-quirk)
> below), so one stored `AreaCalibration` per `AreaX` conflates them.
> The asset name in the `[Map_<X>]` runtime-key bracket is the per-scene
> identifier that calibration should be keyed on instead.

### Event shape

```
[no timestamp] Downloading Map [<GUID>] GUID <GUID> for area <FriendlyAreaName> runtime key <GUID>[Map_<AssetName>]
[no timestamp] Completed load of [<GUID>]: ChainOperation<IList`1> - Dependencies [Assets/Art/Maps/Map_<AssetName>.png, Assets/Art/Maps/Map_<AssetName>.png]. Succeeded.
```

The lines are emitted by PG's asset loader, **not** by the gameplay
logger, so they carry **no `[hh:mm:ss]` bracket** — they sit between
bracketed gameplay lines, not on the gameplay clock. The `Completed
load` follow-up usually fires twice (the same dependency listed twice,
back-to-back); the `UnloadTime: <ms>` filler that surrounds these lines
is the same asset-loader noise documented elsewhere.

Captured samples (live client, 2026):

| Friendly area name in log | Asset name                | areas.json key      |
|---------------------------|---------------------------|---------------------|
| `Serbule`                 | `Map_AreaSerbule`         | `AreaSerbule`       |
| `Eltibule`                | `Map_AreaEltibule`        | `AreaEltibule`      |
| `Kur Mountains`           | `Map_AreaKurMountains`    | `AreaKurMountains`  |
| `Anagoge Island`          | `Map_AreaNewbieIsland`    | `AreaNewbieIsland`  |
| `Hogan's Basement`        | `Map_HogansKeepBasement`  | *(no entry — aggregated under `AreaCave1`)* |

### Two distinct identifiers on one line

The line carries **two** disjoint identifiers and they are not always
related by a simple prefix:

1. **`for area <FriendlyAreaName>`** — the player-facing **sub-zone**
   name. For directly-registered areas this matches the `FriendlyName`
   from
   [`areas.json`](https://github.com/moumantai-gg/mithril/blob/main/src/Mithril.Shared/Reference/BundledData/areas.json)
   (e.g. `Anagoge Island` for `AreaNewbieIsland`). For sub-zones
   aggregated under a parent area, it carries the **sub-zone-level
   friendly name** that PG ships in
   [`npcs.json`](https://github.com/moumantai-gg/mithril/blob/main/src/Mithril.Shared/Reference/BundledData/npcs.json)'s
   per-NPC `AreaFriendlyName` field (paired with `AreaName: "AreaCave1"`),
   not the parent's `FriendlyName`. Concrete: when the player is in
   the Hogan's Keep basement scene, the line reads `for area Hogan's
   Basement` — never `for area Dungeons Beneath Eltibule`, even though
   `AreaCave1.FriendlyName` says the latter.
2. **`runtime key <GUID>[<AssetName>]`** — the per-scene Unity asset
   identifier. The bracketed string is the **literal Unity Texture2D
   name** — including the `Map_` prefix — and is the same string PG
   uses for the PNG filename in the `Completed load` Dependencies line
   (`Assets/Art/Maps/<AssetName>.png`). Treat it as one opaque
   identifier; do **not** strip the `Map_` prefix when keying or
   storing. (The existing
   [`MapAssetSpike`](https://github.com/moumantai-gg/mithril/tree/main/tools/MapAssetSpike)
   tool already targets `Map_AreaSerbule` as a single string for the
   same reason.)

   Observed shape of `<AssetName>`: for directly-registered areas it
   is `Map_<areasJsonKey>` (e.g. `Map_AreaNewbieIsland` — note: matches
   the *key*, not the renamed friendly name `Anagoge Island`). For
   aggregated sub-zones it is `Map_<SubZoneName>` with no `Area` infix,
   because the sub-zone has no entry of its own in `areas.json`. Both
   forms are stored verbatim as the asset name.

### The `AreaCave1` quirk

Several `AreaX` entries are *gameplay aggregators* — `areas.json` only
records the parent area, but PG ships multiple distinct map textures
under it. `AreaCave1` is the canonical example: `areas.json` exposes
exactly one entry (FriendlyName `"Dungeons Beneath Eltibule"`), but the
asset loader routes through it for at least two visually-distinct
scenes (the Eltibule dungeon proper *and* Hogan's Keep basement, the
latter reachable via the `Cellar Entrance` portal at
`x:1138.05 y:39.09 z:1349.44` in
[`landmarks.json`](https://github.com/moumantai-gg/mithril/blob/main/src/Mithril.Shared/Reference/BundledData/landmarks.json)).
Each scene has its own `Map_<AssetName>` that the runtime-key bracket
discloses, **and** carries its own sub-zone-level friendly name in the
`for area <…>` half — `Hogan's Basement` for `Map_HogansKeepBasement`,
sourced from `npcs.json`'s `AreaFriendlyName` field. Both halves of the
line therefore disambiguate which sub-scene is active; either is a
valid discriminator. The asset name is the more robust key (literal
Unity name, less likely to drift with friendly-name renames).

The implication for any per-map state (calibration, overlay region,
cached pin layouts): **key off the literal asset-name string from the
runtime-key bracket (e.g. `Map_HogansKeepBasement`, prefix included),
not off the friendly area name or any `areas.json` key**.
Whether other aggregator areas (`AreaCave2`, `AreaDesert1Caves`,
`AreaFaeRealm1Caves`, …) exhibit the same multi-scene routing is
[Verification owed](#verification-owed-7).

### Asset names lag friendly-area renames

`Map_AreaNewbieIsland` ↔ friendly name `"Anagoge Island"` shows the
asset name can preserve the original codename across a player-facing
rename. Don't assume `Map_Area<X>` and `Area<X>.FriendlyName` agree on
spelling — the asset name tracks the `areas.json` *key*, which is
stable, while the friendly name can be retitled.

### Authoritative inventory: enumerate from `StreamingAssets`

The full per-scene map inventory does **not** require per-zone log
capture and is **not** bounded by NPC-presence. Each scene's PNG is
shipped as a separate addressable bundle under the player's PG install:

```
<PG install>\WindowsPlayer_Data\StreamingAssets\aa\StandaloneWindows64\
    maps_assets_assets_art_maps_<lowercased_asset>.png_<hash>.bundle
```

The asset name is **encoded in the bundle filename**, so listing the
directory is enough — no bundle decoding required. A vanilla install
ships **79** such bundles (verified 2026-06-03). Categories:

- **12 directly-registered areas** (`map_area*` shape, one-to-one with
  the corresponding `Area<X>` entry in `areas.json`):
  `map_animalnexus`, `map_areacasino`, `map_areadesert1`,
  `map_areaeltibule`, `map_areafaerealm1`, `map_areagazluk`,
  `map_areakurmountains`, `map_areanewbieisland`, `map_arearahu`,
  `map_areaserbule`, `map_areaserbule2`, `map_areastatehelm`,
  `map_areasunvale`.
- **~51 sub-zone scenes** (no `area` infix; not in `areas.json` as
  their own entries) — the calibration-keying multiplier. Examples:
  `map_hoganskeepbasement`, `map_goblindungeon`,
  `map_goblindungeon_topfloor`, `map_carpaltunnels`,
  `map_khyrulekscrypt`, `map_eltibulecrypt`, `map_serbulesewer`,
  `map_rahusewer`, `map_kurcourtyard`, `map_kurtower`,
  `map_winternexus`, `map_wolfcave`, `map_yeticave`,
  `map_newprestonbule`, `map_snowblood`, `map_brainbugcave`,
  `map_spidercave`, `map_crystalcavern`, `map_darkchapel`,
  `map_labyrinth`, `map_myconiancave`, `map_newbieislanddungeon`,
  `map_nonamecave`, `map_povus`, `map_povuscaves_aktaaricave`,
  `map_povuscaves_elvenjudgement`, `map_povuscaves_errrukascave`,
  `map_povuscaves_forthragariancaves`, `map_povuscaves_level1`
  through `_level4`, `map_povuscaves_nightmarecaves`, `map_puckhalls`,
  `map_pvparena`, `map_ranalonbase`, `map_snowbloodcave`,
  `map_statehelmcaves_safehousea`, `map_sunvalecave1` through `_3`,
  `map_thewintertide`, `map_towerview`, `map_vidaria`,
  `map_wardencave`, `map_windyviewcave`, `map_boardedupbasement`,
  `map_borghild`.
- **16 War Cache maps** (`map_warcache_*`) — almost certainly **not
  scene textures**. These correlate with the
  `CreateIlmariWarCacheMap(MacGuffin_IlmariWarCacheMap_<Region><N>, …)`
  quest invocations in
  [`quests.json`](https://github.com/moumantai-gg/mithril/blob/main/src/Mithril.Shared/Reference/BundledData/quests.json)
  (5 region groups: `drug`, `flood`, `mummy`, `scorp`, `torn`), which
  hand the player a static treasure-map *image item*, not an in-game
  scene the player visits via M. A calibration consumer should
  almost certainly skip the `map_warcache_*` cluster — these need
  no projection. Verification owed: confirm none of these ever appear
  in a `Downloading Map ... for area …[Map_WarCache…]` line at scene
  load.

**Case-preservation gotcha.** The bundle filename is fully lowercased,
but the actual Unity Texture2D name (and the literal string in the
runtime-key bracket in the log) preserves PascalCase
(`Map_HogansKeepBasement`, not `Map_hoganskeepbasement`). For an
inventory-only enumeration the lowercase form is enough; for keying
against live emissions, match case-insensitively (or recover the
PascalCase from a captured log line, or by decoding one bundle with
`tools/MapAssetSpike`'s approach).

### What's not signalled

- **No `[hh:mm:ss]` bracket.** Asset-loader lines bypass PG's gameplay
  log clock, so they cannot be merged into the timestamped-event
  stream as-is. Pairing them with the timestamped gameplay context
  requires using the surrounding bracketed lines as a sandwich (the
  load fires between gameplay events, not on a clock tick).
- **No verb name.** Unlike gameplay events, these aren't
  `ProcessXxx(...)` invocations — they're free-form English from the
  asset loader. A parser must shape-match `^Downloading Map \[` rather
  than dispatching by verb.
- **No load-cancelled signal.** The pair is "request" + "completed";
  if a zone change fires another download before the first completes,
  there is no observed line that retracts the first request.

### Verification owed

- **Sub-zone ↔ aggregator mapping.** The full asset inventory is
  enumerable from StreamingAssets (see
  [Authoritative inventory](#authoritative-inventory-enumerate-from-streamingassets)
  above) but the **mapping from each `map_<subzone>` bundle to its
  parent `AreaX`** is not in `areas.json`. Cross-referencing
  [`npcs.json`](https://github.com/moumantai-gg/mithril/blob/main/src/Mithril.Shared/Reference/BundledData/npcs.json)'s
  `(AreaName, AreaFriendlyName)` pairs gives partial coverage —
  surfaces six aggregators (`AreaCave1`, `AreaCave2`, `AreaGazlukCaves`,
  `AreaKurCaves`, `AreaPovusCaves2`, `AreaTomb1`) with 16 named
  sub-zones — but is bounded by NPC-presence, so NPC-less scenes
  (Povus cave numbered levels, Forthragarian Caves, several
  Sunvale/Brainbug caves) are invisible to this method. A complete
  mapping requires either (a) per-scene log capture or (b) cracking
  each bundle and reading whatever scene→area metadata Unity ships
  alongside the Texture2D. Note also that for `AreaCave1`, the
  npcs.json names (`Goblin Dungeon`, `Hogan's Basement`) differ from
  `AreaCave1.FriendlyName = "Dungeons Beneath Eltibule"` in
  `areas.json` — i.e. **the parent's `areas.json` FriendlyName may
  never appear in the log line at all** for aggregator areas; the
  npcs.json `AreaFriendlyName` is the operative name source.
- **GUID stability across patches.** The `[<GUID>]` in `Downloading
  Map` is the Unity addressable hash. Whether it survives a game patch
  is unverified; if it doesn't, any persisted "calibration was solved
  against asset hash H" stamp needs to track the friendly key alongside
  the hash to survive a patch.
- **Re-emit on zone refresh / login replay.** Does the loader re-fire
  `Downloading Map` when the player re-enters an already-loaded zone,
  or only on cold first-load? The
  [`Weather is per-map`](#weather-is-per-map) section flags the same
  question for `ProcessSetWeather`; both depend on it.
- **Minimap vs. full M map.** Whether the pair fires when only the
  corner minimap is showing (i.e. asset already needed for the
  always-on minimap render) vs. only on full M-map open. Affects whether
  the signal can be used as a "user opened the map" intent marker or
  only as a "this zone's map is now resident" marker.
- **`Completed load` arrival-time invariant.** Sample fixtures show the
  `Completed load` line a handful of `UnloadTime` lines after
  `Downloading Map`. Whether that always arrives in the same session
  tail (rather than e.g. being deferred until next zone) determines
  whether a consumer can wait on it.
- **Promotion to `log-patterns.json`.** Held back until at least one
  consumer ships against the grammar.

---

## World map UI (open / close / pan / zoom)

**No signal observed — verified 2026-06-06.** PG emits nothing to
`Player.log` when the player opens, closes, pans, or zooms the world
map UI. The map's runtime view state (current pan offset, zoom level,
whether the panel is showing) lives entirely inside the Unity client
and is invisible to log consumers.

This was load-bearing for the
[mithril#1100](https://github.com/moumantai-gg/mithril/pull/1100)
live-view detector design ([#1095](https://github.com/moumantai-gg/mithril/issues/1095)
umbrella): the PR assumes there is no log-driven primary signal and
must therefore drive the detector off a gesture-triggered screenshot
probe with a periodic-background poll
([#1101](https://github.com/moumantai-gg/mithril/issues/1101)) as the
fallback. This section confirms that assumption.

### Search corpus

The canonical
[mithril-logs](https://github.com/moumantai-gg/mithril-logs) archive
plus the live `%LocalAppData%Low` triple, all 2026-04 → 2026-06,
machine `Arthur (UTC+1)`:

| File | Size | Sessions covered |
|---|---|---|
| `mithril-logs/sessions/2026-04/Player-2026-04-25-1440.log` | 3.71 MB | Single session |
| `mithril-logs/sessions/2026-05/Player-2026-05-20-0002.log` | 13.93 MB | Multi-session (login/logout/relog) |
| `mithril-logs/sessions/2026-05/Player-2026-05-20-0040.log` | 18.58 MB | Single long session |
| `mithril-logs/sessions/2026-05/Player-2026-05-20-0400.log` | 22.59 MB | Multi-zone exploration (14 `ProcessMapFx` encounters) |
| `mithril-logs/ingest/*.log` (7 files) | ~5 MB total | Session-boundary fixtures (startup, char-select, in-world quit, relog 2 chars) |
| `%LocalAppData%Low/.../Player.log` (live) | 866 KB | Partial current session |
| `%LocalAppData%Low/.../Player-prev.log` | 1.18 MB | Previous session (rotated on launch) |
| `%LocalAppData%Low/.../olderPlayer.log` | 13.91 MB | Multi-session archive |

**Total searched:** ~78 MB across ~12 distinct sessions, covering
single-character single-session, cross-character relog, char-select-only,
in-world quit, and multi-zone exploration with active combat
encounters.

### Candidate verbs / keywords searched

Case-insensitive across all three files. **Zero matches** for every
verb in this list:

`Zoom`, `Pan ` (with trailing space, to avoid `PanIcon` / `Spanish`
false-positives), `ShowMap`, `HideMap`, `OpenMap`, `CloseMap`,
`ProcessZoom`, `ProcessPan`, `ToggleMap`, `MapOpen`, `MapClose`,
`WorldMap`, `MapPanel`, `MainMap`, `MapView`, `ViewMode`, `MapTab`,
`ButtonClick`, `Gesture`.

`SetPanel(…)` does appear, but only in the pre-login boot/character-pick
flow (`WaitScreen`, `ServerSelect`, `SteamLoginStart`, `Invalid`) — the
in-game world-map UI does **not** emit a `SetPanel` line for its
visibility transitions.

### What `Process*Map*` verbs DO fire

Across the full corpus, exactly **four** verb names match
`Process\w*Map\w*`, none of which is a UI-state signal:

| Verb | What it is | Why it's not a UI signal |
|---|---|---|
| `ProcessMapPinAdd` | Player or quest creates a pin | State mutation; fires on session-load replay and on user pin-add, never on UI open/zoom/pan |
| `ProcessMapPinRemove` | Player or quest removes a pin | Same as above — state mutation |
| `ProcessMapFog` | Fog-of-war state load | Fires at session start (carries `List<MapFogHistory>` plus per-map `Set fog for map ID #N` lines); not user-driven |
| `ProcessMapFx` | Contextual finder-hint emission (e.g. `"The Rubywall Crystal is 1087m west and 1066m north."`) | Triggered by combat/encounter context, not UI; co-located with `ProcessCombatModeStatus`, not with any pan/zoom event |

The closest neighbouring signal — the per-scene texture-load pair
documented in [Map asset loads](#map-asset-loads-per-scene-map-textures)
(`Downloading Map [<GUID>] … runtime key …[Map_<X>]` + `Completed
load`) — is a **zone-change** signal, not a UI-gesture signal. It
fires when the player physically traverses a scene boundary (which
forces a new map texture to load), and at most once per session for
the same scene on cold-load. It is irrelevant to "did the player just
open the M panel" / "did the player just zoom" intent detection.

### Implication for `ILiveMapViewService` (mithril#1100, #1101)

The current `LiveViewDetector` architecture is the right one:

- **Gesture-triggered screenshot probe** is the primary driver
  (`#1100`).
- **Periodic background detection** stays as the fallback for the
  drift case (`#1101`).
- There is no log-derived primary signal to wire in instead of, or
  alongside, the screenshot probe — Phase A of `#1100`'s design
  remains the only available source of "current world-map view
  state" facts.

A future game patch could add UI-state telemetry; this section's
verdict is bounded to 2026-04 → 2026-06 client behaviour.

### Verification owed

- **Other machines.** Search was on captures from one machine (UTC+1,
  Windows 11). No mechanism known by which host config would change UI-
  event emission, but the cross-machine TZ proof for the
  [timestamp contract](#cross-source-timestamp-contract) is the
  precedent: a second machine's archive landing in `mithril-logs/`
  would close the absent-data case.
- **Targeted UI-toggle sweep.** The current corpus covers organic
  gameplay — pins are added, fog state loads, encounters fire
  `ProcessMapFx`. A future capture that deliberately mashes M / ESC
  / mouse-wheel / right-click-drag for ~30 seconds and gets archived
  to `mithril-logs/sessions/` would close the "didn't sample enough
  UI events" case more rigorously than organic coverage does.
- **Future patches.** Re-run the sweep after major game patches; PG
  has historically added new `Process*` verbs in patches (the
  `ProcessMapFx` finder hint is itself relatively recent in the
  archive). A net-new map-related verb would invalidate this
  section's verdict.
