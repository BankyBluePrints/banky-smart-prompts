# Agent rules for banky-smart-prompts

Read this before every task. It applies to Claude Code, Codex and any other AI tool working in this repository.

## One open pull request, few merges (owner rule, 21 December 2026)

The owner merges. Agents never merge or push straight to `main`.

1. **Check before you open a pull request.** List the open pull requests in this repository. If one is open from an agent branch (`claude/…`, `codex/…` or similar), continue on that branch and add your commits to that pull request, even across several sessions or tasks. Open a new pull request only when none is open, or when the owner asks for a separate one.
2. **Batch the work.** Keep adding tasks to the same pull request. Tell the owner it is ready to merge only when the requested work is complete, or about 8 to 10 tasks are in it. Partly finished work is never "done": list what is still missing.
3. **At most one merge per day.** Before saying a pull request is ready, check whether anything was merged into the base branch today, in the owner's local time. If it was, say: "One merge already happened today. I will keep adding to this pull request. Please merge it tomorrow."
4. **No GitHub checks run here.** This repository has no workflows. Do not add any without the owner asking. Before pushing, check locally that every relative Markdown link resolves and every code fence is closed.
5. If the pull request you would continue belongs to another person or another tool, or the work does not fit it, ask the owner before you add to it or open another.

## Content rules

- Follow [CONTRIBUTING.md](CONTRIBUTING.md) and the [prompting guide](PROMPTING_GUIDE.md).
- Do not rename or move existing prompt files: the owner's website links to them by path.
- Use placeholders and fictional examples only. No employer, client, or private details.
