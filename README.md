# Sean Kress

AI product manager who builds. Berlin.

Four and a half years as a digital freelancer and five years in product roles.
Each layer paid into the next. Freelancing taught me to work out what a client
actually needed before anyone wrote it down. Product work turned that into
discipline: requirements precise enough to test (CPRE-certified), which turns out
to be exactly what building reliable AI systems demands.

The thing I am best at is **building alignment**. In regulated, data-heavy
environments, engineering, compliance, legal and the business each arrive with a
different definition of done, and getting all of them behind one direction is what
decides whether a product ships at all.

What was missing was building the systems myself. Since July 2026 I have been
building that skill: a full-time AI engineering programme (SPICED Academy) alongside
a part-time M.Sc. in Data Science and Management (DBU Berlin), both finishing in
spring 2027. Most of what is below was built in that time, with Claude Code as my pair
programmer.

## What I work on

**Making AI systems trustworthy enough to ship.** A demo that works is not a
system that works. The gap between the two is where AI products fail: quietly,
months in, when a model drifts, an edge case compounds, or an agent reports a
change it never made. I defined evaluation workflows for LLM features in a
regulated wealth-management product, where "it looks good" is not an answer anyone
can sign off on.

So every project here follows the same pattern:

1. **Intent first.** What must it do, what must it never do, how will we know.
2. **A baseline before any model.** The simplest thing that could work, so a model
   has to earn its place.
3. **Evals as the test.** Test sets fixed before the first run, one change per
   experiment, results that CI re-derives.
4. **Safety decided in code.** Models judge and write; rules that must hold are
   checks, not prompts.
5. **Honest numbers.** Including the ones that did not work, and how far the
   measuring instrument itself can be trusted.

## Projects

### AI products and evaluation

