# Extract Jobs and Events from Multiple GitLab CI Files

## Purpose
Extract job details from multiple GitLab CI configurations and generate a combined structured output, for example to compare projects or audit manual jobs.

## Inputs
- One GitLab CI file per project, each clearly labelled
- The project name for each file
- Optional: a list of job names to check for in every project

Remove tokens, secrets, and private URLs before sharing configuration.

## Prompt
```text
Analyze the provided GitLab CI configuration files.

Each file corresponds to a project:
- File 1 → <PROJECT_1_NAME>
- File 2 → <PROJECT_2_NAME>
- File 3 → <PROJECT_3_NAME>
...
- File N → <PROJECT_N_NAME>

Jobs to check in every project (optional):
<JOB_NAMES_OR_ALL>

Extract:
Project Name, Stage, Job Name, Job Exists, Is Manual, Trigger Event, Enabled

Rules:
- Map each file to its corresponding project name.
- Extract stage and job name from each GitLab CI configuration.
- If a listed job is not present in a project, write "Job does not exist".
- If a job uses "when: manual", mark Is Manual = Yes, else No.
- Extract trigger events from rules, only/except, and workflow.
- If a job depends on an include that was not supplied, write "Defined in include".
- If the trigger event is unclear, write "Review required".
- Create one row per (Project + Job + Trigger Event).
- Combine all projects into a single CSV or table.
- Output must be structured and concise, without explanations.
```

## Validation
Spot-check a few rows per project against the pipeline editor or a real pipeline run, and confirm the file-to-project mapping before sharing the table.
