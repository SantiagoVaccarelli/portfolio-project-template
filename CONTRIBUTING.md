# Development workflow

Solo project, run as if it were a team project. Everything below is visible in the repo.

## Planning

- Every deliverable is an issue (template: Feature) with a "Done when" checklist.
- Issues belong to a milestone with a due date (e.g. `MVP — YYYY-MM-DD`).
- The GitHub Projects board has four columns: Backlog → This week → In progress → Done.
- Anything that doesn't fit the milestone goes to Backlog and to the README roadmap.

## Branches

Trunk-based with short-lived branches. `main` is always deployable.

- One branch per issue, named `<type>/<issue>-<slug>`: `feat/12-dia-adapter`, `fix/18-cart-timeout`.
- Branches live for hours, not days.
- `main` is protected: changes only through pull requests, with CI green.

## Commits

[Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `test:`, `docs:`, `refactor:`, `perf:`, `chore:`, `ci:`.

## Pull requests

- Use the PR template. Link the issue with `Closes #N`.
- CI must pass: lint, types, tests and the eval gate.
- PRs that touch prompts, matching or planning include the eval delta.
- Squash merge, so `main` keeps one commit per PR.

## Releases

- Tag `vX.Y.Z` at each milestone; GitHub release notes are generated from the merged PRs.
- `v0.1.0` = MVP.

## Costs

- Every cloud resource carries the tag `project=<repo-name>`.
- The README reports the real monthly cost, not an estimate.
