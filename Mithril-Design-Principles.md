# Mithril design principles

Cross-cutting decisions that shape how Mithril's modules read game state and
expose it to the user. Recorded here so future modules don't relitigate
them.

---

## The game is the authoritative gate

**Mithril does not re-evaluate eligibility checks the game already enforced.**

When a `Process*` line shows up in `Player.log`, it represents an action the
server already validated. Re-checking the requirements client-side — favor
levels, skill levels, "quest completed recently" predicates,
`MinDelayAfterFirstCompletion*` delays, sustaining-effect requirements,
membership conditions — is redundant authority-shopping at best, and at
worst causes Mithril to drop legitimate observations because the local
copy of the rule is over-broad or out-of-date.

This rule cuts both ways:

- **No pre-check before stamping state.** When `ProcessCompleteQuest` /
  `ProcessAddQuest` / equivalents fire, stamp the row. Don't filter on
  whether *we* think the requirements are met.
- **No catalog-time gate based on game-side rules.** Build catalogs from
  what's repeatable (`Reuse*`) or otherwise observable, not from a local
  reproduction of the server's eligibility predicate.
- **Mithril is a timer / observation surface, not a quest browser.**
  "What can I take right now" is a discovery feature that belongs to a
  separate quest-browser module, not to Gandalf's Quests tab. The Quests
  tab only renders rows the player has demonstrably interacted with
  (pending in journal, on cooldown, ready).

### Captured drops

The Gandalf `QuestSource` previously dropped any quest with a
`QuestCompletedRecently` requirement (the chain pattern, e.g. Orrrilund's
Doctrine-Keeper ↔ Den Mother dailies in the Ranalon Den) on the theory
that we couldn't compute the cooldown correctly. The actual fix was to
remove the filter: when the game emits `ProcessCompleteQuest` for the
chained quest, we know every requirement was satisfied. The 20 h `Reuse*`
is the cooldown to display.

The same principle generalises:

- Skill-XP-gated repeatables — don't filter by skill level.
- Favor-locked NPCs' dailies — don't filter by favor level.
- Sustaining-effect requirements — don't pre-check the effect.
- One-shot prerequisite chains — don't pre-check the unlocking quest.

If the player's seeing the line, the gate passed.

---

*Add new principles as new sections under top-level `##` headings.*
