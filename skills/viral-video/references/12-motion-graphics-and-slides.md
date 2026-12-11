# 12 — Motion graphics and slides

Slides carry the argument when words alone can't. Build them as a system, not one-off paintings.

## Visual system

- Palette: 1 background colour, 1 accent colour for the key number, 2 supporting neutral colours. Same family across the channel.
- Type: one headline face, one data face; ≥32 px equivalent at 1080p for full-screen text; stronger for numbers.
- Grid: consistent margins, baseline and safe area; never place text in the bottom 12% where subtitles sit.
- Brand: lower-third, corner mark and end card are constant layers — place once per span, not per shot.

## Slide types and their jobs

| Type | Use | Build rule |
|---|---|---|
| Seat/dot grid | Show distribution or proportion | One dot per unit; colour-code by group; animate fill row by row |
| Map | Show geography of a claim | One highlight colour; no more than 3 regions emphasised |
| Bar / line chart | Show change over time | Y-axis labelled; reveal bars sequentially; highlight the target value |
| Timeline | Establish sequence | Equal spacing; markers only at real events |
| Flow diagram | Explain a mechanism | Max 5 boxes; arrows one direction; reveal one box per spoken clause |
| Number card | Punch a statistic | One number, one word of context, nothing else |
| Document crop | Prove a source | Highlight the exact sentence; add a source chip |
| Comparison split | Contrast two options | Left/right, same orientation, one winner accent |

## Animation rules

- Elements enter with 0.2–0.5 s ease-out; stagger by 0.1–0.2 s.
- One element changes at a time unless the narration says "at once".
- Never animate a chart so slowly that it outlives the spoken line.
- Motion must express meaning: direction of arrows, growth of bars, accumulation of dots.
- Keep text static while it is being read; animate on entry and exit only.

## Data honesty

- Axes start at zero for bars; state the unit and year on screen.
- Don't crop a chart to exaggerate change; label estimates.
- Cite the source in a small chip on the slide; full URL in the description.

## Deliverable

`graphics/` editable project files, `frames/` exported key frames, and a `motion_map.md` describing each element's entry time, direction and colour.

## Failure modes

- Reusing the reference video's exact maps/grids → copying.
- Charts with unreadable labels → viewer distrust.
- Over-animated slides → motion becomes noise.
