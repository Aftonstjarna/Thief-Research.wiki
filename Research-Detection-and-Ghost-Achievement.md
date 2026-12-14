> [Home](Home) · [Gameplay, AI, and Stealth](Research#gameplay-ai-and-stealth) · Detection & Ghost Achievement

# Detection mechanics and the Ghost achievement

Both the end-level **Detected?** stat and the Steam **Ghost** achievement
(`TTDPR_GHOST`) read the same mission quest variable: **`DrAchDetected`**
(`0` = undetected, `1` = detected).

| At a Glance | Details |
|---|---|
| **Category** | [Gameplay, AI, and Stealth](Research#gameplay-ai-and-stealth) |
| **Verified Against** | `gen-windows-x86_64.dll`, `miss14-windows-x86_64.dll`, `thiefee.kpf`, `base.kpf` (`achievements.json`, `post_stats.rml`), `t1fixed.kpf` |
| **Key Symbols** | `DrAchDetected`, `AchPlayerDetected::OnAlertness`, `TTDPR_GHOST`, `AIAwareness`, `ConsRitual`, `MaxAlertness`, `TTDPR_THE_REAL_TRICKSTER` |

**Contents:** [Source of truth: `DrAchDetected`](#source-of-truth-drachdetected) · [Script attachment (`thiefee.kpf`)](#script-attachment-thiefeekpf) · [`cScr_AchPlayerDetected::OnAlertness` (`gen-windows-x86_64.dll`)](#cscr_achplayerdetectedonalertness-gen-windows-x86_64dll) · [End-level stats screen & best stats](#end-level-stats-screen--best-stats) · [Steam `Ghost` achievement (`TTDPR_GHOST`)](#steam-ghost-achievement-ttdpr_ghost) · [Related achievements](#related-achievements) · [Testing note (`win_mission`)](#testing-note-win_mission) · [See also](#see-also)

---

## Source of truth: `DrAchDetected`

`DrAchDetected` is stored as a **mission quest variable** (`kQuestDataMission`).
Because mission quest variables are serialized inside savegames and reset on
mission start/restart:

- Reloading a save made *before* detection restores `DrAchDetected = 0`.
- Loading a save made *after* detection preserves `DrAchDetected = 1`.

---

## Script attachment (`thiefee.kpf`)

In `thiefee.kpf` (`dbmods/ND-achievement.dml`), the remaster defines
`AchPlayerDetectedScript` (`Script 0 = "AchPlayerDetected"`, `Don't Inherit = FALSE`)
and applies it to the root **`Creature`** archetype:

```text
CreateArch "MetaProperty" "AchPlayerDetectedScript"
{
   +ObjProp "Scripts"
   {
      "Script 0" "AchPlayerDetected"
      "Don't Inherit" FALSE
   }
}

+MetaProp "Creature" "AchPlayerDetectedScript"
```

Every concrete object inheriting from `Creature` (humans, undead, beasts,
elementals, and `Robot` security cameras) inherits `AchPlayerDetected`. Non-`Creature`
objects (such as `TheEye` in `miss7`) do not.

---

## `cScr_AchPlayerDetected::OnAlertness` (`gen-windows-x86_64.dll`)

In `gen-windows-x86_64.dll`, `cScr_AchPlayerDetected` (`0x180035aa0`, bound via
the script message dispatch table at vtable offset `+0x198` for `"Alertness"`)
handles `sAIAlertnessMsg` transitions and sets `DrAchDetected = 1` when **all**
of the following checks pass:

1. **High Alert transition**: `msg->level >= 3` (`[rdx + 0x60] >= 3`, `kHighAlert`).
   - Alert Level `1` (Low) and Alert Level `2` (Moderate) do not trigger it.
2. **Existing `AIAwareness` link to `"Player"`**:
   `Link.AnyExist("AIAwareness", self, Object.Named("Player"))` is non-zero.
3. **Full awareness of Player**: Iterates `AIAwareness` links from `self` to
   `Player` and checks `LinkTools.LinkGetData(link, "Level") >= 3` (`(3) High`).
   - It **only** checks `Level >= 3`. It does **not** check `Flags` (`Seen`,
     `Heard`, `CanRaycast`, `HaveLOS`, `FirstHand`, etc.).
   - High awareness from sound, bumping into an AI, or alert broadcast counts
     the same as direct sight.
4. **No `NoStatDetect` exemption**:
   `Property.Get(self, "NoStatDetect") == 0` (`"Doesn't Count Detections"`).
5. **Writes quest variable**:
   `Quest.Set("DrAchDetected", 1, 0)` (`kQuestDataMission`).

> [!NOTE]
> **Engine quirk (`OnAlertness` only fires on transitions):** Because `AchPlayerDetected`
> runs inside `"Alertness"`, which only fires when an AI's alert level
> *transitions*, an AI already stuck at Alert Level `3` (e.g., from fighting a
> rival faction or reacting to a body) before its `AIAwareness(Player)` reaches
> `3` will not re-fire `OnAlertness` unless its alert level drops below `3` and
> returns to `3`.

### Detection vs. Alert Level 3 vs. Combat

These three AI states overlap in normal play, though each tracks a distinct condition in Dark Engine:

| State | Condition | Cases where it differs from the others |
|---|---|---|
| **Detection (`DrAchDetected`)** | `Alertness >= 3` **and** `AIAwareness(Player).Level >= 3` on a `Creature` without `NoStatDetect` | Requires awareness directly attached to `Player`; skips indirect Alert `3` searches (bodies, missing loot, rival faction fights) where `AIAwareness(Player) < 3`, and fires even for non-combatants (`AI_NonHst`) that never attack. |
| **Alert Level 3 (`AI.GetAlertLevel(ai) >= 3`)** | High-alert state on an AI | Fires on indirect triggers (`AIInvest` high-alert searches from explosions, loud noises, bodies, stolen loot, or alert broadcasts) and on fleeing/cowering non-combatants (`AI_NonHst`, servants, civilians) without entering combat. Also persists while searching after active combat drops. |
| **Combat (`AIAttack` / `AITarget` / `AI_Mode == 4`)** | Active offensive targeting (e.g., `AIAttack` or `AITarget` link to `Player`, or `AI_Mode == 4`) | Excludes fleeing non-combatants and indirect Alert `3` searches. Direct provocation (slashing or bumping an enemy in the dark) or scripted encounters can also attach an `AIAttack` / `AITarget` link before `AI.GetAlertLevel` finishes ramping to `3`. |

---

## End-level stats screen & best stats

- **`base.kpf` (`menu/post_stats.rml`)**: Pushes `"DrAchDetected"` (`stats[19]`)
  and renders `$stats:detected` (`"Detected?"`) as **`No`** when `0` and **`Yes`**
  when non-zero.
- **`Thief1Remastered.exe` (`0x14043abfa` / `0x14043acc3`)**: When saving
  mission best stats on completion, `DrAchDetected` keeps `min(best, current)`,
  so an undetected run (`0`) overwrites a previous `1`.

---

## Steam `Ghost` achievement (`TTDPR_GHOST`)

Checked on mission completion in `Thief1Remastered.exe` (`0x140430bd0`, called
from `0x140437d1f`). All of the following gates must pass:

| Gate | Requirement | Notes |
|---|---|---|
| Mission skip | `MISSION_SKIP == 0` | Using `win_mission` sets `MISSION_SKIP = 1` and blocks Steam achievements |
| Campaign | `0x140386320` returns `1` | Base *The Dark Project* only (excludes Fan Missions, *The Tarnished Mirror* `thief-ttm`, and Mission 18 *Blooper Reel*) |
| Mission ID | `mission != 1` | Excludes Mission 1 (*A Keeper's Training*) |
| Detection | `DrAchDetected == 0` | Must be `0` at mission completion |
| Cheats | Not enabled | Checked inside `cAchievementSrv::UnlockAchievement` (`0x1403860f0`) |

### Explicitly NOT checked by `Ghost`

`TTDPR_GHOST` does **not** check difficulty (`Normal`, `Hard`, `Expert` all
qualify), knockouts (`DrSKnockout`), kills (`DrSKills`), bodies discovered
(`DrSBodyFound`), damage dealt/taken, or loot.

---

## Related achievements

- **`TTDPR_GUESS_IT_WAS_NOTHING`** (*Guess it was nothing*): Checks
  `DrSKnockout == 0 && DrSKills == 0` (and `mission != 1`, main campaign, no
  skip/cheats); does not check `DrAchDetected`.
- **`TTDPR_FURTA_SACRA`** (*Furta Sacra* — *Undercover*, `miss10`): Uses a
  separate script `AchStealHammerDetected` attached to object `643`
  (`thiefee.kpf :: dbmods/miss10.mis/miss10_ach.dml`). It uses the same
  `Alertness >= 3` + `AIAwareness(Player).Level >= 3` check (without
  `NoStatDetect`) and writes to `DrAchStealHammerDetected`.

### The Real Trickster (`TTDPR_THE_REAL_TRICKSTER` — *The Maw of Chaos*, `miss14`)

`TTDPR_THE_REAL_TRICKSTER` (ordinal `14`, `dark_hidden: true` in
`base.kpf :: achievements.json`, description: *"Swapped the real Eye for the
fake Eye without making Constantine suspicious"*) is handled directly inside
the `ConsRitual` script on `MrCon` (Constantine, `oid 1124`) in
`miss14-windows-x86_64.dll`.

| Stage / Handler | Offset | Behavior |
|---|---|---|
| `OnSim` | `0x18003f1b0` | Initializes script variable `MaxAlertness = 0` on `MrCon` at mission start (`fStarting != 0`). |
| `OnAlertness` | `0x1800403c0` | Fires whenever Constantine's own alert level changes (`sAIAlertnessMsg`), with no stage or eye filter; if `msg->level > MaxAlertness`, updates `MaxAlertness` permanently (never decreases). |
| Final ritual trigger | `0x18003da00` | Runs when Constantine finishes the final ritual (`State == 4`), right before sending `"TurnOn"` to `CurEye`. Unlocks `TTDPR_THE_REAL_TRICKSTER` (`0x18003dc53`) if all three checks pass: achievements enabled (cheats off, `AchievementSrv` vtable `+0x38` returns `1`), `CurEye == "FakeEye"` (8-byte match against `"FakeEye\0"`), and `MaxAlertness <= 0` (`0x18003dc28`). |

Key differences and caveats compared to `TTDPR_GHOST`:

- **Strict zero-alert threshold**: Unlike `TTDPR_GHOST` (which requires Alert Level `3` plus `AIAwareness(Player).Level >= 3`), `TTDPR_THE_REAL_TRICKSTER` fails if Constantine reaches even **Alert Level `1` (Low)** at any point before activating the Fake Eye. Because `MaxAlertness` is a script variable stored on `MrCon`, reloading a save made before he was alerted restores `MaxAlertness = 0`.
- **Only Constantine is tracked**: Alerting other creatures in *The Maw of Chaos* only breaks the achievement if it causes Constantine himself to reach Alert Level `1` or higher.
- **Unlock timing**: The check executes when Constantine reaches `State == 4` and triggers the Fake Eye, so you must keep him at Alert Level `0` both during the swap and while waiting for the ritual to finish.

### Other achievement & playthrough quest variables

The following counters and rules were observed in Kinboat's Achievement UI Tracker (`achievement_ui_tracker.nut`) and cross-checked end-of-mission screens:

- **Mission vs. campaign split (`DrS*` + `DrSCm*`)**: The engine merges a mission's `DrS*` stats into campaign totals (`DrSCm*`) only on mission completion, so live playthrough progress is `DrSCm* + DrS*`:
  - `DrSCmKnockout + DrSKnockout` (*Pleasant Dreams*, goal `50`)
  - `DrSCmLockPickDoors + DrSLockPickDoors` (*Breaking and Entering*, goal `25`)
  - `DrSCmAerials + DrSAerials` (*Aerial Assault*, goal `10`)
  - `DrSCmDmgDeal + DrSDmgDealt` (*Pacifist*, `< 20`)
  - `DrSCmLootTotal - DrSCmLoot` (*Master Thief*, missed loot across completed missions `<= 0`)
  - `DrSCmMissions`: completed mission count, compared against the current mission's campaign index (`0`–`15`) to distinguish full runs from mission-select starts.
- **Direct achievement counters**: `DrAchAsperseZombies` (`10`), `DrAchBreakDoors` (`3`), `DrAchFindAllLoot` (`3`), `DrAchDouseTorches` (`100`), and `DrAchMinDifficulty` (unset until first recorded on a new campaign; mission-select runs initialize it to `0`).
- **Difficulty & loot caveats**:
  - Difficulty is stored in `difficulty` (lowercase) with fallback to `Difficulty`.
  - `TOTAL_LOOT` updates only on mission completion; live carried loot must sum `Loot` (`Gold`, `Gems`, `Art`) across `Link.GetAll("Contains", player)`.
  - *Break from Cragscleft Prison* (`miss3`) total loot differs between Normal (`1938`) and Expert (`1688`), and *The Lost City* (`miss9`) total (`3205` vs. `2845`) includes `360` in masks that only have loot value if the papyrus was purchased from Gervasius.

---

## Testing note (`win_mission`)

The `win_mission` command (default binding `end+alt+ctrl+shift` in `user.bnd`)
jumps immediately to the debrief / stats screen so you can verify `Detected?:
No / Yes` (`DrAchDetected`), though it sets `MISSION_SKIP = 1`, which disables
Steam achievement unlocks (including `TTDPR_GHOST`) for that skip. See
[Mods, KEX packaging, and config paths](Mods#skipping-to-the-end-level-screen-without-an-end-key)
for rebinding this shortcut on keyboards without an `End` key.

---

## See also

- [AI senses, vision cones, and creature profiles](Research-AI-Senses-and-Creature-Profiles)
- [Combat backstabs, arrow sticking, and mission stats](Research-Combat-Backstabs-Arrow-Sticking-and-Stats)
- [Detection triggers, conversations, and creature audit](Research-Detection-Triggers-and-Creatures)
- [Mods, KEX packaging, and config paths](Mods)
