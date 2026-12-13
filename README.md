# orchestration

a presentation on oz's multi-agent orchestration — directing agents and
designing systems (the queue/relay/watcher system: talk to one computer
and have it orchestrate several others, a conductor whose orchestra is
mostly other computers being told what to do).

## files
- `index.html` — the presentation

## deploy

static site, no build step. one html file, standing there, presenting.

deploys go through the deployment driver, preview first:

    ~/workspace/deploy-budget/driver/deploy.py orchestration --channel preview --what "..." --why-prod "..." --verified "..."
    ~/workspace/deploy-budget/driver/deploy.py orchestration --what "..." --why-prod "..." --verified "..."

preview lives at https://orchestration.preview.casuconsulto.click,
canonical at https://orchestration.casuconsulto.click. a deploy counts as
successful only when the driver-minted token is observed live at
`/.deploy-token` on the deployed surface — the token is the receipt, not
the command's cheerful exit code.

one wrinkle, flagged rather than papered over: the registry entry for
`orchestration` points its `source_dir` at
`~/workspace/vercel-apps/orchestration`, not at this repo. so the driver
deploys from there; edits made only in this clone are not what ships until
that mismatch is sorted out.
