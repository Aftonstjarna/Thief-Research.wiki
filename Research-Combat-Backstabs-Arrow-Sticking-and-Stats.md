> [Home](Home) · [Gameplay, AI, and Stealth](Research#gameplay-ai-and-stealth) · Combat Backstabs, Arrow Sticking & Stats

# Combat backstabs, arrow sticking, and mission stats

Reference for the sneak-attack backstab damage multiplier, `CollisionStick::ShouldStick` arrow attachment rules, and mission stat / shop counters in *Thief: The Dark Project Remastered*.

| At a Glance | Details |
|---|---|
| **Category** | [Gameplay, AI, and Stealth](Research#gameplay-ai-and-stealth) |
| **Verified Against** | `Thief1Remastered.exe` (`1.1.7314`), `gen-windows-x86_64.dll`, `thief.kpf` (`dark.gam`), `mods/t1fixed.kpf` (`t1fdark.gam`) |
| **Key Chunks & Properties** | `DARKCOMBAT`, `P$CanAttach`, `P$ScriptTim`, `DrSBackStabs`, `DrSKnockout`, `DrSAerials` |
| **Key Addresses** | `0x14044a880`, `0x140441900`, `0x140416610`, `0x180025d70`, `0x1800262b0` |

**Contents:** [Backstab / sneak-attack damage multiplier (`0x14044a880`)](#backstab--sneak-attack-damage-multiplier-0x14044a880) · [Arrow sticking rules (`gen-windows-x86_64.dll`)](#arrow-sticking-rules-gen-windows-x86_64dll) · [Mission stat, shop, and achievement hooks](#mission-stat-shop-and-achievement-hooks) · [Attribution & notes](#attribution--notes) · [See also](#see-also)

---

## Backstab / sneak-attack damage multiplier (`0x14044a880`)

In `Thief1Remastered.exe`, the damage filter at `0x14044a880` evaluates whether an incoming hit qualifies for a sneak-attack bonus:

1. **AI awareness check (`0x14044a89e`–`0x14044a8ca`)**: Reads the victim AI's current awareness record through `[0x141578d98]` (`+0xb8`). Any AI at awareness level **`>= 2`** skips the backstab branch immediately (`cmp dword ptr [rax], 2; jge`).
2. **Player attribution (`0x14044a8cc`–`0x14044aace`, `0x14044aa2d`–`0x14044aac2`)**: Requires positive damage (`[rsi] > 0`) and resolves the culprit back to the local `Player` (`[0x14f71eb78]`) either directly, via the `Firer` relation (`[0x14f71ebf0]`), or via `Contains` (`[0x14f6f5200]`).
3. **Blackjack exclusion (`0x14044a8eb`–`0x14044a90d`)**: Calls `0x140456760(player, culprit)` (inspecting active weapon links at `[0x14f7226f0]`) and skips the multiplier when the active weapon state (`[0x1414b3658]` / `[0x1414b3654]`) equals `1` (blackjack).
4. **Damage scaling & stat credit (`0x14044a90f`–`0x14044a947`)**:
   ```text
   damage = (damage * (100 + backstab_bonus)) / 100
   ```
   `backstab_bonus` is loaded from the `DARKCOMBAT` gamesys chunk (`sCombatVars`, `0x140f639d8` -> `0x1419d0ad0` via `0x140018d80`) and credited to `DrSBackStabs` (`0x140cbe730`) via `0x140441900("DrSBackStabs", 1, 0)`.

### `DARKCOMBAT` chunk values (`dark.gam` & `t1fdark.gam`)

Both vanilla `thief.kpf :: dark.gam` and `mods/t1fixed.kpf :: t1fdark.gam` store identical `DARKCOMBAT` bytes (`90 01 00 00 00 00 c8 41`):

| Field | Offset | Value | Meaning |
|---|---:|---:|---|
| `backstab bonus` (`[0x1419d0ad0]`) | `0x00` (`int32`) | **`400`** | `(100 + 400)% = 5×` sneak-attack damage multiplier |
| `'in combat' min distance` | `0x04` (`float`) | `25.0` | Distance threshold for combat state checks |

---

## Arrow sticking rules (`gen-windows-x86_64.dll`)

`CollisionStick::OnPhysCollision` (`0x1800262b0`) calls `ShouldStick` (`0x180025d70`) on the collided target (`[rdx + 0x68]`), sets `Immobile = 1` if it sticks, and returns physics collision reply `4` (`stick`) when `ShouldStick` returns non-zero or `3` (`slay`) when it returns `0` (`0x1800265e5`–`0x1800265f0`).

`ShouldStick` evaluates targets in this exact order:

1. **`CanAttach` required (`0x180025dc6`–`0x180025e89`)**: The target must possess `"CanAttach"` (`0x1800634f0`) with a non-zero integer/float value; otherwise returns `0`.
2. **Terrain fast path (`0x180025f24`–`0x180026065`)**: If the target has `"Texture"` (`0x180063500`, world brush geometry), it returns `1` immediately (`100%` stick rate).
3. **Non-terrain exclusions (`0x180025f24`–`0x18002608f`)**: Non-terrain objects must have `"Immobile"` (`0x180063508`) non-zero and must **not** carry `"RotDoor"` (`0x180062ed8`), `"TransDoor"` (`0x180062ee0`), or `"MovingTerrain"` (`0x180061fc0`). Movable props, doors, moving terrain, and creatures return `0`.
4. **`scriptTiming` stick probability (`0x180026095`–`0x18002616f`)**: For qualifying immobile non-door objects, reads `"scriptTiming"` (`0x1800623e0`, defaulting to `100.0` at `0x1800730a0` when absent) and returns `1` if `Random.Float(0, 1) * 100.0 <= threshold`.

### Complete `P$CanAttach` material table (`dark.gam` & `t1fdark.gam`)

All archetypes carrying `P$CanAttach` in `thief.kpf :: dark.gam` (identical in `mods/t1fixed.kpf :: t1fdark.gam`), sorted alphabetically:

| Archetype | Object ID | `CanAttach` | Notes |
|---|---:|---:|---|
| **`MatCarpet`** | `-2425` | **`1`** | Arrows attach |
| **`MatCeramic`** | `-2421` | `0` | Does not stick |
| **`MatEarth`** | `-4584` | **`1`** | Arrows attach |
| **`MatGlass`** | `-2422` | `0` | Does not stick |
| **`MatMetal`** | `-2419` | `0` | Does not stick |
| **`MatStone`** | `-2420` | `0` | Does not stick |
| **`MatTile`** | `-4586` | `0` | Does not stick |
| **`MatVegetation`** | `-1437` | **`1`** | Arrows attach |
| **`MatWood`** | `-2418` | **`1`** | Arrows attach |

---

## Mission stat, shop, and achievement hooks

| Target | RVA / Name | Behavior |
|---|---|---|
| **`DarkStatInc`** | `0x140441900` | Queries `IQuestData` (`0x14f6f5200`) to add a delta to a named `DrS*` mission quest variable (creating it if absent). |
| **Knockout & aerial stats** | `0x140416610` | Handles knockout crediting (`DrSKnockout`, *Pleasant Dreams*) and off-ground check (`DrSAerials`, *Aerial Assault*). |
| **Damage / kill accounting** | `0x14044ad00` | *(Reported by Harbringer2207 in [taffer-thief-coop](https://github.com/IanGleeson/taffer-thief-coop))* Tracks mission damage dealt and kill counts before mission-end flush. |
| **Achievement unlock gate** | `0x1403860f0` | `cAchievementSrv::UnlockAchievement` (checks campaign and cheat flags). |
| **Shop & loot quest vars** | `TOTAL_LOOT`, `DrSMoneySpent` | *(Reported by Harbringer2207 in [taffer-thief-coop](https://github.com/IanGleeson/taffer-thief-coop) & [taffer-thief-mods](https://github.com/IanGleeson/taffer-thief-mods))* `TOTAL_LOOT` updates on mission completion (`0x436700`) and is read at shop open (`0x2b0070`); `DrSMoneySpent` writes on clicking Play in loadout (`0x2b1ba0`). |

---

## Attribution & notes

- Initial hook addresses and symbol discoveries were identified by **Harbringer2207** in [IanGleeson/taffer-thief-coop](https://github.com/IanGleeson/taffer-thief-coop).
- The `DARKCOMBAT` bytes, `0x14044a880` backstab math, `0x140441900` stat counter, `0x140416610` knockout/aerial handler, `gen-windows-x86_64.dll` `ShouldStick` (`0x180025d70`) / `OnPhysCollision` (`0x1800262b0`), and `P$CanAttach` table were verified locally against `Thief1Remastered.exe` `1.1.7314`, `gen-windows-x86_64.dll`, `thief.kpf`, and `mods/t1fixed.kpf`.
- **Hotfix #1 (`1.1.2`, Dec 11, 2026)**: Team Nightdive fixed player-fired arrows despawning in `15` seconds out of view instead of `150` seconds, Fire Arrow pickups giving `2` instead of `1`, and shop stack refunds not returning money (binary offsets above remain verified against `1.1.7314`).

---

## See also

- [Detection mechanics and the Ghost achievement](Research-Detection-and-Ghost-Achievement)
- [Footsteps, surface materials, and AI sound propagation](Research-Footsteps-Materials-and-Sound-Propagation)
- [Physics bash damage, thrown hammers, and the Holy Symbol](Research-Physics-Bash-Damage-Hammers-and-Holy-Symbol)
- [Squirrel runtime, services, and overlay API](Research-Squirrel-Runtime-and-API)
