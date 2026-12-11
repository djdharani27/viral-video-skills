# 14 — Subtitles and on-screen packaging

Subtitles are retention tools, not an accessibility afterthought. Most viewers watch muted at least part of the time.

## Subtitles

- Burn in every spoken word; provide an `.srt` alongside for accessibility and translation.
- Max 2 lines, ~32–42 characters each; line height ~4–5% of frame; safe area above the bottom 10%.
- Style: heavy sans, white or black text with a thin outline or soft shadow; one accent colour for keywords, consistent with `12-motion-graphics-and-slides.md`.
- Entrances: hard-in for most lines; scale-pop for key numbers; type-on for quotes; fade for emotional lines. Don't mix more than 3 styles in one video.
- Timing: subtitle in ≤2 frames after the word; out on the completed thought.
- Keywords change colour as they are spoken; highlight numbers, names and the verdict.
- Proofread: names, acronyms and numbers are the usual error sources. Check against `pronunciation.md`.

## Text labels and stickers

- Labels (channel bugs, source chips, "2019 vs 2026") are placed **once per span**, not recreated at every cut.
- On-screen labels must follow the object when it moves; otherwise lock them to the frame.
- Use text labels to add context, never to repeat the narration verbatim.
- Stickers/emoji: at most 1–2 per minute; each must have a named visual event. If it can't be justified, delete it.
- Distinguish real picture content (a nameplate baked into news footage) from added overlays — don't re-label what's already in frame.

## Persistent layers

Track: title bar, lower-third, corner mark, disclaimer, source chip. Each is a single layer with a start and end time; this prevents drift and makes re-edits cheap.

## Deliverable

`subtitles.srt`, `overlays.ass`, `packaging_map.md` with every layer's time span, style and trigger.

## Failure modes

- Subtitles covering the chart they describe.
- Tiny text on mobile.
- Different styles every video → no brand recognition.
- Overlays stacked so densely that the picture is unreadable.
