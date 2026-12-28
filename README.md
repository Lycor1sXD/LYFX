# LYFX v7.2.0 — Modular VRChat VFX Uber-Shader (100% Free)

Unified zero-if modular VFX shader suite (`lycor1s/LYFX`) for **Unity 2022.3.22f1 (Built-in RP)** and **any Humanoid VRChat avatar** (plus standalone VRChat worlds).

## 1-Click Install via VCC / ALCOM

- **Official VPM Landing Page:** https://lycor1sxd.github.io/LYFX/
- **1-Click Add to VCC / ALCOM:** `vcc://vpm/addRepo?url=https://lycor1sxd.github.io/LYFX/index.json`
- **VPM Repository URL:** `https://lycor1sxd.github.io/LYFX/index.json`
- **Manual `.unitypackage` Download:** [https://github.com/Lycor1sXD/LYFX/releases/latest](https://github.com/Lycor1sXD/LYFX/releases/latest)

## What's New in v7.2.0
- **Rebuilt All 10 Ready 3D Combo / Trail / Particle Prefabs:** Upgraded `Katana Ultimate` (Sumi-e ink shadow + crimson/gold cross-cut + spark fan), `Boss Demon Aura`, `Singularity Black Hole` (v7.1 Einstein Lens + Doppler Accretion Disk + obsidian shards), `Dimensional Rift Portal` (deep cosmic SpaceRift, zero square edge), `AudioLink Club Stage`, `Cyber Crystal Armor` (clean Hex Dome + 5 frosted VRCLV3 ice crystals), `Ground Impact Crater` (0 visible borders), `Anime Fire Burst` (3-layer dark smoke + flipbook fire + embers), and 2-layer `Katana Ink` & `Plasma Ribbon` sword trails.
- **Independent World Drop Toggle (`Drop / Follow`):** New checkbox on `LYFX_PropAttachment` generates a dedicated Write Defaults OFF FX layer + `VRCParentConstraint` (`FreezeToWorld`) + Modular Avatar menu switch so you can drop any 3D VFX into world space and walk around it.
- **1-Click `Quick Add VFX to Avatar` Wizard (`Tools > lycor1s > LYFX > Quick Add VFX to Avatar...`):** Browse 10 Ready Combos + 71 Presets with thumbnails, pick avatar & bone anchor, toggle World Drop / Local Only / Auto Depth Light / Quest Strip in 1 click (also accessible via `+ Add` in the unified shader inspector).
- **Live 3D Screen Material Preview inside the Unity Inspector:** `[CustomPreview(typeof(Material))]` renders a real 3D studio room with live `GrabPass` + `_CameraDepthTexture`, `Animate` toggle, mouse orbit, and 3 room themes (`Cyber Room`, `Bright Studio`, `Night Abyss`).
- **Quest / Android Safety Strip + Out-of-the-Box `LYFX_ScreenFX_DragOnAvatar`:** Auto-strips PC-only Screen FX on Mobile/Quest builds; default `World Cyber Grid` + Depth Light assigned out of the box; custom inspectors with 1-click fixes.
- **Self-Contained BuiltIn Shaders (0 Pink VPM Materials) & VRChat SDK 3.5–3.10.6+ Compatibility.**

## Highlights
- **One Unified Shader (`lycor1s/LYFX`):** Switch between **3D Surface / Particles / Volumetric Raymarch / Geometry** and **Screen Space FX** at the top of the inspector (0% cross-pipeline GPU overhead).
- **35 Zero-If Modules & 71 Curated Presets** (`38 Screen + 33 Surface`), batched NDMF & VRCSDK Auto-Lock, 0 MB dead VRAM stripping.
- **VR Stereo Optical Lock (`_VRConvergenceDist`):** Eliminates HMD double vision on Black Hole Lens, Shockwaves, HUDs & Vignettes.
- **Free Mesh-Surface Particle Spawner, VRC Light Volumes 3.0 + Anti-Blotch GGX, AudioLink 3.1.2, Pure-C# GIF -> Flipbook & `.cube` LUT Baker, and 74 EN / JA / RU Guidebook Articles.**

## Requirements
- Unity `2022.3.22f1` (Built-in Render Pipeline)
- VRChat Avatars SDK `3.5+` (`3.10.3` and `3.10.6` tested)
- Optional (for 1-click Drag & Drop avatar toggles, World Drop & Auto-Lock): **NDMF** + **Modular Avatar**

## License
MIT License — 100% Free.
