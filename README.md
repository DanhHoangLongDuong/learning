# learning

A running log of what I'm learning on the road **Data Engineer → Data Scientist → ML Engineer**: strong fundamentals first, then adjacent skills, built up [every day](https://jamesclear.com/continuous-improvement).

**Updated**: Weekly | **Current Focus**: dbt Fundamentals · PL-300 (Power BI Data Analyst) | **Target markets**: 🇦🇺 Australia · 🇻🇳 Vietnam · 🇸🇬 Singapore

**Timeline**: [TIMELINE.md](TIMELINE.md) says what to do when: data engineering first, then a full switch to ML research in July 2027, aiming for an AI/ML PhD (applications due ~Dec 2028)

**Already learned**: ✅ SQL · ✅ Python (pandas, NumPy) · ✅ Power BI (basic) · ✅ Looker Studio (basic) · ✅ Git (basic)

**Legend**: ✅ Done · ⏳ In progress · ⬜ Not started · **DE** Data Engineer · **DS** Data Scientist · **MLE** ML Engineer

**Resources**: only hands-on courses. **Official** means the tool's own course or tutorial. **Udemy** means the most-rated hands-on course for that tool. **Course** means a widely recommended free or paid program with labs or projects.

## Contents

- [dbt Fundamentals](#dbt-fundamentals)
- [PL-300: Power BI Data Analyst](#pl-300-power-bi-data-analyst)
- [Data Engineering](#data-engineering)
- [Data Science](#data-science)
- [ML Engineering](#ml-engineering)
- [Infrastructure & Cloud](#infrastructure--cloud)

---

## dbt Fundamentals

> Builds on: SQL ✅ · Git ✅

- [ ] Models, `ref`, materializations
- [ ] Layers: staging → intermediate → marts
- [ ] Sources and freshness
- [ ] Data tests (generic and singular), documentation
- [ ] Macros and Jinja, packages
- [ ] Incremental models, snapshots
- [ ] Deployment: environments and jobs

|Format|Resource|Length|Progress|
|---|---|---|---|
|Official|[dbt Fundamentals](https://learn.getdbt.com/learn/course/dbt-fundamentals)|~5h|⏳|
||[dbt Learn catalog: Jinja & Macros, Advanced Testing, Refactoring SQL](https://learn.getdbt.com/catalog)||⬜|
|Udemy|[The Complete dbt Bootcamp: Zero to Hero + Certification Prep](https://www.udemy.com/course/complete-dbt-data-build-tool-bootcamp-zero-to-hero-learn-dbt/)|13h|⬜|
|Cert|[dbt Certified Developer](https://www.getdbt.com/certifications/analytics-engineer-certification-exam)||⬜|

|dbt Fundamentals module|Progress|
|---|---|
|Welcome & who is an analytics engineer|⬜|
|Set up dbt (warehouse + repo connection)|⬜|
|Models (`ref`, materializations, staging → marts)|⬜|
|Sources (`source`, freshness)|⬜|
|Data tests (generic + singular)|⬜|
|Documentation (`description`, `dbt docs`)|⬜|
|Deployment (environments, jobs)|⬜|
|Final assessment|⬜|

---

## PL-300: Power BI Data Analyst

> Builds on: Power BI (basic) ✅ · Looker Studio (basic) ✅ · SQL ✅

|Format|Resource|Length|Progress|
|---|---|---|---|
|Official|[Course PL-300T00: Microsoft Power BI Data Analyst](https://learn.microsoft.com/en-us/training/courses/pl-300t00)||⏳|
||[PL-300 hands-on lab files (Microsoft Learning, GitHub)](https://github.com/MicrosoftLearning/PL-300-Microsoft-Power-BI-Data-Analyst)||⬜|
||[PL-300 Study Guide (skills measured)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)||⬜|
||[Free Practice Assessment](https://learn.microsoft.com/en-us/credentials/certifications/practice-assessments-for-microsoft-certifications)||⬜|
|Udemy|[Microsoft Power BI: PL-300 Certification Prep (Maven Analytics)](https://www.udemy.com/course/microsoft-power-bi-certification-da-100-exam-prep/)||⬜|
|Cert|[Microsoft Certified: Power BI Data Analyst Associate](https://learn.microsoft.com/en-us/credentials/certifications/data-analyst-associate/)|100 min, pass 700|⬜|

|Exam domain|Weight|Progress|
|---|---|---|
|Prepare the data (Power Query, cleaning, profiling)|25–30%|⬜|
|Model the data (star schema, relationships, DAX, performance)|25–30%|⬜|
|Visualize and analyze the data (reports, interactivity, AI visuals)|25–30%|⬜|
|Manage and secure Power BI (workspaces, RLS, refresh, sharing)|15–20%|⬜|

---

## Data Engineering

> Build reliable batch and streaming pipelines, from raw data to tested, documented, modeled tables. Transformation is covered in [dbt Fundamentals](#dbt-fundamentals).

|Format|Resource|Length|Progress|
|---|---|---|---|
|Course|[DataTalksClub: Data Engineering Zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp) (free; homework and a final project cover most categories below)|~9 wks|⬜|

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
|Official|[Snowflake: Hands-On Essentials (free badges)](https://learn.snowflake.com/)||⬜|
||[Databricks Academy (free self-paced + Free Edition workspace)](https://www.databricks.com/learn/training/home)||⬜|
|Udemy|[Data Warehouse – The Ultimate Guide](https://www.udemy.com/course/data-warehouse-the-ultimate-guide/)||⬜|
||[Snowflake – The Complete Masterclass](https://www.udemy.com/course/snowflake-masterclass/)|18.5h|⬜|
||[Databricks Certified Data Engineer Associate – Preparation](https://www.udemy.com/course/databricks-certified-data-engineer-associate/)|6h|⬜|
|Cert|[SnowPro Core](https://learn.snowflake.com/en/certifications/snowpro-core/) (named by AU consultancies)||⬜|
||[Databricks Data Engineer Associate](https://www.databricks.com/learn/certification/data-engineer-associate) (Spark / lakehouse roles in VN and SG)||⬜|

### Databases & Storage

**Used in:** DE · MLE | **Tools:** PostgreSQL, MongoDB, DynamoDB, S3, ADLS, GCS

- [ ] PostgreSQL internals: indexes, transactions, query plans
- [ ] NoSQL: document and key-value stores (MongoDB / DynamoDB)
- [ ] Blob storage: S3 / ADLS / GCS, file formats (Parquet, Avro)

|Format|Resource|Length|Progress|
|---|---|---|---|
|Official|[PostgreSQL Tutorial](https://www.postgresql.org/docs/current/tutorial.html)||⬜|
||[MongoDB University (free, with labs)](https://learn.mongodb.com/)||⬜|

### Data Ingestion

**Used in:** DE · DS | **Tools:** requests, Scrapy / Playwright, Airbyte, Fivetran, Debezium

- [ ] Pulling from REST APIs: pagination, rate limits, auth
- [ ] Web scraping
- [ ] ELT tools: Airbyte / Fivetran
- [ ] Change data capture (CDC) with Debezium
- [ ] Batch vs incremental loads

|Format|Resource|Length|Progress|
|---|---|---|---|
|Official|[Scrapy Tutorial](https://docs.scrapy.org/en/latest/intro/tutorial.html)||⬜|
||[Debezium Tutorial](https://debezium.io/documentation/reference/stable/tutorial.html)||⬜|
|Udemy|[The Complete Hands-on Introduction to Airbyte](https://www.udemy.com/course/the-complete-hands-on-introduction-to-airbyte/)||⬜|

### Workflow Orchestration

**Used in:** DE · MLE | **Tools:** Apache Airflow (also Dagster, Prefect)

- [ ] DAGs, operators, sensors
- [ ] Retries, SLAs, backfills, idempotency
- [ ] Running dbt from Airflow

|Format|Resource|Length|Progress|
|---|---|---|---|
|Official|[Astronomer Academy: Airflow 101 (free)](https://academy.astronomer.io/)||⬜|
||[Airflow Tutorial](https://airflow.apache.org/docs/apache-airflow/stable/tutorial/fundamentals.html)||⬜|
|Udemy|[The Complete Hands-On Introduction to Apache Airflow 3](https://www.udemy.com/course/the-complete-hands-on-course-to-master-apache-airflow/)|4.5h|⬜|

### Big Data Processing

**Used in:** DE · MLE | **Tools:** Apache Spark / PySpark, Databricks, Hadoop / Hive

- [ ] DataFrames and Spark SQL
- [ ] Partitioning, shuffles, join strategies
- [ ] Reading execution plans, tuning
- [ ] Hadoop ecosystem basics: HDFS, Hive (common in VN)
- [ ] Optional: Scala or Java basics for Spark and Kafka

|Format|Resource|Length|Progress|
|---|---|---|---|
|Official|[PySpark Getting Started (live notebooks)](https://spark.apache.org/docs/latest/api/python/getting_started/index.html)||⬜|
|Udemy|[Taming Big Data with Apache Spark 4 and Python – Hands On!](https://www.udemy.com/course/taming-big-data-with-apache-spark-hands-on/)|9h|⬜|

### Streaming

**Used in:** DE | **Tools:** Apache Kafka, Spark Structured Streaming, Flink

- [ ] Kafka: topics, partitions, consumer groups, offsets
- [ ] Event-driven architecture
- [ ] Spark Structured Streaming / Flink basics

|Format|Resource|Length|Progress|
|---|---|---|---|
|Official|[Confluent Developer: Kafka 101 and more (free, with exercises)](https://developer.confluent.io/courses/)||⬜|
|Udemy|[Apache Kafka Series – Learn Apache Kafka for Beginners v3](https://www.udemy.com/course/apache-kafka/)||⬜|

### Data Quality & Governance

**Used in:** DE · DS · MLE | **Tools:** dbt tests, Great Expectations, data catalogs

- [ ] Data tests and validation
- [ ] Observability: freshness, volume, schema changes
- [ ] Lineage and catalogs
- [ ] Privacy and compliance (AU Privacy Act, SG PDPA and MAS rules, VN data rules)
- [ ] Access control and data classification

|Format|Resource|Length|Progress|
|---|---|---|---|
|Official|[Great Expectations (GX Core) tutorials](https://docs.greatexpectations.io/docs/core/introduction/)||⬜|
||[dbt Learn: Advanced Testing](https://learn.getdbt.com/catalog)||⬜|

---

## Data Science

> Turn business questions into analyses and models, and explain the results. Builds on: Python (pandas, NumPy) ✅ · SQL ✅

### Statistics & Maths

**Used in:** DS · MLE | **Topics:** probability, statistics, linear algebra, calculus

- [ ] Probability: distributions, conditional probability, Bayes' rule
- [ ] Statistics: CLT, confidence intervals, hypothesis tests, Bayesian basics
- [ ] Linear algebra: vectors, matrices, eigenvalues, SVD
- [ ] Calculus: derivatives, gradients, chain rule (for backprop)

|Format|Resource|Length|Progress|
|---|---|---|---|
|Course|[Mathematics for Machine Learning and Data Science (DeepLearning.AI, Python labs)](https://www.coursera.org/specializations/mathematics-for-machine-learning-and-data-science)|3 courses|⬜|
|Udemy|[Statistics for Data Science and Business Analysis (365 Careers)](https://www.udemy.com/course/statistics-for-data-science-and-business-analysis/)|5h|⬜|

### Machine Learning

**Used in:** DS · MLE | **Tools:** scikit-learn, XGBoost, LightGBM, statsmodels, matplotlib / seaborn

- [ ] EDA, data cleaning, feature engineering on messy real-world data
- [ ] Plotting in Python: matplotlib / seaborn / plotly
- [ ] Supervised: linear and logistic regression, trees, random forests, gradient boosting
- [ ] Unsupervised: clustering, PCA
- [ ] Model evaluation: cross-validation, ROC-AUC / PR-AUC, calibration
- [ ] Pitfalls: leakage, class imbalance, overfitting

|Format|Resource|Length|Progress|
|---|---|---|---|
|Course|[Machine Learning Specialization (Andrew Ng, with labs)](https://www.coursera.org/specializations/machine-learning-introduction)|3 courses|⬜|
||[DataTalksClub: ML Zoomcamp (free; includes a churn prediction project)](https://github.com/DataTalksClub/machine-learning-zoomcamp)||⬜|
||[Kaggle Learn: Intermediate ML, Feature Engineering, Data Visualization](https://www.kaggle.com/learn)||⬜|
|Udemy|[Machine Learning A-Z: ML, DL, AI with Python & R](https://www.udemy.com/course/machinelearning/)||⬜|

### Experimentation & Causal Inference

**Used in:** DS | **Tools:** statsmodels, scipy

- [ ] A/B tests: power, sample size, significance
- [ ] Variance reduction (CUPED)
- [ ] When A/B tests break: network effects, switchback and geo tests
- [ ] Causal basics: diff-in-diff, propensity scores, uplift modeling

|Format|Resource|Length|Progress|
|---|---|---|---|
|Course|[Udacity: A/B Testing (by Google, with a final project)](https://www.udacity.com/course/ab-testing--ud257)||⬜|
||[DataCamp: A/B Testing in Python](https://www.datacamp.com/courses/ab-testing-in-python)|4h|⬜|

### Business Analytics

**Used in:** DS | **Topics:** churn, CLV, forecasting, segmentation

- [ ] Churn prediction and retention modeling
- [ ] Customer lifetime value (CLV)
- [ ] Customer segmentation
- [ ] Time-series forecasting

|Format|Resource|Length|Progress|
|---|---|---|---|
|Course|[Kaggle Learn: Time Series](https://www.kaggle.com/learn/time-series)||⬜|
||Churn: covered in the [ML Zoomcamp](https://github.com/DataTalksClub/machine-learning-zoomcamp) churn project||⬜|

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
|Official|[PyTorch Tutorials](https://pytorch.org/tutorials/)||⬜|
|Course|[fast.ai: Practical Deep Learning for Coders (free)](https://course.fast.ai/)|9 lessons|⬜|
||[Deep Learning Specialization (Andrew Ng, with labs)](https://www.coursera.org/specializations/deep-learning)|5 courses|⬜|
|Udemy|[PyTorch for Deep Learning Bootcamp (Daniel Bourke)](https://www.udemy.com/course/pytorch-for-deep-learning/)|52h|⬜|

### MLOps

**Used in:** MLE | **Tools:** MLflow, Weights & Biases, Kubeflow, feature stores

- [ ] Experiment tracking and model registry
- [ ] Feature stores
- [ ] CI/CD for ML, reproducible training
- [ ] Monitoring: data and model drift, alerting, retraining

|Format|Resource|Length|Progress|
|---|---|---|---|
|Official|[MLflow Getting Started](https://mlflow.org/docs/latest/ml/getting-started/)||⬜|
|Course|[DataTalksClub: MLOps Zoomcamp (free, with a final project)](https://github.com/DataTalksClub/mlops-zoomcamp)||⬜|
||[Made With ML (free)](https://madewithml.com/)||⬜|
|Udemy|[MLOps with AWS – Bootcamp – Zero to Hero](https://www.udemy.com/course/practical-mlops-for-data-scientists-devops-engineers-aws/)||⬜|

### Model Serving & Optimization

**Used in:** MLE | **Tools:** FastAPI, vLLM, ONNX, TensorRT

- [ ] Batch vs real-time serving
- [ ] Model APIs with FastAPI
- [ ] LLM serving with vLLM
- [ ] Optimization: quantization, distillation, ONNX / TensorRT

|Format|Resource|Length|Progress|
|---|---|---|---|
|Official|[FastAPI Tutorial](https://fastapi.tiangolo.com/tutorial/)||⬜|
||[vLLM Quickstart](https://docs.vllm.ai/en/latest/getting_started/quickstart.html)||⬜|
|Udemy|[AI Engineer Production Track: Deploy LLMs & Agents at Scale](https://www.udemy.com/course/generative-and-agentic-ai-in-production/)||⬜|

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
|Official|[Hugging Face: LLM Course](https://huggingface.co/learn/llm-course)||⬜|
||[Hugging Face: Agents Course](https://huggingface.co/learn/agents-course)||⬜|
||[LangChain Academy: Intro to LangGraph (free)](https://academy.langchain.com/)||⬜|
|Course|[DataTalksClub: LLM Zoomcamp (free; RAG project)](https://github.com/DataTalksClub/llm-zoomcamp)||⬜|
||[DeepLearning.AI Short Courses (RAG, agents, evals; notebooks)](https://www.deeplearning.ai/short-courses/)||⬜|
|Udemy|[AI Engineer Core Track: LLM Engineering, RAG, QLoRA, Agents (Ed Donner)](https://www.udemy.com/course/llm-engineering-master-ai-and-large-language-models/)||⬜|
||[LangChain & LangGraph AI Engineer: Agents, Agentic RAG & MCP (Eden Marco)](https://www.udemy.com/course/langchain/)|20.5h|⬜|
|Cert|[Microsoft AI-102: Azure AI Engineer](https://learn.microsoft.com/en-us/credentials/certifications/azure-ai-engineer/) (Azure OpenAI shops)||⬜|

### Research

**Used in:** PhD · research-scientist roles | **Timeline:** [Phase 2 onwards](TIMELINE.md#phase-2-the-switch-to-ml-and-research-jul-2027--feb-2028)

- [ ] Neural networks from scratch: backprop, language models, Transformers
- [ ] Reproduce one paper end to end
- [ ] Contribute to an open-source research tool
- [ ] Join a community research project
- [ ] Distributed training basics

|Format|Resource|Length|Progress|
|---|---|---|---|
|Course|[Neural Networks: Zero to Hero (Karpathy, free)](https://karpathy.ai/zero-to-hero.html)||⬜|
||[Mathematics for Machine Learning (free book)](https://mml-book.github.io/)||⬜|
||[Dive into Deep Learning (free book, with code)](https://d2l.ai/)||⬜|
|Project|[nanoGPT: train and fine-tune a GPT from scratch](https://github.com/karpathy/nanoGPT)||⬜|
||[EleutherAI lm-evaluation-harness (open source, good first contributions)](https://github.com/EleutherAI/lm-evaluation-harness)||⬜|
|Community|[Cohere Labs Open Science Community (apply online)](https://cohere.com/research)||⬜|
||[EleutherAI (open Discord, community research)](https://www.eleuther.ai/)||⬜|
||[Kaggle Playground Series (monthly practice competitions)](https://www.kaggle.com/competitions)||⬜|

---

## Infrastructure & Cloud

> Run all of the above in the cloud: start alongside Data Engineering and go deeper for ML Engineering

### Containers & Kubernetes

**Used in:** DE · MLE | **Tools:** Docker, Docker Compose, Kubernetes

- [ ] Docker images, Dockerfiles, Compose
- [ ] Kubernetes: pods, deployments, services, jobs

|Format|Resource|Length|Progress|
|---|---|---|---|
|Official|[Docker: Get Started](https://docs.docker.com/get-started/)||⬜|
||[Kubernetes Basics (interactive)](https://kubernetes.io/docs/tutorials/kubernetes-basics/)||⬜|
|Udemy|[Docker for the Absolute Beginner – Hands On (browser labs)](https://www.udemy.com/course/learn-docker/)|3h|⬜|
||[Kubernetes for the Absolute Beginners – Hands-on (browser labs)](https://www.udemy.com/course/learn-kubernetes/)|6.5h|⬜|

### Infrastructure as Code & CI/CD

**Used in:** DE · MLE | **Tools:** Terraform, GitHub Actions | **Builds on:** Git ✅

- [ ] Terraform: providers, state, modules
- [ ] CI/CD pipelines with GitHub Actions

|Format|Resource|Length|Progress|
|---|---|---|---|
|Official|[HashiCorp: Terraform Tutorials](https://developer.hashicorp.com/terraform/tutorials)||⬜|
||[GitHub Skills: GitHub Actions courses (in your own repo)](https://skills.github.com/)||⬜|
|Udemy|[HashiCorp Certified: Terraform Associate (Zeal Vora)](https://www.udemy.com/course/terraform-beginner-to-advanced/)|25.5h|⬜|

### Cloud Platforms

**Used in:** DE · DS · MLE | **Tools:** AWS (S3, Glue, Redshift, SageMaker, Bedrock), Azure (ADLS, Fabric, Azure ML, Azure OpenAI), GCP (BigQuery, Vertex AI)

- [ ] Learn one cloud in depth (AWS is the safest pick for AU and SG)
- [ ] Cloud data services: storage, warehouse, ETL
- [ ] Cloud ML services: SageMaker / Vertex AI / Azure ML
- [ ] IAM, networking basics, cost control

|Format|Resource|Length|Progress|
|---|---|---|---|
|Official|[AWS Skill Builder (labs and builder games)](https://skillbuilder.aws/)||⬜|
||[Google Cloud Skills Boost (hands-on labs)](https://www.cloudskillsboost.google/)||⬜|
|Udemy|[AWS Certified Data Engineer Associate – Hands On! (Maarek & Kane)](https://www.udemy.com/course/aws-data-engineer/)|24h|⬜|
||[AWS Certified Machine Learning Engineer Associate: Hands On! (Kane & Maarek)](https://www.udemy.com/course/aws-certified-machine-learning-engineer-associate-mla-c01/)|23.5h|⬜|
|Cert|[AWS Certified Data Engineer – Associate](https://aws.amazon.com/certification/certified-data-engineer-associate/) (DE)||⬜|
||[Microsoft DP-700: Fabric Data Engineer](https://learn.microsoft.com/en-us/credentials/certifications/fabric-data-engineer-associate/) (DE, pairs well with PL-300)||⬜|
||[AWS Certified Machine Learning Engineer – Associate](https://aws.amazon.com/certification/certified-machine-learning-engineer-associate/) (MLE, SageMaker / Bedrock are essential in AU)||⬜|
||[Google Cloud Professional ML Engineer](https://cloud.google.com/learn/certification/machine-learning-engineer) (MLE, Vertex AI)||⬜|

---

Format inspired by [amitness/learning](https://github.com/amitness/learning).
