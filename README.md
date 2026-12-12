# learning

A running log of what I'm learning on the road **Data Engineer → Data Scientist → ML Engineer**: strong fundamentals first, then adjacent skills, built up [every day](https://jamesclear.com/continuous-improvement).

**Updated**: Weekly | **Current Focus**: dbt Fundamentals · PL-300 (Power BI Data Analyst) | **Target markets**: 🇦🇺 Australia · 🇻🇳 Vietnam · 🇸🇬 Singapore

**Legend**: ✅ Done · ⏳ In progress · ⬜ Not started · **DE** Data Engineer · **DS** Data Scientist · **MLE** ML Engineer

## Contents

- [Current Focus](#current-focus)
- [Roadmap at a Glance](#roadmap-at-a-glance)
- [Skills Map](#skills-map)
- [Foundations](#foundations)
- [Data Engineering](#data-engineering)
- [Analytics & BI](#analytics--bi)
- [Data Science](#data-science)
- [ML Engineering](#ml-engineering)
- [Infrastructure & Cloud](#infrastructure--cloud)
- [Career](#career)
- [Portfolio Projects](#portfolio-projects)
- [What the Market Asks For (AU · VN · SG)](#what-the-market-asks-for-au--vn--sg)
- [Sources](#sources)

---

## Current Focus

|Course|Category|Progress|
|---|---|---|
|[dbt Fundamentals](https://learn.getdbt.com/learn/course/dbt-fundamentals)|[Data Transformation (dbt)](#data-transformation-dbt)|⏳|
|[PL-300: Microsoft Power BI Data Analyst](https://learn.microsoft.com/en-us/credentials/certifications/data-analyst-associate/)|[BI & Visualization](#bi--visualization)|⏳|

---

## Roadmap at a Glance

```
 PHASE 1: DATA ENGINEER            PHASE 2: DATA SCIENTIST           PHASE 3: ML ENGINEER
 ───────────────────────           ───────────────────────           ────────────────────
 SQL · Python · Git · Linux        Statistics & probability          Deep learning (PyTorch)
 Data modeling (Kimball)           EDA & feature engineering         Model serving & APIs
 dbt · Power BI (PL-300)    ──▶    Classical ML (scikit-learn)  ──▶  MLOps (MLflow, CI/CD)
 Airflow · Docker                  Model evaluation                  Docker · Kubernetes
 Spark · Kafka                     A/B testing & causal basics       LLMs · RAG · agents · evals
 Snowflake / Databricks            Churn, forecasting, segmentation  Monitoring & drift
 Cloud (AWS / Azure / GCP)         Storytelling for business         Cloud ML (SageMaker, Vertex)
```

Each phase builds on the one before it. Data engineering makes you the person who can *get and shape the data*. Data science makes you the person who can *learn from it*. ML engineering makes you the person who can *ship it to production*.

---

## Skills Map

Which categories each role needs. **●●●** core · **●●** important · **●** nice to have. The phase column says when to study it.

|Group|Category|DE|DS|MLE|Phase|
|---|---|---|---|---|---|
|Foundations|[Programming](#programming)|●●●|●●●|●●●|1|
||[Maths & Statistics](#maths--statistics)|●|●●●|●●●|2|
||[Software Engineering](#software-engineering)|●●●|●●|●●●|1|
|Data Engineering|[Data Modeling & Warehousing](#data-modeling--warehousing)|●●●|●●|●|1|
||[Databases & Storage](#databases--storage)|●●●|●|●●|1|
||[Data Transformation (dbt)](#data-transformation-dbt)|●●●|●●|●|1|
||[Data Ingestion](#data-ingestion)|●●●|●●|●|1|
||[Workflow Orchestration](#workflow-orchestration)|●●●|●|●●|1|
||[Big Data Processing](#big-data-processing)|●●●|●|●●|1|
||[Streaming](#streaming)|●●|●|●|1|
||[Data Quality & Governance](#data-quality--governance)|●●●|●●|●●|1|
|Analytics & BI|[BI & Visualization](#bi--visualization)|●●|●●●|●|1|
||[Communication & Storytelling](#communication--storytelling)|●●|●●●|●●|2|
|Data Science|[Machine Learning](#machine-learning)|●|●●●|●●●|2|
||[Experimentation & Causal Inference](#experimentation--causal-inference)||●●●|●|2|
||[Business Analytics](#business-analytics)|●|●●●|●|2|
|ML Engineering|[Deep Learning](#deep-learning)||●|●●●|3|
||[MLOps](#mlops)|●|●|●●●|3|
||[Model Serving & Optimization](#model-serving--optimization)|||●●●|3|
||[LLMs & Generative AI](#llms--generative-ai)|●|●●|●●●|3|
||[Research (optional)](#research-optional)|||●|3|
|Infrastructure & Cloud|[Containers & Kubernetes](#containers--kubernetes)|●●|●|●●●|1 → 3|
||[Infrastructure as Code & CI/CD](#infrastructure-as-code--cicd)|●●|●|●●|1 → 3|
||[Cloud Platforms](#cloud-platforms)|●●●|●●|●●●|1 → 3|
|Career|[Career](#career)|●●|●●|●●|all|

---

## Foundations

> Skills every role needs, whatever the stack

### Programming

**Used in:** DE · DS · MLE | **Tools:** Python, SQL, Bash, Scala / Java (optional)

- [ ] SQL: joins, window functions, CTEs, query plans, performance
- [ ] Python: pandas / polars, typing, OOP, generators, packaging
- [ ] Bash scripting
- [ ] Optional: Scala or Java basics for Spark and Kafka

|Format|Resource|Length|Progress|
|---|---|---|---|
|Practice|[SQLBolt](https://sqlbolt.com/)||⬜|
||[DataLemur SQL questions](https://datalemur.com/)||⬜|
|Course|[Kaggle Learn: Python, Pandas](https://www.kaggle.com/learn)||⬜|

### Maths & Statistics

**Used in:** DS · MLE | **Topics:** probability, statistics, linear algebra, calculus

- [ ] Probability: distributions, conditional probability, Bayes' rule
- [ ] Statistics: CLT, confidence intervals, hypothesis tests, Bayesian basics
- [ ] Linear algebra: vectors, matrices, eigenvalues, SVD
- [ ] Calculus: derivatives, gradients, chain rule (for backprop)

|Format|Resource|Length|Progress|
|---|---|---|---|
|Youtube|[StatQuest: Statistics Fundamentals](https://www.youtube.com/@statquest)||⬜|
||[3Blue1Brown: Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab)|16 videos|⬜|
|Book|[Practical Statistics for Data Scientists](https://www.oreilly.com/library/view/practical-statistics-for/9781492072935/)|360 pgs|⬜|

### Software Engineering

**Used in:** DE · DS · MLE | **Tools:** Git, Linux, pytest, FastAPI

- [ ] Git: branching, rebasing, pull requests
- [ ] Linux and the command line
- [ ] Testing with pytest, linting, clean code
- [ ] REST APIs: consuming them, and building them with FastAPI
- [ ] Data structures and algorithms (for interviews)
- [ ] System design basics

|Format|Resource|Length|Progress|
|---|---|---|---|
|Book|[Pro Git](https://git-scm.com/book/en/v2)||⬜|
|MIT|[The Missing Semester](https://missing.csail.mit.edu/)|11 lectures|⬜|
|Practice|[NeetCode 150](https://neetcode.io/practice)|150 problems|⬜|
|Github|[ByteByteGo: System Design 101](https://github.com/ByteByteGoHq/system-design-101)||⬜|

---

## Data Engineering

> Build reliable batch and streaming pipelines, from raw data to tested, documented, modeled tables

|Format|Resource|Length|Progress|
|---|---|---|---|
|Course|[DataTalksClub: Data Engineering Zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp) (covers most categories below)|~9 wks|⬜|
|Book|[Fundamentals of Data Engineering](https://www.oreilly.com/library/view/fundamentals-of-data/9781098108298/)|450 pgs|⬜|
||[Designing Data-Intensive Applications](https://dataintensive.net/)|616 pgs|⬜|

### Data Modeling & Warehousing

**Used in:** DE · DS | **Tools:** Snowflake, BigQuery, Databricks, Delta Lake, Iceberg, Trino

- [ ] Star schema, facts and dimensions, slowly changing dimensions (SCDs)
- [ ] Normalization, OLTP vs OLAP
- [ ] Kimball vs Data Vault
- [ ] Data lake, warehouse, lakehouse, data mesh
- [ ] Snowflake: warehouses, stages, time travel, cost control
- [ ] Databricks / BigQuery basics
- [ ] Open table formats: Delta Lake, Iceberg; query engines: Trino

|Format|Resource|Length|Progress|
|---|---|---|---|
|Book|[The Data Warehouse Toolkit (Kimball)](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/books/data-warehouse-dw-toolkit/)|600 pgs|⬜|
|Course|[Snowflake: Hands-On Essentials](https://learn.snowflake.com/)||⬜|
||[Databricks Academy](https://www.databricks.com/learn/training/home)||⬜|
|Cert|[SnowPro Core](https://learn.snowflake.com/en/certifications/snowpro-core/) (named by AU consultancies)||⬜|
||[Databricks Data Engineer Associate](https://www.databricks.com/learn/certification/data-engineer-associate) (Spark / lakehouse roles in VN and SG)||⬜|

### Databases & Storage

**Used in:** DE · MLE | **Tools:** PostgreSQL, MongoDB, DynamoDB, S3, ADLS, GCS

- [ ] Relational databases: PostgreSQL, indexes, transactions
- [ ] NoSQL: document and key-value stores (MongoDB / DynamoDB)
- [ ] Blob storage: S3 / ADLS / GCS, file formats (Parquet, Avro)

|Format|Resource|Length|Progress|
|---|---|---|---|
|Docs|[PostgreSQL Tutorial](https://www.postgresql.org/docs/current/tutorial.html)||⬜|
|Course|[MongoDB University](https://learn.mongodb.com/)||⬜|

### Data Transformation (dbt)

**Used in:** DE · DS | **Tools:** dbt Core, dbt Cloud

- [ ] Models, `ref`, materializations
- [ ] Layers: staging → intermediate → marts
- [ ] Sources and freshness
- [ ] Data tests (generic and singular), documentation
- [ ] Macros and Jinja, packages
- [ ] Incremental models, snapshots
- [ ] Deployment: environments and jobs

|Format|Resource|Length|Progress|
|---|---|---|---|
|dbt Learn|[dbt Fundamentals](https://learn.getdbt.com/learn/course/dbt-fundamentals)|~5h|⏳|
|Cert|[dbt Certified Developer](https://www.getdbt.com/certifications/analytics-engineer-certification-exam)||⬜|

**dbt Fundamentals modules**

|Module|Progress|
|---|---|
|Welcome & who is an analytics engineer|⬜|
|Set up dbt (warehouse + repo connection)|⬜|
|Models (`ref`, materializations, staging → marts)|⬜|
|Sources (`source`, freshness)|⬜|
|Data tests (generic + singular)|⬜|
|Documentation (`description`, `dbt docs`)|⬜|
|Deployment (environments, jobs)|⬜|
|Final assessment|⬜|

### Data Ingestion

**Used in:** DE · DS | **Tools:** requests, BeautifulSoup / Playwright, Airbyte, Fivetran, Debezium

- [ ] Pulling from REST APIs: pagination, rate limits, auth
- [ ] Web scraping
- [ ] ELT tools: Airbyte / Fivetran
- [ ] Change data capture (CDC) with Debezium
- [ ] Batch vs incremental loads

|Format|Resource|Length|Progress|
|---|---|---|---|
|Docs|[Airbyte Docs](https://docs.airbyte.com/)||⬜|
||[Debezium Tutorial](https://debezium.io/documentation/reference/stable/tutorial.html)||⬜|

### Workflow Orchestration

**Used in:** DE · MLE | **Tools:** Apache Airflow (also Dagster, Prefect)

- [ ] DAGs, operators, sensors
- [ ] Retries, SLAs, backfills, idempotency
- [ ] Running dbt from Airflow

|Format|Resource|Length|Progress|
|---|---|---|---|
|Course|[Astronomer Academy: Airflow 101](https://academy.astronomer.io/)||⬜|
|Docs|[Airflow Tutorial](https://airflow.apache.org/docs/apache-airflow/stable/tutorial/fundamentals.html)||⬜|

### Big Data Processing

**Used in:** DE · MLE | **Tools:** Apache Spark / PySpark, Databricks, Hadoop / Hive

- [ ] DataFrames and Spark SQL
- [ ] Partitioning, shuffles, join strategies
- [ ] Reading execution plans, tuning
- [ ] Hadoop ecosystem basics: HDFS, Hive (common in VN)

|Format|Resource|Length|Progress|
|---|---|---|---|
|Book|[Learning Spark, 2nd Ed.](https://pages.databricks.com/rs/094-YMS-629/images/LearningSpark2.0.pdf)|400 pgs|⬜|
|Docs|[PySpark Getting Started](https://spark.apache.org/docs/latest/api/python/getting_started/index.html)||⬜|

### Streaming

**Used in:** DE | **Tools:** Apache Kafka, Spark Structured Streaming, Flink

- [ ] Kafka: topics, partitions, consumer groups, offsets
- [ ] Event-driven architecture
- [ ] Spark Structured Streaming / Flink basics

|Format|Resource|Length|Progress|
|---|---|---|---|
|Course|[Confluent Developer: Kafka 101](https://developer.confluent.io/courses/)||⬜|

### Data Quality & Governance

**Used in:** DE · DS · MLE | **Tools:** dbt tests, Great Expectations, data catalogs

- [ ] Data tests and validation
- [ ] Observability: freshness, volume, schema changes
- [ ] Lineage and catalogs
- [ ] Privacy and compliance (AU Privacy Act, SG PDPA and MAS rules, VN data rules)
- [ ] Access control and data classification

|Format|Resource|Length|Progress|
|---|---|---|---|
|Docs|[Great Expectations](https://docs.greatexpectations.io/)||⬜|

---

## Analytics & BI

> Turn data into dashboards and decisions

### BI & Visualization

**Used in:** DE · DS | **Tools:** Power BI, DAX, Power Query, Tableau, matplotlib, seaborn, plotly

- [ ] Power BI: Power Query, star-schema semantic models, DAX
- [ ] Report design and interactivity
- [ ] Row-level security (RLS), workspaces, refresh
- [ ] Python plotting: matplotlib / seaborn / plotly
- [ ] Tableau awareness (SG finance roles)

|Format|Resource|Length|Progress|
|---|---|---|---|
|Microsoft|[PL-300 Study Guide (skills measured)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)||⬜|
||[Course PL-300T00: Microsoft Power BI Data Analyst](https://learn.microsoft.com/en-us/training/courses/pl-300t00)||⏳|
||[Practice Assessment](https://learn.microsoft.com/en-us/credentials/certifications/practice-assessments-for-microsoft-certifications)||⬜|
|Cert|[Microsoft Certified: Power BI Data Analyst Associate](https://learn.microsoft.com/en-us/credentials/certifications/data-analyst-associate/)|100 min, pass 700|⬜|

**PL-300 exam domains**

|Exam domain|Weight|Progress|
|---|---|---|
|Prepare the data (Power Query, cleaning, profiling)|25–30%|⬜|
|Model the data (star schema, relationships, DAX, performance)|25–30%|⬜|
|Visualize and analyze the data (reports, interactivity, AI visuals)|25–30%|⬜|
|Manage and secure Power BI (workspaces, RLS, refresh, sharing)|15–20%|⬜|

### Communication & Storytelling

**Used in:** DE · DS · MLE

- [ ] Explaining results to non-technical audiences
- [ ] Turning a business question into a data question (scoping)
- [ ] Slide decks and written reports
- [ ] Technical writing (READMEs, design docs)

|Format|Resource|Length|Progress|
|---|---|---|---|
|Book|[Storytelling with Data](https://www.storytellingwithdata.com/books)|260 pgs|⬜|
|Course|[Google: Technical Writing One](https://developers.google.com/tech-writing/one)||⬜|

---

## Data Science

> Turn business questions into analyses and models, and explain the results

### Machine Learning

**Used in:** DS · MLE | **Tools:** scikit-learn, XGBoost, LightGBM, statsmodels

- [ ] EDA, data cleaning, feature engineering on messy real-world data
- [ ] Supervised: linear and logistic regression, trees, random forests, gradient boosting
- [ ] Unsupervised: clustering, PCA
- [ ] Model evaluation: cross-validation, ROC-AUC / PR-AUC, calibration
- [ ] Pitfalls: leakage, class imbalance, overfitting

|Format|Resource|Length|Progress|
|---|---|---|---|
|Course|[Machine Learning Specialization (Andrew Ng)](https://www.coursera.org/specializations/machine-learning-introduction)|3 courses|⬜|
||[DataTalksClub: ML Zoomcamp](https://github.com/DataTalksClub/machine-learning-zoomcamp)||⬜|
||[Kaggle Learn: Feature Engineering, Intermediate ML](https://www.kaggle.com/learn)||⬜|
|Book|[An Introduction to Statistical Learning (Python)](https://www.statlearning.com/)|600 pgs|⬜|
||[Hands-On Machine Learning (Géron)](https://www.oreilly.com/library/view/hands-on-machine-learning/9781098125967/)|850 pgs|⬜|

### Experimentation & Causal Inference

**Used in:** DS | **Tools:** statsmodels, scipy

- [ ] A/B tests: power, sample size, significance
- [ ] Variance reduction (CUPED)
- [ ] When A/B tests break: network effects, switchback and geo tests
- [ ] Causal basics: diff-in-diff, propensity scores, uplift modeling

|Format|Resource|Length|Progress|
|---|---|---|---|
|Udacity|[A/B Testing](https://www.udacity.com/course/ab-testing--ud257)||⬜|
|Book|[Trustworthy Online Controlled Experiments](https://experimentguide.com/)|290 pgs|⬜|

### Business Analytics

**Used in:** DS | **Topics:** churn, CLV, forecasting, segmentation

- [ ] Churn prediction and retention modeling
- [ ] Customer lifetime value (CLV)
- [ ] Customer segmentation
- [ ] Time-series forecasting

|Format|Resource|Length|Progress|
|---|---|---|---|
|Book|[Forecasting: Principles and Practice](https://otexts.com/fpp3/)||⬜|

---

## ML Engineering

> Train, ship, serve, and monitor ML and LLM systems in production

### Deep Learning

**Used in:** MLE | **Tools:** PyTorch (also JAX, TensorFlow)

- [ ] Backprop, optimizers, regularization, training dynamics
- [ ] PyTorch in depth
- [ ] Architectures: CNNs, RNNs / sequence models, Transformers, attention

|Format|Resource|Length|Progress|
|---|---|---|---|
|Course|[fast.ai: Practical Deep Learning for Coders](https://course.fast.ai/)|9 lessons|⬜|
||[Andrej Karpathy: Neural Networks Zero to Hero](https://karpathy.ai/zero-to-hero.html)||⬜|
||[PyTorch Tutorials](https://pytorch.org/tutorials/)||⬜|
|Book|[Dive into Deep Learning](https://d2l.ai/)||⬜|

### MLOps

**Used in:** MLE | **Tools:** MLflow, Weights & Biases, Kubeflow, feature stores

- [ ] Experiment tracking and model registry
- [ ] Feature stores
- [ ] CI/CD for ML, reproducible training
- [ ] Monitoring: data and model drift, alerting, retraining

|Format|Resource|Length|Progress|
|---|---|---|---|
|Course|[DataTalksClub: MLOps Zoomcamp](https://github.com/DataTalksClub/mlops-zoomcamp)||⬜|
||[Made With ML](https://madewithml.com/)||⬜|
|Book|[Designing Machine Learning Systems (Chip Huyen)](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/)|386 pgs|⬜|

### Model Serving & Optimization

**Used in:** MLE | **Tools:** FastAPI, vLLM, ONNX, TensorRT

- [ ] Batch vs real-time serving
- [ ] Model APIs with FastAPI
- [ ] LLM serving with vLLM
- [ ] Optimization: quantization, distillation, ONNX / TensorRT

|Format|Resource|Length|Progress|
|---|---|---|---|
|Docs|[FastAPI Tutorial](https://fastapi.tiangolo.com/tutorial/)||⬜|
||[vLLM Docs](https://docs.vllm.ai/)||⬜|

### LLMs & Generative AI

**Used in:** DS · MLE | **Tools:** OpenAI / Anthropic / Bedrock / Azure OpenAI APIs, LangChain, LangGraph, pgvector, OpenSearch, Pinecone, FAISS

- [ ] LLM APIs, prompting, structured output
- [ ] RAG: chunking, embeddings, vector DBs, reranking
- [ ] Agents and tool use (LangGraph)
- [ ] Workflow automation (sales flows with n8n / Zapier-style tools)
- [ ] Fine-tuning (LoRA)
- [ ] Evaluation: LLM-as-judge, regression suites, human review loops

|Format|Resource|Length|Progress|
|---|---|---|---|
|Course|[Hugging Face: LLM Course](https://huggingface.co/learn/llm-course)||⬜|
||[DataTalksClub: LLM Zoomcamp](https://github.com/DataTalksClub/llm-zoomcamp)||⬜|
||[DeepLearning.AI Short Courses (RAG, agents, evals)](https://www.deeplearning.ai/short-courses/)||⬜|
|Book|[AI Engineering (Chip Huyen)](https://www.oreilly.com/library/view/ai-engineering/9781098166298/)|530 pgs|⬜|
|Cert|[Microsoft AI-102: Azure AI Engineer](https://learn.microsoft.com/en-us/credentials/certifications/azure-ai-engineer/) (Azure OpenAI shops)||⬜|

### Research (optional)

**Used in:** research-scientist roles (Reference JD 2)

- [ ] Read papers regularly
- [ ] Reproduce one paper end to end
- [ ] Distributed training basics

|Format|Resource|Length|Progress|
|---|---|---|---|
|Paper|[Attention Is All You Need](https://arxiv.org/abs/1706.03762)||⬜|

---

## Infrastructure & Cloud

> Run all of the above in the cloud: start in Phase 1 and go deeper in Phase 3

### Containers & Kubernetes

**Used in:** DE · MLE | **Tools:** Docker, Docker Compose, Kubernetes

- [ ] Docker images, Dockerfiles, Compose
- [ ] Kubernetes: pods, deployments, services, jobs

|Format|Resource|Length|Progress|
|---|---|---|---|
|Docs|[Docker: Get Started](https://docs.docker.com/get-started/)||⬜|
||[Kubernetes Basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/)||⬜|

### Infrastructure as Code & CI/CD

**Used in:** DE · MLE | **Tools:** Terraform, GitHub Actions

- [ ] Terraform: providers, state, modules
- [ ] CI/CD pipelines with GitHub Actions

|Format|Resource|Length|Progress|
|---|---|---|---|
|Docs|[HashiCorp: Terraform Tutorials](https://developer.hashicorp.com/terraform/tutorials)||⬜|
||[GitHub Actions Quickstart](https://docs.github.com/en/actions/writing-workflows/quickstart)||⬜|

### Cloud Platforms

**Used in:** DE · DS · MLE | **Tools:** AWS (S3, Glue, Redshift, SageMaker, Bedrock), Azure (ADLS, Fabric, Azure ML, Azure OpenAI), GCP (BigQuery, Vertex AI)

- [ ] Learn one cloud in depth (AWS is the safest pick for AU and SG)
- [ ] Cloud data services: storage, warehouse, ETL
- [ ] Cloud ML services: SageMaker / Vertex AI / Azure ML
- [ ] IAM, networking basics, cost control

|Format|Resource|Length|Progress|
|---|---|---|---|
|Cert|[AWS Certified Data Engineer – Associate](https://aws.amazon.com/certification/certified-data-engineer-associate/) (DE)||⬜|
||[Microsoft DP-700: Fabric Data Engineer](https://learn.microsoft.com/en-us/credentials/certifications/fabric-data-engineer-associate/) (DE, pairs well with PL-300)||⬜|
||[AWS Certified Machine Learning Engineer – Associate](https://aws.amazon.com/certification/certified-machine-learning-engineer-associate/) (MLE, SageMaker / Bedrock are essential in AU)||⬜|
||[Google Cloud Professional ML Engineer](https://cloud.google.com/learn/certification/machine-learning-engineer) (MLE, Vertex AI)||⬜|

---

## Career

**Used in:** DE · DS · MLE

- [ ] Resume and LinkedIn profile for each target market
- [ ] English for interviews (many VN roles serve foreign clients)
- [ ] Mock interviews: SQL, Python, ML, system design
- [ ] Work rights and visa rules (AU work rights, SG citizen / PR-only roles)

|Format|Resource|Length|Progress|
|---|---|---|---|
|Book|[The Tech Resume Inside Out](https://thetechresume.com)|280 pgs|⬜|
|Practice|Mock interviews in English, and write project READMEs in English||⬜|

---

## Portfolio Projects

> One end-to-end project per phase, built around the kinds of problems in the reference JDs

|Phase|Project|Stack|Progress|
|---|---|---|---|
|DE|**Restaurant data growth engine**: scrape and pull public restaurant / F&B data from APIs, then clean, enrich, and load it into a CRM-ready warehouse|Python, Airflow, dbt, Snowflake or BigQuery, Docker|⬜|
|DE|**Streaming pipeline**: Kafka → Spark Structured Streaming → Delta / Iceberg → dashboard|Kafka, Spark, Databricks, Power BI|⬜|
|DS|**Customer churn and retention model**: EDA, gradient boosting, calibration, uplift-style targeting, plus a slide deck for a non-technical audience|pandas, scikit-learn, LightGBM, Power BI|⬜|
|DS|**A/B test analysis**: power analysis, CUPED, result write-up|Python, statsmodels|⬜|
|MLE|**Deploy the churn model**: FastAPI service, MLflow registry, CI/CD, drift monitoring|MLflow, Docker, Kubernetes, GitHub Actions, AWS|⬜|
|MLE|**AI sales assistant**: RAG over company docs plus agent tools for lead enrichment, with an eval suite|LLM API, pgvector, LangGraph, LLM-as-judge|⬜|

---

## What the Market Asks For (AU · VN · SG)

A snapshot from job postings on Employment Hero, Workable, ITviec, VietnamWorks, JobStreet, Indeed, and careers.gov.sg (December 2026), plus 3 reference job descriptions. This comes from a sample of individual postings, so treat it as a guide and not a survey.

**Key:** ●●● almost every posting · ●● common · ● sometimes

### Data Engineer

|Category|Skill|🇦🇺 AU|🇻🇳 VN|🇸🇬 SG|Notes|
|---|---|---|---|---|---|
|Programming|SQL + Python|●●●|●●●|●●●|Employment Hero: Python in 84% of AU DE listings, pipeline design in 80%|
|Programming|Java / Scala|●|●●|●|Reference JD 3|
|Data Modeling|Dimensional modeling, OLTP/OLAP|●●|●●|●●●|SG asks about lake / warehouse / lakehouse / mesh|
|Data Modeling|Snowflake / Databricks|●●●|●●|●●|Certs valued: SnowPro Core, Databricks DE|
|Databases & Storage|RDBMS + NoSQL + blob storage|●●|●●|●●|Reference JD 3|
|Transformation|dbt (staging → intermediate → marts)|●●●|●●|●●|AU's most common pairing is **Snowflake + dbt**|
|Orchestration|Airflow|●●|●●●|●●|VN: "Airflow strongly preferred"|
|Big Data|Spark / PySpark (partitioning, shuffles, plans)|●●|●●●|●●|VN also asks for Trino, Hadoop/Hive, Iceberg/Delta|
|Streaming|Kafka / streaming / CDC|●|●●|●●|Flink and Spark Structured Streaming show up in VN|
|Governance|Governance / privacy / compliance|●●|●|●●●|SG: MAS, data classification; AU: privacy regs|
|Containers|Docker / Kubernetes|●●|●●|●●|Kubernetes is common in VN platform roles|
|Cloud|AWS / Azure / GCP|●●●|●●|●●●|SG gov roles ask for AWS/Azure certs|

### Data Scientist

|Category|Skill|🇦🇺 AU|🇻🇳 VN|🇸🇬 SG|Notes|
|---|---|---|---|---|---|
|Programming|Python + SQL|●●●|●●●|●●●|ITviec: Python used by ~43% of DS, SQL ~40%|
|Software Engineering|Git + engineering practices|●●|●●|●|AU: "version control and governance practices"|
|Experimentation|Statistics, hypothesis testing, A/B testing|●●|●●●|●●|VN interviews go into network effects, switchback and geo tests|
|Machine Learning|ML + model evaluation|●●●|●●●|●●●|Reference JD 1|
|Machine Learning|Messy real-world data & EDA|●●●|●●|●●|Reference JD 1|
|Business Analytics|Churn / retention / customer analytics|●●|●●|●|Reference JD 1|
|BI & Visualization|Power BI / Tableau|●●|●|●●|SG finance roles name Tableau|
|Communication|Explaining to non-technical people|●●●|●●|●●●|Reference JD 1, plus most SG postings|
|Governance|Privacy-enhancing tech / synthetic data|●|●|●●|SG|
|LLMs & Ingestion|LLMs, automation, scraping, APIs|●●|●●|●●|Reference JD 1 lists these as an advantage|

### ML Engineer

|Category|Skill|🇦🇺 AU|🇻🇳 VN|🇸🇬 SG|Notes|
|---|---|---|---|---|---|
|Machine Learning|Python + ML fundamentals|●●●|●●●|●●●||
|Deep Learning|PyTorch (TensorFlow / JAX)|●●|●●|●●|Reference JD 2: DL fundamentals, sequence models, training dynamics|
|MLOps|MLflow / Kubeflow, CI/CD, versioning|●●●|●●●|●●●||
|Containers|Docker + Kubernetes|●●|●●●|●●||
|Serving|vLLM, ONNX, TensorRT, quantization|●|●●|●●||
|LLMs|LLM apps (OpenAI / Bedrock / Azure OpenAI)|●●●|●●●|●●|AU: Bedrock and SageMaker often listed as essential|
|LLMs|RAG + vector DBs (pgvector, OpenSearch, FAISS)|●●●|●●|●●||
|LLMs|Agents (LangChain / LangGraph)|●●|●●|●●||
|LLMs|LLM evaluation (LLM-as-judge, regression suites)|●●|●●|●●|VN (OPSWAT)|
|Cloud|SageMaker / Vertex / Azure ML|●●●|●●|●●|AWS ML cert is "highly desirable" in AU|
|Research|Papers (NeurIPS / ICML / ICLR)|●|●|●|Research-scientist roles only (Reference JD 2)|

### Market notes

- **🇦🇺 Australia**: The stack is mostly Snowflake + dbt + Airflow, on AWS or Azure. Many roles are at consultancies. Some require Australian work rights or a security clearance. Mining is a large share of DS jobs. In the posting sample, senior DE pay ran from about AUD 120k to 208k.
- **🇻🇳 Vietnam**: Big-data stacks are common (Spark, Hadoop/Hive, Trino, Kafka, Airflow, Airbyte). Many roles are with outsourcing or product companies serving foreign clients, so **English** is often required. Expect hands-on Spark depth, such as tuning and reading execution plans.
- **🇸🇬 Singapore**: Postings lean on architecture and governance: lakehouse, data mesh, CDC, MAS and finance rules. Government roles use GCC, SHIP-HATS, and TechPass. Some roles are open only to citizens or PRs. In the posting sample, AI/ML engineer pay ran around SGD 7k to 11k per month.

### Reference job descriptions (screenshots)

1. **Data Science intern (Sydney consultancy)**: Python, SQL, ML and model evaluation, messy real-world data, explaining results to non-technical people. LLMs, automation, web scraping, APIs, and cloud are a plus. Example projects: churn prediction, a restaurant CRM growth engine, AI sales automation.
2. **ML research (PhD level)**: ML, probability and statistics, deep learning fundamentals (architectures, sequence modeling, training dynamics, optimization), PyTorch / TensorFlow / JAX, publications.
3. **Data Engineer**: Spark, Python, SQL plus Java, Scala, or Kafka. Data integration pipelines, RDBMS, NoSQL, blob storage. AWS, Azure, or GCP, plus Docker or OpenStack.

---

## Sources

Market snapshot built from job postings and career pages (December 2026):

- 🇦🇺 [Employment Hero: Data Engineer career guide](https://employmenthero.com/career-advice/data-engineer/) · [Senior Data Engineer (Snowflake, dbt, Airflow)](https://employmenthero.com/jobs/position/softwarescale-senior-data-engineer-snowflake-dbt-airflow-6aldw/) · [Senior Snowflake / dbt Engineer](https://employmenthero.com/jobs/position/wattlecore-technologies-pty-ltd-senior-snowflake-dbt-engineer-9unit) · [Intelligen: Consultant Data Engineer (Snowflake)](https://apply.workable.com/intelligen-group/jobs/view/61A9C21E8C.md) · [Xero: Data Engineer](https://jobs.anitab.org/companies/xero/jobs/86234294-data-engineer-data-platforms) · [Hays: Data science jobs](https://www.hays.com.au/it/data-science-jobs) · [Indeed AU: Data Scientist](https://au.indeed.com/Data-Scientist-jobs) · [MYOB: Senior AI Engineer](https://jobs.lever.co/myob-2/ac143cf9-be7f-4919-9297-7dfefdabf150) · [Hays: ML Platform Engineer](https://www.hays.com.au/job-detail/ml-platform-engineer-nsw---sydney-cbd_2958390) · [Machine Learning Engineer (APS6)](https://employmenthero.com/jobs/position/wattlecore-technologies-pty-ltd-machine-learning-engineer-aps6-9y2yt/)
- 🇻🇳 [ITviec: Data Engineer (Ahamove)](https://itviec.com/it-jobs/data-engineer-ahamove-0552) · [ITviec: Middle Data Engineer (Spark, Trino)](https://itviec.com/it-jobs/middle-data-engineer-apache-spark-trino-imip-technology-and-solution-consultancy-5547) · [VietnamWorks: Senior Data Engineer](https://www.vietnamworks.com/senior-data-engineer-2000446-jv) · [ITviec: Data Scientist (Python, SQL, English)](https://itviec.com/viec-lam-it/data-scientist-python-sql-english-hiptech-solution-3905) · [ITviec: Senior Data Scientist](https://itviec.com/viec-lam-it/senior-data-scientist-spiraledge-0613) · [ITviec blog: Data Scientist salaries](https://itviec.com/blog/?p=88578) · [ITviec: Senior ML Engineer](https://itviec.com/viec-lam-it/senior-machine-learning-engineer-keytechx-3033) · [ITviec: ML Engineer (CADDi)](https://itviec.com/it-jobs/machine-learning-engineer-python-cloud-ai-caddi-vietnam-co-ltd-4049) · [OPSWAT: ML Engineer](https://jobs.bpc.com/companies/opswat/jobs/90960076-machine-learning-engineer) · [CareerLink: Data Scientist guide](https://www.careerlink.vn/cam-nang-viec-lam/tim-viec/data-scientist-la-gi)
- 🇸🇬 [Indeed SG: Data engineering jobs](https://sg.indeed.com/q-data-engineering-jobs.html) · [CSIT: Data Engineer](https://jobs.lever.co/csit/26a57501-f8ed-4406-b51b-33e27c6a7eca) · [Temus: Data Engineer](https://job-boards.greenhouse.io/temus/jobs/5211840008) · [JobStreet SG: Data Scientist](https://sg.jobstreet.com/data-scientist-jobs/full-time) · [Robert Half: Applying for DS jobs in Singapore](https://www.roberthalf.com/sg/en/insights/landing-job/how-apply-data-scientist-jobs-singapore) · [Indeed SG: ML Engineer](https://sg.indeed.com/Machine-Learning-Engineer-jobs) · [EPAM: Senior MLOps Engineer](https://careers.epam.com/en/vacancy/senior-software-engineer-mlops-blti9i5gclwlc6yk56a_en) · [Tenth Revolution: Senior AI Platform](https://www.tenthrevolution.com/job/senior-it-con-ai-platform/)
- Certs: [Microsoft PL-300 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)

Format inspired by [amitness/learning](https://github.com/amitness/learning).
