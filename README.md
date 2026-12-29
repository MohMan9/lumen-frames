<h1 align="center">lumen-frames</h1>

<p align="center">An Agent Skill for cinematic stills, storyboards, and video-generation prompts, with Chinese prompt templates and an HTML workspace.</p>

<p align="center">
  <img src="https://img.shields.io/github/stars/MohMan9/lumen-frames?style=social" alt="GitHub stars">
  <img src="https://img.shields.io/github/last-commit/MohMan9/lumen-frames" alt="Last commit">
  <img src="https://img.shields.io/github/issues/MohMan9/lumen-frames" alt="Open issues">
  <img src="https://img.shields.io/github/languages/top/MohMan9/lumen-frames" alt="Top language">
</p>

<p align="center">
  <img src="assets/fantasy-brand/fantasy-logo.png" alt="FANTASY logo" width="120">
</p>

## Table of contents

- [Introduction](#introduction)
- [What it does](#what-it-does)
- [Features](#features)
- [Quick start](#quick-start)
- [Usage](#usage)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## Introduction

lumen-frames mirrors the CINEMA DNA skill (`cinema-dna-21x9x3`), a director-style Agent Skill for planning cinematic image generation and video generation. Given a story sentence, a character, a scene, or a reference image, it works out camera position, staging, light, color, film texture, and shot-to-shot continuity, then delivers cinematic stills, triptych or nine-shot storyboards, and complete Chinese video prompts.

The skill handles creative judgment, prompt writing, and generation orchestration. Actual image or video output comes from whichever image or video backend your environment provides. The skill does not bundle models, API keys, or a video generation service.

## What it does

The skill focuses on the decisions behind a shot: why the camera stands where it does, what the characters are doing, how the space limits them, and what the next shot changes. Grain, shallow depth of field, and color are treated as supporting these relationships.

| Area | What the skill produces |
| --- | --- |
| Stills | Widescreen key frames designed from viewing position, light sources, and color distribution |
| Storyboards | Single frames, three-shot triptychs, or nine-shot boards that keep each source image separately editable |
| Video planning | Chinese prompts covering motion, camera path, light, sound, and continuity |
| Direction | Shot sizes, blocking, camera moves, and cut logic |
| Film look | Translation of look requests into light, color, grain, and material choices (no LUT or standalone filter engine is included) |

Prompt-only requests are supported: you can ask for shot plans and prompts without generating any media.

## Features

- **Three output modes:** single frame (1 widescreen image), triptych (3 shots plus one vertical triptych), and nine-shot (9 shots, 3 triptychs, and one 3x3 overview). Triptych is the default when no count is given.
- **Fixed Chinese prompt layout:** each video prompt follows nine sections, from clip task through to end state and limits.
- **Prompt structure checker:** rejects missing or empty sections, leftover placeholders, and English body text by default.
- **HTML workspace:** a self-contained page (no CDN) for viewing storyboards and prompts side by side, with copy and TXT download. It is not a video model and does not submit paid jobs.
- **Nine-shot composition scripts:** a Python + Pillow backend plus a PowerShell entry point for assembling existing shots into boards.
- **Seedance 2.5 focus:** the prompt guidance is tuned primarily for Seedance 2.5; other backends are adapted to their actual capabilities.
- **Storyboard rehearsal page:** a separate Beta 1 tool for arranging images and prompt groups, versioned apart from the skill (3.2.3).

The skill version documented upstream is **3.2.3**.

<details>
<summary>Full list of documented capabilities</summary>

- Continuity planning for characters, costumes, props, and space state
- Single-shot continuous video, multi-shot editing, per-shot generation, and extension of existing video (as described in the upstream prompt guidance)
- Camera vocabulary that separates dolly moves, pans, tilts, zooms, and focus pulls
- Reference-image role statements, so references are not treated as frames to crop from
- A rule that reference images are used for style and identity, not as literal frames
- Optional re-use of an approved first shot when repairing a board
- Single failed shots can be regenerated without redoing the rest of the board
- Ask-for-only-the-prompt mode, with no image generation

</details>

## Quick start

### 1. Get the repository

```bash
git clone https://github.com/MohMan9/lumen-frames.git
cd lumen-frames
```

### 2. Install the skill

The skill is designed to be installed into an Agent Skill-capable assistant. The upstream project documents this install path:

```bash
npx skills add dacnay816y62-hub/cinema-dna-21x9x3 --skill cinema-dna-21x9x3
```

Alternatively, copy the `SKILL.md` and supporting `references/`, `scripts/`, and `assets/` folders into your assistant's skill directory, following that assistant's skill rules. Keep the invocation name `cinema-dna-21x9x3`.

### 3. Try it

After installation, ask your assistant:

```text
使用 $cinema-dna-21x9x3。
把“清晨，一位旅人隔着车窗看见即将离开的家乡”设计成三个连续电影镜头。
先给完整中文提示词，写清导演构图、运镜、光线、胶片质感与镜头衔接。
```

## Usage

### Generate an HTML prompt workspace

Build the workspace from an existing storyboard task and its TXT prompts:

```bash
python scripts/build_prompt_html.py 任务目录/交付清单.json
```

The del
