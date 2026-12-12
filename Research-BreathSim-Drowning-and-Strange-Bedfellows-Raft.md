> [Home](Home) · [Gameplay, AI, and Stealth](Research#gameplay-ai-and-stealth) · BreathSim, Drowning, Body Carry & Strange Bedfellows Raft

# BreathSim, drowning, body carry, and the Strange Bedfellows raft

Reference for the Dark Engine drowning pipeline (`BreathSimUpdateFrame`), `BreathConfig` and `AirSupply` creature profiles, carrying bodies in water (`cBodyCarryHandler`), and the *Strange Bedfellows* (`miss13.mis`) High Priest & raft mechanics across OG 1998 *Thief: The Dark Project*, vanilla *Thief Gold* (`thief.kpf`), and *Thief: The Dark Project Remastered* (`mods/t1fixed.kpf`).

| At a Glance | Details |
|---|---|
| **Category** | [Gameplay, AI, and Stealth](Research#gameplay-ai-and-stealth) |
| **Verified Against** | `Thief1Remastered.exe`, `miss13-windows-x86_64.dll`, `thief.kpf` (`dark.gam`, `miss13.mis`), `mods/t1fixed.kpf` (`t1fdark.gam`, `miss13.mis`, `sq_scripts/LiftBodies.nut`, `sq_scripts/M13.nut`), `fms/tdp_1998.kpf` (`miss13.mis`) |
| **Key Properties & Scripts** | `P$AirSupply`, `P$BreathCon` (`BreathConfig`), `P$DiffDestr`, `P$HitPoints`, `cScr_Curate`, `cScr_Corpsed`, `HardLiftedBody`, `FaceWaypoint2` |
| **Key Addresses & Symbols** | `0x140449cb0`–`0x14044a37a` (`BreathSimUpdateFrame`), `0x14f7208f8` (`g_pAirSupplyProp`), `0x14f7208f0` (`g_pBreathProp`), `0x140453e40` / `0x140453fa0` (`cBodyCarryHandler`), `cScr_Curate` (`0x1800709e8`) |

**Contents:** [Drowning pipeline (`BreathSimUpdateFrame` in `Thief1Remastered.exe`)](#drowning-pipeline-breathsimupdateframe-in-thief1remasteredexe) · [Complete `BreathConfig` & `AirSupply` table (`dark.gam` & `t1fdark.gam`)](#complete-breathconfig--airsupply-table-darkgam--t1fdarkgam) · [Carrying bodies in water (`cBodyCarryHandler` & `ContainSys`)](#carrying-bodies-in-water-cbodycarryhandler--containsys) · [Strange Bedfellows (`miss13.mis`): High Priest & raft audit](#strange-bedfellows-miss13mis-high-priest--raft-audit) · [See also](#see-also)

---

## Drowning pipeline (`BreathSimUpdateFrame` in `Thief1Remastered.exe`)

Every frame, `BreathSimUpdateFrame` (`0x140449cb0`–`0x14044a37a`) updates air supply and drowning damage for breathing objects in three stages:

1. **Property & position filter (`0x140449d90`–`0x140449e08`)**:
   Iterates over concrete objects (`id > 0`) carrying `P$AirSupply` (`g_pAirSupplyProp` at `0x14f7208f8`) that also possess `P$BreathCon` (`g_pBreathProp` at `0x14f7208f0`). Any object whose `drown_freq == 0` (`0x140449dbb`, such as `M-PosedCorpse` in `t1fdark.gam`) or whose world position `ObjPosGet(obj)` is `NULL` (`0x140449e05`) is skipped.
2. **Sample point (`0x140449e15`–`0x14044a1a4`)**:
   - **Player (`Player == obj`, `0x140449e1e`–`0x140449fc8`)**: samples Garrett's camera/head position.
   - **AI / Creatures (`0x140449fd1`–`0x14044a1a4`)**: looks up `CreatureGet(obj)` (`0x1419d4350`) and computes the world position of the creature's head joint (`0x14044a043`–`0x14044a104`, averaging both head joints if two are present).
3. **Portal medium check & air update (`0x14044a1bf`–`0x14044a2cf`)**:
   Resolves the portal cell containing the head point (`PortalCellFromPoint`, `0x140534f20` / `0x1405350a0`) and reads `cell->medium` (`[rax+0x5]`):
   - **`MEDIA_WATER` (`0x2`, `0x14044a22e`–`0x14044a29a`)**: subtracts `dt` from `AirSupply`. While `AirSupply < 0`, calls `IDamageModel::DamageObject` (`[0x14f7208e0]+0x20`) with `drown_damage` and damage archetype `"WaterStim"` (`0x140cbe058`), then adds `drown_freq` back to `AirSupply`.
   - **`MEDIA_AIR` (`0x1`, `0x14044a29c`–`0x14044a2cf`)**: recovers `int(dt * recover_rate)` clamped to `max_air`.

---

## Complete `BreathConfig` & `AirSupply` table (`dark.gam` & `t1fdark.gam`)

All archetypes carrying `P$BreathCon` and `P$AirSupply` in `dark.gam` and `t1fdark.gam`, sorted alphabetically:

| Archetype | `Max Air (ms)` (`AirSupply`) | `Drown Freq (ms)` | `Drown Damage` | `Recover Rate` | Notes |
|---|---:|---:|---:|---:|---|
| **`ApeBeast`** (`-1328`) | `5000` | `500` | `5` | `5.0×` | Dies in ~`5.0 s`–`5.5 s` depending on HP. |
| **`BugBeast`** (`-1329`) | `5000` | `500` | `5` | `5.0×` | Standard non-human creature drowning rate. |
| **`Burrick`** (`-1359`) | `5000` | `500` | `5` | `5.0×` | Standard non-human creature drowning rate. |
| **`Human`** (`-14`) | `5000` | `500` | `1` | `5.0×` | `20` HP Hammerites take `5 + 20 * 0.5 = 15.0 s`; `HostagePriest` (`5` HP) takes `5 + 5 * 0.5 = 7.5 s`. |
| **`M-GarrettDiffExpert`** (`-3996`) | `30000` | `3000` | `3` | `5.0×` | `30 s` player air on Expert. |
| **`M-GarrettDiffHard`** (`-3995`) | `32500` | `3250` | `3` | `5.0×` | `32.5 s` player air on Hard. |
| **`M-GarrettDiffNormal`** (`-3994`) | `35000` | `3500` | `3` | `5.0×` | `35 s` player air on Normal. |
| **`M-PosedCorpse`** (`-1832`) | `0` | `0` | `0` | `0.0×` | Added in `t1fdark.gam`; `drown_freq == 0` skips `BreathSim`. |
| **`Spider`** (`-2103`) | `5000` | `500` | `5` | `5.0×` | Standard non-human creature drowning rate. |
| **`SpiderBeast`** (`-3037`) | `5000` | `500` | `5` | `5.0×` | Standard non-human creature drowning rate. |
| **`ZombieTypes`** (`-1321`) | `4000` | `500` | `500` | `5.0×` | `500` damage ticks after `4.0 s`. |

---

## Carrying bodies in water (`cBodyCarryHandler` & `ContainSys`)

- **No forced water drop (`cBodyCarryHandler` `0x140453de0`, `0x140453e40`, `0x140453fa0`)**: Entering `kPM_Swim` (`PlayerMode == 2`) while carrying a body (`0x140f2bff0 == 4`) does not drop the body automatically; `0x140453fa4` skips weapon/carry drop state changes when `PlayerMode == 2`.
- **Head joint must physically be in water**: `BreathSimUpdateFrame` never substitutes Garrett's position for a carried AI; it queries `ObjPosGet` and `CreatureGet` head joints on the creature object itself. Walking or swimming with `HostagePriest` on Garrett's shoulder does not drown him as long as he was picked up dry and is not dropped underwater.

---

## Strange Bedfellows (`miss13.mis`): High Priest & raft audit

### High Priest (`HostagePriest`, obj `656`) profile

- **Archetype & stats**: Inherits `Ham Priest` (`-2606`), `P$GameName = Name_HighPriest`, `P$AI = "null"`, `P$AirSupply = 5000`, and **`P$HitPoints = 5`** (compared to `20` HP on regular Hammerites).
- **No instant-death water trigger**: Neither `HostagePriest` nor `Human` has a `WaterStim` receptron in `dark.gam` or `miss13.mis`. Once submerged, he loses `5000 ms` of air over `5.0 s` and then takes `1` damage every `0.5 s` until reaching `0` HP (**`7.5 s` total**).
- **`cScr_Curate` (`miss13-windows-x86_64.dll`, vtable `0x1800709e8`)**: Only registers `Room` transit (`Route` -> `GateCheck` `942`) and `cScr_JAccuse` messages (`Damage`, `Slain`, etc.). `OnSlain` (`0x18003fd20`–`0x18004012a`) sets `GOAL_STATE_0 = 3` and `GOAL_STATE_4 = 3` (failing the mission). There is no water or drowning logic in `cScr_Curate`.
- **`cScr_Corpsed::OnContained` (`0x1800241a8`–`0x18002437c`)**: In `mods/t1fixed.kpf`, `HostagePriest` gains `['Curate', 'JAccuse', 'Corpsed', 'HardLiftedBody']` (`dont_inherit = 1`). When dropped, `cScr_Corpsed` enables `PhysType["Remove On Sleep"] = 1` if `M-KnockedOut` is absent.

### Version comparison (`fms/tdp_1998.kpf` vs. `thief.kpf` vs. `mods/t1fixed.kpf`)

| Element (`miss13.mis`) | OG 1998 TDP (`tdp_1998.kpf`) | Vanilla *Thief Gold* (`thief.kpf`) | Remaster T1Fixed (`t1fixed.kpf`) |
|---|---|---|---|
| **`Raft` (`obj 655`)** | `DiffDestr = 0x4` (no Expert), `FaceWaypoint` | `DiffDestr = 0x4` (no Expert), `FaceWaypoint` | `DiffDestr = 0x4` (no Expert), `FaceWaypoint2` (`M13.nut`) |
| **`RaftLever` (`obj 1310`)** | Active on all difficulties (missing `DiffDestr`), no `FrobOnce` | `DiffDestr = 0x4` added (no Expert) | `DiffDestr = 0x4` + `FrobOnce` (`M13.nut`) |
| **`HostagePriest` (`obj 656`)** | `Scripts = ['Curate']` (slides off raft into river) | `Scripts = ['Curate']` (slides off raft into river) | `Scripts = ['Curate', 'JAccuse', 'Corpsed', 'HardLiftedBody']` (`LiftBodies.nut` attaches via `DetailAttachement`) |
| **Downstream waypoint `Z`s** | Dips underwater (`830`: `-90.39`, `840`: `-102.80`, `841`: `-121.19`, `845`: `-120.06`) | Same submerged waypoints as OG TDP | Raised (`830`–`838`: `-90.00`, `839`: `-89.00`, `840`: `-101.25`, `841`: `-119.00`, `845`: `-119.75`) |

### Claims vs. binary facts

| Claim (*The Keepers' Chapel FAQ* / Discord) | Verified Behavior |
|---|---|
| **"The priest dies if you touch the water while carrying him"** | **False.** Neither *Thief Gold* nor the Remaster kills `HostagePriest` when Garrett steps into or swims through water while carrying him. |
| **"In *Thief Gold* the raft launch is disabled"** | **False on Normal and Hard.** `Raft` (`655`) has `DiffDestr = 0x4` (removed on **Expert**) in all three versions; *Thief Gold* only added matching `DiffDestr = 0x4` to `RaftLever` (`1310`). On Normal and Hard, `RaftLever -> TerrPt (832)` launches the raft in every version. |
| **"In OG TDP, a bug causes him to drown on any water contact"** | **Exaggerated.** He has standard `BreathSim` drowning (`7.5 s` from `5000 ms` air + `5` HP). Vanilla OG TDP and vanilla `thief.kpf` both lack `HardLiftedBody` and submerge downstream waypoints, causing him to slip off the raft and drown quickly in the river — which Remaster `t1fixed.kpf` fixes with `HardLiftedBody`, `FaceWaypoint2`, and raised waypoints. |

---

## See also

- [AI senses, vision cones, and creature profiles](Research-AI-Senses-and-Creature-Profiles)
- [Detection triggers, conversations, and creature audit](Research-Detection-Triggers-and-Creatures)
- [Physics bash damage, thrown hammers, and the Holy Symbol](Research-Physics-Bash-Damage-Hammers-and-Holy-Symbol)
- [Squirrel cheats, physics control, and AI suppression](Research-Squirrel-Cheats-Physics-and-AI-Control)
