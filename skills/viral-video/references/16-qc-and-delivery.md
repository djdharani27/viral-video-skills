# 16 — QC and delivery

Nothing ships without this pass. Budget 30–60 minutes for a 10-minute video.

## Technical specs

- 1080p or 4K, 16:9 (or 9:16 for Shorts), H.264/H.265, 24/25/30 fps consistent.
- Audio 48 kHz stereo, roughly −14 LUFS integrated, peaks < −1 dBTP.
- Check for black frames at the head, dead air at the tail, and clipped words at cuts.
- Verify subtitles: spelling of names/numbers, max 2 lines, no overlap with on-screen text.

## Content QC

- Promise in the title is delivered on screen before the CTA.
- Every number on screen matches `research.md` (value, unit, year).
- No unsourced claim remains; no line from the reference video was copied.
- Hook pays off; all open loops are closed.
- Sponsor read (if any) is disclosed and placed after the hook.
- Rights cleared for every clip and audio track; log in `sources.csv`.

## Watch protocol

1. Watch muted from 0:00 → does the story read from visuals and subtitles?
2. Watch with sound only → does the narration stand alone?
3. Watch at 0.25× speed → catch micro-stutters and wrong emphasis.
4. Watch the first 15 s three times → it must be impossible to ignore.
5. Check the last 20 s → promise fulfilled, one CTA, clean end card.

## Deliverables

`master.mp4`, `subtitles.srt`, `thumbnail.png`, `metadata.md`, `qc.md` with signed-off checkboxes, and archived project files.

## Failure modes

- Rendering before QC → exporting the same mistake twice.
- Checking only on a large monitor → mobile text failures.
- Skipping the muted watch → videos that collapse without sound.
