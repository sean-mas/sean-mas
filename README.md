# Sean Kress

**AI Product Manager in Berlin | From discovery to production**

I ask three questions. **Are we building the right product? Does it work? Can we trust the tests that say it works?**

I start with users and work with engineers through launch. I also write code myself, from the first Python experiment to a deployed service.

**Test what others might miss.** I [compared three AI judges with human experts](https://github.com/sean-mas/llm-judge-reliability) across 7,012 judgments. On these difficult cases, all three could approve releases the experts would block. My master's thesis investigates which controls catch silent agent failures before they affect users.

At Rhenus I worked with users to take a booking tool from slides to rollout. At Oliver Wyman I helped bring AI features into production and established quality checks for wealth-management summaries. My 5+ years in product roles also include enterprise cloud platforms and co-founding a startup.

## Product decisions you can inspect

| Question | What I learned | Decision |
| --- | --- | --- |
| [Beyond Arrival](https://github.com/sean-mas/beyond-arrival-capstone) · Who would fund support for families after relocation? | I deployed a working AI companion and built a 115-case evaluation suite. Outreach to eight providers and three industry bodies yielded two replies and no commitments. Both saw the need but little client demand. | I stopped pursuing provider funding. [Discovery retrospective](https://github.com/sean-mas/beyond-arrival-capstone/blob/master/docs/1-plan/product/discovery-retrospective.md) |
| [Support assistant](https://github.com/sean-mas/rag-vs-lora-fine-tuning) · Was fine-tuning worth maintaining? | On 40 support questions, fine-tuning gained 0.125 over plain retrieval but only 0.025 over a prompt with one example. | I kept the simpler approach. The gain fell short of my 0.10 threshold. |
| [AI judges](https://github.com/sean-mas/llm-judge-reliability) · Would I let a model approve a release? | I compared three judges with expert labels across 7,012 judgments on difficult cases. All three would approve batches that experts would block at a range of thresholds. | I would keep human review for this task. |
| [Azure documentation assistant](https://github.com/sean-mas/llm-evals-production) · Is it ready to release, and can I trust the test? | The launch check failed because the test itself was wrong. Later, short casual questions exposed a weakness my launch questions had hidden: 33% wrong refusals instead of 8%. | I fixed the test, then rejected two fixes for the refusals. Both answered too many questions the assistant should refuse. |
| [Bank pricing simulation](https://github.com/sean-mas/churn-aware-repricing) · How fast should fees change? | In the simulation, staged increases captured 77% of the revenue upside for half the client losses. | I would test staged increases before a wider rollout. These are simulated outcomes. |

I’m completing an M.Sc. in Data Science and Management at DBU Berlin and the SPICED Academy AI Engineering program.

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
| 6 | [AI evals in production: an Azure documentation assistant](https://github.com/sean-mas/llm-evals-production) | My own project, not a course assignment, to show how I evaluate an AI system step by step. The launch check failed at 47% against a 70% minimum; a validated scorer gave the same answers 84%. Then five simulated changes and two fixes **rejected** by a rule written first |

## Research

| Project | What it is | What came out of it |
| --- | --- | --- |
| [**LLM judge reliability**](https://github.com/sean-mas/llm-judge-reliability) | Three LLM judges against human expert labels on FaithBench: 7,012 judgments, fourteen predictions committed before the test split was opened | Chance correction removes about 34 points of reported agreement; all three judges sit near κ 0.13. Across a 40.6-point band of release thresholds, every judge ships what the experts would block |
| [**Explainability benchmark: SHAP vs Captum**](https://github.com/sean-mas/explainability-benchmark-shap-vs-captum) | Where I started with explainable AI: two frameworks on a fine-tuned BERTweet sentiment model | Three of four pre-set hypotheses rejected; SHAP far more faithful and stable, Captum 1.37x faster |
| **Master thesis: which controls notice when an agent fails quietly?**<br>In progress | A control test harness on τ²-bench: five failure classes injected at the tool boundary, four control layers in shadow mode, about 1,800 planned runs | Detection rate, false alarms and timing per control and failure type. Open source after submission in early 2027 |
