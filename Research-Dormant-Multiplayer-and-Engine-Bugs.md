> [Home](Home) · [Engine, Camera, HUD, and Media](Research#engine-camera-hud-and-media) · Dormant Multiplayer, New Sky & Engine Bugs

# Dormant multiplayer stack, New Sky, and engine bugs

Reference for the dormant *System Shock 2 Remastered* / Dark Engine networking stack still compiled inside *Thief: The Dark Project Remastered* (`Thief1Remastered.exe`), base-game engine bugs and timing quirks, and the Thief II "New Sky" renderer.

| At a Glance | Details |
|---|---|
| **Category** | [Engine, Camera, HUD, and Media](Research#engine-camera-hud-and-media) |
| **Verified Against** | `Thief1Remastered.exe` (`1.1.7314` / `1.1.7352.0`) |
| **Key Systems** | `cNetManager`, `GhostLoop`, `kexMultiplayerManager`, `SKYOBJVAR`, `cAIConversation`, `ResDdsReadImage` |
| **Key Addresses** | `0x1404ac28f`, `0x1404a9831`, `0x14018fdd0`, `0x1403f05c0`, `0x140516c60`, `0x1403d4fc0`, `0x140c65618`, `0x140ca31c0`, `0x1409cda99`, `0x1409cc810`, `0x1400dde4b` |

**Contents:** [Dormant SS2R / Dark Engine multiplayer stack](#dormant-ss2r--dark-engine-multiplayer-stack) · [Base-game bugs & engine quirks (`Thief1Remastered.exe`)](#base-game-bugs--engine-quirks-thief1remasteredexe) · [Thief II "New Sky" renderer (`SKYOBJVAR`–`STAROBJVAR`)](#thief-ii-new-sky-renderer-skyobjvarstarobjvar) · [Official changelogs](#official-changelogs) · [Attribution & notes](#attribution--notes) · [See also](#see-also)

---

## Dormant SS2R / Dark Engine multiplayer stack

*(Initially mapped by Harbringer2207 in [taffer-thief-coop](https://github.com/IanGleeson/taffer-thief-coop) and [taffer-thief-mods](https://github.com/IanGleeson/taffer-thief-mods); strings, gates, and tables verified locally in `Thief1Remastered.exe` `1.1.7314`.)*

`Thief1Remastered.exe` retains most of the compiled Dark Engine and *System Shock 2 Remastered* (SS2R) multiplayer stack: `cNetManager`, `cObjectNetworking`, `GhostLoop` (`0x14018fdd0`), `cKexDPlay`, `kexMultiplayerManager` (LAN UDP and PlayFab drivers), console commands (`net_host`, `net_client`, `net_leave`), `net_avatar`, the `shock2_multi_players` RmlUi data model, `AI_Visibility` auto-sync, `AI_NoHandoff` (`"No Multiplayer Handoff"`), `ai_no_distribution`, AI target discovery, and `TransferAI` (`0x1403f05c0` -> `0x1403ef450`).

### What gates multiplayer off in Thief Remastered

| Layer / Mechanism | Address / Symbol | Status in `Thief1Remastered.exe` |
|---|---|---|
| **`no_network` config checks** | `0x1404ac28f` (`cNetManager` ctor), `0x1404a9831` (`Init`) | Checked twice via `0x1409624a0`; blocks networking when `no_network` is defined. |
| **`net_media` default** | `0x1404a98d5` (`0x140ccfd38`) | Defaults to `"internet"` instead of `"lan"` when unset. |
| **Synch & loop dispatch** | `0x1404aeb90` (`StartSynch`), `0x14018fdd0` (`GhostLoop` msg `0x400`) | Thief never calls `StartSynch` or dispatches loop message `0x400` to flush net queues and send ghost heartbeats. |
| **Gamesys archetypes & props** | `Default Avatar` (`1..4`), `NetworkCategory` | Required avatar archetypes and network category settings are absent from `dark.gam`. |
| **Ghost callbacks** | `[0x14f71eaa8]` physics, `[0x14f71eab0]` weapon, `[0x14f71eab8]` action | Populated in SS2R; left `NULL` in Thief (weapon/attack/carry animations are never triggered natively). |
| **SS2R UI & session messages** | `StartGame`, `LoadGame`, `NetSaveData` | Stripped from Thief's menu handlers and session layer. |
| **Dead ghost config vars** | `ghost_local_frame_rate`, `ghost_local_process_ms` | Registered on `GhostLoop` initialization, never read anywhere in code. |

### Ghost heartbeat intervals, delivery, and AI handoff

- **Minimum heartbeat intervals (`0x140c65618`, `u32` ms)**: type `0` = `0`, AI = `500`, physics object = `250`, player = `100`.
- **Reliability & UDP layer ([taffer-thief-coop](https://github.com/IanGleeson/taffer-thief-coop))**: `GhostFullHB`, `GhostNormHB`, and `TransferAI` send as guaranteed traffic; moving ghost updates (`AIHB`, `MiniHB`, `Terse`, `KexPos`/`KexRot`/`KexVel`) send unreliably. `lanLobbyDriver` enforces Go-Back-N sequencing on reliable packets with a fixed `0.5 s` resend interval (`0x14010de65`) and drops the peer after `40` resends (`0x14010e875`).
- **Combat AI ownership handoff (`0x1403f05c0`)**: When a hosted AI starts chasing or attacking a remote player, combat goal hooks call `IAINetServices +0x30` (`0x1403f05c0`) to send `TransferAI` (`0x1403ef450`), handing AI ownership to that client unless `ai_no_distribution` is defined or the AI carries `AI_NoHandoff`.

---

## Base-game bugs & engine quirks (`Thief1Remastered.exe`)

*(Discovered by Harbringer2207 in [taffer-thief-coop](https://github.com/IanGleeson/taffer-thief-coop) and [taffer-thief-mods](https://github.com/IanGleeson/taffer-thief-mods); assembly checks and speed/timing constants verified locally in `Thief1Remastered.exe` `1.1.7314`.)*

### Box-model AI ghost null dereference (`0x140516c60`)

At `0x140516d27`–`0x140516d37`, when `[rbx + 0x30]` has bit `0x10000000` set, the engine loads `rax = [rbx + 0x248]` and reads `movss xmm0, [rax]` without checking for `NULL`. Remote ghost setup treats every non-player ghost as a creature sphere model, causing a null pointer crash on box-model AIs such as security cameras whose radius pointer is `NULL`.

### AI conversation proxy null dereference (`0x1403d4fc0`)

In `cAIConversation::End` (`0x1403d4fc0`), the loop at `0x1403d4fe0`–`0x1403d4ff4` loads `rcx = [[rbx + 0x10] + 0x8]` and calls `[rax + 0x28]` without a null guard. Network proxy AIs (`cAINetProxyBehaviorSet`) have a null conversation component, crashing when the conversation completes or steps.

### Mocap AI zero physics velocity (`0x140194e50`)

Motion-captured walking guards have zero physics velocity in the world. At `0x140194e5e`–`0x140194e8b`, type-`1` (AI) ghosts query `IAINetServices +0x38` (`0x1403f0780`) rather than the sub-model physics velocity. For mocap locomotion, the enactor impulse stores a dimensionless speed scale (`AI speed` default `1.4` at `0x140dac41c` × speed table `[0.0, 0.1, 0.2, 0.3, 0.65, 1.0]` at `0x140ca31c0` × turn slowdown, roughly `0.84`) rather than true world movement velocity (~`2.4 ft/s`).

### Slain guard `AI_Mode` lag

An AI killed by script stays in `AI_Mode = 3` and keeps moving for roughly `4` seconds before settling into `AI_Mode = 5`. Body carry/drop placement fails during that window, and Squirrel scripts testing whether an AI is awake should check `AI_Mode != 5`, `HitPoints > 0`, and `!Object.HasMetaProperty(o, Object.Named("M-KnockedOut"))`.

### Player death collapse, fade, and revival

*(Reported in [taffer-thief-coop](https://github.com/IanGleeson/taffer-thief-coop).)* Player death collapses physics (`0x1401a2df0`), drives the screen fade via `[pm + 0x40]` / `[pm + 0x44]`, and triggers `DarkGame.EndMission` (`0x140438550`) roughly `4.5` seconds later. Calling `SetPlayerMode` (`0x1401a1db0`) can revive the player and rebuild the physics body.

### Unregistered console strings & command context flags

- **`quick_load`, `zoominsome`, `echo`, and `dump_tagblocks_vals`**: Strings exist in `Thief1Remastered.exe` (`quick_load` internal helper at `0x14043fc00`), yet none are registered console commands.
- **Custom command flags**: Custom console commands registered against the engine command table must pass flags `-1` (`0xffffffff`), because the command dispatcher bitwise-ANDs command flags against the active context mask.

### Uncompressed 32-bit BGRA `.dds` `swapRB` pointer bug (`0x1409cda99`)

In `ResDdsReadImage` (`0x1409cc560` in `1.1.7352.0`), the uncompressed 32-bit BGRA branch (`pf_flags` `0x41`/`0x40` without FourCC, `bpp == 32`) executes `add rbx, 0x50` inside the mip loop **before** calling `swapRB(rbx)` (`0x1409cc4e0`) at `0x1409cda99`–`0x1409cdae7`. As a result, mip 0 keeps unswapped R/B channels and `swapRB` reads the next uninitialized `grs_bitmap` slot, causing either wrong colors or an access-violation crash (logged at `+0x9cc629` in `1.1.7314`, still unfixed in `1.1.7352.0`). The uncompressed 24-bit BGR path (`0x1409cd3cc`–`0x1409cd3ed`) calls `swapRB` before incrementing `rbx` and is unaffected. Workaround: convert uncompressed 32-bit `.dds` textures to lossless 8-bit RGBA `.png` or compressed BC7/DXT5 `.dds`.

### DXT1 1-bit alpha dropped as opaque (`0x1409cc810`, Vulkan `0x1400dde4b`)

In `1.1.7352.0`, `ResDdsReadImage` (`0x1409cc810`–`0x1409cc849`) forces `flags = 0x500` (opaque, omitting `BMF_TRANS`) for all `DXT1` (`0x122`) `.dds` bitmaps, and the Vulkan format lookup (`0x1400dde4b`) maps `DXT1` (`14`) to `0x83` (`VK_FORMAT_BC1_RGB_UNORM_BLOCK`) instead of `BC1_RGBA_UNORM_BLOCK`. Any DXT1 `.dds` texture relying on 1-bit punch-through alpha blocks (`c0 <= c1`, index 3) renders opaque. Workaround: re-encode alpha-cutout textures as DXT3/DXT5/BC7 `.dds` or 8-bit RGBA `.png`.

---

## Thief II "New Sky" renderer (`SKYOBJVAR`–`STAROBJVAR`)

*(Discovered and tested in-game by Harbringer2207 for the Night Skies mod in [taffer-thief-mods](https://github.com/IanGleeson/taffer-thief-mods); tag-block names verified in `Thief1Remastered.exe` `1.1.7314`.)*

`Thief1Remastered.exe` still contains Thief II's procedural "New Sky" renderer (`SKYOBJVAR`, `CELOBJVAR1`, `CLOUDOBJVAR`, and `STAROBJVAR`). Vanilla *The Dark Project* missions ship with these disabled so they display their painted skyboxes instead.

- **Runtime control (`Engine.SetTagBlock`)**: Writing `SKYOBJVAR`, `CELOBJVAR1`, `CLOUDOBJVAR`, and `STAROBJVAR` fields from Squirrel switches on the gradient sky dome, moon/glow, drifting cloud deck, and starfield immediately in real time without modifying `.mis` files.
- **First-frame latch quirk**: The renderer reads moon coordinates (`latitude` / `longitude`), sizes, and cloud opacity once when first drawing the sky; toggling the sky off and back on mid-mission does not re-read those fields, and only colors update dynamically after the first sky draw.
- **Light-gem independence**: The procedural sky dome emits no world lighting, so enabling or tinting New Sky does not affect stealth visibility.

---

## Official changelogs

RVA tables in earlier sections were recorded against launch build `1.1.7314` (`buildid 27108750`) and shift in `1.1.7352.0`.

### Hotfix #1 (`1.1.2` — Dec 11, 2026)

> [!NOTE]
> *Team Nightdive advisory:* "We also recommend adjusting your Windows Defender Smart App Control settings as we've had reports of the game failing to load or misbehaving while playing due to this blocking the dynamic libraries from loading. We are working to resolve the issue."

#### Additions

- Added Low Pass Filter sound option.

#### General Changes/Bug Fixes

- Fixed a crash when fighting the Fire Elementals that appear around the Lost City after taking the Talisman of Fire.
- Fixed some crashes in the bindings menu.
- Fixed picking up 2 Fire Arrows instead of getting only 1 on any Fire Arrow pickup.
- Fixed a crash caused by opening the load / save game menus many times over a long play session.
- Fixed a crash related to placing Mines.
- Fixed a shop bug where refunding stacks of items didn't give you your money back.
- Fixed a bug where it was possible to permanently pause the game by opening the game overlay and pressing the menu key at the same time.
- Fixed the wrong sword appearing in the weapon wheel.
- Fixed an issue with not being able to cycle back to a weapon or tool you had previously used, ran out of, then got more of.
- Fixed a bug where arrows fired by the player would despawn in 15 seconds when not looked at, instead of the intended 150 seconds.
- Fixed an oversight where the `mod_path` variable was limited to 256 characters.
- Fixed a bug where videos in some fan missions would stop after a few seconds of playback.
- Miscellaneous localization fixes for German, Italian, and Simplified and Traditional Chinese.

#### Level Adjustments — Undercover

- Fixed the softlock prevention from failing the mission when goals are all completed.
- Fixed the `WallbuilderPoem` being based on a timer instead of the line's length.
- Made the talisman available immediately upon saving/loading when the line's cancelled.

#### Local binary verification (`1.1.7352.0`, Steam `buildid 27330325`)

- **`Thief1Remastered.exe`**: Version `1.1.7352.0`, `22,874,112` bytes, SHA-256 `794f41e73f0d978f94ad6b999a14a49d8ffa7af04c073c0ed617ae36a0176c1f` (SteamStub `.bind` PE section removed, ~227 KB smaller than `1.1.7314`).
- **Fixed items verified locally**:
  - `mod_path` dynamic buffer: `BuildModsList` (`0x1404a0ec8`–`0x1404a0eec` -> `config_get_raw` `0x14094a010` / `0x140053860`) and `mod_config_save` (`0x1404a11b0`–`0x1404a11dd`) now grow dynamically; the `63`-entry combined path cap remains unchanged.
  - Low Pass Filter: `sound_lowpass_filter` registered at `0x14000e810` (`CVF_ARCHIVE`, default `"0"`, `"Enable low pass filter for digital sound effects"`) and wired in `base.kpf :: menu/options_audio.rml` (`L65`–`L67`, `data-if="snd_driver == 'kexsnd'"`).
  - `gen-windows-x86_64.dll` (`3c627812...`) carries the `150.0f` (`0x718a4`) constant and `mods/t1fixed.kpf` (`d1b59a6d...`) sets `P$StackCoun FireArr = 1`.
- **Still unfixed in `1.1.7352.0`**: Mods-menu `modimage.png` path loss in `LoadTexture` (`0x1405b221e`–`0x1405b2261` -> `LoadBinaryFromZip` `0x14049e3d0`), the `mods/thiefee.kpf` (`20f6285c...`) `decoration_handler.nut` arity mismatch (`L106`/`L116`/`L126` vs. `player.nut` `L424`/`L457`/`L472`), the `ResDdsReadImage` uncompressed 32-bit BGRA `swapRB` bug (`0x1409cda99`–`0x1409cdae7`), and the DXT1 1-bit alpha opaque mapping (`0x1409cc810`, Vulkan `0x1400dde4b`).

---

## Attribution & notes

- Research and initial reverse engineering by **Harbringer2207** across [IanGleeson/taffer-thief-coop](https://github.com/IanGleeson/taffer-thief-coop) and [IanGleeson/taffer-thief-mods](https://github.com/IanGleeson/taffer-thief-mods).
- Binary strings, `no_network` / `net_media` gates, `0x1403f05c0`, `0x140516c60`, `0x1403d4fc0`, `0x140194e5e`, `0x140c65618`, and `0x140ca31c0` / `0x140dac41c` were verified locally against `Thief1Remastered.exe` `1.1.7314`.

---

## See also

- [Config stores, persistence, RmlUi Lua bindings, and `.cfg` mechanics](Research-Cfg-Persistence-and-RmlUi-Config)
- [FM overrides, mod loading order, and `uber_mod_path`](Research-FM-Overrides-and-Mod-Loading)
- [HUD status bars, cHPBar, and DarkOverlay](Research-HUD-HPBar-and-DarkOverlay)
- [Squirrel runtime, services, and overlay API](Research-Squirrel-Runtime-and-API)
- [Thief II FM compatibility & KEX engine quirks](Research-Thief2-FM-Compatibility-and-Engine-Quirks)
