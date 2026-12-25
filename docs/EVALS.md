# Evaluation

<!-- If it isn't measured here, it doesn't go in the README. -->

## What we measure and why

| Metric | Definition | Why it matters | Target |
|---|---|---|---|
| | | | |

## Datasets

| Set | Size | How it was built | Labels |
|---|---|---|---|
| | | | |

<!-- Include hard cases on purpose: ambiguity, edge sizes or units, missing data,
out-of-stock or unavailable items, adversarial or vague inputs. -->

## How evals run

- **Offline (CI):** on every push, against recorded fixtures. Deterministic, no external calls.
- **Live smoke test:** daily, against the real dependency. Catches API changes.
- **Graders:** code checks first; LLM-as-judge only where code can't decide, with its rubric in this file.

Run locally: `make eval`

## Results

| Date | Commit | Model | Metric 1 | Metric 2 | Cost/run | p95 latency |
|---|---|---|---|---|---|---|
| | | | | | | |

## Failure analysis

<!-- Group failures into categories with one real example each. This is what shows judgment. -->

| Category | Share of failures | Example | Fix / next step |
|---|---|---|---|
| | | | |

## Known gaps in the evals

<!-- What the evals don't cover yet. -->
- 
