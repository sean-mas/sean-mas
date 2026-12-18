# Sean Kress

AI products rarely fail in the model. They fail in the decisions around it: which problem
to solve, what counts as good enough, and when to ship. Those decisions are my work as an
AI product manager, and I build and test the systems myself so they rest on evidence.

I build along Google's **Agent Development Lifecycle (ADLC)**: intent first, guardrails and must-hold rules
in code, evals in CI, quality weighed against cost before deployment, then a
clear call to keep, revise or stop.

**Lately I've been working on**

- Which controls notice when an AI agent fails quietly (my master thesis, on τ²-bench)
- When an automated judge can be trusted to approve an AI release
- How far a laptop-sized model goes with retrieval and fine-tuning
- Evaluating a RAG assistant while its documents, users, model and grader drift (in progress)

**About me:** AI product manager with 5+ years in regulated, data-heavy environments
(Oliver Wyman, Axel Springer, Rhenus), combining product discovery and stakeholder
alignment with hands-on AI engineering. Finishing the SPICED Academy AI engineering
programme and an M.Sc. in Data Science and Management (DBU Berlin) in spring 2027.

## Projects

| Project | What it is | What came out of it |
| --- | --- | --- |
| [**Beyond Arrival: AI companion for relocated families**](https://github.com/sean-mas/beyond-arrival-capstone)<br>Capstone | White-label companion that keeps supporting families after the relocation contract ends. RAG over 20 situation cards (Postgres/pgvector), personal data removed in code, crisis check, claim check, eval gate in CI. Live demo | Right card in the top 6 for 0.947 of cases; handover recall 0.42 to 0.92. The provider business model missed its pre-set bar (1 commitment from 22), so I stopped it. The judge agrees with my labels at κ 0.13 to 0.16, so its scores show direction only |
| [**Churn-aware repricing**](https://github.com/sean-mas/churn-aware-repricing)<br>Simulation | Agent-based model of a fee-repricing campaign in wealth management: how fast should a bank fix fees that drifted below schedule? | Phasing the increase captures 77% of the revenue upside for half the client losses (50 Monte Carlo runs per policy) |

## Course series: from data to a deployed AI product

Built in the SPICED Academy programme, one stage of taking AI to production per project.

| # | Project | What came out of it |
| --- | --- | --- |
| 0 | [Notebook to production code](https://github.com/sean-mas/notebook-to-production-code) | 23 fixes, including zip codes treated as numbers and a leaky split, lifted test R² from 0.844 to 0.875; tested pipeline and FastAPI service in Docker |
| 1 | [Data pipeline: did congestion pricing change NYC taxi revenue?](https://github.com/sean-mas/data-pipeline-congestion-pricing) | Postgres, dbt, Prefect, with checks that stop a wrong number. No visible effect on Green Taxi revenue; a classmate's pipeline matched to the cent |
| 2 | [Prediction service: taxi trip time](https://github.com/sean-mas/prediction-service-taxi-trip-time) | 24 MLflow runs; caught a leak in the course's reference model; the served model beats guessing the average by 52% |
| 3 | [Self-monitoring model](https://github.com/sean-mas/self-monitoring-model) | One month passed every drift check with 23% higher error; a monthly job opened retraining pull requests for a person to approve |
| 4 | [Support assistant: RAG that cites or refuses](https://github.com/sean-mas/support-assistant-rag) | 17 one-change variants on a fixed stress set. Letting an LLM decide whether the policy applies lifted the score from 0.65 to 0.89 for about 480 tokens per question |
| 5 | [RAG vs LoRA fine-tuning on a laptop-sized model](https://github.com/sean-mas/rag-vs-lora-fine-tuning) | The adapter beat plain RAG by +0.125, but one example in the prompt got within 0.025 of it. My rule, fixed before any model ran, asked for +0.10: **rejected** |
| 6 | AI evals in production | In progress; link follows |

## Research

| Project | What it is | What came out of it |
| --- | --- | --- |
| [**LLM judge reliability**](https://github.com/sean-mas/llm-judge-reliability) | Three LLM judges against human expert labels on FaithBench: 7,012 judgments, fourteen predictions committed before the test split was opened | Chance correction removes about 34 points of reported agreement; all three judges sit near κ 0.13. Across a 40.6-point band of release thresholds, every judge ships what the experts would block |
| [**Explainability benchmark: SHAP vs Captum**](https://github.com/sean-mas/explainability-benchmark-shap-vs-captum) | Where I started with explainable AI: two frameworks on a fine-tuned BERTweet sentiment model | Three of four pre-set hypotheses rejected; SHAP far more faithful and stable, Captum 1.37x faster |
| **Master thesis: which controls notice when an agent fails quietly?**<br>Upcoming | A control test harness on τ²-bench: five failure classes injected at the tool boundary, four control layers in shadow mode, about 1,800 pre-registered runs | Detection rate, false alarms and timing per control and failure type. Open source after submission in early 2027 |
