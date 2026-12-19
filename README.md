# AI Video Production Framework

A platform-agnostic framework for producing AI-assisted videos for YouTube, Facebook, Instagram, TikTok, and other platforms.

It covers every kind of video work: generation, editing, motion, sound, and repurposing. It is not tied to one visual style, one AI model, or one editor.

**Core rule:** one master video can be published on every platform, but it is not made the same way for each one. Each platform gets its own adaptation.

## Quick start

1. Download this repo as a ZIP from GitHub (Code > Download ZIP) and extract it, or clone it with Git.
2. Open the folder in Cursor (File > Open Folder).
3. Install the two starter tools:
   - FFmpeg: see `tools/setup-ffmpeg.md`
   - Remotion: see `tools/setup-remotion.md`
4. Open the Cursor terminal and start your AI agent (for example, run `claude` for Claude Code).
5. Ask the agent to read `AGENTS.md`, pick a workflow from `workflows/README.md`, and start a new project from `projects/_template/`.

## Reading order

1. `docs/00-overview.md`: purpose and scope
2. `docs/01-platforms.md`: platforms and how they differ
3. `docs/02-content-types.md`: content types, kept separate from platforms
4. `docs/03-architecture.md`: three choices and four layers
5. `docs/05-video-formats.md`: short, mid, and long-form skeletons
6. `docs/06-ai-generation-types.md`: how AI generation tools differ
7. `docs/07-editing-skills.md`: skills to learn
8. `docs/workflows/master-workflow.md`: idea to export, end to end
9. `docs/workflows/measure-and-learn.md`: metrics after publishing

## Working with AI agents

| File | Read by |
|---|---|
| `AGENTS.md` | Shared rules. Codex, Cursor, and other agents that follow the AGENTS.md convention read it. |
| `CLAUDE.md` | Claude Code. It imports `AGENTS.md` and adds Claude-specific notes. |

Agents that use another file name (for example `GEMINI.md`) can be pointed to `AGENTS.md` in their own settings.

## Folder map

| Path | What it holds |
|---|---|
| `docs/` | Framework design: platforms, content types, formats, layers, AI generation types, skills, workflows |
| `tools/` | Tool map and setup guides for the starter tools |
| `tracking/` | Tracked repos with status, plus a daily log |
| `workflows/` | Step-by-step production workflows; see `workflows/README.md` |
| `projects/` | One folder per video project; copy `_template/` to start |

## Adding skills and tools

The framework is style-neutral on purpose. Add style-specific skills or tools (for example, an animation style) per project when you need them, and record them in `tracking/`.

## Updates

This repo is updated over time with new workflows. See `CHANGELOG.md` for what changed.

## Tracking

- `tracking/repos.md` lists repos collected for evaluation. All start as `Not evaluated`.
- `tracking/daily-log.md` starts empty. Add one line per action as you test tools.

## License

No license has been chosen yet. Add a `LICENSE` file before publishing if you want others to reuse this work.
