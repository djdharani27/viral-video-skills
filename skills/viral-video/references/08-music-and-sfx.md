# 08 — Music and sound effects

Sound carries emotion and signals structure. Music and SFX are designed from the script's act map, not sprinkled on at the end.

## Music bed

- Pick **one** bed per video. Tempo 90–130 BPM for explainers; key and mood follow the tone in the brief.
- Structure: intro lift (0–15 s) → steady bed → lift at the twist → resolve in the payoff → tail under the CTA.
- Place section changes at act boundaries from the script, not at arbitrary times.
- Duck the music 10–16 dB under narration; automate fades at cuts to avoid pumping.
- Never let music obscure a number or a name.
- **Source**: stock library or licensed track is the default. If AI-generated, disclose if required by platform rules. Log the source and licence in `metadata.md`.
- Ending: either resolve with the picture or fade naturally; don't hard-cut a paid track mid-phrase.

## SFX vocabulary (build a small library)

| Type | Use | Placement |
|---|---|---|
| Pop / tick | number or label appears | exactly on the visual entry frame |
| Whoosh | fast transition or whip pan | on the cut |
| Ding | correct answer / key reveal | 0.2 s after the word |
| Click | UI/document interaction | on the mouse/action |
| Risers | building to twist | 1–2 s before the reveal |
| Impact | contradiction or verdict | on the peak word |

## Alignment rules

- Each SFX must have a named visual event; if you can't name it, cut the SFX.
- Maximum ~1 SFX every 5–10 s in a talk video; sparse is professional.
- Sound leads picture by 0–1 frame at most for perceived sync.
- Keep a consistent family of sounds across the channel (same "pop" every time).

## Deliverable

`music.wav` (final bed), `sfx/` (individual files), `sound_map.csv` with time | sound | visual event | source.

## Failure modes

- Music chosen by personal taste rather than act map.
- SFX on every cut → exhausting.
- Unlicensed track → demonetisation or takedown.
- Loudness inconsistency: target roughly −14 LUFS integrated for upload, peaks below −1 dBTP.
