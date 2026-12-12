> [Home](Home) · [Gameplay, AI, and Stealth](Research#gameplay-ai-and-stealth) · Physics Bash Damage, Thrown Hammers & Holy Symbol

# Physics bash damage, thrown hammers, and the Holy Symbol

Reference for Dark Engine physics collision bash damage (`BASH`, `BashFactor`, `BashParams`), why thrown prop hammers kill Haunts, and what the *Return to the Cathedral* Holy Symbol (`CeremonialHammer`) actually does in *Thief: The Dark Project Remastered*.

| At a Glance | Details |
|---|---|
| **Category** | [Gameplay, AI, and Stealth](Research#gameplay-ai-and-stealth) |
| **Verified Against** | `Thief1Remastered.exe`, `miss11-windows-x86_64.dll`, `thief.kpf` (`dark.gam`, `miss1.mis`–`miss18.mis`, `strings/english/OBJNAMES.STR`), `mods/t1fixed.kpf` (`t1fdark.gam`, `miss11.mis.dml`) |
| **Key Properties & Chunks** | `BASH`, `P$BashFacto` (`BashFactor`), `P$BashParam` (`BashParams`), `P$PhysAttr`, `P$HitPoints`, `P$Scripts`, `L$Receptron`, `L$arSrcDesc` |
| **Key Addresses & Symbols** | `0x14045cb90`–`0x14045cdbf`, `0x14f722530` (`g_pBashFactorProp`), `0x14f722538` (`g_pBashParamsProp`), `0x1419d0c20` / `0x1419d0c24` (`BASH`), `cScr_HolySymbol` (`0x1800400d0`, `0x1800403f0`) |

**Contents:** [Physics collision bash pipeline (`Thief1Remastered.exe`)](#physics-collision-bash-pipeline-thief1remasteredexe) · [Complete `BashFactor` table (`dark.gam` & `t1fdark.gam`)](#complete-bashfactor-table-darkgam--t1fdarkgam) · [Hammer archetypes & Haunt vulnerabilities](#hammer-archetypes--haunt-vulnerabilities) · [The Holy Symbol (`CeremonialHammer`) & `cScr_HolySymbol`](#the-holy-symbol-ceremonialhammer--cscr_holysymbol) · [Mission hammer inventory & notes](#mission-hammer-inventory--notes) · [See also](#see-also)

---

## Physics collision bash pipeline (`Thief1Remastered.exe`)

When a physical object collides with another object, the collision bash handler (`0x14045cb90`–`0x14045cdbf`) runs through five stages:

1. **Sensor check (`0x140cc0f98`, `0x14045cc71`–`0x14045cc9f`)**:
   The engine resolves `"BashStim"` and queries whether the target has an Act/React sensor listening for `BashStim`. Targets with no `BashStim` receptron chain are skipped immediately.
2. **Global `BASH` baseline (`0x1419d0c20`, `0x1419d0c24`, `0x14045cce0`–`0x14045ccf0`)**:
   Using the global `BASH` chunk values (`threshold = 500.0`, `coeff = 0.1`), collision momentum is converted to a baseline value:
   ```text
   base = (momentum - 500.0) * 0.1
   ```
3. **Attacker `BashFactor` multiplier (`g_pBashFactorProp` at `0x14f722530`, `0x14045ccf5`–`0x14045cd19`)**:
   The engine queries `P$BashFacto` on the colliding prop. If present, it scales the baseline:
   ```text
   scaled = base * BashFactor
   ```
   When `BashFactor` is absent, `scaled = base` (equivalent to `1.0`).
4. **Victim `BashParams` threshold & coefficient (`g_pBashParamsProp` at `0x14f722538`, `0x14045cd1e`–`0x14045cd4a`)**:
   The engine queries `P$BashParam` on the victim and computes the final stimulus intensity:
   ```text
   intensity = (scaled - bash_threshold) * bash_coeff
   ```
5. **`BashStim` delivery (`0x14045cd53`–`0x14045cdbe`)**:
   If `intensity > 0.0`, the engine stimulates the victim with `BashStim`. `BashStim` (`-900`) inherits from `WeaponStim` (`-1261`), so victims inheriting `fleshy` (`-62`) take `1.0×` HP damage from that intensity unless a receptron modifies or aborts it.

### Victim `P$BashParam` table (`dark.gam`)

| Archetype | `BashParams` Threshold | `BashParams` Coefficient | Momentum Needed at `BashFactor = 1.0` | Momentum Needed at `BashFactor = 8.75` |
|---|---:|---:|---:|---:|
| **`Creature`** (`-8`) | `8500.0` | `0.00133` | `> 85,500.0` | `> 10,214.3` |
| **`Garrett`** (`-2099`) | `8500.0` | `0.00133` | `> 85,500.0` | `> 10,214.3` |
| **`physical`** (`-7`) | `200.0` | `0.01000` | `> 2,500.0` | `> 728.6` |

---

## Complete `BashFactor` table (`dark.gam` & `t1fdark.gam`)

All archetypes carrying `P$BashFacto` in vanilla `dark.gam` and `mods/t1fixed.kpf` (`t1fdark.gam`), sorted alphabetically:

| Archetype | `dark.gam` `BashFactor` | `t1fdark.gam` `BashFactor` | Inherited / Set `Mass` (`P$PhysAttr`) | Notes |
|---|---:|---:|---:|---|
| **`BodyParts`** (`-3406`) | *(unset)* | `1.00` | — | Added in `t1fdark.gam`. |
| **`climbable`** (`-1377`) | `0.00` | `0.00` | — | Prevents bash damage from climbable geometry. |
| **`Creature`** (`-8`) | `0.10` | `0.10` | `100.0` (`Undead`) | Heavy reduction for creature body collisions. |
| **`FrogBeast`** (`-1776`) | `0.30` | `0.30` | `—` | Frogbeast body collision multiplier. |
| **`Garrett`** (`-2099`) | `0.10` | `0.10` | `150.0` | Matches `Creature` body collision suppression. |
| **`Projectile`** (`-59`) | `0.00` | `0.00` | — | Projectiles deal `PokeStim` / `FireStim` rather than physics bash. |
| **`rock`** (`-1380`) | `2.20` | `2.20` | `150.0` | Heavy throwable prop. |
| **`Sandbag`** (`-3458`) | `2.20` | *(unset)* | `150.0` | Present in `dark.gam`; omitted in `t1fdark.gam`. |
| **`ShortHammer`** (`-459`) | **`8.75`** | **`8.75`** | `50.0` (`Hammers`) | Tied with `Warhammer` for the highest `BashFactor` in the game. |
| **`TexRepRubble`** (`-3657`) | `2.20` | `2.20` | — | Same multiplier as `rock`. |
| **`Warhammer`** (`-3852`) | **`8.75`** | **`8.75`** | `50.0` (`Density = 3.0`) | Tied with `ShortHammer` for the highest `BashFactor` in the game. |

- Because `Creature` sets `bash_threshold = 8500.0`, an ordinary thrown prop with default `BashFactor = 1.0` rarely clears `85,500` momentum on a player throw.
- `Warhammer` and `ShortHammer` multiply `(momentum - 500.0) * 0.1` by **`8.75`**, lowering the threshold to `10,214.3` momentum and multiplying damage above threshold by `8.75×`.

---

## Hammer archetypes & Haunt vulnerabilities

All child archetypes of `Hammers` (`-458`, `Mass = 50.0`, `Elasticity = 1.0`, `FrobInfo = (1, 1, 0)`), sorted alphabetically:

| Archetype | `ModelName` | `BashFactor` | `PhysAttr` Overrides | `Scripts` | Role |
|---|---|---:|---|---|---|
| **`AncientHammer`** (`-2461`) | `hamcrude` | `1.00` *(default)* | — | — | Decorative / mission hammer (`miss10.mis`). |
| **`CeremonialHammer`** (`-2484`) | `hammis11` | `1.00` *(default)* | — | `Reporter`, `HolySymbol` | Quest item (*Holy Symbol*) in *Return to the Cathedral*. |
| **`CritterWeapHammer`** (`-1311`) | `hamlong` | `1.00` *(default)* | — | — | AI melee weapon emitting `BashStim` (`2.5` / `5.0` / `7.5`). |
| **`GoldHammer`** (`-2962`) | `hamgold` | `1.00` *(default)* | — | — | Loot hammer (`IsLoot`). |
| **`HolyHammer`** (`-2462`) | `holyham` | `1.00` *(default)* | — | — | Quest / decorative hammer (`miss10.mis`). |
| **`ShortHammer`** (`-459`) | `hamshort` | **`8.75`** | — | — | Regular prop hammer (`Mass = 50.0` unless overridden per mission). |
| **`StoneHammer`** (`-2460`) | `hamrelic` | `1.00` *(default)* | Inherits `MatStone` | — | Stone hammer (`miss10.mis`). |
| **`Warhammer`** (`-3852`) | `hamlong` | **`8.75`** | `Density = 3.0` (`Mass = 50.0`) | — | Large regular prop hammer. |

### Haunt (`Haunt -1320`) damage receptrons

- `Haunt` has `HitPoints = 15` (`MAX_HP = 15`) and inherits `Undead` (`-1319`) -> `Creature` (`-8`) -> `fleshy` (`-62`).
- `fleshy` receives `WeaponStim` (`-1261`) — parent of `BashStim`, `SlashStim`, and `PokeStim` — at `1.0×` HP damage.
- Unlike `AirMage` (`-3223`) and `WaterMage` (`-3222`), which carry `Abort` receptrons on `BashStim`, `Haunt` and `Undead` have no `BashStim` resistance or abort rule (their `Undead` immunities/modifiers target `PokeStim <= 1.0`, `ToxicStim`, `LightBright`, and `HolyStim`).

---

## The Holy Symbol (`CeremonialHammer`) & `cScr_HolySymbol`

Guides referencing killing Haunts with hammers refer to **regular prop hammers** (`Warhammer` / `ShortHammer` with `BashFactor = 8.75`), rather than the **Holy Symbol** (`CeremonialHammer`, object `802` in `miss11.mis`, `GameName = Name_CeremonialHammer: "Holy Symbol"`):

- **No combat or undead overrides**: `CeremonialHammer` (`-2484`) and concrete object `802` carry no `BashFactor` override (remaining at `1.0`), no `HolyStim` source in `L$arSrcDesc`, and no custom damage/bash receptron.
- **Blessing activation (`L$Receptron` & `Flow Group 3` / `4`)**: In `miss11.mis`, `Flow Group 3` (`589`) and `Flow Group 4` (`587`) emit `HolyStim = 30.0`. `CeremonialHammer` carries a receptron on `HolyStim` (`>= 25.0`, effect `tweq_control`), which fires `TweqModel` (`P$CfgTweqMo`) to swap its model from `hammis11` to `hamis11a`.
- **`cScr_HolySymbol` behavior (`miss11-windows-x86_64.dll`, vtable `0x18008c370`)**: Disassembly confirms `cScr_HolySymbol` implements only two custom script handlers beyond its base `Reporter` initialization:
  1. **`OnTweqComplete` (`0x1800400d0`–`0x1800403bf`)**: On `Tweq` type `3` (`TweqModel`), if internal state `"Activated"` is `0`, sets `GameName` to `"Name_BlessedHammer"` (`"Blessed Holy Symbol"`), sets `"Activated"` to `1`, and plays `"task_done"`.
  2. **`OnMessage` (`0x1800403f0`)**: Responds to `"Activated?"` by returning `"Activated"` for Brother Murus's ritual check.

Blessing the Holy Symbol changes its visual model, inventory display name, and quest state for Brother Murus; it grants no `HolyStim`, `BashFactor`, or anti-undead combat property.

---

## Mission hammer inventory & notes

### Placed `Hammers` instances across `thief.kpf`

| Mission | Title | Placed `Hammers` Instances | Notes |
|---|---|---:|---|
| **`miss3.mis`** | *Cragscleft Prison* | `5` `Warhammer`, `4` `GoldHammer` | First mission with `BashFactor = 8.75` `Warhammer` props. |
| **`miss4.mis`** | *The Bonehoard* | `1` `Warhammer` | — |
| **`miss7.mis`** | *The Sword* | `1` `Warhammer`, `1` `GoldHammer` | — |
| **`miss10.mis`** | *Undercover* | `11` `Warhammer`, `7` `ShortHammer`, `1` `AncientHammer`, `3` `GoldHammer`, `1` `HolyHammer`, `1` `StoneHammer` | Largest supply of `8.75` hammers (`18` total). |
| **`miss11.mis`** | *Return to the Cathedral* | `7` `Warhammer`, `1` `ShortHammer`, `1` `CeremonialHammer`, `5` `GoldHammer` | Obj `120` (`ShortHammer`) overrides `P$PhysAttr` `Mass = 2.0`; use the `7` `Warhammer` props (`Mass = 50.0`). |
| **`miss13.mis`** | *The Lost City* | `1` `Warhammer` | — |

### Quirks

- **Low-mass `ShortHammer` in `miss11.mis`**: Concrete object `120` overrides `P$PhysAttr` `Mass` from `50.0` down to `2.0`, so its collision momentum when thrown is minimal compared to the mission's `7` `Warhammer` props (`Mass = 50.0`).
- **No per-mission `BashFactor` overrides**: No `.mis` file (`miss1.mis`–`miss18.mis`) overrides `P$BashFacto`, and `mods/t1fixed.kpf` leaves `Warhammer`, `ShortHammer`, and `CeremonialHammer` unchanged.

---

## See also

- [AI senses, vision cones, and creature profiles](Research-AI-Senses-and-Creature-Profiles)
- [Combat backstabs, arrow sticking, and mission stats](Research-Combat-Backstabs-Arrow-Sticking-and-Stats)
- [Detection triggers, conversations, and creature audit](Research-Detection-Triggers-and-Creatures)
- [Footsteps, surface materials, and AI sound propagation](Research-Footsteps-Materials-and-Sound-Propagation)
- [Squirrel cheats, physics control, and AI suppression](Research-Squirrel-Cheats-Physics-and-AI-Control)
