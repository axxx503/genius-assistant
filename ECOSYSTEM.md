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

---

## Nano Banana / Nano Banana Pro Prompt & Production Hub *(Optional)*

| Project | Author / Source | Official Repository | Practical Role | License |
| :--- | :--- | :--- | :--- | :--- |
| **Awesome Nano Banana Pro Prompts** | `YouMind-OpenLab` | [awesome-nano-banana-pro-prompts](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts) | 10,000+ curated Nano Banana Pro prompts with preview images (16 languages) | Check upstream `LICENSE` |
| **Awesome NanoBanana Pro Guide** | `ZeroLu` | [awesome-nanobanana-pro](https://github.com/ZeroLu/awesome-nanobanana-pro) | Prompt engineering patterns & creative Nano Banana Pro examples | `MIT` |
| **Nano Banana Pro Prompts Recommend** | `YouMind-OpenLab` | [nano-banana-pro-prompts-recommend-skill](https://github.com/YouMind-OpenLab/nano-banana-pro-prompts-recommend-skill) | Smart AI skill recommending prompts by use case & style | No explicit `LICENSE` |
| **NB3 Pixel Character Craft** | `cayden970207` | [nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) | True-pixel 2D character sprites (12 studio styles + 2-bone IK) | Check upstream `LICENSE` |
| **TerraBanana** | `xikhar` | [terrabanana](https://github.com/xikhar/terrabanana) | Browser tool turning 2D painted layouts into 3D terrain concepts | No explicit `LICENSE` |
| **Nano Banana 3 Live2D Rig** | `fanhhh1103` | [nano-banana-3-live2d-rig](https://github.com/fanhhh1103/nano-banana-3-live2d-rig) | WebGL2 Live2D rig viewer & 25-part RGBA extractor for PhotoCraft / Rigby2D | `MIT` |
| **Nano Banana Render** | `Kovname` | [nano-banana-render](https://github.com/Kovname/nano-banana-render) | Cloud AI render engine & video pipeline for Blender 4.5–5.2 (up to 8K) | `GPL-3.0` |
| **NanoBanana PPT Skills** | `op7418` | [NanoBanana-PPT-Skills](https://github.com/op7418/NanoBanana-PPT-Skills) | AI-generated PPT slides, visuals & smart transitions | No explicit `LICENSE` |
| **RedInk** | `HisMax` | [RedInk](https://github.com/HisMax/RedInk) | One-sentence Nano Banana Pro image-and-text carousel generator | Check upstream `LICENSE` |
| **Oneshot Hero Landing Pages** | `nroadley` | [Creating-Oneshot-Hero-Landing-Pages](https://github.com/nroadley/Creating-Oneshot-Hero-Landing-Pages) | Antigravity skill for video-driven parallax hero landing pages | `MIT` |
| **StoryGen-Atelier** | `0xsline` | [StoryGen-Atelier](https://github.com/0xsline/StoryGen-Atelier) | AI storyboard & Veo transition clip studio feeding FilmCraft / EffectCraft | `Apache-2.0` |
| **Visual Skills** | `smixs` | [visual-skills](https://github.com/smixs/visual-skills) | AI film director skills (Murch dramaturgy, blocking, montage & prompt syntax) | `CC-BY-4.0` |

---

## Agent Engineering, Planning Loops & Knowledge Graphs *(Optional)*

| Project | Author / Source | Official Repository | Practical Role | License |
| :--- | :--- | :--- | :--- | :--- |
| **Graphify** | `Graphify-Labs` | [graphify](https://github.com/Graphify-Labs/graphify) | Converts codebases, docs, schemas & PDFs into a queryable knowledge graph | `Apache-2.0` |
| **Addy Osmani Agent Skills** | `addyosmani` | [agent-skills](https://github.com/addyosmani/agent-skills) | Production-grade spec-driven planning & verification agent skills | `MIT` |
| **Ralph Loop Extension** | `gemini-cli-extensions` | [ralph](https://github.com/gemini-cli-extensions/ralph) | Bounded iterative self-correction loops for quality convergence | `Apache-2.0` |
| **Antigravity Sample Skills** | `rominirani` | [antigravity-skills](https://github.com/rominirani/antigravity-skills) | Reference Google Antigravity skills & workflow automation patterns | No explicit `LICENSE` |
