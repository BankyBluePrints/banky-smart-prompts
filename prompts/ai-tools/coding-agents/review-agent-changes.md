# Review Changes Made by an AI Coding Agent

## Purpose

Check an agent's pull request or report against what was actually asked, and catch the typical agent failure modes before merging.

## When to use

Use when an agent reports a task as done, before you merge its branch.

## Inputs

- The original task or brief
- The agent's final report
- The diff
- Test or check output, if any

## Prompt

```text
Review this work done by an AI coding agent.

Original task:
<TASK_OR_BRIEF>

Agent's report:
<AGENT_REPORT>

Diff:
<DIFF>

Test and check output:
<TEST_OUTPUT_OR_NONE>

Check and report on:
1. Completeness: each requested item marked Done, Partial, or Missing, with evidence from the diff
2. Claims versus evidence: statements in the report that the diff or test output does not support
3. Scope creep: changes that were not requested (renamed files, reformatting, new dependencies, edited CI or config)
4. Weakened safeguards: deleted or skipped tests, loosened assertions, disabled lint rules, broadened permissions
5. Hidden risk: hard-coded values, secrets, placeholder logic left in, error handling removed
6. Verification: commands I should run myself to confirm the result
7. Verdict: Ready to merge, Needs changes (list them), or Redo

Rules:
- Treat the report as a claim, not as evidence.
- Quote file paths and lines for every problem.
- Do not assume tests ran unless output is supplied.
- Say "Cannot tell from the supplied diff" rather than guessing.
```

## Validation

Run the verification commands yourself. For anything marked Missing or Partial, send the list back to the agent rather than fixing it silently, so the next report is accurate.
