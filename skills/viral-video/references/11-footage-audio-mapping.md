# 11 — Footage ↔ audio mapping

Every shot exists because a specific piece of audio asks for it. This skill enforces that link.

## The mapping table

Extend `audio_timeline.csv` into `shot_list.csv`:

`id | start | end | spoken_line | visual_job | footage_source | shot_type | on_screen_text | transition | sfx_anchor`

## Mapping rules by audio event

| Audio event | Required visual response |
|---|---|
| A number is spoken | The number appears as large on-screen text within 1 s |
| A person is named | Their image or a labelled card appears within 2 s |
| A claim is made | Evidence visual (document, chart, clip) within the same beat |
| A contrast ("but", "however") | Hard cut or visual reversal on the conjunction |
| A question is asked | The screen holds a question card until the answer |
| A pause / `[PAUSE]` | Hold the frame or let a graphic settle; no new information |
| A reveal | Build-up graphic → snap to final state exactly on the peak word |
| A CTA | Presenter or end card with one action and one line of text |

## Shot-type rhythm

Alternate at least three of these within every 60 s: presenter, evidence clip, full-screen graphic, document/screenshot, still image with push, silent number card. Never two consecutive graphics longer than ~12 s each without a human or real-world frame.

## Coverage rules

- Insert shots 0.3–1.5 s for punctuation between longer beats.
- Let a hero visual breathe 4–10 s when it carries a complex chart.
- Cap any single continuous presenter shot at ~30 s in a long video; punch in or cut to a graphic before attention drops.

## Verification

Read the narration aloud with the shot list beside you. For every line, ask: "What does the viewer *see* that they wouldn't know from the sound alone?" If the answer is "nothing", the shot is decoration — replace or cut it.

## Deliverable

`shot_list.csv` fully populated, with each row traceable to one audio line.

## Failure modes

- B-roll added in a separate pass with no audio anchor → "empty time" and drift.
- Graphics repeating the spoken words verbatim → redundant; show the *implication* instead.
- A clip whose content contradicts the narration → credibility damage.
