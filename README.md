# Problem Radar

A running dashboard of candidate real-world problems worth solving, each
categorized and scored for impact — not a vibes-based list.

Not every problem here gets built — this is the finder, not the fixer.
Each entry tracks title, category, description, source (with citations
for anything pulled from a web scan), status
(`new` / `scoped` / `building` / `shipped` / `shelved`), a 4-part impact
score, and a link to its own spun-off project (own Hermes profile + repo +
Discord channel) once work actually starts.

## Categories

- **Health & Aging** — elderly care, rural healthcare, etc.
- **Safety & Fraud** — scams, AI-enabled fraud, security.
- **Climate & Disaster** — early warning, resilience, environment.
- **Economic & Environment** — waste, supply chains, resource efficiency.
- **Infrastructure & Civic** — roads, public data, local government.
- **Internal/Ops** — Jordan's own fleet/tooling problems (real, but not
  public-facing — kept separate so they don't crowd out bigger external
  problems when sorting by impact).

## Scoring method

Each problem gets four 0-10 sub-scores:

- **reach** — how many people/orgs are affected
- **severity** — how bad the harm is per person/org affected
- **ai_leverage** — how much AI specifically (not just any software) moves
  the needle on this problem
- **feasibility** — buildable solo with the current pool/Claude setup, no
  new paid services

```
impact_score = (reach*0.3 + severity*0.3 + ai_leverage*0.25 + feasibility*0.15) * 10
```

Scaled to 0-100. The dashboard sorts by this automatically. Scores are a
judgment call grounded in the cited sources where available — not a
precise measurement. Re-score an entry if better data shows up; don't
treat the number as more exact than the sourcing behind it.

## Structure

- `data/problems.json` — the list, source of truth
- `index.html` — static dashboard reading that JSON, filterable by
  category, sorted by impact score
- `docs/PRD.md` — fuller spec, TBD pending Jordan's input in `#problem-radar`

## Adding a problem

Append an object to `data/problems.json`:

```json
{
  "id": "slug-id",
  "title": "Short title",
  "category": "Health & Aging",
  "description": "One line on what the problem actually is, with a stat if you have one.",
  "source": "where this came from (web scan date + outlet, or Jordan)",
  "status": "new",
  "note": "optional extra context",
  "spun_off_project": null,
  "citations": ["https://..."],
  "scores": {"reach": 0, "severity": 0, "ai_leverage": 0, "feasibility": 0, "impact_score": 0}
}
```

Compute `impact_score` with the formula above rather than guessing it.

## Deploy

Static site on Vercel (project `problem-radar`, connected to this repo):
https://problem-radar-roan.vercel.app
