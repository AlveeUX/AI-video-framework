# 03 - Architecture

## Three independent choices

Every project sets three things. Keep them separate.

| Choice | Examples | File |
|---|---|---|
| Content type | Advertisement, Documentary, Explainer | `docs/02-content-types.md` |
| Format | Short-form, mid-form, long-form | `docs/05-video-formats.md` |
| Platform | YouTube, Facebook, Instagram, TikTok | `docs/01-platforms.md` |

## Four layers

Each layer takes the output of the one before it.

| Layer | Name | Steps | Output |
|---|---|---|---|
| 01 | Content Strategy | Topic → Research → Story → Script | Approved script |
| 02 | Creative Planning | Scene → Storyboard → Visual Direction → Assets | Shot list and asset list |
| 03 | Video Production | AI Generation → Editing → Motion → Sound → Post-production | Master video |
| 04 | Platform Adaptation & Delivery | Aspect Ratio → Resolution → Captions → Platform Variants → Export | One file per platform variant |

After publishing, results are measured and fed back into the next brief (see `docs/workflows/measure-and-learn.md`).

Details for each layer are in `docs/layers/`. Workflows that cross layers are in `docs/workflows/`.
