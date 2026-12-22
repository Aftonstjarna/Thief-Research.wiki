> [Home](Home) · [Gameplay, AI, and Stealth](Research#gameplay-ai-and-stealth) · Squirrel Cheats, Physics & AI Control

# Squirrel cheats, physics control, and AI suppression

Verified engine cheat-gate checks, KEX Squirrel API quirks (`thiefee.kpf`),
and achievement-safe sandbox patterns used in **Director Tools**
(`mods/ae_dt.kpf`).

| At a Glance | Details |
|---|---|
| **Category** | [Gameplay, AI, and Stealth](Research#gameplay-ai-and-stealth) |
| **Verified Against** | `Thief1Remastered.exe`, `mods/thiefee.kpf`, `mods/ae_dt.kpf` |
| **Key Targets** | `[0x140f6da00]`, `0x14f71eb00`, `noclip`, `unfly`, `aiawareofplayer`, `IDarkOverlayHandler.HandleKey` |

---

## Engine cheat command gates (`Thief1Remastered.exe`)

`Thief1Remastered.exe` separates command context checks from the cheat/achievement lock:

- **`[0x140f6da00]` (command context bitmask)**: Checks whether a game context is active (`& 1` requires in-game mode `HK_GAME_MODE`; non-zero requires any active context).
- **`0x14f71eb00` (`g_bCheatsEnabled` cheat gate)**: Flipped by the KEX console command `enable_cheats <true|false|int>` (`0x1403383e0`) or loaded from the `enable_cheats` config key (`0x14045daf1`). Enabling cheats sets bit `0` of `[0x141578748] + 0x8` and prints `"Cheats have been enabled. All achievements will be disabled."`

| Command / Function | Address / Gate | Behavior & Notes |
|---|---|---|
| `noclip` | `0x140336440` → `0x140492e10`; checks `[0x140f6da00] & 1` and `0x14f71eb00` | Blocked unless cheats are enabled (which disables achievements); setting `enable_cheats 1` in `cam_user.cfg` alone did not unlock it in-game. |
| `unfly <integer>` | KEX table only (`0x1414ae2d8` → `0x1403363e0` → `0x140492da0`); checks `[0x140f6da00] & 1` only | **No cheat gate and leaves achievements enabled.** Inverted argument: `unfly 1` (any non-zero int) calls `0x140518120(player, 0.0f)` (`PhysSetGravity`) and writes `320.0f` (`0x43a00000`) air damping to `playerPhysModel + 0xa0`; `unfly 0` restores gravity to `1.0f` and resets `+0xa0` to `0.0f`. Absent from the legacy Dark Engine table, so Squirrel `Debug.Command` cannot resolve it directly. |
| `aiawareofplayer` / `ai_aware_of_player` | Dark table (`0x140f3e060` / `0x140f3e088` → `0x1403d3050`) and KEX table (`0x1414ad878` / `0x1414ad898` → `0x1403332a0`); checks `0x14f71eb00` | Exact aliases gated by `0x14f71eb00` (blocked unless cheats are enabled; `cam_user.cfg` alone did not unlock it in-game). Accepts `0`, `1`, or no argument (toggles) and writes global `0x140f39e10` (default `1`, prints `"Set AI Aware to %d"`). When `0`, AI awareness/vision checks (`0x1403bfa91`, `0x1403c05ab`, `0x1403c0682`, `0x1404156ca`) skip the `Player` object (`0x14f71eb78`), making NPCs ignore you. Sibling `aiforgetplayer` (`0x1403d30b0`, flag `0x14f720594`) sits right next to it in both tables behind the same `0x14f71eb00` gate. |
| `ai_sleep_all` / `ai_wake_all` | Exposed via `Debug.Command` | Works directly mid-mission without setting internal cheat flags. |
| `Physics.SetGravity` / `Physics.GetGravity` | Squirrel `Physics` service | Works directly mid-mission on the `Player` object. |
| `DrkInv.AddSpeedControl` / `RemoveSpeedControl` | Squirrel `DrkInv` service | Works directly mid-mission for movement multipliers. |

Compared to `noclip`, `unfly` leaves world/terrain collisions active and adds no `NoclipTimeScale` speed scaling, while the legacy `fly` bind (`0x140f6e450` → `0x14002d730`) is a stub (`xor eax, eax; ret`), so `unfly 1` provides damped zero-gravity hover (without full noclip). Setting `CollisionType = 0` on `Player` also fails as a noclip replacement: it only affects object-to-object collisions and does not disable world/terrain brush collisions. Likewise, setting `AI_Team = 0` (Neutral) on `Player` leaves AIs hostile/alerting normally.

---

## Squirrel API quirks (`thiefee.kpf`)

Verified against `mods/thiefee.kpf` (`sq_scripts/defines/defines_props.nut`,
`sq_scripts/libs/player.nut`, `sq_scripts/libs/ND/camera.nut`,
`sq_scripts/libs/ND/math.nut`, and `sq_scripts/debug/handler.nut`):

- **`Property.Set` takes 4 arguments**: single-field properties still require
  `""` as the field name (`Property.Set(player, "SlayResult", "", 3)`). Calling
  `Property.Set` with 3 arguments raises an exception (often hidden when wrapped
  in an empty `catch` block).
- **No `Physics.GetVelocity` / `Physics.SetVelocity`**: those methods are not
  exposed on Squirrel's `Physics` table (`thiefee.kpf` only uses
  `Physics.LaunchProjectile`, `Physics.SubscribeMsg`, and `Physics.ValidPos`).
  Read and write velocity through object properties instead:
  - `Property.Get(obj, "PhysState", "Velocity")` / `Property.Set(obj, "PhysState", "Velocity", vec)`
  - `Property.Get(obj, "PhysControl", "Velocity")`
- **No global `LinkSource()` / `LinkDest()`**: wrap link handles in `sLink(l)`
  to access `link.source`, `link.dest`, and `link.flavor`.
- **`Engine.SimTime()` units**: returns integer milliseconds (so frame deltas
  divide by `1000.0`). `GetTime()` is a `SqRootScript` method and is not
  available inside `IDarkOverlayHandler.DrawHUD()`.
- **`IDarkOverlayHandler.HandleKey(ch, keycode)`**:
  - Receives ASCII character codes in `ch` and flags + scancode/keycode in
    `keycode` (`(keycode & KB_FLAG_DOWN) != 0`, `keycode & ~KB_FLAG_DOWN`).
  - Mixing numeric scan codes with printable keys collides (for example ASCII
    Space `32` collides with AT scan code `32` for `D`). Match Space (`' '` /
    `32`) and letters on `ch`, and restrict numeric codes to non-printable
    modifiers such as Ctrl (`29`, `157`) and Shift (`42`, `54`).
  - Does not receive raw gamepad buttons (and Dark Engine ignores Jump while the
    player is airborne).
- **Detecting AIs in Thief 1 (`dark.gam`)**: `Object.Named("AI")` returns `0`.
  Scan entity IDs (`1..4096`) and check:
  `Property.Possessed(id, "AI") || Property.Possessed(id, "AI_Team") || Object.InheritsFrom(id, Object.Named("Creature"))`.

---

## Achievement-safe Squirrel patterns (`ae_dt.kpf`)

- **Godmode without HUD overflow**:
  - Set `SlayResult = 3` (`No Effect`), keep `HitPoints` topped up to the
    player's normal `MAX_HP`, and clamp downward velocity
    (`PhysState.Velocity.z < -22.0` → `-22.0`) when not noclipping so tall drops
    do not trigger lethal fall damage.
  - Leave `MAX_HP` at its original value (`16`–`24`); raising `MAX_HP` to `10000`
    causes Thief's HUD to render hundreds of health shields across the bottom
    bar and pushes the light gem off-screen.
- **AI Disable via metaprop (`M-DtAiDisabled`)**:
  - Define a gamesys metaprop (`M-DtAiDisabled` in `gamesys.dml`) carrying
    `AI_Vision = Null`, `AI_Hearing = Null`, and `AI_AlertCap = (0) None`, attach
    it to each AI when AI Disable is active, call `AI.ClearAlertness(id)`, run
    `Debug.Command("ai_forget_player", "")`, and destroy `AIAwareness` /
    `AIAttack` / `AITarget` links targeting `Player` via `sLink(l)` +
    `Link.Destroy(l)`.
  - Applying a removable metaprop avoids writing zeroed senses directly onto
    per-AI object properties, which can otherwise remain baked into savegames
    if the player saves while AI Disable is enabled.
- **Save-safe tool suspension (`OnDatabaseSave` / `OnDatabasePostSave` / `OnDatabasePostLoad`)**:
  - Hook `OnDatabaseSave()` on `Player` (`SqRootScript`) to set a suspension
    flag and strip active tool state (godmode, `M-DtAiDisabled`, AI sleep,
    noclip, zero-gravity, and speed control) immediately before serialization.
  - Re-poll and re-apply active toggles in `OnDatabasePostSave()` and
    `OnDatabasePostLoad()`, and guard `DrawHUD()` / timer polls while suspended
    so saved games remain clean even if Director Tools is uninstalled later.
- **Free-flight Noclip**:
  - Combine `Physics.SetGravity(player, 0.0)`, `PhysState.Velocity = vector(0, 0, 0)`,
    and per-frame `Object.Teleport(player, pos, Object.Facing(player))` along
    the camera look vector derived from `Camera.GetFacing()` (`pitch = facing.y`,
    `yaw = facing.z`, `forward = vector(cos(pitch)*cos(yaw), cos(pitch)*sin(yaw), -sin(pitch))`).
  - Support both `HandleKey` WASD / `Space` / `C` / `Ctrl` / `Shift` input on
    keyboard and Left Stick movement on controller (via `PhysControl.Velocity` /
    `PhysState.Velocity` / position delta projection onto horizontal forward &
    right axes, flown along 3D `forward`).

---

## See also

- [AI senses, vision cones, and creature profiles](Research-AI-Senses-and-Creature-Profiles)
- [Config stores, persistence, RmlUi Lua bindings, and `.cfg` mechanics](Research-Cfg-Persistence-and-RmlUi-Config)
- [Mods, KEX packaging, and config paths](Mods)
- [Squirrel runtime, services, and overlay API](Research-Squirrel-Runtime-and-API)
