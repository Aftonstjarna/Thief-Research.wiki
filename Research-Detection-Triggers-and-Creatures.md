> [Home](Home) · [Gameplay, AI, and Stealth](Research#gameplay-ai-and-stealth) · Detection Triggers & Creatures

# Detection triggers, conversations, and creature audit

A complete audit of every event, NPC archetype, security camera, NPC-NPC
conversation (`Abort level >= 3`), and exemption across *The Dark Project*
(`t1fdark.gam` and `miss1.mis`–`miss17.mis` in `mods/t1fixed.kpf`).

| At a Glance | Details |
|---|---|
| **Category** | [Gameplay, AI, and Stealth](Research#gameplay-ai-and-stealth) |
| **Verified Against** | `Thief1Remastered.exe`, `mods/t1fixed.kpf` (`t1fdark.gam`, `miss1.mis`–`miss17.mis`), `gen-windows-x86_64.dll`, `miss05-windows-x86_64.dll` |
| **Key Triggers** | Sight, hearing, contact, damage/botched KO, `Abort >= 3` conversations, `Inform others` |
| **Companion Page** | [Detection mechanics and the Ghost achievement](Research-Detection-and-Ghost-Achievement) |

**Contents:** [Case study: Bafford's front door guards (`miss2.mis`)](#case-study-baffords-front-door-guards-miss2mis) · [Case study: Assassins (`miss5.mis`) `BaseGuard` Alert-3 lock](#case-study-assassins-miss5mis-baseguard-alert-3-lock) · [Actions & events that trigger `DrAchDetected = 1`](#actions--events-that-trigger-drachdetected--1) · [Complete `Creature` archetype tree (`t1fdark.gam`, 85 archetypes)](#complete-creature-archetype-tree-t1fdarkgam-85-archetypes) · [Surprising non-hostile & special `Creature`s per mission](#surprising-non-hostile--special-creatures-per-mission) · [Conversations that can trigger detection (`Abort level >= 3`)](#conversations-that-can-trigger-detection-abort-level--3) · [Who CANNOT trigger detection](#who-cannot-trigger-detection) · [Notes & bugs](#notes--bugs) · [See also](#see-also)

---

## Case study: Bafford's front door guards (`miss2.mis`)

In *Lord Bafford's Manor* (`miss2.mis`), `FrontGateGuard1` (`587`),
`FrontGateGuard2` (`570`), and `FrontGateGuard3` (`461`) all combine two setups:

1. **`M-Front Gate Guard` (`-1689`)**:
   - `AI_NonHst = 5` (`Until threatened`) — they do not attack unless provoked.
   - `AI_InvKnd = 1` (`Don't investigate`) — they do not leave their post to search.
   - `AI_InfOtr = false` (`Inform others` disabled).
2. **`ConvBears` conversation (`258`)**:
   - `Abort level = 3 (High)`, `Abort priority = 3 (Normal)`.
   - They keep talking through Low (`1`) and Moderate (`2`) alerts, and even at
     High alert `AI_NonHst` prevents them from attacking or barking combat lines.

Because `AI_NonHst`, `AI_InvKnd`, and active conversations do **not** disable an
AI's senses (`cAISenses`) or cap its alertness (`AI_AlertCap`), walking close
enough to trigger Garrett's front-gate line still lets their `AIAwareness(Player)`
and `AI_Alertness` climb to **Level 3**, firing `AchPlayerDetected` without any combat bark or chase.

---

## Case study: Assassins (`miss5.mis`) `BaseGuard` Alert-3 lock

In *Assassins* (`miss5.mis`), **15** guards and assassins (`RamirezGuard`, `RamirezBowMan`, `Thief`, including `Lead Assassin` `721`) carry `BaseGuard` (`-1810`), which sets `AI_AlertCap = (3, 0, 3)` (`Max = 3`, `Min = 0`, `Min relax after peak = 3`). `Ramirez` (`292`) likewise carries `BaseRamirez` with `AI_AlertCap = (3, 0, 3)`.

Once an indirect trigger (`RingTheAlarm`, a discovered body, or a distant sound while `AIAwareness(Player) < 3`) pushes a `BaseGuard` to Alert `3`, `Min relax after peak = 3` locks their `AI_Alertness` at `3` permanently. Because `AchPlayerDetected::OnAlertness` only runs on alert-level transitions, a locked `BaseGuard` can later spot and charge Garrett head-on without re-firing `OnAlertness` or setting `DrAchDetected = 1`.

Other `miss5.mis` alert and sense overrides:

- **20 `Searcher` guards and bowmen** (`877`–`887`, `891`–`899`) carry `AI_AlertCap = (3, 1, 1)`.
- **6 NPCs** (`1323` `Sword Guard`, plus servants `1325`, `1328`, `1502`, `1600`, `1692`) carry `M-AlertCapZero` (`(0, 0, 0)`).
- **`RestoreDetection` (`miss05-windows-x86_64.dll`)**: At `0x180044862` (triggered from `NearRamirezHouse` at `0x180041d8e`), the mission script resets `AI_Vision = 3` and `AI_Hearing = 3` when the assassins reach Ramirez's house.

---

## Actions & events that trigger `DrAchDetected = 1`

| # | Event / Action | Mechanism |
|---|---|---|
| 1 | **Direct sight (Vision)** | Entering a `Creature`'s vision cone (or a security camera's arc) with enough light/proximity for `AIAwareness(Player)` and `AI_Alertness` to reach `3`. |
| 2 | **Loud / close sound (Hearing)** | Running, jumping, landing, sword swings, noisy items, or footsteps next to an AI. `AchPlayerDetected` does **not** check `Flags` (`Seen`), so pure hearing reaching Level `3` counts even without line of sight. |
| 3 | **Physical contact (Bumping / Touch)** | Walking into or brushing against a `Creature` spikes `AIAwareness(Player)` and `AI_Alertness` straight to `3`, even in pitch darkness or from behind (see [Notes & bugs](#notes--bugs)). |
| 4 | **Non-lethal player damage or botched KO** | `cAISenses::OnDamage` (`0x1403bf920`–`0x1403bfb3e`) listens for `kDamageMsgDamage` (`kind == 2` at `0x1403bf96c`). When the culprit resolves to `Player` (`0x14019fba0`, `0x1403bfa6b`) and either `awareness(Player) >= 2` or `simTime - lastUnknownHit > 10,000 ms` (`0x2710` at `0x1403bfab2`), it injects `pulse = 3` (`High`, `0x1403bfae1`) directly onto `Player`, bypassing darkness and line of sight. A non-lethal arrow hit from pitch darkness (for example against a spider, even if Garrett runs away before impact) sets `DrAchDetected = 1`; only an instant stealth kill (`Slay`) or clean `Knockout` avoids `kDamageMsgDamage`. |
| 5 | **Flashbombs (approaching to KO)** | At `0x14043c0ee` → `0x14040fdf0`, flashbombs call `cAIStun::SetStun` with motion tag `"Blinded 0, Stalled 0"` (`[cAIStun + 0x2c] \|= 0x2`). Stun locks locomotion and combat into the flailing animation while `cAISenses::Update` (`0x1403c02c0`) and `cAISenses::OnTouch` (`0x1403bf850`) remain active with `AI_Vision` and `AI_Hearing` intact. Throwing a flashbomb from cover does not itself set `AIAwareness(Player) = 3`, though walking up to KO a blinded guard still triggers close-range sight, hearing, or contact detection. |
| 6 | **Conversations with `Abort level = 3` or `4`** | Senses still reach `AIAwareness = 3` and `Alertness = 3` while the AI keeps talking (or as the conversation breaks), often with no bark or combat reaction. |
| 7 | **Non-hostile (`AI_NonHst`) / `Don't investigate` NPCs** | Civilians, servants, opera actors/guests, unarmed thieves, prisoners, and Bafford's front gate guards still reach Alert `3` + Awareness `3` while fleeing, cowering, ringing alarms, or standing still. |
| 8 | **Alert broadcasts (`Inform others`)** | An alerted AI broadcasting Garrett's position (`Alert three broadcast`) can push nearby AIs to `Alertness = 3` + `AIAwareness(Player) = 3`. |
| 9 | **Removing alert caps mid-mission** | Blowing cover in *Undercover* (`miss10`, removing `M-AlertCapZero`) or waking a possum zombie (`M-ZombiePossum`) or sleeping servant immediately allows Alert `3`. |

### Events that do NOT count on their own

- **Alert Level 1 (Low) or 2 (Moderate)** — muttering, turning toward noise, or drawing a weapon to search (`AIInvest`).
- **Bodies, blood, open doors, doused torches, or missing loot** — awareness attaches to the evidence object, not `Player` (`AIAwareness(Player) < 3`), unless the AI also senses Garrett to Level `3`.
- **AI vs. AI faction infighting** — reaching Alert `3` against another faction does not count if `AIAwareness(Player) < 3`.

### Why "clean" blackjack knockouts trip `DrAchDetected`

A clean `Knockout` (`0x140416610`, incrementing `DrSKnockout` at `0x1404167e7`) dispatches event `kind = 8` (`0x140416687` → `[IAI + 0x120]` at `0x1404166ec`), which skips `cAISenses::OnDamage` (`kind == 2`). Detections that feel like they came from a clean knockout are triggered on the same beat by one of three adjacent checks:

1. **`cAISenses::OnTouch` (`0x1403bf850`, vtable `0x140c99d80`)**: Physical contact calls `UpdateAwareness` (`0x1403c11c0`) with `pulse = 3` (`High`). Stepping slightly too close while lining up the blackjack trips contact detection on the same frame the guard drops.
2. **Default Vision Cone #5 (`320°`, `Range = 6`, `Acuity = 70`, Flags `0x47`)**: Leaves only a `40°` rear dead zone (`±20°` behind the AI's facing line) inside `6` ft, and `t1fdark.gam` raises Cone #1 (`170°`, `Acuity = 1500`) from `5` ft to `7` ft. `Bowman` (`-547`) also carries `P$TimeWarp = 0.85` (`0x3f59999a`, faster animation and turn cadence) and an angled `WithBow 0` stance whose shoulders make off-center approaches easy.
3. **Non-instant damage before KO**: If the blackjack fails to apply `Knockout` immediately (alerted/turning enemy or glancing hit), `cAISenses::OnDamage` (`kind == 2`) immediately injects `pulse = 3`.

### Zombie knockdown & resurrection (`ZombieRegen` / `M-ZombiePossum`)

Verified against `t1fdark.gam` and `gen-windows-x86_64.dll`:

- `ZombieTypes`, `Undead`, and `Creature` all have `P$Scripts` `DontInherit = 0`, so every `Zombie` and `HammerZombie` inherits `AchPlayerDetected` normally.
- When knocked down non-lethally (`Slain` with `SlayResult = NoEffect`), `ZombieRegen` saves `AI_Mode` (`OldMode`) and patrol state (`DidPatrol`) and applies `M-ZombiePossum` (`AI_AlertCap = (0, 0, 0)`, `AI_NonHst = 6 Always`, and an `AIWatchObj` watchpoint triggering `Resurrect`).
- On `Resurrect`, `ZombieRegen` removes `M-ZombiePossum`, removes the self `AIWatchObj` link, and restores `AI_Mode`:
  - If `DrAchDetected` was still `0` (e.g., stealth knockdown), getting up and spotting or attacking Garrett transitions `Alertness` from `0` to `3` with `AIAwareness(Player) == 3`, setting `DrAchDetected = 1`.
  - If `DrAchDetected` was already `1` from the earlier encounter, it stays `1` (`DrAchDetected` is a one-way latch and does not re-trigger `0 -> 1` unless you reload an earlier undetected save).
- For why zombies (`ZombieTypes`) drop `AIAwareness(Player)` unpredictably during a chase (`AI_AwareCap = (0, 0, 0)`), `AI_Sloth`, and `M-Swaying Burrick` details, see [AI senses, vision cones, and creature profiles](Research-AI-Senses-and-Creature-Profiles).

---

## Complete `Creature` archetype tree (`t1fdark.gam`, 85 archetypes)

`AchPlayerDetected` is attached to `Creature`, covering all 85 archetypes in
`t1fdark.gam` (61 distinct base archetypes are placed across `miss1`–`miss17`):

- **`Animal`**: `Burrick` (`DeadBurrick1`, `DeadBurrick2`, `Defective Burrick`), `Crayman`, `Spider` (`HugeSpider`, `SewerSpider`), `Human`:
  - `Bystander`: `Actor`, `Hermit`, `Merchant`, `OperaGuest`, `Servant`, `UTheif` (`UnarmedMaleThief`, `UnarmedFemaleThief`)
  - `Guard`: `Bowman`, `Swordsman` (including `BaffGuard`, `BaffSergeant`, `Con Guard`, `MageGuard`, `OperaGuard`, `RamirezGuard`, `ThiefGuard`, and bowman variants)
  - `Hammerite`: `Ham Guard`, `Ham Novice`, `Ham Priest`, `Ham Worker`, `HammerCorpse`
  - `KeeperAgent`, `Mage` (`AirMage`, `EarthMage`, `FireMage`, `WaterMage`), `Thief`
- **`Beast`**: `ApeBeast` (`Apebeast2`), `BugBeast`, `CrayBeast`, `FrogBeast`, `SpiderBeast`, `Trickster` (`AI_B_m14`)
- **`Elemental`**: `AirElement`, `FireElement`
- **`Robot`**: `Cameras` (`SecCamera2`), `ClockworkEye`
- **`Undead`**: `Apparition`, `FireShadow`, `Haunt`, `Murus`, `ZombieTypes` (`HammerZombie`, `Zombie`)

> [!IMPORTANT]
> **Security cameras count (`SecCamera2`)**: `Robot` → `Cameras` → `SecCamera2`
> inherits from `Creature`. Both `SecCamera2` cameras in *Break from Cragscleft
> Prison* (`miss3`) have `Team = Bad 1` and `maxAlert = 3`, so being spotted to
> Alert `3` by a Cragscleft camera sets `DrAchDetected = 1`.

---

## Surprising non-hostile & special `Creature`s per mission

Every mission's concrete `Creature` instances with `Team = Bad 1` (`2`), `maxAlert = 3`,
and `AI_NonHst != 0` (so they can trigger `DrAchDetected = 1` without attacking):

| Mission | Creatures | `AI_NonHst` / Notes |
|---|---|---|
| `miss1` (*A Keeper's Training*) | `HearingDetector`, `SightDetector` | Stealth test NPCs (`miss1` is excluded from Steam `Ghost`) |
| `miss2` (*Lord Bafford's Manor*) | `FrontGateGuard1`, `FrontGateGuard2`, `FrontGateGuard3` (+1 other `M-Front Gate Guard`); awake `Servant` / `MaleServ1` / `FemServ2` | Guards `5` (`Until threatened`); servants `6` (`Always`) |
| `miss3` (*Break from Cragscleft Prison*) | `2x SecCamera2`; `CellStaGuard1/2/3` (`Ham Guard`), `JackTheBoxman` (`Servant`), `8x MaleServ1`; `2x MaleServ1`, `1x FemServ3`, `1x Ham Priest` | Cameras `0`; prisoners/servants `6`; final group `1` |
| `miss5` (*Assassins*) | `Ramirez`, `Farkus` (`Merchant`), `Joe` (`Servant`), awake `MaleServ1` / `FemServ2` | `6` (`Always`) |
| `miss13` (*Strange Bedfellows*) | `MaleServ1`, `FemServ2`, `FemServ3` | `6` (`Always`) |
| `miss15` (*Thieves' Guild*) | `4x UnarmedMaleThief`, `4x UnarmedFemaleThief`, `2x Merchant`, `5x MaleServ1`, `4x FemServ2`, `1x FemServ3` | All `6` (`Always`) |
| `miss16` (*The Mage Towers*) | `MaleServ1`, `FemServ1`, `FemServ2` | `6` (`Always`) |
| `miss17` (*Song of the Caverns*) | `3x MaleActor`, `6x FemActor`, `3x MaleOpGuest`, `4x FemOpGuest`, `1x Merchant`, `6x MaleServ1`, `1x FemServ2` | All `6` (`Always`) |

---

## Conversations that can trigger detection (`Abort level >= 3`)

Conversations across `miss1`–`miss17` where actors do **not** abort on Low (`1`)
or Moderate (`2`) alerts (`4` = **Never** abort):

| Mission | Conversation | Abort Level | Priority | Actors |
|---|---|---:|---:|---|
| `miss2` | `ConvBears` | `3` (High) | `3` | `FrontGateGuard1`, `FrontGateGuard2`, `FrontGateGuard3` |
| `miss10` | `GateCaller_` | `4` (Never) | `3` | `GateCaller_` (`Ham Guard`, only if cover blown / `M-AlertCapZero` removed) |
| `miss15` | `ConvBaff` | `4` (Never) | `3` | 2 `ThiefGuard`s |
| `miss15` | `ConvPartners` | `3` (High) | `3` | `ThiefGuard`, `UnarmedMaleThief` |
| `miss15` | `ConvDoor` | `3` (High) | `3` | `Sutter`, `Danno` (`ThiefGuard`), `UnarmedMaleThief` |
| `miss15` | `ConvDon&Reub` | `3` (High) | `3` | 2 `ThiefGuard`s |
| `miss15` | `ConvSutter` | `3` (High) | `3` | `ThiefGuard`, `UnarmedMaleThief` |
| `miss15` | `ConvDoors` | `3` (High) | `3` | `ThiefGuard`, `ThiefBowMan` |
| `miss15` | `ConvHitMe` | `3` (High) | `3` | `MaleServ1`, `UnarmedFemaleThief` |
| `miss16` | `great hall conv` | `4` (Never) | `3` | `Bertram`, `Rafael` (`MageBowMan`) |
| `miss16` | `Water Conv` | `4` (Never) | `3` | `Abe`, `Rob` (`MageGuard`) |
| `miss17` | `PracActorsConversation` | `3` (High) | `3` | `FemActor`, `MaleActor` |
| `miss17` | `GuardConversation` | `3` (High) | `3` | 2 `OperaGuard`s |
| `miss17` | `ActorsGripeConversation` | `3` (High) | `3` | `FemActor`, `MaleActor` |
| `miss17` | `CriticsConversation` | `3` (High) | `3` | `MaleOpGuest`, `FemOpGuest` |

---

## Who CANNOT trigger detection

- **Explicit `NoStatDetect = true` exemptions** (`mods/t1fixed.kpf`):
  - `miss1`: `Dummy`, `SparringPartner`
  - `miss11`: `Brother Murus`
  - `miss13`: `TakeOutGuy`
- **`P$Scripts` `DontInherit = 1` exemptions** (blocks inheriting `AchPlayerDetected` from `Creature`; only two concrete `Creature` objects across `miss1`–`miss17`):
  - `miss13` (*Strange Bedfellows*): `HostagePriest` (`656`)
  - `miss17` (*Song of the Caverns*): `Hermit` (`884`)
- **AIs with an alert cap (`AI_AlertCap.Max < 3`) while capped**:
  - `Cutty` (`miss3`, `maxAlert = 0`)
  - Sleeping/capped servants (`M-AlertCapZero`, `M-Sleeping Servant`, `maxAlert = 0` or `1`)
  - `Hermit` (`miss17`, `maxAlert = 0`)
  - Undercover Hammerites (`miss10`) while your Hammerite cover holds (`M-AlertCapZero`)
  - Possum zombies (`M-ZombiePossum`, `maxAlert = 0`) until awakened
- **Friendly (`Good` / Team `0`) & Neutral (`Neutral` / Team `1`) AIs** while non-hostile:
  - `miss3` neutral `Merchant` (`Team = 1`)
  - `miss13` allied Hammerites (`Ham Guard` / `Ham Priest`) and `BeastStooge` (`Team = 0`)
  - `miss17` `Hermit` (`Team = 0`)
- **Dead / KO'd / stasis AIs** (`DeadBurrick1`, `DeadBurrick2`, `HammerCorpse`, or any slain/knocked-out enemy) and **non-`Creature` AI objects** (`TheEye` in `miss7`).

---

## Notes & bugs

- **Physical contact inconsistency**: Brushing against a `Creature` occasionally fails to spike `AIAwareness(Player)` / `AI_Alertness` to `3` as expected; the exact engine condition behind the exception has not been isolated.

---

## See also

- [AI senses, vision cones, and creature profiles](Research-AI-Senses-and-Creature-Profiles)
- [BreathSim, drowning, body carry, and the Strange Bedfellows raft](Research-BreathSim-Drowning-and-Strange-Bedfellows-Raft)
- [Detection mechanics and the Ghost achievement](Research-Detection-and-Ghost-Achievement)
- [Footsteps, surface materials, and AI sound propagation](Research-Footsteps-Materials-and-Sound-Propagation)
- [Physics bash damage, thrown hammers, and the Holy Symbol](Research-Physics-Bash-Damage-Hammers-and-Holy-Symbol)
- [Squirrel cheats, physics control, and AI suppression](Research-Squirrel-Cheats-Physics-and-AI-Control)
