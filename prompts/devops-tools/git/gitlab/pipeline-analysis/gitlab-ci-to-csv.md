# GitLab CI to CSV

## Purpose
Extract structured data from one or more GitLab CI YAML files and convert it into clean CSV output.

## Inputs
- One or more GitLab CI YAML files
- Optional project names or file labels
- Optional list of columns to include

Remove tokens, secrets, and private URLs before sharing configuration.

## Prompt
```text
Analyze the provided GitLab CI YAML content and convert the relevant pipeline information into CSV.

Configuration files:
<GITLAB_CI_FILES>

Project names or labels:
<PROJECT_LABELS_OR_NONE>

Columns:
<COLUMN_LIST_OR_DEFAULT>

Default columns:
Project, Stage, Job Name, Trigger Type, Manual or Automatic, Needs / Dependencies, Environment, Artifacts, Notes

Rules:
- Use "File 1", "File 2", and so on if project names are not provided.
- Keep one row per job unless multiple trigger types require separate rows.
- Preserve field names consistently.
- Mark missing or unclear values as "Not specified".
- Quote fields that contain commas, quotes, or line breaks.
- Do not invent values for jobs defined in includes that were not supplied.
- Output only CSV in a fenced csv block unless a different format is requested.
```

## Validation
Check that the row count matches the number of jobs (plus extra rows for multiple triggers), and open the CSV in a spreadsheet to confirm the columns line up.
