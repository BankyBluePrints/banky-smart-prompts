# Revert

## Purpose
Undo a commit by creating a new commit that reverses it, without rewriting shared history.

## Commands
- `git revert <commit>`
  Create a new commit that undoes the changes from one commit.
  Use when the commit is already pushed to a shared branch.
  Example: `git revert a1b2c3d`
- `git revert --no-edit <commit>`
  Revert using the default commit message.
  Use for quick, routine reverts.
- `git revert -m 1 <merge-commit>`
  Revert a merge commit, keeping the first parent's side.
  Use when a merged pull request must be backed out.
- `git revert --abort`
  Cancel a revert that stopped on conflicts.
  Use when conflict resolution should be abandoned.

## Notes
- Prefer `git revert` over `git reset` on branches other people use; it keeps history intact.
- Reverting a merge means re-merging the same branch later needs care: revert the revert first.
