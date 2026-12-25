# Architecture

<!-- Goal: a reviewer can explain the system after two minutes on this page. -->

## Context

<!-- What the system talks to: users, external APIs, model providers, storage. -->

```mermaid
flowchart LR
  User --> App
  App --> LLM[(Model provider)]
  App --> Ext[(External API)]
  App --> DB[(Database)]
```

## Components

| Component | Responsibility | Inputs → Outputs | Tested by |
|---|---|---|---|
| | | | |

## The LLM boundary

<!-- The most important section. What the model decides, what code guarantees,
and how model outputs are validated (schemas, allow-lists, retries, fallbacks). -->

| The model decides | Code guarantees |
|---|---|
| | |

## Data flow

<!-- One request end to end, numbered. -->
1. 
2. 
3. 

## Data model

<!-- Core entities only, with the fields that matter. -->

## External dependencies and failure modes

| Dependency | Failure | Detection | Behavior |
|---|---|---|---|
| | Timeout | | |
| | Schema change | Daily live smoke test | |
| Model provider | Invalid output | Schema validation | Retry once, then fail with a clear message |

## Observability

<!-- What is logged per request (cost, latency, model, tokens, errors) and where to see it. -->

## Extension points

<!-- Where the next version plugs in without a rewrite. -->
