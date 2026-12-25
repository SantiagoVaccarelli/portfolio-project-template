<!--
PORTFOLIO PROJECT TEMPLATE · v0 (adjust after project 1)
Rule: someone landing here understands the problem, the solution and the proof in 10 seconds,
without scrolling past "Results at a glance".
Delete every comment before publishing.
-->

# Project Name

**One sentence: what it does, for whom, and the outcome.**
<!-- e.g. "Turns a meal plan into a ready-to-pay supermarket cart, within your budget, using real prices." -->

[Live demo](https://...) · [Demo video](https://...) · [Architecture](docs/ARCHITECTURE.md) · [Evals](docs/EVALS.md)

![demo](docs/assets/demo.gif)

## Results at a glance

| Metric | Value | How it's measured |
|---|---|---|
| <primary quality metric> | xx% | [EVALS.md](docs/EVALS.md) |
| Cost per run | $0.0x | Logged per request |
| Latency p50 / p95 | x s / y s | Logged per request |

<!-- Exactly three numbers. Always with date, commit and model. -->
_Last eval run: YYYY-MM-DD · commit `abc1234` · model `...`_

## The problem

<!-- 3–5 sentences. Who has it, how they solve it today, why that fails. No tech here. -->

## The solution

<!-- 3–5 sentences. What the user does and what they get. -->

**Key idea:** <!-- One line. e.g. "The model plans and chooses; code searches, prices and builds the cart. The model can never invent a product or a price." -->

## What's hard about it

<!-- 2–4 bullets with the real engineering problems you solved. This is what a reviewer is looking for. -->
- 
- 

## How it works

```mermaid
flowchart LR
  A[Input] --> B[Stage 1] --> C[Stage 2] --> D[Output]
```

| Stage | Responsibility | LLM or code |
|---|---|---|
| | | |

More detail: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)

## Evaluation

<!-- What "correct" means, the dataset, the headline result and the most common failure. -->
- **Dataset:** N cases — how they were built and labeled
- **Metrics:** ...
- **Result:** ...
- **Top failure mode:** ...

Run it with `make eval`. CI runs the evals on every push against recorded fixtures. Full report: [docs/EVALS.md](docs/EVALS.md)

## Production readiness

| Concern | How it's handled |
|---|---|
| Deployment | Public URL ... |
| Rate limiting | ... |
| Observability | Cost and latency logged per request |
| External failures | ... |
| Secrets and data | ... |

## Key decisions

<!-- Top 3. One line each: decision → why → trade-off. Full log in DECISIONS.md -->
1. **...** — because ... Trade-off: ...
2. 
3. 

Full log: [docs/DECISIONS.md](docs/DECISIONS.md)

## Limitations

<!-- Honest and specific. A project that says what it doesn't do is more credible. -->
- 

## Roadmap

<!-- What's next, and what was left out of the MVP on purpose and why. -->
- [ ] 
- **Out of scope on purpose:** ...

## Run it locally

```bash
git clone https://github.com/<user>/<repo>.git
cd <repo>
cp .env.example .env   # add your keys
make dev
```

Requirements: ...

## Tech stack

...

## Disclaimer

<!-- Required when integrating third-party services. -->
This project is not affiliated with ... .

---

Built by **Santi** · [Portfolio](https://...) · [LinkedIn](https://...) · [GitHub](https://...)
