# 15 — Shot list and storyboard

The production plan: one row per shot, one frame per idea.

## Shot list columns

`shot_id | act | start | end | duration | spoken_line | visual_job | footage_source | shot_type | on_screen_text | camera | transition_out | sfx | status`

Status: `planned / sourced / filmed / edited / approved`.

## Storyboard rules

- One representative frame per shot; 6–12 frames per sheet, grouped by act.
- Under each frame write the *job* in 3–6 words, not the description.
- Mark the key frames where a state changes (first, peak, last); everything between can be interpolated.
- For graphics, attach the element crop or the motion map reference.
- For filmed shots, attach framing and lighting notes from `01-creative-brief.md`.

## Planning order

1. Derive shots from `audio_timeline.csv`; never invent shots.
2. Group filmed shots into **sessions** by set, wardrobe and light — shoot all talking-head beats together.
3. Group graphics into **builds** by template family (maps, grids, charts) so assets are reusable.
4. Put all third-party footage in one sourcing pass, with rights logged.
5. Estimate total time; if over budget, cut whole beats from the script, not quality from the shots.

## Deliverable

`shot_list.csv`, `storyboard.jpg`, `sessions.md`.

## Failure modes

- Storyboard drawn before the audio is locked → rework.
- Every shot treated as unique → no reusable assets, slow production.
- No status column → lost shots at assembly.
