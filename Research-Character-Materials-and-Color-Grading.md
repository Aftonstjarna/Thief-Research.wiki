> [Home](Home) · [Engine, Camera, HUD, and Media](Research#engine-camera-hud-and-media) · Character Materials & Grading

# Remastered character materials, textures, and OG color comparison

Measured color, luminance, and material breakdown comparing the original
character models (`thief.kpf`) against the **Remastered Graphics** pack
(`mods/thiefee.kpf`) in *Thief: The Dark Project Remastered*.

| At a Glance | Details |
|---|---|
| **Category** | [Engine, Camera, HUD, and Media](Research#engine-camera-hud-and-media) |
| **Verified Against** | `thief.kpf`, `mods/thiefee.kpf`, `mods/ae_c3.kpf`, `mods/ae_neg.kpf` |
| **Key Assets** | `mesh/*.bin`, `mesh/txt16/*.dds`, `materials/*.mtl`, `materials/ND-IR_rim.png` |

---

## OG vs. Remaster visual breakdown (measured)

Measuring both in-game screenshots (Hammerite guard) and the raw diffuse textures
in `thief.kpf` vs. `mods/thiefee.kpf` shows the exact gap:

### In-game screenshots (Hammerite guard: OG vs. Remaster)

| Area | OG | Remaster | Shift |
| --- | --- | --- | --- |
| **Red cape** | `#3a0607`, **89.8% sat**, lum `p5 8.1 / med 20.8 / p95 39.1` (`std 12.9`) | `#371616`, **54.6% sat**, lum `p5 13.8 / med 33.8 / p95 48.8` (`std 10.5`) | **−35 pts saturation**, lifted darks, flatter fold contrast |
| **Back armor** | `#2a2121`, lum `p5 3.7 / med 32.0 / p95 84.8` | `#4a4a50`, lum `p5 25.7 / med 72.0 / p95 124.9` | **7× higher black floor**, cool slate-blue cast |
| **Legs / mail** | `#332211`, **60.7% sat**, `p5 4.0 / med 18.8` | `#402916`, **51.4% sat**, `p5 15.1 / med 28.0` | **~3.8× higher black floor**, softer shadows |

### Raw diffuse textures (`hammer1.GIF` vs. `ND-hamguard.dds`)

- **OG (`thief.kpf`, `mesh/txt16/hammer1.GIF`)**: `p5 = 5.7`, `med = 40.1`,
  `p95 = 165.4`, overall saturation **49.6%**, reds `#6f1512` at **84.8% sat**
  (up to **90.7%** on `HAMMER2.GIF`).
- **Remaster (`mods/thiefee.kpf`, `mesh/txt16/ND-hamguard.dds`)**: `p5 = 16.1`,
  `med = 49.3`, `p95 = 138.7`, overall saturation **30.7%**, reds `#662c27` at
  **57.6% sat**.

### Target color and contrast rules for matching OG

- Lower the diffuse black floor from `p5 ≈ 16` down to `p5 ≈ 5–6` and expand
  highlights from `p95 ≈ 139` up toward `165+`.
- Boost color saturation by **~1.45×–1.6×** (taking dusty brick `#662c27` at
  57% sat back into deep crimson `#6f1512` at ~85% sat, while moderating the
  boost on skin hues so faces stay natural).
- Keep armor shadows neutral dark charcoal (`#1a1a1a`–`#2a2121`) instead of cool
  slate-grey (`#4a4a50`).

---

## Why remastered characters look washed out (vanilla behavior)

Two layers stack together inside `mods/thiefee.kpf`:

1. **Baked-in diffuse textures (`mesh/txt16/*.dds`, 73 diffuse files, BC7):**
   The remastered diffuse textures have a raised black floor, compressed
   highlights, and roughly 20–30 points lower saturation than the original `.gif`
   textures in `thief.kpf`.
2. **The 6-pass `specular_special` `.mtl` stack (`mesh/txt16/ND-*.mtl`, 60 of
   the 68 `.mtl` files):**
   - Passes 1–4 compute `(diffuse * light) * (1 + 2 * spec_map * env_def)`.
     Because `env/env_def` is cool-tinted and doubled (`blend DST_COLOR
     SRC_COLOR`, `shaded 0`), metallic regions such as the Hammerite's plate
     armor are lifted into bright, flat slate-grey.
   - Passes 5–6 add the unshaded fill (`0.1 * diffuse * ND-IR_rim`) and shaded
     rim (`1.0 * diffuse * light * ND-IR_rim`) via `materials/ND-IR_rim.png`,
     raising darks and edge sheen further.
3. **Monster `.mtl` variant (`materials/ND-monster.inc`):** `ND-frog.mtl`,
   `ND-spidera.mtl`, `ND-spiderg.mtl`, `ND-spiderr.mtl`, and `ND-zombie.mtl`
   include `ND-pass_fill.inc` and `ND-pass_rim.inc` plus two `ND-IR_SHINE`
   incidence passes, with no `env/env_def` reflection pass.

---

## Character asset inventory and OG pairing

- **`mods/thiefee.kpf` `mesh/*.bin` (73 meshes):** **71 of 73** meshes (all
  character and viewmodel meshes; only `rope.bin` and `ropevine.bin` omit `.gif`
  references) embed both their remastered `ND-*.psd` texture name and their
  original `.gif` filename from `thief.kpf`.
- **`mods/thiefee.kpf` `mesh/txt16/`:** Contains **73** diffuse `.dds` files
  (**59** character diffuse textures including `ND-unthglw.dds` for
  `mesh/unthglw.bin`, **11** weapon/viewmodel textures, and **3** prop/FX
  textures: `ND-servtray`, `ND-frakglas`, `ND-fshadow`), plus `*_s.dds` specular
  maps and **68** `.mtl` files.
- **`mods/ttm_hd.kpf`:** Contains **61** `FI-*` diffuse character textures under
  `mesh/txt16/` and **35** `.mtl` files (**0** use `env/env_def`).
- **`base.kpf` shaders:** Articulated character meshes use compiled `KSDR`
  shaders (`progs/spirv/DarkMMModel*.shader.resource`), separate from rigid
  objects (`DarkMDModel*`). Texture and `.mtl` overrides avoid patching compiled
  SPIR-V/DXBC shader binaries.

---

## Runtime character texture overrides (`MeshTex` vs. `OTxtRepr0` / `OTxtRepr1`)

*(Runtime probes reported by **Harbringer2207** in [taffer-thief-coop](https://github.com/IanGleeson/taffer-thief-coop).)*

- **`MeshTex` and KEX mesh material `alpha` have no effect at runtime**: Setting `MeshTex` fields via `Property.Set` leaves them blank, copying a `.dml`-defined `MeshTex` onto a live creature causes no visible swap, and the `alpha` float (at `+20` after the 20-byte material name) inside KEX mesh material records is ignored by the renderer.
- **`OTxtRepr0` / `OTxtRepr1` work on renamed material slots**: Renaming material names inside a `.bin` character mesh to `replace0` / `replace1` allows live texture swaps through `OTxtRepr0` / `OTxtRepr1` when given a full asset path such as `"mesh/txt16/<name>"` (passing a bare texture name renders magenta; both `.png` and DXT1 `.dds` files load).
- **Hiding individual sub-meshes**: Assigning a material with `"blend ZERO ONE"` (or a fully transparent PNG) via `OTxtRepr0` / `OTxtRepr1` hides specific mesh parts such as baked-in weapons.

---

## Intentional mod overrides

- **`ae_c3.kpf` (*Classic Character Contrast*):** Grades character diffuse textures locally
  from `mods/thiefee.kpf` and patches the `env/env_def` pass in the
  `specular_special` character `.mtl` files from `blend DST_COLOR SRC_COLOR` to
  `blend DST_COLOR ZERO` with `RGB 0.65 0.65 0.65`, leaving the `ND-IR_rim` fill
  and rim passes untouched.
- **`ae_neg.kpf` (*No Enemy Dark Glow*):** Replaces `materials/ND-IR_rim.png` with solid black
  (`#000000`) to remove the unshaded additive Fresnel rim pass independently, so
  both mods compose without conflict.

---

## See also

- [FM overrides, mod loading order, and `uber_mod_path`](Research-FM-Overrides-and-Mod-Loading)
- [Mods, KEX packaging, and config paths](Mods)
- [Thief II FM compatibility & KEX engine quirks](Research-Thief2-FM-Compatibility-and-Engine-Quirks)
