# Step 4 - Edit Your Raw Clip

**Goal:** turn your raw clip into a finished video by following the playbook. The agent plans the edit, but every part of the plan still has to be built and rendered.

## Six jobs, in order

| # | Job | What happens | Tool |
|---|---|---|---|
| 1 | Transcribe | Every word with its exact time | Speech-to-text with word timestamps **[TO CONFIRM]** |
| 2 | Cut | Remove retakes, false starts, and dead air, using the audio | FFmpeg |
| 3 | Plan | The agent checks each line against the playbook: zoom, graphic, B-roll, or sound | AI agent |
| 4 | Build | Make each graphic and animation, timed to its word | Remotion or another code-based tool |
| 5 | Sound | Place each effect on the frame where it lands | Sound library |
| 6 | Render | Export at 1080 x 1920, then watch it on a phone | FFmpeg or Remotion |

Approve the cut (job 2) and the plan (job 3) before building.

## Common problems

- Captions a few frames off the words.
- Graphics covering the face or cut off on a phone screen.
- Too many sound effects, or the wrong ones.
- The plan drifting away from the playbook in longer videos.

## Done when

You have a rendered vertical video and have watched it on a phone.
