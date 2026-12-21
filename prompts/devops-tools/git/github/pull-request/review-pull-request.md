# Review a GitHub Pull Request

## Purpose

Produce a reviewer-focused assessment of a GitHub pull request that separates real defects from preferences and never invents test results or intent.

## When to use

Use before approving a pull request, or to prepare review comments. For GitLab merge requests, use [Extract Merge Request Insights](../../gitlab/merge-request/extract-mr-insights.md).

## Inputs

- Pull request title, description, and base branch
- Diff or changed-file list
- Linked issue or requirement, when available
- Check results and existing review comments
- Repository conventions (for example `CONTRIBUTING.md` or an agent-instructions file)

## Prompt

```text
Review this GitHub pull request using only the supplied evidence.

Pull request:
<PR_TITLE_DESCRIPTION_AND_BASE_BRANCH>

Linked issue or requirement:
<ISSUE_OR_REQUIREMENT>

Diff:
<DIFF>

Checks and existing comments:
<CHECK_RESULTS_AND_COMMENTS>

Repository conventions:
<CONVENTIONS>

Produce:
1. One-paragraph summary of what the change does
2. Findings, each with: severity (Blocking, Should fix, Nit), file and line, the problem, a concrete failure scenario, and a suggested fix
3. Requirement coverage: what the linked issue asks for and whether the diff delivers it
4. Test coverage gaps
5. Security, data, migration, and backward-compatibility notes
6. Recommendation: Approve, Approve with follow-ups, or Request changes

Rules:
- Report a finding as Blocking only when you can describe the input or state that breaks.
- Keep style preferences under Nit and do not let them change the recommendation.
- Do not claim checks passed unless their results are supplied.
- Say "Insufficient evidence" when a conclusion needs files that were not supplied.
- Do not repeat secrets or sensitive values that appear in the diff; flag them instead.
```

## Validation

Open each cited file and line before posting a comment. Run the failure scenario for every Blocking finding, or ask the author to, rather than posting it as fact.
