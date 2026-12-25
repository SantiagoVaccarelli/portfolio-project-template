---
description: Prepare the current branch for a pull request. Runs the checks, drafts the commit and PR, and waits for confirmation before pushing.
disable-model-invocation: true
---

# Ship the current branch

1. Run `make check`. If it fails, show the errors and stop. Don't fix code in `hand-written` areas without asking me.
2. If the change touches prompts, matching or planning and `make eval` exists, run it and compare with `backend/evals/baseline.json`.
3. Check whether docs/DECISIONS.md, docs/ARCHITECTURE.md or docs/EVALS.md need an update for this change, and tell me which.
4. Draft, following CONTRIBUTING.md:
   - the commit message (Conventional Commits),
   - the PR title (conventional; it becomes the squash commit on `main`),
   - the PR body using `.github/pull_request_template.md`, with `Closes #<issue>` and the eval delta if step 2 ran.
5. Show me all of it and wait for my confirmation.
6. After I confirm: `git add`, `git commit`, `git push -u origin HEAD`, then `gh pr create --title "<title>" --body-file <file>`.
7. Don't merge. I merge with `gh pr merge --squash --delete-branch` after CI is green.
