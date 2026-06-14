# NEOSPARK Agent Guide

## Project Goal

NEOSPARK is the main local workspace for product, code, and creative experiments.

## Working Rules

- Explain changes clearly for a beginner.
- Prefer small, safe commits.
- Do not delete user files unless explicitly asked.
- Before editing, inspect existing files and preserve user changes.
- Keep unrelated refactors out of task-focused changes.
- For frontend work, run the app and verify visually when possible.

## Commands

- Check status: `git status --short --branch`
- Review diff: `git diff`
- List files: `rg --files`

## Git Workflow

- Keep the main branch stable.
- Use branches or worktrees named `codex/<task-name>` for feature work.
- Create local worktrees under `.worktrees/` unless the user asks for a different location.
- Commit small, understandable checkpoints before larger follow-up changes.