| Project | What it is | What came out of it |
| --- | --- | --- |
| [**beyond-arrival-capstone**](https://github.com/sean-mas/beyond-arrival-capstone) | A white-label AI companion that keeps supporting relocated families after the relocation provider's contract ends. Live demo on Render. RAG over 20 situation cards in Postgres/pgvector, a six-step answer pipeline (personal data removed in code, crisis check, advice limits, retrieval, answer, claim check), FastAPI backend, built along the six phases of the Agent Development Lifecycle with an eval gate in CI | 115 test cases with a frozen held-out set labelled blind. The right card is in the top 6 chunks for 0.947 of cases. Four answer models compared against a no-model baseline; the shipped one leads on relevance (0.81) and useful next steps (0.79). The LLM judge behind those scores agrees with my human labels only at κ 0.13 to 0.16, so I report them as direction, not truth. Handover to a person: recall 0.42 to 0.92 on 24 held-out posts |
| [**rag-support-assistant**](https://github.com/sean-mas/rag-support-assistant) | A support assistant that answers only from approved policy documents, cites every sentence, refuses when the policy does not cover the question and ignores instructions hidden in documents. Python, Qdrant, open-source embedding models, Groq | 17 variants, each changing one thing, scored for quality and tokens on a 32-question stress set fixed before the first run. Better search barely moved the score; letting an LLM decide whether the policy applies lifted it from 0.65 to 0.89 for about 480 tokens per question. A token-economy rule then chose the context size |
| [**llm-judge-reliability**](https://github.com/sean-mas/llm-judge-reliability) | Three LLM judges (paid frontier API, hosted open weights, a model on my laptop) measured against human expert labels on FaithBench. 7,012 judgments, fourteen predictions committed to git before the test split was opened, CI that re-derives every published number | Correcting for chance removes about 34 points of the agreement the field reports. No tier was distinguishable from another, so the 22 USD the paid arm cost bought nothing I could measure. Across a 40.6-point band of release thresholds, every judge ships what the human labels would block |

### ML engineering and MLOps

| Project | What it is | What came out of it |
| --- | --- | --- |
| [**cicd-monitoring-mlops**](https://github.com/sean-mas/cicd-monitoring-mlops) | A model inside a complete MLOps loop: DVC-versioned data, retraining with a quality gate in GitHub Actions, MLflow registry, FastAPI, Evidently, Prometheus and Grafana, and a monthly job that opens a retraining pull request instead of shipping a model by itself | Drift checks and the real-error check catch different problems: one month passed every drift check while the model's error was 23% higher. Running unattended, the monthly job found two newer months that had fallen behind and opened retraining pull requests for both |
| [**end-to-end-ml-microservice**](https://github.com/sean-mas/end-to-end-ml-microservice) | From 3.5 million raw taxi trips to a tested FastAPI prediction service in Docker, with 24 runs compared in MLflow and the winner promoted in the model registry | Caught a leak in the course's reference model (a feature known only after the trip), retired that version with the reason, and served an honest model that beats guessing by 52% |
| [**nyc-taxi-congestion-pricing-pipeline**](https://github.com/sean-mas/nyc-taxi-congestion-pricing-pipeline) | ELT pipeline with Postgres, dbt and Prefect, extended from 3 to 18 months to answer a real question | Congestion pricing left no visible mark on Green Taxi trips or revenue; the January drop was smaller than the winter dip a year earlier. A classmate's independent pipeline matched the numbers to the cent |

### Earlier analysis work

[shap-vs-captum-benchmark](https://github.com/sean-mas/shap-vs-captum-benchmark) ·
[churn-aware-repricing](https://github.com/sean-mas/churn-aware-repricing) ·
[cost-sensitive-credit-risk](https://github.com/sean-mas/cost-sensitive-credit-risk) ·
[undervalued-homes-king-county](https://github.com/sean-mas/undervalued-homes-king-county)

## Building next: master thesis on agent controls

**Which controls actually notice when an AI agent fails quietly?** An agent that
tells a customer a booking was changed when it was not raises no error. Teams
surround agents with evaluations, monitors, AI judges and guardrails, but there is
little evidence on which of them catches which failure, and whether in time.

For my master thesis I am building a **control test harness** on τ²-bench, an open
benchmark where an agent serves a simulated customer under a written policy:

- **Fault injection at the tool boundary.** Five failure classes, from loud tool
  errors to quiet ones such as a save that reports success but changes nothing, or
  a plausible wrong price.
- **Four control layers in shadow mode.** The benchmark's outcome check,
  deterministic code checks (including read-back of every save), an AI-judge
  monitor from a different model family, and a policy gate before every write.
- **Three numbers per cell.** Detection rate, false-alarm rate, and whether the
  alarm came before or after the damaging action. Then: which smallest combination
  of controls is enough.
- **Pre-registered and enforced in code.** About 1,800 runs, predictions committed
  before measurement, and a harness that refuses to run if its code differs from
  the frozen version. Model cost capped at 100 EUR.
- **A dashboard as demonstrator** that shows not only what the agents do, but how
  far each control's verdict can be trusted.

The harness will be released as open source after submission in early 2027.

## Background

- **Product craft:** requirements engineering (CPRE), product ownership (CSPO),
  stakeholder alignment, discovery, product analytics
- **Shipped:** evaluation workflows for LLM features in a regulated
  wealth-management product (Oliver Wyman), product ownership of an enterprise
  cloud landing zone adopted by 100+ IT services and a RAG assistant concept (Axel
  Springer), product analytics for data-driven prioritisation (Rhenus)
- **Stack:** Python, FastAPI, PostgreSQL and pgvector, Qdrant, Docker, GitHub
  Actions, MLflow, DVC, dbt, Prefect, Prometheus and Grafana, LLM APIs (Groq,
  OpenAI-compatible, local models), Claude Code for AI-assisted development
- **Studying:** M.Sc. Data Science and Management (DBU Berlin), AI Engineering at
  SPICED Academy
- **Languages:** German and English native, Spanish fluent

## Elsewhere

[LinkedIn](https://www.linkedin.com/in/sean-kress)
