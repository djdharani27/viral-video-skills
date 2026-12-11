# 09 — Audio timeline (aligning narration, music and SFX to the script)

This is the bridge between the script and the picture. Build it before sourcing footage.

## The master timeline format

`audio_timeline.csv` with columns:

`id, start, end, duration, spoken_text, voice_file, music_event, sfx, visual_job, loop_status, notes`

- `start`/`end` in `hh:mm:ss.mmm`.
- `duration` from the actual narration file, not an estimate.
- `visual_job` is the *function* of the shot: "prove the claim", "show scale", "contradict speaker", "reset attention".
- `loop_status`: open / closed / none.

## Build steps

1. Lock `script.md`.
2. Render or record narration per line; place lines on the timeline with their real durations.
3. Add `[PAUSE]` gaps explicitly; don't let visual editing create them later.
4. Mark act boundaries and every number/reveal; these get music lifts and SFX.
5. Add the music bed and automate ducking under voice.
6. Add SFX to the marked events.
7. Export stems: `narration.wav`, `music.wav`, `sfx/*.wav`, plus `mix.wav`.
8. Freeze the timeline. Visuals are now built to these times.

## Alignment rules

- The spoken line determines the shot length; never stretch a shot to fill a silence.
- A number spoken must appear on screen within 1 s of the word.
- If a line changes after the timeline is frozen, re-time only the affected shots and check music/SFX anchors.
- Leave 0.3–0.5 s of "air" after a hard cut before the next key text appears, so the change registers.
- For long videos, insert a 1–2 s breath/silence at each act boundary — it reads as a chapter break.

## Deliverable

`audio_timeline.csv`, `mix.wav`, and the three stems. `shot_list.csv` must reference the same `id` values.

## Failure modes

- Building visuals first and fitting narration to them → rushed delivery and cut-off words.
- No stable IDs between timeline and shot list → drift during assembly.
- Silence treated as empty space to be filled with random B-roll → the "empty time" problem; every second must have a job.
