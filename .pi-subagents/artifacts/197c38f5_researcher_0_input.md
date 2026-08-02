# Task for researcher

Research current best practices for Python project infrastructure and development workflows in 2025/2026. Focus on:
1. Modern dependency management (uv vs poetry vs pip).
2. CI/CD pipelines for Python (GitHub Actions patterns).
3. Testing frameworks (pytest, tox, nox).
4. Linting and formatting (Ruff, Mypy).
5. Project layout standards (src layout vs flat layout).
Return findings with source links, confidence levels, and a recommended stack for a new, high-quality Python project.

---
Update progress at: /galab/yaochu/atmos/meshtw/.pi-subagents/artifacts/progress/197c38f5/progress.md

---
**Output:**
Write your findings to exactly this path: /galab/yaochu/atmos/meshtw/.pi-subagents/artifacts/outputs/197c38f5/parallel-0/0-researcher/research.md
This path is authoritative for this run.
Ignore any other output filename or output path mentioned elsewhere, including output destinations in the base agent prompt, system prompt, or task instructions.

## Acceptance Contract
Acceptance level: attested
Completion is not accepted from prose alone. End with a structured acceptance report.

Criteria:
- criterion-1: Return concrete findings with file paths and severity when applicable

Required evidence: review-findings, residual-risks

Finish with a fenced JSON block tagged `acceptance-report` in this shape:
Use empty arrays when no items apply; array fields contain strings unless object entries are shown.
`criteriaSatisfied[].status` must be exactly one of: satisfied, not-satisfied, not-applicable.
`commandsRun[].result` must be exactly one of: passed, failed, not-run.
`manualNotes` and `notes` are optional strings; an empty string means no note and does not satisfy `manual-notes` evidence.
```acceptance-report
{
  "criteriaSatisfied": [
    {
      "id": "criterion-1",
      "status": "satisfied",
      "evidence": "specific proof"
    }
  ],
  "changedFiles": [
    "src/file.ts"
  ],
  "testsAddedOrUpdated": [
    "test/file.test.ts"
  ],
  "commandsRun": [
    {
      "command": "command",
      "result": "passed",
      "summary": "short result"
    }
  ],
  "validationOutput": [
    "validation output or concise summary"
  ],
  "residualRisks": [
    "none"
  ],
  "noStagedFiles": true,
  "diffSummary": "short description of the diff",
  "reviewFindings": [
    "blocker: file.ts:12 - issue found, or no blockers"
  ],
  "manualNotes": "anything else the parent should know"
}
```