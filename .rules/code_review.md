# Review Standards

No code exists in this repo yet — it's markdown only. Once source code is added, restore the full code-quality checklist (error handling, no silent failures, no mocks in tests, etc.) from the `project` plugin's default template.

## PR Review Toolkit
When the `pr-review-toolkit` plugin is available, use it after creating PRs to catch issues before merge:
1. Create PR with `gh pr create`.
2. Run `/review-pr` (or the relevant review agents) on the changes.
3. Address all findings; only skip genuine false positives or intentionally different choices, and note why.

## Markdown/Docs Checklist (current state)
- [ ] No sensitive data (tokens, emails beyond what's intended) committed.
- [ ] Links and issue references (`Closes #N`) are correct.
- [ ] Content matches CONTRIBUTING.md conventions.

---
*Review early, review often — even for docs-only changes.*
