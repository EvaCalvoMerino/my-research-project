# my-research-project Instructions

## Project Context
**Purpose:** Personal learning project for practicing git and GitHub workflows, done as part of the *osc.earth agentic-research* course (currently week 2).
**Tech Stack:** None yet — markdown files only (README, CONTRIBUTING, LICENSE, notes).
**Architecture:** N/A until code is introduced in a later course week.

## Development Workflow
1. **Check context:** Review `.context/plan.md` for current tasks.
2. **Branch:** `gh issue develop <issue-number>` (open an issue first).
3. **Commit:** Atomic, <50 chars, no emojis, no AI attribution — see `.rules/git.md`.
4. **PR:** Link the issue with `Closes #N`.
5. **Review:** Run `/review-pr` after creating the PR — see `.rules/code_review.md`.
6. **Document failures or dead ends:** Log in `.context/scratch_history.md`.

## [NEVER DO THIS]
- Never commit secrets, .env files, or credentials.
- Never add a TODO without a linked issue.

## [REFERENCE] Rules Directory
- `.rules/git.md` - Commit, branch, and PR conventions (source of truth: CONTRIBUTING.md)
- `.rules/code_review.md` - PR review workflow

Once real code is added in a later course week, re-run `/init-project` (or otherwise restore) the language- and testing-specific rules (Python/UV, JS/Bun, CI, no-mocks testing policy, documentation/MkDocs) that don't apply to a markdown-only repo yet.

## Context Files
- `.context/plan.md` - Current tasks and phases
- `.context/research.md` - Technical explorations
- `.context/ideas.md` - Design concepts
- `.context/scratch_history.md` - Failed attempts

These are mostly unused placeholders for now, since there's no active development beyond the course exercises.

## Project-Specific Guidelines
No custom requirements beyond CONTRIBUTING.md yet.

---
Remember: this repo is a course exercise. Keep instructions proportional to what actually exists — don't invent structure ahead of need.
