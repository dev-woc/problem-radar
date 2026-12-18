# Problem Radar

A running dashboard of candidate real-world problems worth solving.

Not every problem here gets built — this is the finder, not the fixer.
Each entry tracks title, description, source, status
(`new` / `scoped` / `building` / `shipped` / `shelved`), and a link to its
own spun-off project (own Hermes profile + repo + Discord channel) once
work actually starts.

## Structure

- `data/problems.json` — the list, source of truth
- `index.html` — static dashboard reading that JSON
- `docs/PRD.md` — fuller spec, TBD pending Jordan's input in `#problem-radar`

## Adding a problem

Append an object to `data/problems.json`:

```json
{
  "id": "slug-id",
  "title": "Short title",
  "description": "One line on what the problem actually is.",
  "source": "where this came from",
  "status": "new",
  "note": "optional extra context",
  "spun_off_project": null
}
```

## Deploy

Static site — any static host works (Vercel, per Jordan's convention).
