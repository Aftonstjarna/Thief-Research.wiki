> [Home](Home) · [Gameplay, AI, and Stealth](Research#gameplay-ai-and-stealth) · AI Senses & Creature Profiles

# AI senses, vision cones, and creature profiles

Reference for `AI_AwareCap`, `AI_Sloth`, `AI_Vision`, `AI_Hearing`, `AI_VisDesc`, and creature archetype defaults across *Thief: The Dark Project Remastered*.

| At a Glance | Details |
|---|---|
| **Category** | [Gameplay, AI, and Stealth](Research#gameplay-ai-and-stealth) |
| **Verified Against** | `Thief1Remastered.exe`, `thief.kpf` (`dark.gam`, `miss*.mis`), `mods/t1fixed.kpf` (`t1fdark.gam`) |
| **Key Properties** | `AI_AwareCap`, `AI_Sloth`, `AI_Vision`, `AI_Hearing`, `AI_VisDesc`, `AI_Aggression`, `AI_AlertCap`, `AI_BlkVis` |
| **Key Addresses** | `0x1403c136f`, `0x140f39d60`, `0x140f39c70`, `0x141578d18`, `0x1403c58b0`, `0x1403c80e6`, `0x1403d9c80`, `0x14040ce60` / `0x1419d13d0` (Steam `1.1.7352.0`) |

**Contents:** [Core AI sensing & combat properties (`Thief1Remastered.exe`)](#core-ai-sensing--combat-properties-thief1remasteredexe) · [Creature AI property matrix (vanilla `dark.gam`)](#creature-ai-property-matrix-vanilla-darkgam) · [Zombie detection myths vs. binary facts (`ZombieTypes`)](#zombie-detection-myths-vs-binary-facts-zombietypes) · [Burricks (`Burrick`, vanilla vs. `t1fixed.kpf`)](#burricks-burrick-vanilla-vs-t1fixedkpf) · [Notes & mission quirks](#notes--mission-quirks) · [See also](#see-also)

---

## Core AI sensing & combat properties (`Thief1Remastered.exe`)

### `eAIRating` scale

Several sensory and combat properties (`AI_Vision`, `AI_Hearing`, `AI_Sloth`, `AI_Aggression`) share the integer `eAIRating` enum in `Thief1Remastered.exe`:

| Value | Label | Notes |
|---:|---|---|
| `0` | `Default/None` | Disables the rating when explicitly set (for example `AI_Vision = 0` or `AI_Hearing = 0`). |
| `1` | `Very low` | Used on `ZombieTypes` (`AI_Sloth`), `Haunt` (`AI_Sloth`), and sleeping/weak overrides. |
| `2` | `Low` | Used on `Crayman` / `CrayBeast` (`AI_Aggression`). |
| `3` | `Normal` | Engine default when a property is omitted on an archetype. |
| `4` | `High` | Used on `Haunt`, `FireShadow`, `Con Guard` (`AI_Aggression`), and `Trickster` (`AI_Hearing`). |
| `5` | `Very high` | Used on `ZombieTypes` (`AI_Aggression`), `Trickster` (`AI_Vision`), and `AirElement` (`AI_Vision` / `AI_Hearing`). |
| `6` | `Absolute` | Maximum rating value in the enum. |

### `AI_AwareCap` (`Awareness capacitor`)

`AI_AwareCap` (`g_pAIAwareCapProperty` at `0x141578db8`) stores three millisecond timers (`Discharge time 1`, `Discharge time 2`, `Discharge time 3`) in `sAIAwareCapacitor` (16 bytes):

- **Engine default (`0x140f39d60`)**: `(4000, 8000, 45000)` (`4 s` at Level 1, `8 s` at Level 2, `45 s` at Level 3).
- **Binary update logic (`0x1403c136f`–`0x1403c13bd`)**: On each sense tick where the incoming pulse is below the AI's current awareness level (or absent at Level 3), the engine checks `elapsed_ms >= DischargeTime[level - 1]` and drops `AIAwareness.Level` by one tier.
- Setting `AI_AwareCap` to `(0, 0, 0)` causes `AIAwareness(Player)` to step down on the very next sense tick after direct sensory contact lapses.

### `AI_Sloth` (`Sloth`)

`AI_Sloth` (`g_pAISlothProperty` at `0x141578d18`) is read in melee combat (`0x1403c58b0` and `0x1403c80e6`), where `0x1403c8103` computes a combat pause of `sloth * 200 + 100` ms:

- `0` (`None`, e.g., `Con Guard`, `ApeBeast`): `100 ms`
- `1` (`Very low`, e.g., `ZombieTypes`, `Haunt`, `BaseRamirez`): `300 ms`
- `3` (`Normal`, default guards): `700 ms`

`AI_Sloth` does not modify vision, hearing, awareness decay, or detection checks.

### `AI_VisDesc` (`sAIVisionDesc`, 236 bytes)

`AI_VisDesc` stores up to 10 vision cones starting at offset `0x20` (`20` bytes per cone: `Flags`, `Angle`, `Z angle`, `Range`, `Acuity`) plus float `Z Offset` (eye height) at offset `0xe8` (engine default `3.0` at `0x140f39d58`, table start `0x140f39c70`).

- **Rear blind-spot width (`40°` dead zone)**: Default Vision Cone #5 (`Flags = 0x47`, `Angle = 320°`, `Range = 6`, `Acuity = 70`) leaves only a `40°` rear dead zone (`±20°` behind the AI's facing vector) within `6` ft; `t1fdark.gam` also raises Cone #1 (`170°`, `Acuity = 1500`) from `5` ft to `7` ft on `Creature` (`-8`).
- **`Bowman` (`-547`) cadence and stance**: `Bowman` sets `P$TimeWarp = 0.85` (`0x3f59999a`, faster turn and animation cadence) and uses an angled `WithBow 0` stance, making it easier to drift outside the `40°` rear dead zone during a blackjack approach.

### `cAIBodyResponse` body-spotting thresholds

Verified in `cAIBodyResponse` (`0x1403d9c80`–`0x1403da05d`):

- **Max sight range**: `15.0` ft (`dist^2 < 225.0`, constant at `0x140dacd48` checked at `0x1403d9db2`).
- **Minimum body lighting**: `ComputeObjectLighting(body) > 0.15` (`call 0x14055e810` at `0x1403d9f76` compared against `double 0.15` at `0x140dac478` / `0x1403d9f82`). A body in dim shadow that looks dark to the player can still exceed `0.15` and be spotted within `15` ft.
- **Occlusion trace (`enhanced_aidetect_trace`)**: `0x14f7205e4` (checked at `0x1403d9f24`–`0x1403d9f6b`) controls raycast occlusion through closed doors and blocking objects; it does not change the `0.15` lighting threshold.
- **Stat vs. detection**: Spotting a body increments `DrSBodyFound` (`0x140c9e700` at `0x1403da035`) and does not set `DrAchDetected = 1` on its own.

### `AI_BlkVis` (vision-blocking objects)

Verified in Steam `1.1.7352.0` (`Thief1Remastered.exe`, SHA-256 `794f41e73f0d978f94ad6b999a14a49d8ffa7af04c073c0ed617ae36a0176c1f`):

- **Property name string**: `"AI_BlkVis"` is at `0x140f51920` (GOG `1.1.7352.0`: `0x140ecb8c0`).
- **Concrete-only listener (`0x14040ce60`)**: The live property listener adds or removes entries in the global vision-blocker list `g_AIBlockVisObjs` (`0x1419d13d0`) only for concrete object IDs (`o > 0`). Setting `AI_BlkVis` on an archetype does not populate `g_AIBlockVisObjs`.
- **Save-clean Squirrel lifecycle**: Mods that apply `AI_BlkVis` dynamically to world props should track which object IDs they modified, remove only mod-owned `AI_BlkVis` properties inside `OnDatabaseSave()` (preserving mission-authored entries), and reapply synchronously in `OnSim()` (`message().starting`), `OnDatabasePostSave()`, and `OnDatabasePostLoad()`. Restoring inside those lifecycle hooks avoids waiting until the next `DrawHUD()` tick, which prevents a brief post-quickload gap where guards can see through cover props.

---

## Creature AI property matrix (vanilla `dark.gam`)

Inherited values across `thief.kpf` (`dark.gam`), grouped by category and sorted alphabetically. Properties unset on an archetype fall back to the engine defaults (`Vision = 3`, `Hearing = 3`, `Sloth = 3`, `AwareCap = 4s / 8s / 45s`, `Aggression = 3`, `UsesDoors = 1`, `VisDesc = default`).

### Humans

| Archetype | Behavior Set (`P$AI`) | Vision | Hearing | Sloth | AwareCap (ms) | Aggression | Doors | Vision Cones (`dark.gam`) |
|---|---|---|---|---|---|---|---|---|
| `BaffGuard` | `Human with sword` | `3` (def) | `3` (def) | `3` (Norm) | `(4000, 8000, 45000)` | `3` (Norm) | `1` | default (`9c`, `maxR=80`, `z=3.0`) |
| `BaseRamirez` | `Human with sword` | `3` (def) | `3` (def) | `1` (V.Low) | `(4000, 8000, 45000)` | `5` (V.High) | `1` | default (`9c`, `maxR=80`, `z=3.0`) |
| `Con Guard` | `Human with sword` | `3` (def) | `3` (def) | `0` (None) | `(4000, 8000, 45000)` | `4` (High) | `1` | default (`9c`, `maxR=80`, `z=3.0`) |
| `Human` | `Human with sword` | `3` (def) | `3` (def) | `3` (def) | `(4000, 8000, 45000)` | `3` (def) | `1` | default (`9c`, `maxR=80`, `z=3.0`) |
| `thief` | `Human with sword` | `3` (def) | `3` (def) | `1` (V.Low) | `(4000, 8000, 45000)` | `3` (def) | `1` | default (`9c`, `maxR=80`, `z=3.0`) |

### Undead

| Archetype | Behavior Set (`P$AI`) | Vision | Hearing | Sloth | AwareCap (ms) | Aggression | Doors | Vision Cones (`dark.gam`) |
|---|---|---|---|---|---|---|---|---|
| `Apparition` | `Human spellcaster` | `3` (def) | `3` (def) | `3` (def) | `(4000, 8000, 45000)` | `3` (def) | `1` | default (`9c`, `maxR=80`, `z=3.0`) |
| `FireShadow` | `Human with sword` | `3` (def) | `3` (def) | `1` (V.Low) | `(4000, 8000, 45000)` | `4` (High) | `1` | default (`9c`, `maxR=80`, `z=3.0`) |
| `Haunt` | `Human with sword` | `3` (def) | `3` (def) | `1` (V.Low) | `(4000, 8000, 45000)` | `4` (High) | `1` | default (`9c`, `maxR=80`, `z=3.0`) |
| `ZombieTypes` | `Human with sword` | `3` (def) | `3` (def) | `1` (V.Low) | **`(0, 0, 0)`** | `5` (V.High) | `1` | default (`9c`, `maxR=80`, `z=3.0`) |

### Animals & Beasts

| Archetype | Behavior Set (`P$AI`) | Vision | Hearing | Sloth | AwareCap (ms) | Aggression | Doors | Vision Cones (`dark.gam`) |
|---|---|---|---|---|---|---|---|---|
| `ApeBeast` | `Human with sword` | `3` (def) | `3` (def) | `0` (None) | `(4000, 8000, 45000)` | `3` (Norm) | `1` | default (`9c`, `maxR=80`, `z=3.0`) |
| `BugBeast` | `Bug` | `3` (def) | `3` (def) | `3` (def) | `(4000, 8000, 45000)` | `3` (def) | `1` | default (`9c`, `maxR=80`, `z=3.0`) |
| `Burrick` | `Burrick` | `3` (def) | `3` (def) | `3` (def) | `(4000, 8000, 45000)` | `3` (def) | `0` | `9c`, `maxR=80`, `z=2.0` |
| `CrayBeast` | `Crayman` | `3` (def) | `3` (def) | `1` (V.Low) | `(4000, 8000, 45000)` | `2` (Low) | `1` | default (`9c`, `maxR=80`, `z=3.0`) |
| `Crayman` | `Crayman` | `3` (def) | `3` (def) | `3` (def) | `(4000, 8000, 45000)` | `2` (Low) | `1` | default (`9c`, `maxR=80`, `z=3.0`) |
| `FrogBeast` | `Frog` | `3` (def) | `3` (def) | `3` (def) | `(4000, 8000, 45000)` | `3` (def) | `0` | `9c`, `maxR=80`, `z=0.5` |
| `HugeSpider` | `Spider` | `3` (def) | `3` (def) | `3` (def) | `(4000, 8000, 45000)` | `3` (def) | `0` | `9c`, `maxR=80`, `z=1.0` |
| `SewerSpider` | `Spider` | `3` (def) | `3` (def) | `3` (def) | `(4000, 8000, 45000)` | `3` (def) | `0` | `9c`, `maxR=80`, `z=0.3` |
| `Spider` | `Spider` | `3` (def) | `3` (def) | `3` (def) | `(4000, 8000, 45000)` | `3` (def) | `0` | default (`9c`, `maxR=80`, `z=3.0`) |
| `SpiderBeast` | `Ranged spider` | `3` (def) | `3` (def) | `3` (def) | `(4000, 8000, 45000)` | `3` (def) | `0` | `9c`, `maxR=80`, `z=0.75` |
| `Trickster` | `Human with bow` | `5` (V.High) | `4` (High) | `3` (def) | `(4000, 8000, 45000)` | `3` (def) | `1` | `9c`, `maxR=160`, `z=3.5` |

### Elementals & Robots

| Archetype | Behavior Set (`P$AI`) | Vision | Hearing | Sloth | AwareCap (ms) | Aggression | Doors | Vision Cones (`dark.gam`) |
|---|---|---|---|---|---|---|---|---|
| `AirElement` | `Frog` | `5` (V.High) | `5` (V.High) | `3` (def) | `(4000, 8000, 45000)` | `3` (def) | `0` | `7c`, `maxR=100`, `z=0.0` |
| `Cameras` | `DarkCamera` | `3` (def) | `0` (None) | `3` (def) | **`(0, 0, 0)`** | `3` (def) | `0` | `9c`, `maxR=80`, `z=0.0` |
| `FireElement` | `Elemental` | `3` (def) | `3` (def) | `3` (def) | `(4000, 8000, 45000)` | `3` (def) | `0` | `9c`, `maxR=80`, `z=0.0` |

**Changes under `mods/t1fixed.kpf` (`t1fdark.gam`)**:
- `Creature` (`-8`) sets `AI_VisDesc` (`9c`, `maxR=80`, `z=3.0`), raising Cone #1 range from `5` to `7` and Cone #9 acuity from `40` to `63` for all inheriting archetypes (`Human`, `ZombieTypes`, `Spider`, `Crayman`, `ApeBeast`, `BugBeast`, etc.).
- `Burrick` and `FireElement` expand to `10` cones with max range `120`.
- `Trickster` switches from `9` cones / `maxR=160` (`z=3.5`) to `10` cones / `maxR=120` (`z=3.5`).

---

## Zombie detection myths vs. binary facts (`ZombieTypes`)

| Claim | Binary Fact | Mechanism |
|---|---|---|
| **Zombies have bad eyesight or narrower cones** | Same `AI_Vision = 3` (`Normal`) and 9 human vision cones (`z = 3.0`) | `Zombie`, `HammerZombie`, `ZombieTypes` (`-1321`), and `Undead` (`-1319`) set no `AI_Vision` or `AI_VisDesc` overrides. Only 2 zombies in the campaign (`miss7.mis` objects `1019` and `1127`) override `AI_Vision = 1` and `AI_Hearing = 1`. |
| **Zombies have maximum `AI_Sloth` (laziness)** | `AI_Sloth = 1` (`Very low`, `300 ms` combat pause) | Lower sloth than normal guards (`3`, `700 ms`), matching `Haunt`, `FireShadow`, `CrayBeast`, and `BaseRamirez`. `AI_Sloth` affects melee combat pause timing only. |
| **Chasing zombies fail to trip `Detected?`** | `AI_AwareCap = (0, 0, 0)` drops `AIAwareness(Player)` in `0 ms` | Only `ZombieTypes` and `Cameras` set `AI_AwareCap = (0, 0, 0)` in `dark.gam`. When direct sight/sound lapses briefly, `AIAwareness(Player)` begins dropping on the very next sense tick even while alertness lingers, whereas `AchPlayerDetected` requires both `AI_Alertness >= 3` and `AIAwareness(Player).Level >= 3`. |

- **Other `ZombieTypes` / `Undead` properties**: `ZombieTypes` sets `AI_Aggression = 5` (`Very high`), `AI_Defensiveness = 0`, `AI_Dodging = 1`, and the `Possum` signal response (`ZombieRegen`); `Undead` sets `AI_Fidget = 0`, `AI_FleeCond = (0, 0, 0)`, and `AI_Team = 6`.

---

## Burricks (`Burrick`, vanilla vs. `t1fixed.kpf`)

- **Normal `AI_AwareCap`, `AI_Sloth`, and `AI_Vision`**: In vanilla `dark.gam`, `Burrick` (`-1359`) omits `AI_AwareCap` (`4s / 8s / 45s`), `AI_Sloth` (`3`), and `AI_Vision` (`3`), and sets `AI_UsesDoors = 0`. Burricks build and retain `AIAwareness(Player)` like human guards rather than dropping awareness immediately like zombies.
- **Vanilla `AI_VisDesc` vs. Humans & Zombies**: `Burrick` overrides `AI_VisDesc` solely to lower `Z Offset` from `3.0` to `2.0`. All 9 cone flags, angles, ranges, and acuities match the engine default.
- **Bonehoard exception (`M-Swaying Burrick`)**: Across `miss4`, `miss5`, `miss7`, and `miss9`, no live burrick carries mission-level `AI_Vision`, `AI_VisDesc`, `AI_Sloth`, or `AI_AwareCap` overrides. In `miss4.mis` (*The Bonehoard*), 8 of the 18 non-corpse `Burrick` instances carry `M-Swaying Burrick` (`AI_AlertCap = (0, 0, 0)`, `MotActorTag = Drunk 0`, script `HeStartedIt`), keeping those 8 un-alertable until provoked.
- **`t1fdark.gam` (`mods/t1fixed.kpf`) vision cone upgrade**: `t1fdark.gam` leaves `AI_AwareCap`, `AI_Sloth`, and `AI_Vision` unchanged on `Burrick`, while expanding its `AI_VisDesc` cones well beyond vanilla burricks, humans, and zombies:

| Cone | Vanilla Default / Zombie (`z=3.0`) & Vanilla `Burrick` (`z=2.0`) | `t1fdark.gam` `Burrick` (`z=2.0`) |
|---:|---|---|
| `#1` | Flags `0x87`, Angle `170°`, Z `170°`, Range `5`, Acuity `1500` | Flags `0x87`, Angle `170°`, Z `170°`, Range **`6`**, Acuity `1500` |
| `#2` | Flags `0x99`, Angle `50°`, Z `100°`, Range `5`, Acuity `1500` | Flags `0x99`, Angle `50°`, Z `100°`, Range `5`, Acuity `1500` |
| `#3` | Flags `0x19`, Angle `170°`, Z `170°`, Range `5`, Acuity `1500` | Flags `0x19`, Angle `170°`, Z `170°`, Range `5`, Acuity `1500` |
| `#4` | Flags `0x01`, Angle `60°`, Z `90°`, Range `10`, Acuity `200` | Flags **`0x47`**, Angle **`360°`**, Z `90°`, Range **`10`**, Acuity **`250`** |
| `#5` | Flags `0x47`, Angle `320°`, Z `90°`, Range `6`, Acuity `70` | Flags `0x01`, Angle `60°`, Z `90°`, Range **`20`**, Acuity **`250`** |
| `#6` | Flags `0x01`, Angle `120°`, Z `90°`, Range `22`, Acuity `120` | Flags `0x01`, Angle `90°`, Z `85°`, Range **`40`**, Acuity **`125`** |
| `#7` | Flags `0x01`, Angle `150°`, Z `70°`, Range `35`, Acuity `80` | Flags `0x01`, Angle `130°`, Z `90°`, Range **`60`**, Acuity **`85`** |
| `#8` | Flags `0x21`, Angle `230°`, Z `70°`, Range `60`, Acuity `60` | Flags `0x23`, Angle `270°`, Z `90°`, Range `5`, Acuity `75` |
| `#9` | Flags `0x21`, Angle `230°`, Z `110°`, Range `80`, Acuity `40` | Flags `0x21`, Angle `230°`, Z `90°`, Range **`80`**, Acuity **`63`** |
| `#10` | *(none)* | Flags **`0x21`**, Angle **`250°`**, Z **`120°`**, Range **`120`**, Acuity **`43`** |

---

## Notes & mission quirks

- In `t1fdark.gam` (`mods/t1fixed.kpf`), `M-KnockedOut` (`-3665`) also sets `AI_AwareCap = (0, 0, 0)` alongside `AI_Vision = 0` and `AI_Hearing = 0`.
- In `miss18.mis` (training/test mission in `thief.kpf`), all 8 zombies override `AI_AlertCap = (0, 0, 1)` and 3 of the 7 burricks override `AI_AlertCap = (0, 0, 1)`.

---

## See also

- [BreathSim, drowning, body carry, and the Strange Bedfellows raft](Research-BreathSim-Drowning-and-Strange-Bedfellows-Raft)
- [Detection mechanics and the Ghost achievement](Research-Detection-and-Ghost-Achievement)
- [Detection triggers, conversations, and creature audit](Research-Detection-Triggers-and-Creatures)
- [Footsteps, surface materials, and AI sound propagation](Research-Footsteps-Materials-and-Sound-Propagation)
- [Physics bash damage, thrown hammers, and the Holy Symbol](Research-Physics-Bash-Damage-Hammers-and-Holy-Symbol)
- [Squirrel cheats, physics control, and AI suppression](Research-Squirrel-Cheats-Physics-and-AI-Control)
