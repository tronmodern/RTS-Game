<div align="center">

# OYMYAKON — Space RTS & Orbital Base-Builder

**Grimdark Narrative Sci-Fi Real-Time Strategy (Unity 6 · URP)**  
*Portfolio case study in AI-Assisted Production Management, Cross-Discipline Orchestration & Visual Polish*

<p>
  <a href="README.md">🇷🇺 Русский</a> &nbsp;|&nbsp; <b>🇬🇧 English</b>
</p>

<p>
  <img src="https://img.shields.io/badge/Engine-Unity%206%20(URP%20Forward%2B)-111111?style=flat-square&logo=unity" alt="Unity 6 URP"/>
  <img src="https://img.shields.io/badge/Role-AI%20Manager%20%2F%20Product%20Lead-b86b24?style=flat-square" alt="AI Manager"/>
  <img src="https://img.shields.io/badge/Graphics-Custom%20HLSL%20%26%20PBR-2f3e4e?style=flat-square" alt="Custom HLSL"/>
  <img src="https://img.shields.io/badge/Pipeline-Blender%20%E2%86%92%20Unity%20LOD-4a3828?style=flat-square" alt="Blender to Unity"/>
  <img src="https://img.shields.io/badge/Status-Active%20WIP-3a5a40?style=flat-square" alt="WIP"/>
</p>

<img src="media/hero_overview.gif" alt="Oymyakon — Orbital base overview around the Home Star, Dyson Rings and 3D diegetic HUD" width="100%"/>

</div>

---

## Project Overview

**Oymyakon** is an atmospheric 3D real-time space strategy game centered on orbital base construction around a colossal star, perimeter defense against hostile civilizations, and deep-space signal interception.

This repository serves as a **portfolio showcase for an AI Manager / AI Production Lead role**. Rather than publishing source code, it demonstrates how disciplined AI orchestration — combining product vision, structured technical specifications, multi-agent execution, profiling, and automated visual QA — enables a solo creator to elevate a raw prototype into a cohesive, atmospheric 3D game.

> *Note: This repository is a visual showcase and case study only; active game source code is maintained in a private main repository.*

---

## Visual & Production Evolution: Before → After

A direct look at what structured **AI-assisted production management** (art direction, custom shader R&D, headless 3D asset pipelines, and iterative visual QA) achieved over the initial prototype:

<table>
  <tr>
    <th width="50%">Early Prototype (Primitives)</th>
    <th width="50%">Current Build (URP + 3D HUD + PBR)</th>
  </tr>
  <tr>
    <td><img src="images/photo_2026-08-01_17-12-35.jpg" alt="Early Unity prototype" width="100%"/></td>
    <td><img src="media/hero_banner.jpg" alt="Current URP showcase" width="100%"/></td>
  </tr>
  <tr>
    <td><sub>Flat unlit star sphere, basic ring meshes, and grey primitive blocks (<a href="https://www.youtube.com/watch?v=FG9L2SGI-yo">archived prototype video</a>).</sub></td>
    <td><sub>Optimized solar furnace with eclipsed corona rays, 4K PBR Dyson rings, physical orbital scrap conduits, GPU micro-dust, and a cohesive 3D diegetic HUD.</sub></td>
  </tr>
</table>

---

## Core Systems & Live Gameplay

### 1. Solar Atmosphere, Megastructures & Diegetic 3D HUD

<div align="center">
  <img src="media/star_proximity.gif" alt="Hold-Alt tactical overlay and close-up flyby toward the star and Dyson rings" width="92%"/>
</div>

- **Optimized Solar Furnace & Ring Eclipses**: Multi-layered boiling surface shader paired with volumetric corona rays broken by rotating 4K Dyson rings.
- **Colossal Scale & Proximity Feedback**: Approaching the star and rings drives escalating thermal edge-heat distortion, riveted high-frequency camera vibration, and coupled HUD chassis tremor (calmly attenuated when inspecting the Dyson Station).
- **Iron Pulse 3D Diegetic HUD**: Rendered on a shared overlay camera — featuring a plasma-charging solar manifold, analog radar terminal, and Nixie-tube mechanical resource rack whose lighting reacts dynamically to star heat and base assaults.
- **Minimalist Tactical Overlay (`Hold Alt`)**: Single-draw-call geometric corner brackets for instant orbital readability with zero text clutter and analytic star occlusion.

---

### 2. Automated 3D Asset Pipeline, Station Progression & Custom PBR

<div align="center">
  <img src="media/radar_upgrades.gif" alt="Nabat Radar Station instant L1 -> L2 -> L3 upgrade and synchronized LOD animation" width="92%"/>
</div>

- **Headless Blender → Unity Pipeline**: Python automation packs shared 2K PBR maps (embedding baked ambient occlusion into the `G` channel of `MetallicSmoothness` at **zero extra VRAM cost**), switches working UV layers, merges `LOD0` draw calls from ~20 down to 3–5, and preserves animated rig pivots across all 3 LODs (`LOD0 / LOD1 / LOD2`).
- **Seamless Multi-Tier Upgrades (`L1 → L2 → L3`)**: Upgrading the *Nabat* Radar Station immediately transitions the 3D structure while preserving live azimuth/dish rotation angles synchronously across all LOD tiers.
- **Custom `SpaceStationPBR` Shader**: Physically grounded star illumination and baked crevice AO with zero skybox Fresnel contour washout.
- **Physical Orbital Conduits**: Procedural weathered-steel highway spans linking orbital stations without rebuilding existing routes, breaking apart dynamically when anchor structures are destroyed.

