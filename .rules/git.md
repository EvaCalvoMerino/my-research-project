# Git & Version Control Standards

Source of truth: [CONTRIBUTING.md](../CONTRIBUTING.md). This file expands on it with concrete commands.

## Workflow
1. Open an issue before starting work.
2. Branch from `main` with `gh issue develop <N>`.
3. Make atomic commits, each under 50 characters.
4. Push the branch and open a PR with `gh pr create`, linking the issue with `Closes #N`.

## Commit Messages
- Atomic: one logical change per commit.
- Under 50 characters.
- No emojis.
- No AI attribution (no "Co-Authored-By: Claude" or similar) — this is a personal learning repo with a single author.

## Branch Strategy
- No spaces in branch names; use hyphens.
- Delete the branch after merge.
- Never force-push to `main`.

## Git Commands
```bash
# Start work from an issue
gh issue develop <N>

# Atomic commits
git add -p
git commit -m "short atomic change"

# Push and open a PR
git push -u origin <branch>
gh pr create --body "Closes #<N>"
```

---
*Follow CONTRIBUTING.md. Atomic commits, no emojis, no AI attribution.*
