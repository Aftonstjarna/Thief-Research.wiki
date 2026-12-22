> [Home](Home) · [Engine, Camera, HUD, and Media](Research#engine-camera-hud-and-media) · Camera, Pitch & Head Offsets

# First-person camera, vertical pitch, and head-offset mechanics

Engine disassembly notes covering how *Thief: The Dark Project Remastered*
handles first-person vertical look (pitch), what camera and head-bob `.cfg`
variables exist in the binary, how `cPlayerMotion` drives `PLAYER_HEAD`
submodel offsets, and what Squirrel or native hooks are available for
modding a pitch-linked neck pivot.

| At a Glance | Details |
|---|---|
| **Category** | [Engine, Camera, HUD, and Media](Research#engine-camera-hud-and-media) |
| **Verified Against** | `Thief1Remastered.exe` (SHA-256 `6b15368b15c6a1309c4f10e050bd558e218072e7021e26f43415090ae036f31c`), `base.kpf` (`defaults/cam_ext.cfg` SHA-256 `a8ef14275384062fa18119d7d934cb66a3f925700287916009c3036fcf9dd23d`, `cam.cfg`, `dark.cfg`), `thiefee.kpf` |
| **Key Targets** | `CameraUpdate` (`0x140538930`), `PhysPlayerCameraOffset` (`0x1404fa0e0`), `cPlayerMotion`, `Physics.PlayerMotionSetOffset` |

**Contents:** [First-person camera and vertical pitch pipeline](#first-person-camera-and-vertical-pitch-pipeline) · [Relevant `.cfg` variables](#relevant-cfg-variables) · [`cPlayerMotion` table and Squirrel script APIs](#cplayermotion-table-and-squirrel-script-apis) · [Modding options](#modding-options) · [Notes & open questions](#notes--open-questions) · [See also](#see-also)

---

## First-person camera and vertical pitch pipeline

### Look input handlers

The input command table around `0x140f6eb70` (stride `0x98`) dispatches
first-person look commands to:

- `mlook` (`0x140496f10`)
- `lookup` (`0x140497140`)
- `lookdown` (`0x140497210`)
- `lookcenter` (`0x1404972e0`)

Mouse and keyboard pitch deltas feed the head-angle update function at
`0x1401958f0`, which updates only the relative rotation of submodel `0`
(`PLAYER_HEAD`) through `cPhysModel::SetSubModRotation` (`0x1404e6080`, also
reached via `0x140515b00` from `0x140195e62` and `0x140195fba`). Pitch input
does not translate `PLAYER_HEAD`.

### Submodel world offset (`0x1404fff30`)

When computing submodel world positions for the player physics model
(`flags & 0x800`), `0x1404fff30` constructs a heading-only rotation matrix
from `model->rot.tz` (`[rcx + 0x58]`, zeroing bank and pitch at
`0x1404fff41`–`0x1404fff50`), adds `g_pPlayerMotion->m_SubModOffsets[submod]`
(`[0x14f722be8] + 0x1c`) to the base submodel offset (`[rbx + 0x124]`), and
rotates that sum by horizontal heading alone.

### `CameraUpdate` (`0x140538930`) in first-person (`cam->mode == 0`)

1. Reads `cam->pos` from `PhysGetSubModLocation(player, 0 /* PLAYER_HEAD */, &cam->pos)` (`0x140538a34` -> `0x1405159e0`).
2. Copies player body angles (`model + 0x54..0x58`) into `cam->ang` (`0x140538a63`–`0x140538a7b`).
3. Calls `PhysPlayerCameraOffset(&cam->pos, &cam->ang)` (`0x1404fa0e0`, invoked at `0x140538a83`), which adds a fixed world-space vertical offset `(0, 0, eyeloc)` (`0x1419c56b8`, default `0.8f` / `0x3f4ccccd`, never rotated by head pitch) directly to `cam->pos.z` (`0x1404fa258`–`0x1404fa281`), along with climb/mantle tilt when active.
4. Branches past `CameraModeOffsets` (`0x140f77850`) when `mode == 0` (`0x1405391e3`), then calls `0x140538810` (`0x1405392fb`) to read `PLAYER_HEAD`'s relative angles (`m_SubModLocations[0] + 0x10..0x14`) and adds them to `cam->ang` (`0x140539300`–`0x140539314`).

### Render handoff

`rendloop` (`0x140570b0e`) passes `cam->pos` (or its interpolated copy when
`[0x14f722be0] != 0`) and `cam->ang` into `portal_render_scene`
(`0x1405700f0`) -> `0x14051ed10` -> `r3_set_view_angles` (`0x140976ce0`) and
the WSR camera path (`0x14051f1e5`) with no pitch-linked translation.

In `Thief1Remastered.exe`, first-person vertical pitch is therefore strictly
an in-place rotation around `PLAYER_HEAD_pos + (0, 0, eyeloc)`.

---

## Relevant `.cfg` variables

No `.cfg` setting or hidden engine flag in `Thief1Remastered.exe` enables a
pitch-linked forward offset or neck pivot.

| Variable | Config init VA | Global VA | Default / state | Behavior & relation to pitch |
|---|---|---|---|---|
| `eyeloc` | `0x1404fa466` | `0x1419c56b8` | `0.8f` (`0x3f4ccccd`) | Static world-space `+Z` shift applied to `cam->pos.z`; unrotated by pitch. |
| `bob_factor` | `0x14050600b` | `[g_pPlayerMotion + 0x38]` | `1.0f` (clamped `[0.0, 1.0]`) | Scales walk, crouch, and swim step-bob offsets in `cPlayerMotion::SetMode` (`0x140506090`); unrelated to pitch. |
| `user_camera_offset` | `0x1401a0a9a` | `0x140f778a4`..`0x140f778ac`, `0x140f77842`..`0x140f77846` | `(0, 0, 0)` | Parses up to 6 integers (`cvtdq2ps`) into mode `7` (`USER_DEFINED`) of `CameraModeOffsets`; ignored in first-person (`mode == 0`). |
| `wsr_actual_camera_pos` | `0x14035e7e4` | `0x14f720443` | `1` in `defaults/cam_ext.cfg` | Passes actual camera position to WSR (`0x14051f1ee`) and bypasses portal-plane repulsion (`0x1401a4227`, `0x140466c33`). |
| `no_portal_repel` | `0x14056e445` | `0x140f7fd50` | `1` in `defaults/cam_ext.cfg` | Disables cell-plane camera repulsion (`0x140535130` / `0x140535480`); unrelated to pitch. |
| `small_portal_repel` | `0x14056e3fb` | `0x141805bdc` | `0` | Shrinks cell-plane camera repulsion margins (`0x140535130` / `0x140535480`); unrelated to pitch. |

---

## `cPlayerMotion` table and Squirrel script APIs

### `g_pPlayerMotion` layout

`g_pPlayerMotion` (`0x14f722be8`, constructor `0x140505f50`) is updated every
physics tick by `cPlayerMotion::Update` (`0x140506340`, called from
`0x1404f831b`):

- `+0x04`: `m_TimeScale` (`float` transition duration)
- `+0x1c`: `m_SubModOffsets` (current 3-element `mxs_vector` array for submodels `0..2`: `PLAYER_HEAD`, `PLAYER_BODY`, `PLAYER_KNEE`)
- `+0x28`: `m_TargetSubModOffsets` (target 3-element `mxs_vector` array)
- `+0x34`: `m_ElapsedTime` (`float`)
- `+0x38`: `bob_factor` (`float`)

### Hardcoded `sPlayerMotionInfo` table (`0x140f74010`)

The 18-entry table (`stride 0x40`, indices `0..17`) defines the posture and
bob target offsets in player-local coordinates (`+X` forward, `+Y` left, `+Z`
up):

| Index | Posture / motion | `tscale` | `sm0` (`PLAYER_HEAD`) `(x, y, z)` | Additional submodels |
|---|---|---|---|---|
| `0` | Stand | `0.80` | `(0.00, 0.00, 0.00)` | — |
| `1` / `2` | Walk steps | `0.60` | `(0.00, ∓0.10, -0.40)` | — |
| `3` | Crouch | `0.80` | `(0.00, 0.00, -2.03)` | `sm2 = (0.00, 0.00, -1.00)` |
| `4` / `5` | Crouch steps | `0.60` | `(0.00, ∓0.15, -2.50)` | `sm2 = (0.00, 0.00, -1.00)` |
| `6` | Swim | `0.80` | `(0.00, 0.00, -0.80)` | — |
| `7` / `8` | Swim strokes | `0.60` | `(0.00, -0.50, -1.50)` / `(0.00, +0.15, -1.10)` | — |
| `9` | Land | `0.00` | `(0.00, 0.00, -0.50)` | Snaps immediately (`hold = 0.10`) |
| `10` / `11` | Forward step / climb | `0.60` | `(+0.80, 0.00, 0.00)` / `(+0.80, 0.00, -2.02)` | `[11]` `sm2 = (+0.80, 0.00, -1.00)` |
| `12` / `13` / `14` | Stand lean L / R / F | `1.50` | `(0.00, +2.20, 0.00)` / `(0.00, -2.20, 0.00)` / `(+2.20, 0.00, 0.00)` | — |
| `15` / `16` / `17` | Crouch lean L / R / F | `1.50` | `(0.00, +1.70, -2.00)` / `(0.00, -1.70, -2.00)` / `(+1.70, 0.00, -2.00)` | `sm2 = (0.00, 0.00, -1.00)` |

### Squirrel `Camera` and `Physics` APIs

- **`Camera` script service (`cCameraSrv`, vtable `0x140c904a0`)**:
  - `Camera.GetPosition()` (`0x1403876b0`)
  - `Camera.GetFacing()` (`0x140387720`): reads `cam->ang` (`+0x14..+0x18`) and returns `vector(bank, pitch, heading)` in degrees (`[0, 360)`).
  - Remaining methods (`StaticAttach` `0x140387480`, `DynamicAttach` `0x140387540`, `CameraReturn`, `ForceCameraReturn`, `CameraToWorld`, `WorldToCamera`, `GetCameraParent`, `IsRemote`, `LockMovement` `0x140387a80`) do not expose a first-person camera offset setter, and `StaticAttach` / `DynamicAttach` switch out of first-person mode `0`.
- **`Physics.PlayerMotionSetOffset(subModel, offset)`** (wrapper `0x1402f34f0` -> `cPhysSrv::vtable[+0xa8]` = `0x1405120d0`):
  - For `subModel < 3`, writes `offset` directly into `g_pPlayerMotion->m_SubModOffsets[subModel]` (`+0x1c`) and resets `m_ElapsedTime = 0` (`+0x34`).
  - Leaves `m_TargetSubModOffsets` (`+0x28`) unchanged, and no Squirrel getter (`PlayerMotionGetOffset`) exists.

### `cPlayerMode` height scales & Squirrel crouch detection

- In Steam `1.1.7352.0`, the `cPlayerMode` height scale table at `0x140f2f2c0` stores `[1.0, 1.0, 0.6, 0.6, 0.7, 0.7, 0.5, 0.7]` (`1.0` Stand, `0.6` Crouch, `0.7` Swim, `0.5`/`0.7` Climb).
- Squirrel does not expose a `GetPlayerMode()` getter (`PlayerMode` and `PlayerModeSimple` are Shock 2 setters).
- To detect player crouching reliably from Squirrel, compare `Camera.GetPosition().z - Object.Position(player).z` against the `sPlayerMotionInfo` head drops (`-2.03` ft crouching, `-2.50` ft crouch steps, `-2.00` ft crouch-leaning) with hysteresis thresholds, and skip updates while `Camera.IsRemote()` is true.

---

## Modding options

### Option A: Pure Squirrel `.kpf` mod

A Squirrel script using `IDarkOverlayHandler.DrawHUD()` can read vertical pitch
every frame via `Camera.GetFacing()` and shift `PLAYER_HEAD` in local space via
`Physics.PlayerMotionSetOffset(0, offset)`, with three structural caveats:

1. **Clobbers built-in posture offsets**: because no `PlayerMotionGetOffset`
   getter exists, writing `m_SubModOffsets[0]` overwrites crouching
   (`z = -2.03`), leaning (`±2.20` standing / `±1.70` crouching), swimming
   (`z = -0.80`), and head-bob unless the script tracks posture state and
   reconstructs those offsets manually.
2. **Target-lerp conflict**: `PlayerMotionSetOffset` resets `m_ElapsedTime = 0`
   without updating `m_TargetSubModOffsets[0]`, so `cPlayerMotion::Update`
   (`0x140506340`) immediately begins lerping the offset back toward the active
   posture's target on every physics tick (`phys_freq 60`).
3. **Physics-sphere movement**: shifting `PLAYER_HEAD` moves the actual head
   physics submodel at physics tick rate and interacts with world collision,
   rather than applying a render-only camera transform.

### Option B: Native hook on `PhysPlayerCameraOffset` (`0x1404fa0e0`)

`PhysPlayerCameraOffset` is called directly from `CameraUpdate` (`0x140538a83`)
with `(&cam->pos, &cam->ang)` after `PLAYER_HEAD` already incorporates
crouching, leaning, swimming, and head-bobbing. Replacing or augmenting the
unrotated `(0, 0, eyeloc)` addition (`0x1404fa258`–`0x1404fa281`) with a
pitch-and-heading neck-pivot arc produces a render-rate offset that stacks with
every player posture without disturbing `cPlayerMotion` or physics collision.

---

## Notes & open questions

- No direct binary disassembly comparison against classic NewDark (`thief.exe` /
  `thief2.exe`) was performed here to confirm whether NewDark applies a native
  pitch-linked neck pivot or whether the perceived difference comes from another
  camera or rendering difference.
- Live in-game behavior of driving `Physics.PlayerMotionSetOffset(0, ...)` from
  `IDarkOverlayHandler.DrawHUD()` alongside `phys_interpolate 1`, leaning,
  crouching, and mantling has not yet been playtested.

---

## See also

- [HUD status bars, cHPBar, and DarkOverlay](Research-HUD-HPBar-and-DarkOverlay)
- [Non-vanilla MCM settings & Thief 2 movement binds](Research-MCM-Non-Vanilla-Settings-and-Movement-Binds)
- [Squirrel cheats, physics control, and AI suppression](Research-Squirrel-Cheats-Physics-and-AI-Control)
