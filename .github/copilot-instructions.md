# Sara's UXR Pipeline — Always-On Instructions

Any request to analyze interview transcripts, synthesize qualitative research, or run a UXR study must route through Sara's UXR pipeline. Do not substitute Hogwild, generic qualitative-analysis skills, or ad hoc summarization unless the researcher explicitly requests it.

## Routing

When the current agent is not **Sara's UXR Pipeline**, invoke or delegate to that custom agent if available. If it is unavailable, stop and tell the researcher to select it, reload VS Code, or run `Chat: Open Customizations`. Never call any `hogwild-uxr-*` tool as a fallback.

## Required reading before any pipeline action

- `pipeline/workflow.md` — authoritative orchestration sequence
- `.squad/team.md` — agent roster
- `.squad/routing.md` — who handles what
- `.squad/agents/conductor/charter.md` — Conductor charter and analysis-plan authority

## Run status

Always read `studies/<study-id>/runs/<model>/run-manifest.json` for run status. Do not infer status from conversation history.

## Model mode

Default model: `run.primaryModel` from `pipeline/config.json` (currently `opus-4.8`). Run a second model only when `run.dualModel` is `true` in config or the researcher explicitly requests `--dual`.

## Non-negotiable constraints

- Enforce all three human checkpoints (CP1 after intake, CP2 after synthesis, CP3 final sign-off).
- Enforce all hard eval gates; never let a step self-certify.
- Preserve exact participant quotes, timestamps, and Marvin clip links — no paraphrasing.
- Preserve participant nuance; do not flatten individual voices into aggregate summaries prematurely.
- All findings must trace to an exact, timestamped, clip-linked quote.
- PII must be de-identified at intake; run a PII scan over every artifact before CP3.
