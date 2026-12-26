# Mohammed Mouhajer

**Generative AI & Data Engineering** · Casablanca, Morocco

[LinkedIn](https://www.linkedin.com/in/mohammed-mouhajer-48053b2a8/) · [Email](mailto:mouhajermed02@gmail.com)

I build AI agents and document search tools in Python. I also use SQL and Python to automate data quality checks. You can [inspect how RAG Scholar cites PDF pages](https://github.com/MedByteSystems/Rag-learning-assistant) or [trace sales data from CSV files to Power BI](https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform).

I’m a final-year engineering student at **EMSI Casablanca**, specializing in AI, Data and Cloud. I’m available for a **six-month engineering internship (PFE) starting in March 2027**.

## Generative AI and automation

### TenderGuard AI · Checking tender submissions

I built a retrieval-augmented generation (RAG) pipeline that matches tender requirements to supporting documents. It extracts text from PDF and Word files, runs OCR on scanned pages and retrieves relevant passages with LangChain and Qdrant.

In a test submission, TenderGuard flagged **four critical issues**, including a **700 MAD** discrepancy in the declared amount.

### [RAG Scholar](https://github.com/MedByteSystems/Rag-learning-assistant)

This local assistant answers questions about course PDFs and cites the file and page. It routes requests to specialized agents, runs language models locally with Ollama and retrieves passages from ChromaDB.

[See a sample answer](https://github.com/MedByteSystems/Rag-learning-assistant/blob/main/rag-learning-assistant/docs/images/rag-answer.png) · [Architecture and setup](https://github.com/MedByteSystems/Rag-learning-assistant/tree/main/rag-learning-assistant#readme)

### Windows diagnostics · AI agents with human approval

I used FastAPI and LangGraph to coordinate agents that analyze system and network data and recommend diagnostic steps. A technician must approve each action before it runs. I simulated a remote API outage to verify that the application switches to a local LLM through Ollama.

## Data engineering and machine learning

### [EODIP](https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform)

During my Data Engineering internship at **PERFECT IPP**, I automated ingestion from six CSV files into PostgreSQL. The pipeline checks for duplicates, missing values and invalid references. The cleaned synthetic dataset contains **98,315 sales** and **19,646 purchases**. A Power BI dashboard tracks seven indicators, including late deliveries.

[Python pipeline](https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform/blob/main/run_pipeline.py) · [Validation checks](https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform/blob/main/src/validation/validate_pipeline.py) · [Power BI dashboard](https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform/blob/main/docs/images/EODIP_Sales_SupplyChain_Dashboard.png.png)

### Bike sharing · Forecasting station demand

I combined live availability updates from MySQL, Debezium and Kafka with historical trips in Spark and Delta Lake. A Random Forest model trained with Spark MLlib forecasts bike flows **30 minutes ahead** so operators can plan transfers before stations fill up or run out of bikes. Airflow orchestrates the pipeline, Great Expectations checks the data and MLflow tracks experiments.
