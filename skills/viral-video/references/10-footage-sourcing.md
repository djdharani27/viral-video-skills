# 10 — Footage sourcing

Footage is evidence or atmosphere, never decoration. Source it from the `visual_job` column of the audio timeline.

## The five buckets

1. **Presenter / host** — your own filmed talking head. One set, one camera height, one light scheme. Films in batches per act.
2. **Archival / news / documentary** — third-party broadcast clips, press conferences, parliament, protests, historical footage. Use for *evidence*; log source and rights.
3. **Stock B-roll** — city, nature, office, hands, product. Use only where it adds a new fact or emotional tone; otherwise cut it.
4. **Screen capture** — real UI, documents, spreadsheets, articles, search results. Capture at native resolution, zoom 110–140%, hide personal data, add a subtle cursor movement.
5. **Graphics / slides** — maps, seat grids, charts, timelines, diagrams. Built in `12-motion-graphics-and-slides.md`.

## Sourcing rules

- For web sourcing (stock sites, news pages, social posts), open pages in `ego-browser` (https://github.com/citrolabs/ego-lite, `npx skills add citrolabs/ego-lite`, `/ego-browser`) so real logins/cookies and JS-heavy pages work; log the URL and licence in `sources.csv`.
- For each shot, write the exact evidence it provides. If you can't, don't source it.
- Prefer primary footage (official video, original dataset) over commentary clips.
- Match aspect ratio; letterbox intentionally with a designed frame, never accidentally.
- Normalise frame rate to the master timeline; keep native motion for archive clips if it reads as archival.
- Take 20% more coverage than needed so edits have breathing room.
- Keep a `sources.csv`: file | source URL | licence | clip in/out | used at timecode.

## Quality gates

- No shaky, low-resolution or heavily compressed clips in a hero position.
- Faces must be identifiable when the narration names a person.
- No burned-in subtitles or channel logos from other creators unless they are the subject of analysis — and then crop/blur where possible.
- Text inside a clip must not contradict your narration.

## Deliverable

`footage/` organised by act, plus `sources.csv` and a note of which clips need licensing.

## Failure modes

- Choosing footage because it "looks nice" → the video drifts from its argument.
- Using the reference video's footage → copyright and originality failure.
- Ignoring rights → monetisation or takedown risk. See `21-legal-and-ethics.md`.
