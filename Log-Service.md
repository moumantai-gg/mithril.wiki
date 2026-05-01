# Log service & replay behaviour

How Mithril reads `Player.log` and `ChatLogs/` and feeds those lines to
modules, plus the load-bearing semantics module authors need to design
ingestion services correctly.

## Architecture

| Component | Path | Responsibility |
|---|---|---|
| `PlayerLogTailReader` | `Mithril.Shared/Logging/PlayerLogTailReader.cs` | Single-file tail. Holds an offset; reads new bytes on each tick; splits on `\n`; deals with mid-write residuals, file rotation, truncation. |
| `PlayerLogStream` (`IPlayerLogStream`) | `Mithril.Shared/Logging/PlayerLogStream.cs` | Owns one reader per active log path. Polls every `PollIntervalSeconds` (configurable, min 0.25 s). Fan-outs to N subscribers via per-subscriber bounded `Channel<RawLogLine>`. Holds the **session replay buffer**. |
| `ChatLogTailReader` | `Mithril.Shared/Logging/ChatLogTailReader.cs` | Sibling for `ChatLogs/Chat-YY-MM-DD.log`. Different rotation model (one file per day). |

Modules consume the stream via constructor-injected `IPlayerLogStream` and
iterate `SubscribeAsync(ct)`. Every line surfaces as `RawLogLine(Timestamp, Line)`,
where `Timestamp` is the wall-clock at which the reader observed the line
(not the in-line `[hh:mm:ss]` prefix — the prefix is opaque to the reader,
parsers extract their own timestamps if they need them).

## Session-start seek

