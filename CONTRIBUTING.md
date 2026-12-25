# Development workflow

Solo project, run as if it were a team project. Everything below is visible in the repo.

## Planning

- Every deliverable is an issue (template: Feature) with a "Done when" checklist.
- Issues belong to a milestone with a due date (e.g. `MVP — YYYY-MM-DD`).
- The GitHub Projects board has four columns: Backlog → This week → In progress → Done.
- Anything that doesn't fit the milestone goes to Backlog and to the README roadmap.

## Feature cycle

Every issue follows the same five steps:

1. **Start:** create the branch from the issue and agree on the design and the test list before writing code.
2. **Tests first** for deterministic logic.
3. **Implement.** Issues labeled `hand-written` are implemented by me; AI assistance is limited to review, explanations and tests.
4. **Review** the branch against main, including the questions a reviewer would ask.
5. **Ship:** `make check`, conventional commit, PR with the template, CI green, squash merge.

If I couldn't explain a change in an interview, it doesn't get merged.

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
