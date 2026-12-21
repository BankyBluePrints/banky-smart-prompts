# Git Basics

Concise command references for everyday Git work. Run `git status` first, and check `git diff` before anything that discards work or rewrites history.

## Basic
- [Clone](basic/clone.md)
- [Status](basic/status.md)
- [Add and commit](basic/add-commit.md)
- [Push and pull](basic/push-pull.md)

## Branching
- [Create and switch branches](branching/create-switch.md)
- [Merge](branching/merge.md)
- [Rebase](branching/rebase.md)

## History
- [Log](history/log.md)

## Remote
- [Fetch](remote/fetch.md)
- [Remote](remote/remote.md)

## Tagging
- [Tag](tagging/tag.md)

## Undo
- [Restore](undo/restore.md)
- [Stash](undo/stash.md)
- [Reset](undo/reset.md)
- [Revert](undo/revert.md)

## Which undo command?

| Situation | Command |
| --- | --- |
| Discard unstaged edits in a file | `git restore <file>` |
| Unstage a file but keep the edits | `git restore --staged <file>` |
| Set work aside temporarily | `git stash` |
| Redo the last local, unpushed commit | `git reset --soft HEAD~1` |
| Undo a commit that is already pushed and shared | `git revert <commit>` |
