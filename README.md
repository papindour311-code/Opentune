# Opentune — The Chronicles of Aetheria

Music for the AI anime series **The Chronicles of Aetheria**. Story from [`artcraft/canon`](https://github.com/papindour311-code/artcraft/tree/main/canon); pipeline, IDs and specs in [`PRODUCTION_CONVENTIONS.md`](PRODUCTION_CONVENTIONS.md).

## Contents

| Path | What |
|---|---|
| [`music/direction.md`](music/direction.md) | Overall sound, main theme, leitmotifs, kingdom palettes |
| [`music/prompts.md`](music/prompts.md) | Ready-to-use prompts for AI music generators |
| [`cues/TEMPLATE.md`](cues/TEMPLATE.md) | Cue sheet for one episode |

## The core idea

With 80 one-minute episodes, viewers recognise the series by its **sound** before anything else. So:

1. A short **main theme** that is reused everywhere.
2. A **leitmotif** per main character, built from the same musical material.
3. One **cliffhanger sting** (≈4 s) that ends **every** episode. It becomes the series' signature.
4. A **palette of instruments** per kingdom.

## Workflow for one episode

1. Copy `cues/TEMPLATE.md` to `cues/S01E01.md` and map cues to the five beats.
2. Generate or reuse tracks with `music/prompts.md`. Reuse beats regenerating: a library of ~20 strong tracks covers most episodes.
3. Export WAV 48 kHz stereo, named `S01E01_M01.wav`, or reference a library track by its file name in the cue sheet.
4. The edit (`opencut`) places cues, ducks music under dialogue, and normalises the mix.

## Licensing

Write down the tool and its license terms for every generated or sourced track in the cue sheet. Third-party tracks go through `openverse-api` for credits.
