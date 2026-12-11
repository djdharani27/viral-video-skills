# 07 — Narration and voice

Voice decides whether the video feels trustworthy. Lock the voice before building the timeline.

## Choose the voice

1. **Human VO** — default for knowledge channels: more trust, subtle emphasis, natural breath.
2. **TTS** — acceptable if the channel voice is already established or speed is critical. Must be checked for mispronunciations of names/numbers and given manual pauses.
3. **On-camera presenter** — highest trust, requires filming and a consistent set.
4. **Hybrid** — on-camera hook and payoff, VO in the middle; good for long videos.

Never mix two synthetic voices in one video unless they are distinct characters.

## Delivery rules

- Pace: 140–165 wpm for explainers; slow to ~110 for a hard reveal; never rush the payoff.
- Pitch movement: keep it wide; monotone narration loses attention in 30 s.
- Emphasis: stress the *new* information in each sentence, not the adjective.
- Pauses: 0.4–0.8 s before a key number or reveal; 1 s after it. Mark `[PAUSE]` in the script.
- Pronunciation: build a pronunciation dictionary for names, places, acronyms and numbers; verify by listening to a 30 s test render.
- Breath: remove big gasps, keep natural micro-breaths. Over-cleaned VO sounds robotic.

## Recording setup (human)

- Cardioid condenser or dynamic mic, 15–20 cm from mouth, pop filter.
- Quiet room with soft furnishings; no fan/AC hum.
- Record in one pass per act; leave 3 s of silence before and after each take for editing.
- Record a 10 s room-tone bed for seamless joins.

## TTS setup

- Generate per-sentence, not per-paragraph, so timing can be adjusted without re-rendering everything.
- Add punctuation for pauses; replace numerals with spoken forms when the engine misreads them.
- Keep a single voice profile for the whole channel.

## Deliverable

`narration.wav` (final, cleaned), `pronunciation.md`, and a note stating voice type (human/TTS) and speed.

## Failure modes

- Script edited after VO is recorded → timing drift; re-record affected lines only.
- No room tone → audible gaps between takes.
- Emphasis on the wrong word → the argument becomes ambiguous.
