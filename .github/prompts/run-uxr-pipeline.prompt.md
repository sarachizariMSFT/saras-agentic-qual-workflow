---
name: run-uxr-pipeline
description: "Run or resume Sara's UXR pipeline on a study. Invokes the dedicated Sara's UXR Pipeline agent."
argument-hint: "study ID, transcript source, research questions, and optional --dual"
agent: "Sara's UXR Pipeline"
---

## Study context

- **Study ID:** ${input:studyId:e.g. acme-checkout}
- **Transcript source / location:** ${input:transcriptSource:e.g. studies/acme-checkout/inputs/transcripts/}
- **Research questions:** ${input:researchQuestions:What are the main research questions for this study?}
- **Hypotheses:** ${input:hypotheses:H1: ..., H2: ...}
- **Run mode:** ${input:runMode:new or resume (defaults: resume if manifest exists, otherwise new)}
- **Model mode:** ${input:modelMode:primary (default from config) or dual (--dual for cross-model comparison)}

## Instructions

Run or resume the UXR pipeline for the study above.

- If `runMode` is blank or "resume" and a manifest exists at `studies/<studyId>/runs/<primaryModel>/run-manifest.json`, resume from where it left off.
- If no manifest exists, start a new run through intake.
- Use the primary model from `pipeline/config.json` unless `modelMode` is "dual" or `--dual` is specified.
- Read `pipeline/workflow.md` for the exact orchestration sequence.
- Enforce all three human checkpoints; stop and wait for sign-off at each.
- Enforce all hard eval gates; do not advance a step that fails.
- Do not substitute Hogwild or ad hoc summarization.
- Never invoke any `hogwild-uxr-*` tool; if the dedicated custom agent is unavailable, stop and tell the researcher to reload VS Code or run `Chat: Open Customizations` rather than falling back.
