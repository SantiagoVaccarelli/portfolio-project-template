# CLAUDE.md

## Project

Turns a meal plan or a shopping list into a ready-to-pay cart at Día (Argentina), within a budget, using real catalog prices.
Portfolio project aimed at AI Engineer / Forward Deployed Engineer roles. MVP due 2027-01-02.

## How to work with me (the developer)

- I write the core logic: `core/`, matching, planner and budget. You explain, review, question, propose options, and write tests, boilerplate, config and doc drafts. Ask before writing core logic.
- Work in small steps, one issue per branch. Explain trade-offs before choosing.
- Don't add a dependency without saying why it's needed now.

## Architecture rules (non-negotiable)

- **Workflow, not agent.** Code orchestrates every step. The LLM is called only for:
  1. generating the meal plan (ingredients per serving, fixed schema),
  2. choosing between candidates when rules can't decide,
  3. replanning when over budget (max 2 rounds, after code tried cheaper offers).
- Anything with numbers or money is code: scaling, unit normalization, pantry subtraction, packs, totals, budget checks, cart URL.
- **The model never invents products or prices.** It can only pick a candidate by id from a list that code provides.
- **Ports and adapters.** `core/` imports nothing from `stores/` or `llm/`. Every store implements `StoreAdapter` (`search`, `build_cart_url`) and must pass `tests/contract/`.
- Día is only called server-side, with timeouts, retries with backoff and a cache. Never in unit tests or CI: use `respx` and recorded fixtures in `evals/fixtures/`. Tests that hit real services are marked `@pytest.mark.live`.
- LLM functions: Pydantic models in and out, validate the output, retry once, then fail clearly. Prompts live in `llm/prompts/` and are versioned. Log cost, latency, model and prompt version for every call.
- Every resolved item keeps a decision trace: resolved by `rule`, `llm` or `user`, and why.

## Layout

```
backend/src/changuito/  core/  stores/  llm/  api/
backend/tests/          unit/  contract/  resilience/
backend/evals/          datasets/  fixtures/  run.py  baseline.json
frontend/               Next.js, thin UI only
infra/                  AWS CDK (Lambda + API Gateway)
docs/                   ARCHITECTURE.md  EVALS.md  DECISIONS.md
```

## Commands

- `make check`: format check, lint, mypy strict and tests (what CI runs)
- `make format`, `make dev` (API), `make web` (frontend)
- Python tooling is `uv` only, never pip.

## Conventions

- Python 3.13, mypy strict, ruff. No `Any` without a reason in a comment.
- Conventional Commits. Branches `<type>/<issue>-<slug>`. PR titles are conventional (they become the squash commit). Never commit to `main`.
- Every change in `core/`, `stores/` or `llm/` comes with tests. PRs that touch prompts, matching or planning include the eval delta.
- When a decision changes, update `docs/DECISIONS.md` (and ARCHITECTURE or EVALS if affected).

## Don't

- No agent frameworks (LangChain and similar). The LLM layer is ours and thin.
- No secrets in code or in the repo: `.env` locally, AWS Parameter Store in the cloud.
- No Día logo or branding. Keep request rates low and use the cache.