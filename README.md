# orchestration

a presentation on oz's multi-agent orchestration — directing agents and
designing systems (the queue/relay/watcher system: talk to one computer
and have it orchestrate several others).

## files
- `index.html` — the presentation

## deploy

static site, no build step. from this directory:

    vercel deploy --prod --yes --scope ozmos

a fresh clone needs `vercel link` first (the `.vercel/` linkage is
per-machine state and is not committed).
