# dl-level-design · Dancing Line Level Design

[简体中文](README.md) | English

A skill for AI assistants to design, refine, and review *Dancing Line*-style 3D rhythm levels—from music, MVs, or rhythm charts to concept frames, local reworks, player-perspective reviews, and section-by-section production in Blender, Unity, or the web.

> This repository provides workflow rules and reference guides for AI assistants. It **does not include a runnable game project or Unity template**. Even without an AI assistant, you can read `references/` directly as a level design and self-review handbook.
>
> *Note: `SKILL.md` and the reference guides are written in Chinese; modern AI assistants can read them directly and collaborate with you in English.*

## What Problems It Solves

When general-purpose AI assistants build *Dancing Line* fan-made levels, they often break core game feel—sending the line up ramps or stairs, turning mid-air, drawing trails while falling, turning charts into strict timing-window kill zones, repeating the same reskinned zigzag path with swapped corner props, locking the camera to a flat orthographic view, or dumping an entire level into one uneditable `.blend` file. This skill codifies hard-won level-making lessons into enforceable rules:

- **Respects core gameplay and spatial physics**: Defaults to instant-turn input and spatial collision rules—the square-section line trail extends only while grounded, stops immediately upon falling (only the line head drops), ignores mid-air turns without input buffering, uses strict 90° turns in world space (with the pyramid finale convergence as the sole exception), and handles elevation climbs via jumps rather than stairs or slopes. Charts serve as pacing and Autoplay references, not timing-window judges or auto-snap rails (gameplay variants can be explicitly declared up front).
- **Scale-calibrated concept art and blind sight-reading checks**: Generates style-consistent, spatially continuous concept frames section by section, calibrating road widths, clearances, and screen proportion against the standard line width `1 W` (compositing projected line geometry separately when image models distort proportions). Reviews hide future path guides and markers to test whether a first-time player can read the next turn from the gameplay camera.
- **Prevents reskinning, static cameras, and animation clipping**: Forces genuinely distinct design directions for similar musical sections or references; prioritizes terrain, mechanisms, and scenery to define navigable space rather than swapping props on corners; requires perceptible camera angle, FOV, and distance progression; and verifies pivots, supports, and clearances across entire animation cycles.
- **Modular standalone assets and section-by-section sign-off**: Confirms how strictly concept frames should be reproduced before production begins; forbids packing a whole level into a single `.blend` file, requiring standalone modular assets with retained source files and per-instance scene assembly in the target engine; moves to the next section only after the current section passes review, avoiding full-level rework.
- **Continuous 6-dimension review from a human player's perspective**: Evaluates Theme & Art Direction, Set Dressing & Visual Organization, Obstacles & Interaction, Spatial Experience & Section Flow, Timing & Audiovisual Sync, and Technical Execution & Delivery throughout production. Autoplay may be used for long regression runs, but reviews must judge readability and fairness as a real manual player, clearly separating design feasibility, in-engine testing, and user sign-off.

## Use Cases & Suggested Inputs

| Stage | Suggested Inputs (as available) | What the Assistant Produces |
|---|---|---|
| **New level pitch & concept frames** | Music track, theme or mood notes; optionally lyrics, MV, or rhythm chart / route data | Audio-visual timeline alignment, section breakdown, divergent directions, and scale- & sight-reading-checked concept frames |
| **Reworking an existing section** | Clips or screenshots of the target section, current pain points, assets or routes that must stay | Root-cause diagnosis against conditional anti-patterns, structurally distinct rework options, and updated concept frames |
| **Greybox / gameplay / video review** | Gameplay capture, design deck, or work-in-progress project, plus target difficulty & rules | Structured report using the [6-dimension review template](assets/review-report.md), flagging sight-reading risks and actionable trade-offs |
| **3D modeling & engine assembly** | Approved concept frames, target engine and platform constraints (Unity, web, etc.) | Standalone `.blend` and exported asset list, per-instance scene & animation setup, and section sign-off logs |

You don't need an MV or a finished chart to start—a music file or core idea is enough. Share whatever you already have, and the assistant will only ask for missing constraints that actually affect decisions.

## Collaboration Flow

The skill keeps the assistant on clear rails so it won't rush ahead or break your project:

1. **Establish a brief**: Align on gameplay rules (classic vs. variant), reference intent (faithful recreation / mood translation / original), geometric & shading style, and target platform.
2. **Concept before production**: Break the track into sections, generate concept frames, and pass scale and blind sight-reading checks—fixing visual flaws in concept art rather than waving them off as "we'll fix it in 3D."
3. **Confirm reproduction fidelity before building**: Even after you approve concept frames, the assistant asks whether to replicate them strictly or keep the style while adjusting layouts for playability.
4. **Build and sign off section by section**: Each section is modeled as standalone assets, assembled per instance in-engine, self-reviewed, and paused for your approval before starting the next section (no unrequested human character modeling, and no "reduce motion" UI toggles to mask design issues).

