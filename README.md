# Mohammed Mouhajer

**Generative AI & Data Engineering | LLMs, RAG and AI agents**

[Portfolio en français](https://github.com/MedByteSystems/MedByteSystems/blob/main/README.fr.md) · [LinkedIn](https://www.linkedin.com/in/mohammed-mouhajer-48053b2a8/) · [mouhajermed02@gmail.com](mailto:mouhajermed02@gmail.com) · Casablanca, Morocco

I’m a final-year engineering student at **EMSI Casablanca** specializing in AI, Data and Cloud. I use Python to match documents to requirements, help technicians diagnose system issues and check the quality of data before it reaches a dashboard.

**Available for a six-month final-year internship (PFE) starting in March 2027.**

## Explore the code

| Project | What you can verify |
| --- | --- |
| [RAG Scholar](https://github.com/MedByteSystems/Rag-learning-assistant) | [See a sample answer](https://github.com/MedByteSystems/Rag-learning-assistant/blob/main/rag-learning-assistant/docs/images/rag-answer.png) and [inspect how the agent cites PDF pages](https://github.com/MedByteSystems/Rag-learning-assistant/blob/main/rag-learning-assistant/backend/agents/rag_agent.py#L165-L187). Ollama runs the models locally and ChromaDB retrieves the relevant passages. |
| [EODIP](https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform) | Follow the [Python pipeline](https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform/blob/main/run_pipeline.py#L10-L16) from CSV ingestion to [SQL integrity checks](https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform/blob/main/src/validation/validate_pipeline.py#L77-L101) and the [Power BI dashboard](https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform/blob/main/docs/images/EODIP_Sales_SupplyChain_Dashboard.png.png). |

## Engineering projects

### TenderGuard AI · Document review for tenders

I built a retrieval-augmented generation (RAG) pipeline to match tender requirements to supporting documents. It extracts text from PDF and Word files, runs OCR on scanned pages and retrieves relevant passages with LangChain and Qdrant.

In a test submission, TenderGuard flagged **four critical issues**, including a **700 MAD** discrepancy in the declared amount.

### Windows diagnostics · AI agents with human approval

I used FastAPI and LangGraph to coordinate agents that analyze system and network data. A technician reviews each proposed action before it runs. I simulated a remote API outage and verified that the application switched to a local LLM through Ollama.

### Bike sharing · Forecasting station demand

I combined live station updates from MySQL, Debezium and Kafka with historical trips in Spark and Delta Lake. A Random Forest model trained with Spark MLlib forecasts bike flows **30 minutes ahead**. Operators can review suggested transfers in Streamlit. Airflow orchestrates the pipeline, Great Expectations checks data quality and MLflow tracks experiments.

## Internship experience

**PERFECT IPP · Data Engineering**

Casablanca, June – September 2026

I automated ingestion from six CSV files into PostgreSQL and modeled a warehouse with five dimensions and two fact tables. The cleaned synthetic dataset contains **98,315 sales** and **19,646 purchases**. The [EODIP dashboard](https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform/blob/main/docs/images/EODIP_Sales_SupplyChain_Dashboard.png.png) tracks seven indicators, including late deliveries.

**Omega Ingenieros · Software Engineering**

Rabat, July – September 2025

I built an incident tracking application with PHP and Laravel, including a dashboard and CSV export.

**EKM · Application Development**

Casablanca, March – April 2024

I developed React interfaces and Laravel REST APIs for inventory and order management.

[Compétences techniques](https://github.com/MedByteSystems/MedByteSystems/blob/main/README.fr.md#compétences-techniques) · [Formation](https://github.com/MedByteSystems/MedByteSystems/blob/main/README.fr.md#formation) · [Langues](https://github.com/MedByteSystems/MedByteSystems/blob/main/README.fr.md#langues)
