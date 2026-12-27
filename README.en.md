# Mohammed Mouhajer

**Generative AI & Automation | LLMs, RAG, AI Agents & Data Engineering**

[Portfolio en français](https://github.com/MedByteSystems/MedByteSystems/blob/main/README.md) · [LinkedIn](https://www.linkedin.com/in/mohammed-mouhajer-48053b2a8/) · [mouhajermed02@gmail.com](mailto:mouhajermed02@gmail.com) · Casablanca, Morocco

I’m a final-year engineering student at **EMSI Casablanca** specializing in AI, Data and Cloud. I use Python to match documents to requirements, help technicians diagnose system issues and check the quality of data before it reaches a dashboard.

**Available for a six-month final-year internship (PFE) starting in March 2027.**

## Engineering projects

### [TenderGuard AI · Document review for tenders](https://github.com/MedByteSystems/TenderGuard-AI/blob/main/README.en.md)

A bid reviewer needs to tell a missing certificate from an unreadable scan. A corrected document also needs to remain traceable to the right revision.

I paired clause retrieval in LangChain and Qdrant with explicit checks on supporting documents and financial totals. Reviewers can trace findings to the source and compare revisions before approval.

A test submission surfaced **four critical issues**, including a **700 MAD** discrepancy.

[Reproduce the 700 MAD discrepancy in a synthetic Word file](https://github.com/MedByteSystems/TenderGuard-AI/blob/main/test_review.py) · [Source retrieval](https://github.com/MedByteSystems/TenderGuard-AI/blob/main/backend/recherche.py)

### [ARI · Windows diagnostics with human approval](https://github.com/MedByteSystems/Agent-autonome-de-r-solution-d-incidents-IT/blob/main/README.en.md)

Two people can report the same printing problem while only one machine has a stopped service. The technician needs evidence before authorizing an action.

I used FastAPI and LangGraph to coordinate agents that analyze system and network observations. A technician approves each intervention. If remote providers fail, the workflow can switch to a local model via Ollama.

[Explore ten diagnostic scenarios](https://github.com/MedByteSystems/Agent-autonome-de-r-solution-d-incidents-IT/blob/main/AIMS/evaluation.py) · [Inspect the simulated failover test](https://github.com/MedByteSystems/Agent-autonome-de-r-solution-d-incidents-IT/blob/main/AIMS/test_routage_relais.py)

### [SmartBike · Forecasting bike station demand](https://github.com/MedByteSystems/SmartBike-Lakehouse/blob/main/README.en.md)

A dispatcher needs to move bikes before rush hour without creating a shortage at the pickup station. The number of bikes available now only tells part of the story.

I combined station updates from MySQL, Debezium and Kafka with historical trips in Spark and Delta Lake. A Spark MLlib Random Forest forecasts net flow **30 minutes ahead**. Operators review suggested transfers in Streamlit. Airflow orchestrates the pipeline, Great Expectations checks data quality and MLflow tracks experiments.

[View the historical mean benchmark on 78,277 synthetic trips](https://github.com/MedByteSystems/SmartBike-Lakehouse/blob/main/docs/baseline_demo.json) · [Inspect the Spark MLlib model](https://github.com/MedByteSystems/SmartBike-Lakehouse/blob/main/src/batch.py)

## Two more projects to explore

| Project | What you can verify |
| --- | --- |
| [RAG Scholar](https://github.com/MedByteSystems/Rag-learning-assistant/blob/main/README.en.md) | How can a student check a generated answer against a course? [See a sample answer](https://github.com/MedByteSystems/Rag-learning-assistant/blob/main/rag-learning-assistant/docs/images/rag-answer.png) and [inspect how the agent cites PDF pages](https://github.com/MedByteSystems/Rag-learning-assistant/blob/main/rag-learning-assistant/backend/agents/rag_agent.py#L165-L187). Ollama runs the models locally and ChromaDB retrieves the relevant passages. |
| [EODIP](https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform/blob/main/README.en.md) | How can analysts reconcile sales and purchases without double counting? Follow the [Python pipeline](https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform/blob/main/run_pipeline.py#L10-L16) from CSV ingestion to [SQL integrity checks](https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform/blob/main/src/validation/validate_pipeline.py#L77-L101) and the [Power BI dashboard](https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform/blob/main/docs/images/EODIP_Sales_SupplyChain_Dashboard.png.png). |

## Internship experience

**PERFECT IPP · Data Engineering**

Casablanca, June – September 2026

A product can appear in several sales and purchases. The [supply chain view](https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform/blob/main/sql/bi/vw_supply_chain_performance.sql) aggregates each side separately before joining the results.

I automated ingestion from six CSV files into PostgreSQL and modeled a warehouse with five dimensions and two fact tables. The cleaned synthetic dataset contains **98,315 sales** and **19,646 purchases**. The [EODIP dashboard](https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform/blob/main/docs/images/EODIP_Sales_SupplyChain_Dashboard.png.png) tracks seven indicators, including late deliveries.

**Omega Ingenieros · Software Engineering**

Rabat, July – September 2025

I built an incident tracking application with PHP and Laravel, including a dashboard and CSV export.

**EKM · Application Development**

Casablanca, March – April 2024

I developed React interfaces and Laravel REST APIs for inventory and order management.

[Compétences techniques](https://github.com/MedByteSystems/MedByteSystems/blob/main/README.fr.md#compétences-techniques) · [Formation](https://github.com/MedByteSystems/MedByteSystems/blob/main/README.fr.md#formation) · [Langues](https://github.com/MedByteSystems/MedByteSystems/blob/main/README.fr.md#langues)
