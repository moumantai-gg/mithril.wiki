# Deep linking with `mithril://` URIs

Mithril registers a custom `mithril://` URI scheme on Windows (`HKCU` only, no admin rights). Other apps — wikis, Discord bots, browser bookmarks — can open Mithril directly at a specific entity or hand it a share payload.

Registration is toggled from **Settings → About → Deep linking**. The scheme is per-user; uninstalling Mithril leaves the registry entry until the toggle is flipped off.

## Reference-browser routes (Silmarillion)

### Preferred — module-scoped

```
mithril://silmarillion/item/<internalName>
mithril://silmarillion/recipe/<internalName>
```

Examples:

- `mithril://silmarillion/item/CraftedLeatherBoots5`
- `mithril://silmarillion/recipe/MakeTomatoSauce`

`<internalName>` is the entity's internal identifier as it appears in `items.json` / `recipes.json` on the CDN. Allowed characters: `[A-Za-z0-9_]`, length 1–128. Hyphens and spaces are not permitted — the human-readable display name is never on the wire.

As Silmarillion adds more tabs (NPCs, Quests, Abilities, …), additional kinds will be added under the same `silmarillion/` prefix.

### Legacy — kind-only (still supported)

```
mithril://item/<internalName>
mithril://recipe/<internalName>
```

These were the original deep-link forms. They keep working indefinitely so existing wiki links, Discord pastes, and bookmarks don't break. Prefer the module-scoped form above for new links — it's symmetric with the other modules' deep-link schemes.

## Module-scoped share routes

Each sharing-capable module owns its own scheme. Payloads are base64url-encoded gzip blobs of the module-specific format.

| Scheme | Module | Payload |
|---|---|---|
| `mithril://list/<base64url>` | Celebrimbor | Shared craft list |
| `mithril://pippin/<base64url>` | Pippin | Shared gourmand progress |
| `mithril://legolas/<base64url>` | Legolas | Shared survey report |
| `mithril://elrond/<skillKey>` | Elrond | Open the skill advisor at a specific skill key (e.g. `Cooking`, `ArmorAugmentBrewing`) |

The shell drops any URI that doesn't match a registered handler's grammar, with a diagnostic line in the shell log. Unknown actions, malformed payloads, or payloads over the per-handler length cap are logged and ignored — never thrown.

## Notes

- The OS hands the URI to a running Mithril instance via the second-instance handoff (single-instance mutex); if Mithril isn't running, opening a `mithril://` URI launches it.
- URI dispatch happens on the WPF Dispatcher thread; handlers are expected to be fast and non-blocking.
- The scheme itself is case-insensitive (`MITHRIL://...` works); the per-handler grammars are case-sensitive on payloads but case-insensitive on the kind segment (e.g. `mithril://silmarillion/ITEM/Foo` works).
