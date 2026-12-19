# Workflows Library

Production workflows for specific kinds of video making or editing. Each workflow is a step-by-step method that runs on top of the framework in `docs/`.

## Available workflows

| Workflow | Use it for | Format | Content type | Status |
|---|---|---|---|---|
| [Reference Style Editing](reference-style-editing/README.md) | Learning an editing style from reference videos, then editing your own raw clips with it | Short-form | Talking Head | Draft |

## How workflows relate to the framework

- `docs/` defines the framework: the three choices (content type, format, platform) and the four layers.
- `workflows/` holds methods for a specific job. Each one says which layers it covers.
- `projects/` holds the actual videos made with a workflow.

## Adding a new workflow

1. Copy `_template/` to `workflows/<workflow-name>/` (lowercase, hyphens).
2. Fill in its `README.md`: purpose, layers covered, requirements, steps.
3. Add one file per step in `steps/`, and reusable forms in `templates/`.
4. Add a row to the table above.
5. Add an entry to `CHANGELOG.md`.

## Rules for workflows

- Write in your own words. If a workflow is inspired by someone else's method, credit them in a "Credits" section, and do not copy their text.
- Name a tool only after reading its README. Otherwise write **[TO CONFIRM]**.
- Each workflow must say which framework layers it covers.
