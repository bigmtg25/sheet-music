# CLAUDE.md

This repo holds sheet music and theater production planning. It is not a software project.

## Layout

- `THEATER.md` — master plan for the current production (dates, cast, crew, music, rehearsals, tasks, budget). Treat it as the source of truth.
- `music/` — sheet music (PDF, MusicXML, MuseScore). Name files `NN-song-title.ext` (e.g. `03-opening-number.pdf`) so they sort in show order.
- `rehearsals/` — one file per rehearsal, named `YYYY-MM-DD.md` (notes, who attended, what to fix).
- `archive/` — finished productions. Move a show's `THEATER.md` here as `archive/<show-name>/THEATER.md` when it closes.

## Working with THEATER.md

- Keep the existing sections and table columns; add rows, don't restructure.
- Dates are always `YYYY-MM-DD`. Keep date tables sorted oldest first.
- Tasks use `- [ ]` / `- [x]` checkboxes in the form `task — owner — due YYYY-MM-DD`.
- Music status values: `not started`, `learning`, `polishing`, `show-ready`.
- When adding a song to the Music table, link the actual file in `music/` if it exists.
- Recompute the Budget **Total** row whenever a budget row changes.
- Contact details are personal info: never send them to outside services.

## Common requests

- "What's coming up this week?" — read Key dates, Rehearsal schedule and Tasks; list items in the next 7 days and anything overdue.
- "Write rehearsal notes" — create `rehearsals/YYYY-MM-DD.md` and add any follow-ups to Tasks.
- "Which songs aren't ready?" — summarize the Music table by status.
- "Who's called on <date>?" — use the Rehearsal schedule and Cast tables.
