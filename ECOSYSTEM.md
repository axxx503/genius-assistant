# Ecosystem Directory — Upstream Open-Source Projects

**English** | [العربية](docs/ar/ECOSYSTEM.ar.md)

This directory catalogs all official open-source repositories referenced by **Genius Assistant**. External projects remain hosted at their original upstream repositories and are governed by their respective licenses.

---

## Core Upstream Projects

| Project | Author / Source | Official Repository | Practical Role | License |
| :--- | :--- | :--- | :--- | :--- |
| **ArtCraft Launcher / Suite** | `storytold` | [craft-launcher](https://github.com/storytold/craft-launcher) | Creative desktop suite launcher & MCP bridge | `MIT / Apache-2.0` |
| **EffectCraft** | `storytold` | [effectcraft](https://github.com/storytold/effectcraft) | Non-destructive motion graphics, VFX & compositing app | `MIT / Apache-2.0` |
| **ArtCraft Skills** | `midasmatterhorn` | [artcraft-skills](https://github.com/midasmatterhorn/artcraft-skills) | Specialized AI agent skills for ArtCraft apps | `MIT` |
| **Habibi-TTS** | `SWivid` | [Habibi-TTS](https://github.com/SWivid/Habibi-TTS) | Realistic Arabic speech synthesis (MSA & dialects) | `MIT` (code), `Apache-2.0` (MSA/dialects), `CC-BY-NC-SA-4.0` (Unified/SAU/UAE) |
| **Qwen3-TTS Arabic** | `VadzimBelski-ScienceSoft` | [Qwen3-TTS-streaming-arabic](https://github.com/VadzimBelski-ScienceSoft/Qwen3-TTS-streaming-arabic) | Bilingual Arabic + English technical speech synthesis | `Apache-2.0` |

---

## Real SFX & Audio Sync (VO + SFX Only — Zero BGM)

This optional 3-stage pipeline brings copyright-safe, frame-accurate sound design into non-destructive **EffectCraft** timelines while strictly maintaining the **VO + SFX only** rule (no background music):

1. **Discover CC0 SFX via API (`WordPress/openverse`):** Search public-domain (`CC0`) real sound effects directly through the Openverse REST API without cloning the monorepo, protecting creator videos from YouTube copyright claims or attribution requirements.
2. **Evaluate & Select Best Candidate (`Leonxlnx/earshot` — Optional):** Compare, rank, and inspect candidate SFX clips (or synthesize missing UI/foley cues) using Earshot's evaluation toolkit.
3. **Frame-Accurate Timeline Placement (`Clipwing/skills` — Optional Reference):** Align selected SFX hits to exact animation keyframes on independent non-destructive audio layers in **EffectCraft** (strictly adapted for **VO + SFX only**, never adding background music).

| Project | Author / Source | Official Repository | Practical Role | License |
| :--- | :--- | :--- | :--- | :--- |
| **Openverse Audio API** *(API Only)* | `WordPress` | [openverse](https://github.com/WordPress/openverse) | REST API search for public-domain (`CC0`) sound effects without local cloning | `MIT` (code) / `CC0` (audio filter) |
| **Earshot** *(Optional)* | `Leonxlnx` | [earshot](https://github.com/Leonxlnx/earshot) | Audio evaluation, ranking, comparison & procedural SFX toolkit (optional `[listen]` extra uses local CLAP/AudioSet models) | `MIT` |
| **Clipwing Real SFX** *(Optional Ref)* | `Clipwing` | [skills/real-sfx](https://github.com/Clipwing/skills/tree/main/skills/real-sfx) | External reference for frame-accurate SFX cue alignment & verification (VO + SFX only) | `No explicit LICENSE` (check upstream; bundled `uisfx` is `CC0`) |

---

## Virality & Content Retention Analytics *(Optional)*

Combine audiovisual pacing diagnostics with hook psychology and copy/SEO evaluation before editing or publishing:

| Project | Author / Source | Official Repository | Practical Role | License |
| :--- | :--- | :--- | :--- | :--- |
| **AI Virality Predictor** *(Optional)* | `123angmish` | [ai-virality-predictor](https://github.com/123angmish/ai-virality-predictor) | ML & computer-vision analyzer for hook motion, cut pacing, audio energy & platform fit (Shorts / TikTok / Reels) | `MIT` |
| **AI Viral Prediction Tool** *(Optional Ref)* | `danilobatson` | [ai-viral-prediction-tool](https://github.com/danilobatson/ai-viral-prediction-tool) | Content psychology & creator-metrics virality app (standalone app uses optional Gemini / LunarCrush API keys) | `No explicit LICENSE` (check upstream) |

---

## Optional Modules & Reference Indexes

| Project | Author / Source | Official Repository | Practical Role | License |
| :--- | :--- | :--- | :--- | :--- |
| **Bang Motion** *(Optional)* | `bangtutorial` | [bang-motion](https://github.com/bangtutorial/bang-motion) | Code-driven HTML / CSS / GSAP / Three.js motion graphics | `MIT` |
| **Claude Drawing Skill** *(Optional)* | `cloveric` | [claude-drawing-skill](https://github.com/cloveric/claude-drawing-skill) | Procedural Python / Pillow illustration generator | `MIT` |
| **Baidu Unlimited-SVG** *(Optional)* | `baidu` | [Unlimited-SVG](https://github.com/baidu/Unlimited-SVG) | Post-generation raster-to-SVG complement converting PNG/JPG images, logos & icons into clean scalable SVG vectors for EffectCraft & Bang Motion (not a full image-generation replacement) | `MIT` |
| **Rigby2D** *(Optional)* | `jaisurya-dev-art` | [rigby2d](https://github.com/jaisurya-dev-art/rigby2d) | 2D skeletal character/mascot rigging (`AutoRig` from layered PSD/SVG, 2.5D turns, IK/physics, lip-sync, MCP & CLI) exporting transparent WebM/PNG layers into EffectCraft | `MIT OR Apache-2.0` |
| **Explainer-Video Topic** *(Ref)* | GitHub Community | [explainer-video](https://github.com/topics/explainer-video) | Curated GitHub topic of open-source video & motion tools | Various (`MIT / Apache-2.0`) |
