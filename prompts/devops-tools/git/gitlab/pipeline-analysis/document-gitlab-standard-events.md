# Document GitLab Standard Pipeline Events

## Purpose
Generate documentation for standard GitLab pipeline sources (the values of `CI_PIPELINE_SOURCE`) and explain how each can be triggered and verified.

## Inputs
- The GitLab version or edition in use
- The audience (developers, release managers, support)
- Optional: the project's `workflow:rules` so the documentation can say which sources actually run

## Prompt
```text
Provide documentation for standard GitLab pipeline sources.

GitLab version:
<GITLAB_VERSION>

Audience:
<AUDIENCE>

Project workflow rules (optional):
<WORKFLOW_RULES_OR_NONE>

Include these sources:
- push
- merge_request_event
- schedule
- web
- api
- trigger
- parent_pipeline
- pipeline
- external
- chat
- webide

Also explain that a tag push runs with source "push" and can be detected with CI_COMMIT_TAG.

For each source, provide:
1. Source name
2. Short description
3. How to trigger it in GitLab
4. Expected pipeline behavior
5. How to verify it in the pipeline list or with CI_PIPELINE_SOURCE

Rules:
- Keep steps practical, using simple numbered steps.
- Use GitLab UI labels and terminology.
- If project workflow rules were supplied, state for each source whether it runs in this project.
- Mark anything that may differ by version as "Verify for your GitLab version".
- Output well-structured Markdown without unnecessary explanation.
```

## Validation
Compare the list with the predefined variables page of the GitLab documentation for your version, and trigger at least one pipeline of each source you rely on.
