# Contributing

This repository demonstrates a transparent, reviewable Git collaboration workflow.

## Before opening a pull request

1. Create a focused feature branch from the default branch.
2. Keep each commit limited to one logical change.
3. Run the relevant checks and review the final diff.
4. Open a pull request that explains the motivation, implementation, and validation.

## Recording shared authorship

When two people materially contribute to the same commit, list each contributor in the commit message using Git's co-author trailer. Put a blank line before the trailer and use an email associated with the co-author's GitHub account.

```text
Document the collaboration workflow

Co-authored-by: Contributor Name <contributor-email>
```

The pull request should be reviewed and merged into the repository's default branch. A reviewer or PR assignee is not automatically a co-author; the trailer records shared authorship of the commit itself.

## Review checklist

- [ ] The change is focused and understandable.
- [ ] Documentation matches the actual workflow.
- [ ] The pull request targets the default branch.
- [ ] Co-author trailers are accurate and use account-linked emails.
