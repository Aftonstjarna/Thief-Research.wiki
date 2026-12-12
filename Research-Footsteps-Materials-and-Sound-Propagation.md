> [Home](Home) · [Gameplay, AI, and Stealth](Research#gameplay-ai-and-stealth) · Footsteps, Materials & Sound Propagation

# Footsteps, surface materials, and AI sound propagation

Reference for player footstep and landing schemas, terrain surface materials, dynamic speed/fall volume scaling, AI hearing distance and alert-pulse formulas, and noisemaker arrow sound/signal dispatch in *Thief: The Dark Project Remastered*.

| At a Glance | Details |
|---|---|
| **Category** | [Gameplay, AI, and Stealth](Research#gameplay-ai-and-stealth) |
| **Verified Against** | `Thief1Remastered.exe`, `gen-windows-x86_64.dll`, `thief.kpf` (`dark.gam`, `miss*.mis`), `mods/t1fixed.kpf` (`t1fdark.gam`, `schema/FEET.SCH`, `schema/ENVSOUND.SPC`, `miss1.mis`–`miss17.mis`), *Thief II* (`Dark.gam`, `gen.osm`, `schema/HITS.SCH`) |
| **Key Properties & Chunks** | `P$AI_SndTyp`, `P$SchAttFac`, `P$SchPlayPa`, `P$Material `, `P$Fungus`, `AISNDTWK`, `AIHearStat` |
| **Key Addresses** | `0x1401a3a20`, `0x1401a3c31`, `0x1401a4012`, `0x1403ac740` (`1.1.2`), `0x1403be1f0`, `0x1403bf550`, `0x1403c1a30`, `0x1403e7e1e`, `0x14059cf1a` (`1.1.2`), `0x14059f9e9`, `0x1405a0ac7`, `0x140c99ec8` |

**Contents:** [Sound propagation pipeline (`Thief1Remastered.exe`)](#sound-propagation-pipeline-thief1remasteredexe) · [AI sound types & hearing ratings (`AISNDTWK` & `AIHearStat`)](#ai-sound-types--hearing-ratings-aisndtwk--aihearstat) · [Player footsteps & landings by surface material](#player-footsteps--landings-by-surface-material) · [Common footstep myths vs. binary facts](#common-footstep-myths-vs-binary-facts) · [Noisemaker arrows (`Thief1Remastered.exe` vs. *Thief II*)](#noisemaker-arrows-thief1remasteredexe-vs-thief-ii) · [Notes & mission quirks](#notes--mission-quirks) · [See also](#see-also)

---

## Sound propagation pipeline (`Thief1Remastered.exe`)

Every player step and jump landing passes through four fixed engine stages before affecting an AI's alertness:

1. **AI sound type gate (`cAIManager::ListenFunc` `0x1403e7e1e`–`0x1403e7e44`, `cAISenses::OnSound` `0x1403bf578`)**:
   The sound system queries `g_pAISoundTypeProperty` (`P$AI_SndTyp` at `0x141578e20`) on the played schema with `default = NULL`. When `P$AI_SndTyp` is omitted (such as `foot_dirt_p`) or set to `0` (`None`, such as `foot_carpet_p` and `foot_fungus`), AI listeners are skipped completely.
2. **Speed & fall-velocity volume modifier (`cPlayerFootsteps` `0x1401a3a6d`–`0x1401a3a89`, `0x1401a3c31`, `0x1401a4012`, `SchemaPlaySample` `0x1405a0ac7`)**:
   `PlayFootstep` (`flags = 0x2002`) and `PlayLanding` (`flags = 0x2`) both set `SCH_ADD_VOLUME` (`0x2`), adding a negative offset to `P$SchPlayPa.volume`:
   - **Footsteps**: `effective_vol = schema_vol + min(-1, int(150 * speed - 1800))` (reaches the `-1` cap once horizontal `speed >= 12.0`).
   - **Landings** (`vel_z < -2.0`): `effective_vol = schema_vol + min(-1, int(-1000 - (2 + vel_z) * 250))` (reaches the `-1` cap once downward `vel_z <= -6.0`).
3. **Distance attenuation & hearing gate (`0x14059f9e9`, `cAISenses::CanHearSound` `0x1403c1a30`)**:
   Attenuation subtracts `55` volume units per foot (`0x140f84200 = 55.0`): `received_vol = effective_vol - int(distance) * 55`. An AI hears the event only if **both** conditions hold:
   - `distance < AISNDTWK[type] * HearingRangeScale[AI_Hearing]`
   - `received_vol > HearingVolumeThreshold[AI_Hearing] - int(int(AISNDTWK[type] * 1.7) * 55.0)`
4. **Awareness pulse & alert cap (`0x140c99ec8`, `cAISenses::UpdateAwareness` `0x1403c11c0`, `0x1403c13f0`)**:
   `SoundType` indexes the pulse lookup table `(0, 0, 1, 2, 3, 3)` at `0x140c99ec8`. `UpdateAwareness` takes `max(vision_pulse, hearing_pulse)` (with `0x1403c13f0` applying `AI_AwareDelay`, which can lower an incoming pulse, never raise it). Repeated `Major anomaly` (`type = 3`, `pulse = 2`) footsteps therefore cap at Alert `2`.

---

## AI sound types & hearing ratings (`AISNDTWK` & `AIHearStat`)

### `eAISoundType` table (`P$AI_SndTyp`, `AISNDTWK`)

| Value | Label | Exe Default (`0x140f3a988`) | Gamesys `AISNDTWK` | Normal Floor (`0x1403be1f0`) | Pulse (`0x140c99ec8`) | Behavior |
|---:|---|---:|---:|---:|---:|---|
| `0` | `None` | `26 ft` | `18 ft` | `-1650` | `0` | Filtered out by `ListenFunc` / `OnSound`; never heard. |
| `1` | `Inform` | `32 ft` | `18 ft` | `-1650` | `0` | Passed to `OnSound`, maps to pulse `0`. |
| `2` | `Minor anomaly` | `23 ft` | `18 ft` | `-1650` | `1` (Low) | Prompts verbal curiosity remarks ("What was that?"). |
| `3` | `Major anomaly` | `32 ft` | `32 ft` | `-2970` | `2` (Moderate) | Triggers weapon draw and active search; capped below Alert `3`. |
| `4` | `Non-combat high` | `39 ft` | `48 ft` | `-4455` | `3` (High) | Escalates directly to Alert `3` (and `DrAchDetected = 1` if `Player` is the source). |
| `5` | `Combat high` | `45 ft` | `48 ft` | `-4455` | `3` (High) | Reserved for combat sounds; escalates directly to Alert `3`. |

### `AIHearStat` scaling (`AI_Hearing` `0`–`5`)

| `AI_Hearing` | Rating Label | Range Scale (`HearingRangeScale`) | Floor Offset (`HearingVolumeThreshold`) |
|---:|---|---:|---:|
| `0` | `Default/None` | `0.00×` | `+1000000` (deaf) |
| `1` | `Very low` | `0.25×` | `+1000` |
| `2` | `Low` | `0.65×` | `+200` |
| `3` | `Normal` *(default)* | `1.00×` | `0` |
| `4` | `High` | `1.50×` | `-200` |
| `5` | `Very high` | `3.00×` | `-1000` |

---

## Player footsteps & landings by surface material

All values below assume Normal hearing (`AI_Hearing = 3`), sorted alphabetically by material.

### Footsteps (`FOOT_PLAYER` & `foot_fungus`)

| Material | Schema (`FEET.SCH`) | Texture / Material Sources | Schema Vol | `AI_SndTyp` (Pulse) | Crouch-creep (`2.5`) | Creep (`5.0`) | Crouch-walk (`6.6`) | Walk (`11.0`) | Run (`>= 12.0`) |
|---|---|---|---:|---|---|---|---|---|---|
| **Carpet** | `foot_carpet_p` | `CarpetTex`, `MatCarpet` | `-2800` | `0` (`None`) | Never | Never | Never | Never | Never |
| **Grass / Dirt** | `foot_dirt_p` | `EarthTex`, `VegetationTex`, `MatEarth`, `MatVegetation` | `-1500` | Unset (`NULL`) | Never | Never | Never | Never | Never |
| **Gravel** | `foot_gravel_p` | `GravelTex`, `MatGravel` | `-667` | `3` (Mod) | `< 16 ft` | `< 23 ft` | `< 28 ft` | `< 32 ft` | `< 32 ft` |
| **Metal** | `foot_metal_p` | `MetalTex`, `MatMetal` | `-500` | `3` (Mod) | `< 19 ft` | `< 26 ft` | `< 31 ft` | `< 32 ft` | `< 32 ft` |
| **Moss** | `foot_fungus` | `mosslump` (`P$Fungus` / `(Fungus True)`) | `-2000` | `0` (`None`) | Never | Never | Never | Never | Never |
| **Stone** | `foot_rock_p` | `StoneTex`, `MawTex`, `MatStone` | `-1200` | `2` (Low) | `0 ft` | `0 ft` | `0 ft` | `< 6 ft` | `< 9 ft` |
| **Tile / Ceramic / Glass** | `foot_tile_p` | `TileTex`, `BoneTex`, `GlassTex`, `MatTile`, `MatCeramic`, `MatGlass` | `-300` | `3` (Mod) | `< 23 ft` | `< 30 ft` | `< 32 ft` | `< 32 ft` | `< 32 ft` |
| **Water** | `foot_water_p` | `Material Liquid` (`MediaLevel Foot`) | `-1200` | `3` (Mod) | `< 7 ft` | `< 14 ft` | `< 18 ft` | `< 30 ft` | `< 32 ft` |
| **Wood** | `foot_wood_p` | `WoodTex`, `MatWood` | `-600` | `2` (Low) | `0 ft` | `0 ft` | `< 5 ft` | `< 17 ft` | `< 18 ft` |

### Landings (`LAND_PLAYER` & `foot_fungus`)

| Material | Schema (`FEET.SCH`) | Schema Vol | `AI_SndTyp` (Pulse) | Small drop (`vel_z = -4`) | Normal jump (`vel_z <= -6`) |
|---|---|---:|---|---|---|
| **Carpet** | `land_carpet_p` | `-1600` | `2` (Low) | `0 ft` | `< 1 ft` |
| **Grass / Dirt** | `land_dirt_p` | `-500` | `2` (Low) | `< 12 ft` | `< 18 ft` |
| **Gravel** | `land_gravel_p` | `-350` | `3` (Mod) | `< 32 ft` | `< 32 ft` |
| **Metal** | `land_metal_p` | `-375` | **`4` (High)** | `< 48 ft` | `< 48 ft` |
| **Moss** | `foot_fungus` | `-2000` | `0` (`None`) | Never | Never |
| **Stone** | `land_rock_p` | `-500` | `3` (Mod) | `< 32 ft` | `< 32 ft` |
| **Tile / Ceramic / Glass** | `land_tile_p` | `-150` | **`4` (High)** | `< 48 ft` | `< 48 ft` |
| **Water** | `land_water_p` | `-500` | **`4` (High)** | `< 48 ft` | `< 48 ft` |
| **Wood** | `land_wood_p` | `-250` | `3` (Mod) | `< 32 ft` | `< 32 ft` |

---

## Common footstep myths vs. binary facts

| Claim | Binary Fact | Mechanism |
|---|---|---|
| **Grass, wood, carpet, and stone are treated the same mathematically** | They span two AI sound tiers plus distinct volumes | Walking or running on carpet (`AI_SndTyp = 0`) and grass/dirt (`NULL`) emits no AI sound (`0 ft`), whereas stone (`-1200`) and wood (`-600`) both emit `Minor anomaly` (`type = 2`) with a `600`-unit (~`11 ft`) volume gap. |
| **Ultra-quiet surfaces never trigger remarks when jumping** | True for moss, nearly true for carpet, false for grass/dirt | Moss (`foot_fungus`) keeps `AI_SndTyp = 0` on landings; `land_carpet_p` (`-1600`) barely clears the `-1650` floor at `< 1 ft`; `land_dirt_p` (`-500`) reaches the full `< 18 ft` `Minor anomaly` cap. |
| **Creeping slowly on metal or tile still escalates alerts to maximum (Alert `3`)** | Audible at long range, but capped at Alert `2` (Moderate) | `foot_metal_p`, `foot_tile_p`, `foot_gravel_p`, and `foot_water_p` all use `Major anomaly` (`type = 3`, `pulse = 2`, floor `-2970`), so creeping stays audible out to `7`–`23 ft`. Repeated `pulse = 2` footsteps never accumulate into Alert `3`; only landings (`type = 4`) on Metal, Tile, or Water hit Alert `3` from sound alone. |
| **Moss arrows only muffle walking footsteps** | They also mute jump landings | `IsOnFungus` (`0x14043c330`, checked at `0x14045335f` and `0x140453390`) tags both footsteps and `(Landing True)` queries with `(Fungus true)` near any `P$Fungus` moss patch, routing them to `foot_fungus` (`AI_SndTyp = 0`). |

---

## Noisemaker arrows (`Thief1Remastered.exe` vs. *Thief II*)

*Verified against `Thief1Remastered.exe` (`1.1.2`), `gen-windows-x86_64.dll`, `thief.kpf` (`dark.gam`), `mods/t1fixed.kpf` (`t1fdark.gam`), and Thief II `Dark.gam` / `gen.osm` / `schema/HITS.SCH`.*

### Engine support in `Thief1Remastered.exe`

Both engine hooks needed for *Thief II* noisemaker behavior are already compiled into `Thief1Remastered.exe`:

- **`SchAttFac` radius scaling (`0x14059cf1a`)**: The sound propagation setup reads `P$SchAttFac` (`g_pSchAttFac` at `0x14185bcd0`, default `1.0`) and multiplies the calculated propagation distance by that factor (`mulss xmm1, xmm2` at `0x14059cf1a`).
- **Sound-to-signal dispatch (`cAI::NotifySound` `0x1403ac740`)**: `cAI::NotifySound` (`cAI` vtable `0x140c96ed0` `+0x138`) checks `pSoundType->szSignal[0] != 0` at `0x1403ac7e4` and sends `SignalAI` (`0x140ba4f50`) to any AI that hears a schema with a non-empty `AI_SndType.Signal` string.

### Why *Thief 1* and *Thief II* noisemakers behave differently

| Component | *Thief 1* (`dark.gam`) | `T1Fixed` (`t1fdark.gam`) | *Thief II* (`Dark.gam` + `gen.osm`) |
|---|---|---|---|
| `noisemaker` `P$AI_SndTyp` | `Type = 3` (`Major anomaly`), `Signal = ""` | `Type = 3`, `Signal = "noisemaker"` | `Type = 3`, `Signal = "noisemaker"` (updated dynamically to `"noisemaker<id>"`) |
| `noisemaker` `P$SchAttFac` | Unset (`1.0` default) | `2.0` (doubled range) | `2.0` (doubled range) |
| `noisemaker` sample & `P$SchPlayPa` | `noisemk1`, `Initial Delay = 0` | `noisemk1`, `Initial Delay = 0` | `noisemk4`, `Initial Delay = 1000` ms |
| `noise` (`-129`) `PlayNoisemaker` | `gen-windows-x86_64.dll` (`0x180025880`) plays `noisemaker` without setting `Signal` | Same native `PlayNoisemaker` | `gen.osm` (`0x1002a000`–`0x1002a404`): `OnPhysCollision` (`0x1002a160`) writes `"noisemaker%d"` to `AI_SndType.Signal`, calls `Sound.PlaySchemaAtObject`, and halts sound/emitter tweq on pickup, non-physical, or schema completion |
| Creature reaction script | None | None | `ReactsNoisemakers` (`gen.osm` `0x1001dc70`–`0x1001defb`) on `Animal` (includes `Human`), `Beast`, `Undead`, `WorkerBot`, `CombatBot`, and `SpiderBot` (excluding stationary `Cameras` / `Turret`): parses `<id>`, tracks `NoiseTrack`, and calls `AI.MakeGotoObjLoc(self, arrow, kNormalSpeed (1), kNormalPriorityAction (1))` |

---

## Notes & mission quirks

- **Vanilla vs. `mods/t1fixed.kpf` & mission overrides**: Every player footstep/landing schema, `AISNDTWK`, and `AIHearStat` entry is identical between `thief.kpf` (`dark.gam`) and `mods/t1fixed.kpf` (`t1fdark.gam`), with zero mission-level `P$AI_SndTyp` overrides on foot or land schemas across `miss1.mis`–`miss17.mis`.
- **Ladders & ropes**: Climbing schemas (`climb_ladder` at `-400` with `AI_SndTyp` unset, and `climb_rope` at `-700` inheriting `AI_SndTyp = 0` from `WEAPONS`) emit no AI hearing events.
- **Custom FM materials**: The Dark Engine supports custom `Material` tags declared in `schema/ENVSOUND.SPC`, attached via `P$Material `, and referenced in `schema/FEET.SCH` with `P$AI_SndTyp` (`t1fdark.gam` itself adds `Material WoodLadder` relative to vanilla `dark.gam`).
- **Controller analog movement & creep**: Because `PlayFootstep` scales volume continuously from horizontal speed without a separate creep toggle, tilting a controller stick gently achieves keyboard creep loudness (`<= 5.5` u/s standing, `<= 3.3` u/s crouching) and can move even slower and quieter. Under the default `g_newGamepad "1"` and `cl_joymovesensitivity "4"`, the left stick follows an `r^5` response curve so the first ~`87%` of stick travel stays at or below `5.5` u/s; see [Non-vanilla MCM settings & Thief 2 movement binds](Research-MCM-Non-Vanilla-Settings-and-Movement-Binds#controller-analog-movement--creep-g_newgamepad-cplayermovement).

---

## See also

- [AI senses, vision cones, and creature profiles](Research-AI-Senses-and-Creature-Profiles)
- [Detection mechanics and the Ghost achievement](Research-Detection-and-Ghost-Achievement)
- [Detection triggers, conversations, and creature audit](Research-Detection-Triggers-and-Creatures)
- [Non-vanilla MCM settings & Thief 2 movement binds](Research-MCM-Non-Vanilla-Settings-and-Movement-Binds)
