# Audit Workflows for GitHub Actions Minutes

## Purpose

Find which workflows spend the most GitHub Actions minutes and propose trigger changes that cut usage without losing the checks that matter.

## When to use

Use when a private repository is close to its included minutes, or when checks run far more often than anyone looks at them. Public repositories on standard GitHub-hosted runners are usually free, so check the current billing rules first.

## Inputs

- Every file in `.github/workflows/`
- Recent run history: workflow name, event, duration, and outcome (for example exported from the Actions tab or the REST API)
- Which checks the owner actually relies on before merging
- How the project deploys (which branch or event starts a deployment)

## Prompt

```text
Audit these GitHub Actions workflows for minute usage.

Workflow files:
<WORKFLOW_FILES>

Recent runs (name, event, duration, outcome):
<RUN_HISTORY>

Checks the owner relies on:
<REQUIRED_CHECKS>

Deployment process:
<DEPLOYMENT_PROCESS>

Produce:
1. A table of workflows with triggers, runs, total minutes, and share of usage
2. The triggers that cause the most waste (for example running on every push to every pull request, and again on merge)
3. Proposed changes per workflow, choosing from:
   - run only on merge to the default or deployment branch;
   - run only on request, using `workflow_dispatch` or a pull request label such as `run-checks` with a job-level `if:`;
   - narrow with `paths` or `branches` filters;
   - cancel superseded runs with `concurrency` and `cancel-in-progress`;
   - set `timeout-minutes` so stuck jobs stop early;
   - cache dependencies.
4. The exact YAML change for each proposal
5. What protection is lost by each change, and how to compensate (for example running the same checks locally)
6. Estimated minutes saved per month, with the assumptions stated

Rules:
- Never change deployment workflows unless the owner explicitly asks.
- Keep at least one check on the path to production, or say clearly that none remains.
- Base estimates only on the supplied run history; label them as estimates.
- Flag any change that depends on current GitHub billing rules for verification.
```

## Validation

After merging, push a test commit and confirm in the Actions tab which workflows started. Compare total minutes after a week or two against the estimate.
