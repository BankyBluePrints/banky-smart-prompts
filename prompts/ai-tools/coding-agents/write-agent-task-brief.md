# Write an Agent Task Brief

## Purpose

Turn a rough request into a clear, bounded task for an AI coding agent, so it finishes the right work, tests it, and stops at the right point.

## When to use

Use before handing a non-trivial change to a coding agent. For a one-line fix, a short direct request is enough.

## Inputs

- What you want changed and why
- The repository area involved, if known
- How you will judge the result
- What the agent must not do (for example merge, deploy, or change certain files)
- How work should be delivered (branch, pull request, report)

## Prompt

```text
Rewrite my request as a task brief for an AI coding agent working in a repository.

My request:
<ROUGH_REQUEST>

Repository context:
<REPOSITORY_AREA_AND_CONVENTIONS>

Definition of done:
<ACCEPTANCE_CRITERIA>

Limits:
<THINGS_THE_AGENT_MUST_NOT_DO>

Delivery:
<BRANCH_PR_OR_REPORT_EXPECTATIONS>

Produce a brief with these sections:
1. Goal: one or two sentences on the outcome, not the method
2. Context: files, docs, or prior decisions the agent should read first
3. Scope: what is in and explicitly out of scope
4. Acceptance criteria: numbered, each one checkable
5. Verification: the exact commands or checks to run before reporting done
6. Limits: actions that need human approval (merging, deploying, deleting, changing CI or secrets)
7. Questions: decisions the agent must ask about instead of guessing
8. Report: what the final message must include (what changed, test results, anything skipped or left open)

Rules:
- Keep the brief short enough to read in two minutes.
- Do not invent file paths, commands, or conventions; mark unknowns as "Agent to confirm".
- Prefer outcomes over step-by-step instructions unless the order matters.
- State that partial work must be reported as partial, with what is missing.
```

## Validation

Read the brief as if you were the agent: could you tell when you are done, and what you must not touch? Remove anything that would not change the agent's behaviour.
