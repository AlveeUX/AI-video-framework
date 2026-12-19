# Workflow: Reference Style Editing

## Purpose

Learn the editing style of strong reference videos, write it down as a measurable rulebook (a "playbook"), and use that playbook with an AI agent to edit your own raw clips. Each finished video improves the playbook.

## When to use it

| Choice | Value |
|---|---|
| Format | Short-form (vertical) |
| Content type | Talking Head (the method can be adapted to others) |
| Platforms | Instagram Reels, TikTok, YouTube Shorts, Facebook Reels |

## Framework layers covered

| Layer | Covered by step |
|---|---|
| 01 Content Strategy | Your script and raw clip are inputs (not created here) |
| 02 Creative Planning | Steps 1-3: references, breakdown, playbook |
| 03 Video Production | Step 4: edit |
| 04 Platform Adaptation & Delivery | Step 4: render; Step 5: phone check |
| Measure and Learn | Step 5: review and update the playbook |

## Requirements

**Inputs**
- 3 to 5 reference videos from one creator whose format and topic match yours
- Your brand basics: colors (hex codes), fonts, logo, handle, and audience
- One raw clip of yours: vertical, good light, clean audio

**Tools**
- An AI agent that can read images and text (for example Claude Code)
- FFmpeg for cutting and rendering (`tools/setup-ffmpeg.md`)
- Remotion, or another code-based tool, for motion graphics (`tools/setup-remotion.md`)
- A speech-to-text tool that gives word-level timestamps **[TO CONFIRM]** tool choice
- A sound-effects library you have the rights to use
- Optional: face tracking and person cut-out **[TO CONFIRM]** tool choice

## Steps

| # | Step | File | Output |
|---|---|---|---|
| 1 | Choose reference videos | `steps/01-choose-references.md` | Reference log |
| 2 | Break the edit down | `steps/02-break-down.md` | One breakdown per reference |
| 3 | Write the playbook | `steps/03-write-playbook.md` | Style playbook |
| 4 | Edit your raw clip | `steps/04-edit-raw-clip.md` | Rendered video |
| 5 | Review and improve | `steps/05-review-and-improve.md` | Fixed video and updated playbook |

## Templates

| File | Used in step |
|---|---|
| `templates/reference-log.md` | 1 |
| `templates/breakdown.md` | 2 |
| `templates/playbook.md` | 3, 5 |

Copy the templates into your project folder (`projects/<project-name>/`). Do not fill them in here.

## Ethics and rights

- Study the editing only. Never re-upload another creator's footage, face, voice, music, or logo.
- Your video uses your own clips, your own brand, and assets you have the rights to.
- Describe your style as "inspired by" a creator, never as theirs.
- Keep downloaded reference videos out of the repo. The `.gitignore` already excludes video files.

## Credits

Inspired by the "Edit like any viral creator, without an editor" workflow shared by @namansoni.ai (Ship Without Code). This version is rewritten for this framework and is not affiliated with or endorsed by the original author.

## Status

Draft. Tool choices for speech-to-text, face tracking, and cut-out are **[TO CONFIRM]**.