---

### 3. Dynamic 3D Space Combat & Iterative Enemy AI

<div align="center">
  <img src="media/space_combat.gif" alt="Dynamic 3D space combat between hostile fighters and orbital defense turrets" width="92%"/>
</div>

- **Rapid AI Behavior R&D**: Multiple enemy flight & combat profiles were prototyped, evaluated, and archived (3D obstacle avoidance, aggressive attack banking before/during/after firing passes, modular tactics per civilization).
- **Orbital Defense & Multi-Cell Construction**: Laser, Plasma, and Railgun defense turrets, magnetic station targeting, `2×2` radial footprint grid placement, and holographic construction sweeps.
- **Live Assault Feedback**: Enemy attacks cast dynamic crimson emergency lighting and aged-wiring voltage dips across the 3D HUD hardware.

---

### 4. Diegetic 3D Signal Terminal & Narrative Telemetry Decay

<div align="center">
  <img src="media/dialogue_terminal.gif" alt="3D analog signal interception terminal opening sequence" width="92%"/>
</div>

- **Analog 3D Dialogue Terminal**: Heavy riveted iron chassis with animated pneumatic arms, CRT phosphor boot sequence, retractable side screens with live typewriter telemetry, and physical steel lever interaction.
- **Narrative Defeat Progression**: Rather than an abrupt Game Over popup, a hybrid station-count + total-HP curve progressively introduces CRT scanline static and destruction shocks until total signal blackout when the final structure falls.

---

## Visual Detail Gallery

<table>
  <tr>
    <td width="50%">
      <img src="media/solar_closeup.jpg" alt="Close-up of Dyson rings and solar prominence" width="100%"/><br/>
      <sub><b>Dyson Rings & Solar Prominence</b> — colossal scale, occlusion, and warm bounce light across the 3D HUD.</sub>
    </td>
    <td width="50%">
      <img src="media/tactical_overlay.jpg" alt="Hold-Alt minimalist tactical overlay" width="100%"/><br/>
      <sub><b>Hold-Alt Tactical Brackets</b> — zero-clutter orbital station awareness on demand.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="media/nabat_closeup.jpg" alt="Nabat Radar Station PBR close-up" width="100%"/><br/>
      <sub><b>Nabat Radar Station (SpaceStationPBR)</b> — honest star lighting and baked crevice AO on intricate pipe geometry.</sub>
    </td>
    <td width="50%">
      <img src="media/defeat_interference.jpg" alt="Narrative CRT interference under critical base damage" width="100%"/><br/>
      <sub><b>Critical Telemetry Interference</b> — atmospheric visual storytelling as base defenses collapse.</sub>
    </td>
  </tr>
</table>

---

## AI Management & Production Methodology

This project demonstrates **practical AI Management** beyond ad-hoc prompting — treating AI tools as a structured, verifiable cross-disciplinary production team:

| Capability | Practice Applied | Measurable Impact |
| :--- | :--- | :--- |
| **Spec Writing & Task Decomposition** | Translating subjective creative goals (grimdark atmosphere, visual weight, narrative tension) into strict technical specs, constraints, and rollback anchors | Predictable multi-step delivery with clean architectural continuity |
| **Cross-Discipline AI Orchestration** | Directing C# gameplay engineering, custom URP HLSL shaders, headless Blender Python asset scripts, 2D/3D UI, and enemy AI under a unified art direction | End-to-end multi-discipline delivery executed by one lead |
| **Hypothesis-Driven R&D** | Rapidly testing variations (5 Dyson material presets, 3 enemy combat AI profiles, shader optimization tiers), archiving viable options, and rolling back regressions immediately | Compressed visual & gameplay R&D cycles from days to minutes |
| **Performance Governance & Profiling** | Enforcing GPU/VRAM budgets: replacing expensive procedural star noise with optimized texture+VFX hybrids, consolidating HUD cameras, 3-tier LODs, and off-base culling | High visual fidelity without GPU bottlenecks or VRAM bloat |
| **Human-in-the-Loop Automated QA** | Driving live Unity Play Mode verification scripts, inspecting before/after captures, and gating every iteration on zero console errors | Production-grade reliability and visual consistency across releases |

---

## Tech Stack

- **Engine & Rendering:** Unity 6 (`6000.7`), Universal Render Pipeline (URP Forward+), Post-Processing Volume, Custom Render Graph Feature (`SilhouetteOutlineFeature`)
- **Engineering & Shaders:** C#, HLSL (custom PBR, solar plasma furnace, screen thermal heat, CRT interference, silhouette outlines)
- **3D & Pipeline Automation:** Blender 5 (headless Python API for LOD0/1/2 export, UV remapping & ORM/AO texture packing), FBX / 2K–4K PBR
- **Workflow & QA:** Git, automated Unity Editor / Play Mode verification & visual capture
