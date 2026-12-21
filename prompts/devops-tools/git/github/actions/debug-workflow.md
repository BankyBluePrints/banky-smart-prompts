# Debug a Failed GitHub Actions Workflow Run

## Purpose

Diagnose a failed GitHub Actions run from the workflow file and job logs, starting with safe, read-only checks.

## Inputs

- The workflow YAML file, and any reusable workflows or composite actions it calls
- The triggering event (push, pull_request, workflow_dispatch, schedule, and so on) and branch
- Failed job name, step name, and log excerpt
- Recent changes to the workflow, dependencies, or runner image
- Whether the run comes from a fork

Remove tokens, secrets, private URLs, and sensitive values from logs before sharing them.

## Prompt

```text
Diagnose this GitHub Actions failure using only the supplied workflow and logs.

Trigger and branch:
<EVENT_AND_BRANCH>

Workflow file:
<WORKFLOW_YAML>

Failed job, step, and sanitized log:
<JOB_STEP_AND_LOG>

Recent changes:
<RECENT_CHANGES>

Provide:
1. Evidence summary, citing the failing step and log lines
2. Category of failure: workflow syntax or conditions, code or tests, dependency or cache, permissions or secrets, runner or image, billing or quota, or external service
3. Most likely cause and confidence
4. Other plausible causes
5. Safe diagnostic checks in order
6. Minimal proposed fix
7. How to verify the fix without wasting runs
8. Missing evidence

Rules:
- If the job never started (no steps ran), check billing, quota, runner availability, and `if:` conditions before suspecting the code.
- Remember that pull requests from forks receive a read-only token and no repository secrets.
- Do not invent secret values, cache contents, or job results.
- Do not suggest printing secrets or weakening `permissions` to debug.
- Prefer one targeted re-run over repeated speculative pushes.
- Flag behaviour that depends on the current runner image or GitHub plan for documentation verification.
```

## Validation

Reproduce the failing command locally where possible. After the fix, confirm the intended triggers still start the workflow and unintended ones do not.
