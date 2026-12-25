---
description: Start work on a GitHub issue. Creates its branch, reads it, and proposes a design and a test list without writing code.
argument-hint: [issue-number]
disable-model-invocation: true
---

# Start issue #$ARGUMENTS

Follow these steps in order. Do not write or edit any source file in this skill.

1. Make sure the working tree is clean and `main` is up to date:
   `git status`, then `git switch main && git pull`. If there are uncommitted changes, stop and tell me.
2. Read the issue: `gh issue view $ARGUMENTS`. Note its labels, "Done when" and "Split".
3. Create the branch linked to the issue:
   `gh issue develop $ARGUMENTS --name <type>/$ARGUMENTS-<short-slug> --checkout`
   Type from the labels: feature → `feat`, docs → `docs`, evals → `test`, infra → `build`, chore → `chore`.
4. Read CLAUDE.md and the code this issue touches.
5. Reply with exactly these sections:
   - **Goal:** the issue in one sentence, and its "Done when" items.
   - **Design:** files to create or change, types and function signatures, data flow. If there is a real choice, give two options with trade-offs and recommend one.
   - **Tests:** the list of cases, including edge cases and failure cases.
   - **Who writes what:** follow the issue's "Split". If the issue has the `hand-written` label, I write the implementation; you may draft tests only when I ask.
   - **Open questions:** anything I must decide before starting.
6. Stop and wait for my approval of the design. Do not start implementing.
