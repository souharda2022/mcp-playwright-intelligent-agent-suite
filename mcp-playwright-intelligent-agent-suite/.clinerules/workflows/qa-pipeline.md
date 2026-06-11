---
name: qa-pipeline
description: Run complete QA pipeline for a web application using PDF use case file
---

# QA Pipeline — Step by Step

## STEP 1 — use-case-analyzer
@use-case-analyzer

Run complete QA pipeline.
PDF : {{pdf}}
APP_URL : {{app_url}}
USERNAME : {{username}}
PASSWORD : {{password}}
GIT_REPO : {{git_repo}}

Only run use-case-analyzer agent tasks 0 through 7.
Do not start test-planner yet.
Do not ask questions.

Expected output:
- .vscode/user-stories/[SCRUM-ID]-[feature-name].md
- testdata/[SCRUM-ID]-data.json (with actual SCRUM ID, not XXX)
- .pipeline-state.json (with scrum_id field populated)
- playwright.config.ts (baseURL updated)

---
Wait for use-case-analyzer to complete before continuing.
---

## STEP 2 — test-planner
@playwright-test-planner

Resume pipeline.
State file: .pipeline-state.json

Only run test-planner agent steps 1 through 8.
Read state file and all referenced artifact files.
Do not start test-generator yet.
Do not repeat completed steps.
Do not ask questions.

Expected output:
- specs/[SCRUM-ID]-[feature-name]-test-plan.md

---
Wait for test-planner to complete before continuing.
---

## STEP 3 — test-generator
@playwright-test-generator

Resume pipeline.
State file: .pipeline-state.json

Only run test-generator agent tasks.
Read state file, test plan, and testdata file.
Generate all spec files and run initial test.
Do not start test-healer yet.
Do not repeat completed steps.
Do not ask questions.

---
Wait for test-generator to complete before continuing.
---

## STEP 4 — test-healer
@playwright-test-healer

Resume pipeline.
State file: .pipeline-state.json

Only run test-healer agent steps 1 through 9.
Read state file and all generated spec files.
Heal all failing tests. Mark unfixable as test.fixme().
Do not start report-compiler yet.
Do not repeat completed steps.
Do not ask questions.

---
Wait for test-healer to complete before continuing.
---

## STEP 5 — report-compiler
@report-compiler

Resume pipeline.
State file: .pipeline-state.json

Only run report-compiler agent tasks 1 through 5.
Read state file, test plan, all spec files, and test results.
Compile full QA report with all sections.
Do not repeat completed steps.
Do not ask questions.

Expected output:
- test-results/[SCRUM-ID]-[feature-name]-report.md