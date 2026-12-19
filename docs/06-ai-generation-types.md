# 06 - AI Generation Types

A way to classify AI video generation tools. Use it to pick the right tool for a shot.

Model examples are listed only where the project README was reviewed. Models change fast; check each project's current README and license before use.

## 1. By input

| Type | What it does |
|---|---|
| Text-to-Video (T2V) | Generates a scene from a written prompt |
| Image-to-Video (I2V) | Animates a starting image, or moves between a first and last frame |
| Video-to-Video (V2V) | Transforms an existing clip: style, lighting, motion, or plain-language edits |
| Audio-to-Video (A2V) | Drives motion and timing from an audio track or voiceover |
| Reference-to-Video (R2V) | Combines character sheets, product images, reference clips, and audio to keep identity and style consistent |

Reviewed examples: Wan 2.2 (T2V, I2V, speech-to-video), LTX-2 (T2V, I2V, audio-to-video), CogVideoX (T2V, I2V).

## 2. By output

| Type | What it means |
|---|---|
| Video only vs. audio and video | Some models output silent clips; others generate synced sound in the same pass (LTX-2 does) |
| Single-shot vs. multi-shot | One continuous take, or a sequence of connected shots with consistent characters |
| Extension and upscaling | Extending a clip's length, or raising a draft to a higher resolution |

## 3. By architecture and compute

| Type | What it means |
|---|---|
| Diffusion Transformers (DiT) | The main architecture in current open models (for example LTX-2 and HunyuanVideo) |
| Older latent video diffusion | Earlier approaches, still used in lighter local workflows |
| Draft vs. full checkpoints | Fast, low-cost versions for iteration; heavy versions for final renders (for example LTX-2 distilled vs. full) |

## 4. By deployment and license

| Category | How it works | Reviewed examples |
|---|---|---|
| Closed, hosted | Runs on the vendor's servers through an app or API. No local GPU, no weight access. | [TO CONFIRM] add examples after review |
| Open weights, permissive | Weights can be downloaded, hosted, and fine-tuned under a permissive license | Wan 2.2 (Apache 2.0), CogVideoX-2B (Apache 2.0) |
| Open weights, custom license | Weights can be downloaded, but a project-specific license sets the terms | LTX-2.5 (LTX-2.x Community License), CogVideoX-5B (CogVideoX License) |

Always read the full license before commercial use.
