> [Home](Home) · [Research](Research)

# Squirrel cheats, physics control, AI suppression, and RmlUi UAF notes

Verified engine cheat-gate checks, KEX Squirrel API quirks (`thiefee.kpf`),
achievement-safe sandbox patterns used in **Director Tools** (`mods/ae_dt.kpf`),
and an RmlUi `Update()` use-after-free hazard discovered while integrating
RmlUi startup probes with simulation loading.

---

## 1. Engine cheat command gates (`Thief1Remastered.exe`)

| Command / Function | Address / Gate | Behavior under `cam_user.cfg` |
|---|---|---|
| `noclip` | `0x140336440` → `0x140492e10` (checks internal flag `0x140f6da00`) | Blocked even when `enable_cheats 1` is set in `cam_user.cfg`. |
| `ai_aware_of_player` | `0x1403d3050` (checks internal flag `0x14f71eb00`) | Blocked even when `enable_cheats 1` is set in `cam_user.cfg`. |
| `ai_sleep_all` / `ai_wake_all` | Exposed via `Debug.Command` | Works directly mid-mission without setting internal cheat flags. |
| `Physics.SetGravity` / `Physics.GetGravity` | Squirrel `Physics` service | Works directly mid-mission on the `Player` object. |
| `DrkInv.AddSpeedControl` / `RemoveSpeedControl` | Squirrel `DrkInv` service | Works directly mid-mission for movement multipliers. |

Setting `CollisionType = 0` on `Player` also fails as a noclip replacement: it
only affects object-to-object collisions and does not disable world/terrain brush
collisions. Likewise, setting `AI_Team = 0` (Neutral) on `Player` leaves AIs
hostile/alerting normally.

---

## 2. Squirrel API quirks (`thiefee.kpf`)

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

## 3. Achievement-safe Squirrel patterns (`ae_dt.kpf`)

- **Godmode without HUD overflow**:
  - Set `SlayResult = 3` (`No Effect`), keep `HitPoints` topped up to the
    player's normal `MAX_HP`, and clamp downward velocity
    (`PhysState.Velocity.z < -22.0` → `-22.0`) when not noclipping so tall drops
    do not trigger lethal fall damage.
  - Leave `MAX_HP` at its original value (`16`–`24`); raising `MAX_HP` to `10000`
    causes Thief's HUD to render hundreds of health shields across the bottom
    bar and pushes the light gem off-screen.
- **AI Disable**:
  - Save each AI's existing `AI_Vision`, `AI_Hearing`, and `AI_AlertCap`
    (`"Max level"`, `"Min level"`, `"Min relax after peak"`), set them all to `0`,
    call `AI.ClearAlertness(id)`, and destroy `AIAwareness` / `AIAttack` /
    `AITarget` links targeting `Player` via `sLink(l)` + `Link.Destroy(l)`.
  - Restore the saved per-AI properties when toggled off.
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

## 4. RmlUi `Update()` UAF hazard (`0x140ae927f`)

Calling `rmlui.contexts.main:Update()` from a Lua script running inside an
active RmlUi document can execute queued frame events from other active
documents in the same context. When `sim_map.rml` calls `gscript.pop_sim()`, the
engine frees the active menu document tree immediately; any subsequent write to
an element property (such as setting `inner_rml` at `0x140ae927f`) crashes
with a use-after-free unless the script checks `kex.get_document_stack_depth()`
and `kex.get_document_path()` after `Update()` and exits early if the document
changed or was popped.
