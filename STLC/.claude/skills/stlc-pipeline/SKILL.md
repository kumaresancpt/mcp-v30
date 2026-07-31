---
name: stlc-pipeline
description: Shared artifact schemas, naming conventions, and run-directory layout for the STLC QA pipeline. Load this before reading or writing any runs/<run-id>/ artifact so the file lands in the right place with the right shape.
---

# STLC Pipeline Conventions

Reference this instead of re-deriving artifact shape from scratch. Full schemas live in
`schemas/*.schema.json` at the repo root — read the relevant one before writing an
artifact that must conform to it.

## Run directory layout

All artifacts for one pipeline run live under `runs/<run-id>/`:

```
runs/<run-id>/
  manifest.json                                    # schemas/run-manifest.schema.json
  00-context/context-bundle.md
  01-requirements/requirements.json                 # schemas/requirements.schema.json
  02-code-analysis/code-analysis.json               # schemas/code-analysis.schema.json
  03-test-design/functional-test-cases.json         # schemas/test-cases.schema.json
  03-test-design/api-test-cases.json                # schemas/test-cases.schema.json
  03-test-design/ui-test-cases.json                 # schemas/test-cases.schema.json
  04-test-data/test-data.json                       # schemas/test-data.schema.json
  04-test-data/files/*                              # large fixtures referenced by file_ref
  05-automation/scripts/*                           # generated automated test scripts
  05-automation/manifest.json                       # test_case_id -> script file/test name
  06-execution/functional-results.json              # schemas/test-results.schema.json
  06-execution/api-results.json
  06-execution/ui-results.json
  06-execution/performance-results.json
  06-execution/accessibility-results.json
  06-execution/security-results.json
  06-execution/regression-results.json
  07-defect-analysis/defect-report.json             # schemas/defect-report.schema.json
  08-implementation-review/review-report.json       # schemas/review-report.schema.json
  09-github/pr-summary.json
```

Always locate prior-phase inputs via `manifest.json`'s `phases[].artifact` field, not by
assuming every numbered folder is populated — optional phases (performance,
accessibility, security, regression) may be `"skipped"` for a given run.

## ID conventions

- Requirements: `REQ-001`, `REQ-002`, ... — stable, never renumbered within a run.
- Test cases: `TC-FUNC-001`, `TC-API-001`, `TC-UI-001` — prefixed by suite.
- Test data: `TD-001`, `TD-002`, ...
- Defects: `DEF-001`, `DEF-002`, ...
- Every test case must trace to ≥1 requirement id; every defect must trace to the
  `test_case_id` that surfaced it.

## Writing an artifact

1. Read the corresponding `schemas/*.schema.json` file for the exact required fields.
2. Write valid JSON (or, for `context-bundle.md`, structured markdown) to the path shown
   above under the current run's directory.
3. Never omit a required field; use `null` only where the schema explicitly allows it.
4. Do not invent new top-level fields not present in the schema.

## Retry routing (for agents whose output can trigger a retry)

`defect-analysis-agent` assigns a `retry_route` per defect. The orchestrator (not the
specialist agents) is responsible for acting on it:

| `retry_route` | Meaning |
|---|---|
| `retry_execution` | Likely flaky/environmental — re-run same test case unchanged |
| `regenerate_test_case` | Test design itself is flawed — redesign then re-run |
| `fix_and_rerun_implementation` | Genuine defect; auto-fix disabled by default (requires `--allow-auto-fix`) |
| `block_pr` | Genuine defect, no auto-fix — must not proceed to an ungated PR |
| `no_action` | Informational only |

Specialist agents should never invoke retries themselves; they only classify and report.
