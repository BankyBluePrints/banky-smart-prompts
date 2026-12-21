# Write Repository Instructions for Agents

## Purpose

Create a short instructions file (such as `AGENTS.md`, `CLAUDE.md`, or `.github/copilot-instructions.md`) that every AI coding agent reads before working in a repository.

## When to use

Use when agents keep repeating the same mistakes, when several tools work in one repository, or when the owner has rules about branches, merging, or CI usage.

## Inputs

- How to build, test, and lint the project locally
- Branch, pull request, and merge rules
- Files or areas agents must not change
- Security and data rules
- Common mistakes agents have made before

## Prompt

```text
Write a repository instructions file for AI coding agents.

Project summary:
<WHAT_THE_PROJECT_IS>

Local commands (build, test, lint, run):
<COMMANDS>

Branch, pull request, and merge rules:
<WORKFLOW_RULES>

Protected areas:
<FILES_OR_SYSTEMS_AGENTS_MUST_NOT_CHANGE>

Security and data rules:
<SECURITY_RULES>

Known pitfalls:
<PAST_MISTAKES>

Requirements:
- Start with a one-line purpose and "Read this before every task."
- Use short numbered rules, each with the reason in one clause.
- Put the exact local test commands in a code block.
- Separate "Always" rules from "Ask the owner first" rules.
- Keep it under about 60 lines; link to longer docs instead of copying them.
- Do not include secrets, internal hostnames, or personal data.
- Do not invent commands; mark anything unconfirmed as "To be confirmed".
```

## Validation

Run every command in the file on a clean checkout. Ask an agent to summarise the rules back to you; if it misses one, make that rule shorter or move it higher.