When `PlayerLogStream` first attaches to a path, `PlayerLogTailReader.SeedToSessionStart()`
scans the log **backward from EOF in 10 MB chunks** (with marker-length overlap
between chunks so a marker spanning a chunk boundary isn't missed) for the most
recent occurrence of:

```
ProcessAddPlayer(
```

That's the player-login event the game emits once per session. The reader
parks the offset at the *start of the line* containing the marker. The first
poll then reads forward from there. Effects:

- **Mid-session launch is consistent with full-session launch.** Whether you
  start Mithril before logging in or 4 hours into a session, both paths see
  the same set of lines: everything from `ProcessAddPlayer(` to EOF.
- **Earlier sessions are not replayed.** If `Player.log` contains a session
  from this morning followed by one from this afternoon, only the afternoon
  session's lines reach modules. Earlier sessions are gone for ingestion
  purposes.
- **No login at all → replay from the top.** If the scan walks back to byte 0
  without finding a marker (rare, but happens with truncated logs), the offset
  is set to 0 and the entire file replays.

## Session replay buffer

Subscribers can attach at any point during the session — eager modules
register at boot, lazy modules register when the user first opens their tab.
`PlayerLogStream` holds an in-memory `_sessionReplay: List<RawLogLine>`
seeded by the initial flush after `SeedToSessionStart()` and grown by every
subsequent `Publish` call.

When a new subscriber calls `SubscribeAsync`, the stream:

1. **Snapshots the replay buffer under a lock** and registers the subscriber's
   channel under the same lock — so a concurrent `Publish` is either entirely
   represented in the snapshot or routes to the new channel (never both,
   never neither).
2. **Yields replay lines directly** (bypassing the bounded channel) so a
   late-joining subscriber can't lose history to `DropOldest` even if the
   replay exceeds the channel's 1024-line bound.
3. **Reads live lines from the bounded channel** for the rest of the
   subscription's lifetime.

The replay buffer is nulled when the last subscriber disconnects or when
the configured `PlayerLogPath` changes. A path rebind starts a fresh
session.

## Implications for module authors

Every line a module sees from `IPlayerLogStream` could be:

- A **live observation** (just emitted by the game), or
- A **replay** (re-emitted from the session buffer because Mithril restarted
  inside an ongoing session, or because the module's gate just opened).

Modules can't distinguish the two from the line alone. Design decisions
that matter:

### 1. Idempotency is mandatory

Replays mean every line gets re-emitted at least once across launches inside
the same game session. Modules that mutate persistent state on observation
must be safe to receive the same line N times.

The standard pattern is to anchor state on a log-derived key the line
provides (an entity ID, a quest ID, an NPC display name, a timestamp prefix)
and skip if the persisted row already has that key + timestamp.

### 2. Anchor cooldown clocks on the log-line timestamp, not "now"

Both sides of the timer model — `LootSource.OnBossKillCredit`,
`QuestSource.OnQuestCompleted`, the chest-interaction paths — pass the log
line's `Timestamp` into `DerivedTimerProgressService.Start(...)` as
`StartedAt`. That way log-replay produces the same `StartedAt` the live
observation did, idempotency-by-timestamp works, and a row stamped 5
hours ago shows the right remaining time even if Mithril is launching for
the first time today.

If a module instead stamps `StartedAt = Clock.GetUtcNow()`, every replay
shifts the cooldown clock forward by the elapsed wall time — the row
behaves as if the kill just happened, every launch.

### 3. Replay must preserve dismissal

When a user clicks the X on a Loot- or Quest-tab row, the row's
`DismissedAt` is set, which is what the UI uses to hide it. The next
session reload will replay the same `ProcessCompleteQuest` /
`Combat Wisdom: Killed` line that originally created the row. If the
ingestion service unconditionally re-`Start()`s on every observation,
`DismissedAt` is cleared and the user's dismissal is silently undone.

The correct guard is "if the prior row's `StartedAt` matches this
observation's timestamp, this is a replay — skip", **regardless of
`DismissedAt`**. Roughly:

```csharp
var prior = _derived.GetProgress(Id, key);
if (prior is not null && prior.StartedAt == startedAt) return;
_derived.Start(Id, key, startedAt);
```

A genuine fresh observation (new kill, new completion) has a different
`StartedAt` and falls through, correctly resurrecting the row with
`DismissedAt = null`.

> **Verification owed.** As of 2026-05-01 the existing Loot and Quest
> sources include `&& prior.DismissedAt is null` in their guards, which
> means replays *do* clobber dismissals today. Tracked separately.

### 4. Restart safety

Module reset / config-rebind paths should drop in-memory transient state
(parser brackets, in-flight quest acceptances) but leave persisted
`DerivedTimerProgressService` rows alone — those are the source of truth
for "what state was the player's world in?" and rebuilding from log
replay should reproduce them, not destroy them.

## ChatLogs

`ChatLogTailReader` mirrors `PlayerLogTailReader`'s offset-and-poll model
but reads `ChatLogs/Chat-YY-MM-DD.log`. Differences worth knowing:

- **One file per local-game-day.** Rotation is hard — a new file appears
  at midnight game-time. The chat reader watches the directory for the
  current day's filename and switches when the date rolls.
- **No session-start marker.** Chat logs don't carry a `ProcessAddPlayer(`
  equivalent; they're conversation streams. The reader seeds to EOF on
  first attach (no historical replay), so chat-driven modules see only
  live messages from subscription onward.
- **Different timestamp shape.** Chat lines start with `26-04-30 22:19:31`
  (date-included) vs the player log's `[22:19:31]`.

## What's NOT replayed

- **Lines before the most recent `ProcessAddPlayer(`.** Earlier sessions in
  the same `Player.log` file, anything in `Player-prev.log`, anything in
  `oldPlayer.log`. These are out of scope for live ingestion.
- **Chat history before subscription.** Chat readers seed to EOF.
- **Lines published while the subscription was paused / the channel was
  full.** The bounded channel uses `DropOldest`, so a slow subscriber that
  falls 1024+ lines behind loses the oldest ones. The session replay path
  bypasses this for the *initial* catch-up; live drift after that is on the
  subscriber.
