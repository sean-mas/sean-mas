# Sean Kress

AI product manager in Berlin. I work out which AI problems are worth solving, define how
we will know the product works, and decide when it is ready to ship. Then I build and test
it myself, and publish the code and the numbers, including what failed.

Most projects here follow the same loop: start from a real problem, set the bar for
success before building, build the smallest version that can answer the question, measure
it against a baseline, then decide: **keep, revise or stop.**

**Lately I've been working on**

- Which controls notice when an AI agent fails quietly (my master thesis, on τ²-bench)
- When an automated judge can be trusted to approve an AI release
- How far a laptop-sized model goes with retrieval and fine-tuning
- Evaluating a RAG assistant while its documents, users, model and grader drift (in progress)

## A bit about me

- **5+ years in product roles** in regulated, data-heavy environments, plus 4.5 years
  taking digital products to market as a freelancer.
- **Associate Team Lead (AI Product Manager), Oliver Wyman, 2026.** Ran the first
  competitor analysis for a wealth-management product whose sales had stalled, proposed
  the category it should own, and brought its AI features into production. Set up the
  team's first repeatable AI quality check; AI summaries held a faithfulness target above
  90% after go-live.
- **Product Owner Cloud & Data, Axel Springer, 2023 to 2025.** Proposed exiting a private
  cloud, which upper management approved and carried out. Led the Azure landing zone in
  4 months with 8 engineers; 100+ IT services moved onto it.
- **Product Owner, Rhenus Logistics, 2022 to 2023.** Started discovery where none existed:
  regular user conversations, click prototypes, automated prototype tests and product
  analytics.
- Finishing a full-time AI engineering programme (SPICED Academy) and an M.Sc. in Data
  Science and Management (DBU Berlin) in spring 2027. Claude Code is my pair programmer.

## Projects, with the product decision behind each

### [Beyond Arrival: AI companion for relocated families](https://github.com/sean-mas/beyond-arrival-capstone) · capstone, live demo

A white-label companion that keeps supporting relocated families after the relocation
provider's contract ends. RAG over 20 situation cards in Postgres/pgvector, a six-step
answer pipeline (personal data removed in code, crisis check, advice limits, retrieval,
answer, claim check), FastAPI, eval gate in CI, built along the six phases of the Agent
Development Lifecycle.

| | |
|---|---|
| **Problem** | Families who relocate lose support exactly when everyday problems start. The eval set is 99 real forum questions, word for word, plus 40 adversarial cases |
| **Success bar, set before outreach** | 1 commitment in time or money from 22 relocation providers |
| **What happened** | 8 providers and 3 industry bodies contacted; the one reply showed company budgets go to visas and housing, not aftercare. Bar missed, so I **stopped the provider business model** and documented why |
| **What I shipped anyway** | The right card is in the top 6 chunks for 0.947 of cases; handover to a person: recall 0.42 to 0.92 on 24 held-out posts |
| **Would I ship it?** | The retrieval, yes. The quality scores, no: the LLM judge agrees with my labels only at κ 0.13 to 0.16, so they show direction, not truth |

### [LLM judge reliability: how much agreement with experts is real?](https://github.com/sean-mas/llm-judge-reliability) · research

Three LLM judges (paid API, hosted open weights, a model on my laptop) against human expert
labels on FaithBench. 7,012 judgments, fourteen predictions committed before the test
split was opened, CI that re-derives every number.

| | |
|---|---|
| **Finding** | Correcting for chance removes about 34 points of the agreement the field reports. Across a 40.6-point band of release thresholds, every judge ships what the experts would block. The paid tier bought nothing measurable |
| **The product question** | When may an automated judge approve a release that a human expert might reject? |
| **My answer** | Only when (1) its chance-corrected agreement with experts on that exact task is measured and reaches κ 0.6, (2) a wrong approval is cheap or reversible, and (3) people spot-check what it approves. All three judges here sit near κ 0.13, so none would pass (1) |

### [RAG vs LoRA fine-tuning on a laptop-sized model](https://github.com/sean-mas/rag-vs-lora-fine-tuning) · course project

