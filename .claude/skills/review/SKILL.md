---
description: Senior-level review of the current branch against main. Reports findings; does not edit files.
disable-model-invocation: true
---

# Review the current branch

1. Run `git diff main...HEAD` and `git status`. Read the issue linked to the branch if there is one (`gh issue view <number>`).
2. Review the change against:
   - **Correctness:** bugs, edge cases, off-by-one, units, rounding, empty and missing data.
   - **Architecture rules in CLAUDE.md:** LLM only in its three places, model picks by id only, money and numbers in code, `core/` imports nothing from `stores/` or `llm/`, no real Día calls in tests.
   - **Types and errors:** mypy-strict friendly, no unexplained `Any`, failures handled and logged.
   - **Tests:** missing cases, tests that don't really assert behavior.
   - **Readability:** naming, function size, dead code, comments that explain why.
   - **Docs:** does this change a decision that should be in docs/DECISIONS.md?
3. Reply with findings grouped by severity (**must fix**, **should fix**, **nit**), each with `file:line`, the problem, and a suggested fix described in words.
4. End with **three questions an interviewer could ask about this code**. I should be able to answer them before merging.
5. Do not edit files unless I ask for a specific fix.
