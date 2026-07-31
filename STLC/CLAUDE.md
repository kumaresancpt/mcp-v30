# STLC — Automated Testing & QA Pipeline

This repo hosts a 16-agent Claude Code pipeline that automates the Software Testing
Life Cycle: gathering context and requirements, analyzing target code, designing and
executing functional/API/UI/performance/accessibility/security tests, generating
automation scripts and test data, triaging defects, reviewing the implementation, and
opening a GitHub PR.

## Entry point

Run the whole pipeline with:

```
/stlc-run <target-repo-path> "<ticket id or description>" [--phases=all|functional,api,...] [--resume=<run-id>]
```

This is defined in [.claude/commands/stlc-run.md](.claude/commands/stlc-run.md). It is the
orchestrator — it sequences Task-tool delegations to the 15 specialist subagents in
[.claude/agents/](.claude/agents/), passing data between them via files rather than
conversation memory (subagents don't share context with each other).

## Artifact contract

Every phase reads/writes structured JSON artifacts under `runs/<run-id>/`, validated
against the schemas in [schemas/](schemas/). `runs/<run-id>/manifest.json` is the
authoritative state tracker — phase status, artifact paths, retry counts, overall status.
Agents should locate their inputs via the manifest, not by assuming folder numbering,
since optional phases (performance/accessibility/security) may be skipped on a given run.

Shared schema/convention knowledge lives in the `stlc-pipeline` skill
([.claude/skills/stlc-pipeline/SKILL.md](.claude/skills/stlc-pipeline/SKILL.md)) so
individual agent prompts don't each restate it.

`runs/` is gitignored except `runs/baselines/`, which holds accepted regression-suite
snapshots promoted by a human after review.

## Pipeline phases

1. context-gatherer → `00-context/context-bundle.md`
2. requirement-reader → `01-requirements/requirements.json`
3. code-reader → `02-code-analysis/code-analysis.json`
4. functional/api/ui-test-agent (design, parallel) → `03-test-design/*-test-cases.json`
5. test-data-generator → `04-test-data/test-data.json`
6. automation-script-generator → `05-automation/scripts/*`
7. functional/api/ui/performance/accessibility/security-test-agent (execute, parallel) → `06-execution/*-results.json`
8. regression-suite-agent → `06-execution/regression-results.json`
9. defect-analysis-agent → `07-defect-analysis/defect-report.json`
10. implementation-reviewer → `08-implementation-review/review-report.json`
11. github-agent → `09-github/pr-summary.json` + real branch/commit/PR

Build status and rationale for the phased rollout are tracked in the build plan at
`C:\Users\thamizhselvan.p\.claude\plans\testing-qa-1-peppy-origami.md`.
