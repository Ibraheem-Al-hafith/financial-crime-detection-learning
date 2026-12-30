# Learning Roadmap

This roadmap supports the 14-day platform project. It is a guide, not a requirement to study every topic to the same depth.

| No. | Learning area | Questions to answer | Practical direction |
|---|---|---|---|
| 00 | Financial-crime foundations | What are fraud, money laundering, AML, transaction monitoring, alerts, and suspicious activity? | Small examples distinguishing fraud from AML scenarios. |
| 01 | Engineering foundations | How should a Python project be structured, configured, versioned, and checked? | Initialize a minimal project with `uv`, Git, linting, and CI. |
| 02 | Transaction data and events | What makes a transaction record valid? What are event time, processing time, duplicates, and idempotency? | Inspect and validate a small dataset. |
| 03 | AML typologies and rules | What patterns may warrant review, and how can rules represent them? | Explore simple temporal/relational examples. |
| 04 | Supervised learning | What do labels mean? How do class imbalance, temporal splits, and leakage affect evaluation? | Train a baseline only if data labels support it. |
| 05 | Anomaly detection | What does an anomaly score mean, and why is an anomaly not necessarily suspicious? | Compare a simple unsupervised baseline. |
| 06 | Evaluation and decisions | How do thresholds affect alert volume, precision, recall, and review capacity? | Compare models/rules under explicit operating constraints. |
| 07 | Streaming and reliability | How do producers, consumers, retries, ordering, and offsets work? | Demonstrate only if streaming is justified. |
| 08 | Persistence and alert workflows | How should alerts be stored, inspected, updated, and traced? | Minimal persistence and alert representation. |
| 09 | ML lifecycle and monitoring | How are experiments, model versions, drift, and model health tracked? | Use a lifecycle tool if it adds value. |
| 10 | APIs and observability | How are services exposed and monitored? | Minimal API and useful metrics. |
| 11 | Testing, performance, and security | What should be tested, measured, and protected? | Test shared/system behavior and measure real bottlenecks. |

## Study method

For each concept:
1. Read one or more reliable resources.
2. Write an explanation in your own words.
3. Include a real-world example where possible.
4. Identify what is still confusing.
5. Send the explanation and sources to ChatGPT for review.
6. Create a concise Markdown note after correcting misunderstandings.
7. Create a notebook only when a practical demonstration adds value.
8. Update `progress.md` and the root `README.md` index.