A support assistant on SmolLM2-135M, built as plain RAG and as RAG plus a LoRA adapter
trained locally, with 5 seeds and CI evals.

| | |
|---|---|
| **Decision rule, fixed before any model ran** | Keep the adapter only if it beats the best prompt-only system by 0.10 or more |
| **Result** | It beats plain RAG by +0.125, but one worked example in the prompt gets within 0.025 of it |
| **Decision** | **Reject.** One example in the prompt does almost the same job, with no training pipeline to maintain |

### [Churn-aware repricing in wealth management](https://github.com/sean-mas/churn-aware-repricing) · simulation

An agent-based model of a fee-repricing campaign, built from a question I met in my
wealth-management work: if a client book has drifted below its fee schedule, how fast
should you fix it?

| | |
|---|---|
| **Trade-off** | Higher fees earn more per client but drive some clients away, and the losses show up months later in a different report |
| **Result** | Phasing the increase captures 77% of the revenue upside for half the client losses (50 Monte Carlo runs per policy) |

## Course series: from data to a deployed AI product

Built in the SPICED Academy programme, one stage of taking AI to production per project.

| # | Project | What came out of it |
| --- | --- | --- |
| 0 | [Notebook to production code](https://github.com/sean-mas/notebook-to-production-code) | 23 fixes, including zip codes treated as numbers and a leaky split, lifted test R² from 0.844 to 0.875; tested pipeline and FastAPI service in Docker |
| 1 | [Data pipeline: did congestion pricing change NYC taxi revenue?](https://github.com/sean-mas/data-pipeline-congestion-pricing) | Postgres, dbt, Prefect, with checks that stop a wrong number. No visible effect on Green Taxi revenue; a classmate's pipeline matched to the cent |
| 2 | [Prediction service: taxi trip time](https://github.com/sean-mas/prediction-service-taxi-trip-time) | 24 MLflow runs; caught a leak in the course's reference model; the served model beats guessing the average by 52% |
| 3 | [Self-monitoring model](https://github.com/sean-mas/self-monitoring-model) | DVC, GitHub Actions, MLflow, Evidently, Prometheus, Grafana. One month passed every drift check with 23% higher error; a monthly job opened retraining pull requests for a person to approve |
| 4 | [Support assistant: RAG that cites or refuses](https://github.com/sean-mas/support-assistant-rag) | 17 one-change variants on a fixed stress set. Letting an LLM decide whether the policy applies lifted the score from 0.65 to 0.89 for about 480 tokens per question |
| 5 | [RAG vs LoRA fine-tuning](https://github.com/sean-mas/rag-vs-lora-fine-tuning) | See above: rejected by a rule fixed in advance |
| 6 | AI evals in production | In progress; link follows |

## Research

- [**Explainability benchmark: SHAP vs Captum**](https://github.com/sean-mas/explainability-benchmark-shap-vs-captum).
  Where I started with explainable AI. Three of four hypotheses I set thresholds for were
  rejected; SHAP is far more faithful and stable, Captum 1.37x faster.
- **Upcoming: master thesis on agent controls.** An agent that tells a customer a booking
  was changed when it was not raises no error. I am building a control test harness on
  τ²-bench: five failure classes injected at the tool boundary, four control layers in
  shadow mode (outcome check, code checks with read-back, an AI-judge monitor, a policy
  gate), and per cell the detection rate, false alarms and whether the alarm came before
  the damage. About 1,800 pre-registered runs, cost capped at 100 EUR. Open source after
  submission in early 2027.

**Earlier analysis work:**
[cost-sensitive-credit-risk](https://github.com/sean-mas/cost-sensitive-credit-risk) ·
[undervalued-homes-king-county](https://github.com/sean-mas/undervalued-homes-king-county)

---

If you are building an AI product and wondering when it is ready to ship, I would like to
hear about it: [LinkedIn](https://www.linkedin.com/in/sean-kress/). Or pick a repository
and try to break its numbers: most of them re-run end to end.
