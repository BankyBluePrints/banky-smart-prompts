# Explain GitLab CI

## Purpose
Explain a GitLab CI YAML file in simple terms so users can understand stages, jobs, and execution flow.

## Inputs
- The complete `.gitlab-ci.yml`
- Any files pulled in with `include:` (local, project, template, or remote), when available
- The GitLab version, if behaviour may depend on it

Remove tokens, secrets, and private URLs before sharing configuration.

## Prompt
```text
Explain the provided GitLab CI YAML configuration in clear, practical language.

Configuration:
<GITLAB_CI_YAML_AND_INCLUDES>

Audience:
<AUDIENCE_LEVEL>

Cover:
- Overall pipeline purpose
- Stages and execution order, including any `needs:` that change the order
- Key jobs and what each job does
- Important `rules`, `only`/`except`, or `workflow` logic, and which events start the pipeline
- Variables, artifacts, caches, dependencies, and environments if present
- Potential risks, confusing areas, or assumptions

Rules:
- Use GitLab terminology.
- Keep the explanation concise but useful, with headings and short bullet points.
- If something depends on an `include:` that was not supplied, say "Defined in an include that was not provided".
- If something is unclear, say "Needs review".
- Do not invent variable values or job results.
- Do not rewrite the YAML unless requested.
```

## Validation
Check the explanation against the pipeline graph in GitLab (CI/CD > Pipelines, or the pipeline editor's visualization) for one real pipeline run.