## Installation & Usage

No GitHub login required. Pick the user-level or project-level Skills directory supported by your AI assistant (paths vary by tool, e.g. `.agents/skills/` or your assistant's `skills/` directory). If a customized skill with the same name already exists there, keep it and install into a different location.

**Option 1: Git** — From your chosen Skills directory, run:

```sh
git clone https://github.com/Hatcat-debug/dl-level-design.git
```

**Option 2: ZIP download** — [Download the `main` branch ZIP](https://github.com/Hatcat-debug/dl-level-design/archive/refs/heads/main.zip), extract it, rename `dl-level-design-main` to `dl-level-design`, and move it into your chosen Skills directory.

Verify that the files sit directly under `dl-level-design` without an extra nested folder:

```text
dl-level-design/
├── SKILL.md
├── references/
└── assets/
```

Refresh your assistant's skill list or start a new session, then invoke `dl-level-design` explicitly. If your assistant can read local files but does not auto-discover skills, point it directly to [SKILL.md](SKILL.md) and let it open the linked reference docs as needed.

## Example Prompts

**1. New level breakdown & concept art**

> Use `dl-level-design` to analyze the first 30 seconds of this track. Have the player weave between sandbars and cross onto a suspension bridge at the climax. Start with a section plan and concept frames, verify that the next turn reads clearly, and hold off on 3D modeling.

**2. Reworking a flat section**

> Use `dl-level-design` to diagnose my gameplay clip from 0:45 to 1:10. Right now it feels like a single zigzag path with rocks swapped at corners and a stiff camera. Keep the Low Poly style and give me two structurally different rework directions.

**3. Manual-player review**

> Use `dl-level-design` to run a 6-dimension review on this gameplay video. The level follows classic *Dancing Line* rules—focus on first-time sight-reading, line width proportion under the low camera, and whether any animations obstruct upcoming turns. Don't edit the project yet.

**4. Section-by-section 3D production**

> Use `dl-level-design` to start building Section 1 from the approved concept frame. Preserve the visual style and key composition, while allowing minor clearance tweaks for playability. Create standalone `.blend` assets, assemble them per instance in Unity, and stop for my sign-off once Section 1 is ready.

## Tooling Requirements

- **Design, chart analysis & review only**: No extra tooling needed—just use your audio, screenshots, or recordings.
- **Concept image generation**: When generating concept frames, the assistant checks your environment first and asks your preference if suitable tools are missing:
  - **Local generation**: Start with the [Kano Launcher & ComfyUI one-click setup video (Bilibili, Chinese)](https://www.bilibili.com/video/BV1TwS4zhEkp), then configure models and workflows via the [ComfyUI Krea 2 tutorial](https://docs.comfy.org/tutorials/image/krea/krea-2); for manual setup, see the [official Krea 2 repository](https://github.com/krea-ai/krea-2).
  - **Cloud generation**: Use an image service you approve, supplying references or importing generated frames as needed.
  - **Bring your own images**: No tool integration required—the assistant outputs per-section prompts, aspect ratios, style baselines, and spatial constraints so you can generate or draw frames in your preferred tool and send them back for the same review.
- **3D modeling & in-engine build**: Only needed when entering 3D production—use Blender (GUI, Blender MCP, or scripts) and your target engine (Unity, web, etc.). Visual and gameplay sign-off always relies on real-time renders in the target engine.

## Repository Contents

| File | Description |
|---|---|
| [SKILL.md](SKILL.md) | Entry point: 16 mandatory design rules, core principles, and task-based doc index |
| [references/design-workflow.md](references/design-workflow.md) | End-to-end workflow from brief, audio-visual sync, and concept divergence to modular 3D delivery |
| [references/concept-review.md](references/concept-review.md) | `1 W` proportion calibration, separate line projection compositing, blind sight-reading views, and revision loop |
| [references/spatial-development.md](references/spatial-development.md) | Developing long sections, crafting transitions, and managing intentional motif callbacks |
| [references/reference-study.md](references/reference-study.md) | Video reference breakdown guide and official level studies (*Dream of Sky*, *All About Us*, *The Earth*, *The Ugly Duckling*) |
| [references/anti-patterns.md](references/anti-patterns.md) | Conditional anti-pattern catalog: when a technique fails vs. when it works |
| [references/review-rubric.md](references/review-rubric.md) | 6-dimension scoring criteria, default weights, evidence tiers, and pass thresholds |
| [assets/review-report.md](assets/review-report.md) | Ready-to-use 6-dimension review report and section sign-off log template |
