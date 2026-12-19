# 04 - Thinking Process

Why the framework is shaped this way.

## 1. Split by question

Each file answers one question. Each file stays short, so an agent can load only what it needs.

## 2. Keep three choices apart

Content type, format, and platform change for different reasons. Mixing them would need a new structure for every combination.

## 3. Master first, variants second

Producing one master video and deriving the rest costs less than making each platform version from scratch.

## 4. Platform adaptation is its own layer

Format, captions, and timing are decided in Layer 04. The master does not need to carry every platform's rules.

## 5. Style-neutral and tool-neutral

The framework does not lock in a visual style or a tool. Skills and tools are added per project, so the framework stays reusable.

## 6. Tracking is separate from design

Tool status changes daily. Keeping it apart means the framework docs are not edited for every new tool.

## 7. Agent-neutral

Shared rules live in `AGENTS.md`, so the repo works with Claude Code, Codex, Cursor, and other agents.

## 8. Measure to close the loop

Publishing is not the end. Results from each video feed the next brief, so the framework improves with use.

## 9. Workflows are separate from the framework

The framework defines the structure. Workflows are reusable methods for specific jobs. New workflows can be added without changing the framework.
