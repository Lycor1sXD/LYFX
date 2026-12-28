# LYFX v7.1.2 — Modular VRChat VFX Uber-Shader (100% Free)

Unified zero-if modular VFX shader suite (`lycor1s/LYFX`) for **Unity 2022.3.22f1 (Built-in RP)** and **any Humanoid VRChat avatar** (plus standalone VRChat worlds).

## 1-Click Install via VCC / ALCOM

- **Official VPM Landing Page:** https://lycor1sxd.github.io/LYFX/
- **1-Click Add to VCC / ALCOM:** `vcc://vpm/addRepo?url=https://lycor1sxd.github.io/LYFX/index.json`
- **VPM Repository URL:** `https://lycor1sxd.github.io/LYFX/index.json`
- **Manual `.unitypackage` Download:** [https://github.com/Lycor1sXD/LYFX/releases/latest](https://github.com/Lycor1sXD/LYFX/releases/latest)

## What's New in v7.1.2
- **Zero Pink Materials Out-of-the-Box in VPM (`Packages/com.lycor1s.lyfx`) & `.unitypackage`:** Baked all 21 shaders used by the 29 bundled Combo, Trail, Particle, and Demo Scene materials into self-contained `Shaders/BuiltIn/` with portable relative `#include "../..."` paths and v7.1 VR Stereo Optical Lock — every bundled prefab and `LYFX_DemoScene.unity` renders cleanly on first open with 0 broken GUIDs and 0 disk writes needed in read-only `Packages/`.
- **Full VRChat SDK 3.5–3.10.6+ Compatibility (v7.1.1+):** Safe reflection binding for `VRCContactReceiver` Material Contact Buffer fields so SDK `3.5–3.10.3` compiles with 0 Safe-Mode errors while `3.10.4+` keeps full Material Contact Buffer support.

## Highlights (v7.1)
- **One Unified Shader (`lycor1s/LYFX`):** Switch between **3D Surface / Particles / Volumetric Raymarch / Geometry** and **Screen Space FX** at the top of the inspector — only the active pipeline compiles (0% cross-pipeline GPU overhead).
- **35 Zero-If Modules & 71 Curated Presets** (`38 Screen + 33 Surface`), zero dead shader branches, batched NDMF & VRCSDK Auto-Lock, 0 MB dead VRAM stripping.
- **VR Stereo Optical Lock (`_VRConvergenceDist`):** Eliminates HMD double vision on Black Hole Lens, Shockwaves, HUD Reticles, Vignettes, and Speedlines across Quest 2/3, Valve Index, and Pico.
- **Free Mesh-Surface Particle Spawner:** 1-Pass / 2-Pass geometry particle spawning straight from any mesh in 1 draw call (no ParticleSystem needed).
- **VRC Light Volumes 3.0 + Anti-Blotch GGX Specular** and **AudioLink 3.1.2** (0-ALU GPU smoothing, 32-bit Chronotensity, ColorChord, Depth-History).
- **Pure-C# Animated GIF -> Flipbook Importer** & **`.cube` 3D LUT Baker** built right into Unity.
- **74 Plain-Language Interactive Guidebook Articles (EN / JA / RU):** Click `[ ? ]` next to any shader block inside Unity.
- **Dual-Root Compatible:** Works identically via VCC/ALCOM (`Packages/com.lycor1s.lyfx` read-only + writable `Assets/LYFX_Generated`) or `.unitypackage` (`Assets/lycor1s/LYFX`).

## Requirements
- Unity `2022.3.22f1` (Built-in Render Pipeline)
- VRChat Avatars SDK `3.5+` (`3.10.3` and `3.10.6` tested)
- Optional (for 1-click Drag & Drop avatar toggles & Auto-Lock): **NDMF** + **Modular Avatar**

## License
MIT License — 100% Free.
