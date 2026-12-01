<p align="center">
  <img src="./assets/data-pipeline.svg" alt="Data engineering pipeline: sources, ingestion, processing, lakehouse and analytics" width="100%" />
</p>

# Hi, I'm Fabio 👋

### Data Engineer | Data Platforms, Analytics Engineering & Real-Time Streaming

I'm focused on designing and building reliable, reproducible data solutions, with a practical background in data consulting and hands-on experience through end-to-end engineering projects.

I combine modern data stack technologies with software engineering practices to transform raw data into trusted information that supports business decisions.

I enjoy working across the data lifecycle — from infrastructure provisioning and ingestion to transformation, data quality, orchestration, and analytical consumption.

I approach new challenges with autonomy, structured problem-solving, documentation, and a commitment to validating the solutions I build.

---

## 🚀 Featured Projects

The projects below represent my learning journey and practical development in Data Engineering, progressing from foundational engineering practices to independently designed data platforms and real-time streaming solutions.

### 01. [Data Engineer Certification — BanVic](https://github.com/fabiodonizetibaptista/certificacao-data-engineer-banvic)

**Focus:** Infrastructure as Code | ELT | Orchestration | Data Reliability

A reproducible data engineering solution developed for the BanVic banking scenario, designed to centralize and validate data from seven business entities.

**Business perspective — What can this solution support?**

- How can customer, account, transaction, branch, employee, and credit proposal data be centralized?
- How can ingestion failures and inconsistencies be identified and audited?
- How can repeated pipeline executions avoid duplicate records?
- How can data ingestion become reproducible and operationally traceable?

**Technologies:**
`Python` `Terraform` `Docker` `Kubernetes` `Kind` `Apache Airflow` `Meltano` `PostgreSQL`

**Engineering practices:** Infrastructure as Code, idempotent ingestion, operational auditing, data validation, retries, secure credential management, and reproducible deployment.

### 02. [Production Data Platform — NYC Taxi](https://github.com/fabiodonizetibaptista/production-data-platform)

**Focus:** Lakehouse Architecture | Analytics Engineering | Data Quality

An independently developed end-to-end data platform using NYC Taxi trip records, covering ingestion, distributed transformations, analytical modeling, and business intelligence.

The platform implements a Bronze/Silver/Gold architecture, with a quarantine mechanism for invalid records and automated validation gates.

**Business perspective — What questions can the platform answer?**

- How does taxi trip volume evolve throughout the month?
- What are the daily and monthly revenue trends?
- What is the average amount per trip?
- How do operational indicators vary over time?
- Where do data quality issues occur, and how do they affect analytical reliability?

**Technologies:**
`Python` `PySpark` `Delta Lake` `Databricks` `Unity Catalog` `dbt` `DuckDB` `Apache Airflow` `Docker` `GitHub Actions`

**Engineering practices:** Medallion Architecture, data contracts, quarantine, analytical testing, CI/CD, lineage, reproducibility, and separation of business logic from visualization.

### 03. [BlueSky Streaming Platform](https://github.com/fabiodonizetibaptista/bluesky-streaming-platform)

**Focus:** Real-Time Data Engineering | Streaming ELT | Lakehouse | Machine Learning

An independently designed streaming platform that collects public events from Bluesky Jetstream and transforms them into validated analytical datasets.

The solution integrates event ingestion, distributed stream processing, lakehouse storage, observability, and an experimental machine learning workflow.

**Business perspective — What questions can the platform help investigate?**

- How does public platform activity evolve over time?
- What patterns emerge from event volumes across time windows?
- How can incoming events be validated and rejected records isolated?
- How can unusual activity patterns be identified through feature engineering and anomaly detection?

**Technologies:**
`Python` `WebSocket` `Apache Kafka` `Apache Flink SQL` `Apache Paimon` `Docker Compose` `Prometheus` `Grafana` `scikit-learn`

**Engineering practices:** Event-time processing, watermarks, stateful streaming, Medallion Architecture, quarantine, checkpointing, operational observability, and end-to-end validation.

### 04. [Real-Time Payment Fraud Pipeline](https://github.com/fabiodonizetibaptista/realtime-payment-fraud-pipeline)

**Focus:** Change Data Capture | Event-Driven Architecture | Real-Time Fraud Detection

A real-time payment fraud detection pipeline developed as part of a DIO technical challenge.

The solution captures database changes through CDC, publishes structured events to Kafka, enriches transactions using historical account state, and applies streaming pattern recognition to identify suspicious transaction sequences.

**Business perspective — What business problem does it address?**

- How can suspicious payment activity be identified within seconds?
- How can multiple transactions from the same card be correlated?
- How can account information be evaluated as it existed at transaction time?
- How can data contracts prevent incompatible schema changes?
- How can infrastructure permissions, execution costs, and resource lifecycles be controlled?

The implemented scenario detects three transactions from the same card within a 60-second window.

**Technologies:**
`PostgreSQL` `Aiven` `Debezium CDC` `Apache Kafka` `Confluent Cloud` `Avro` `Schema Registry` `Apache Flink SQL` `Terraform` `Python`

**Engineering practices:** CDC, temporal joins, MATCH_RECOGNIZE, schema compatibility, least-privilege access, infrastructure automation, execution gates, cost control, and reproducibility.

---

## 🛠️ Technical Skills

![Python](https://img.shields.io/badge/Python-161B22?style=flat-square&logo=python&logoColor=3776AB) ![SQL](https://img.shields.io/badge/SQL-161B22?style=flat-square&logo=postgresql&logoColor=4169E1) ![Apache Spark](https://img.shields.io/badge/Apache%20Spark-161B22?style=flat-square&logo=apachespark&logoColor=E25A1C) ![Databricks](https://img.shields.io/badge/Databricks-161B22?style=flat-square&logo=databricks&logoColor=FF3621) ![Delta Lake](https://img.shields.io/badge/Delta%20Lake-161B22?style=flat-square&logo=deltalake&logoColor=00ADD8) ![dbt](https://img.shields.io/badge/dbt-161B22?style=flat-square&logo=dbt&logoColor=FF694B) ![Airflow](https://img.shields.io/badge/Airflow-161B22?style=flat-square&logo=apacheairflow&logoColor=017CEE)

![Kafka](https://img.shields.io/badge/Kafka-161B22?style=flat-square&logo=apachekafka&logoColor=FFFFFF) ![Flink](https://img.shields.io/badge/Flink-161B22?style=flat-square&logo=apacheflink&logoColor=E6526F) ![Paimon](https://img.shields.io/badge/Paimon-161B22?style=flat-square&logo=apache&logoColor=D22128) ![Meltano](https://img.shields.io/badge/Meltano-161B22?style=flat-square&logo=meltano&logoColor=A0A0FF) ![Debezium](https://img.shields.io/badge/Debezium-161B22?style=flat-square) ![Confluent](https://img.shields.io/badge/Confluent-161B22?style=flat-square&logo=confluent&logoColor=00A7E1) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-161B22?style=flat-square&logo=postgresql&logoColor=4169E1) ![DuckDB](https://img.shields.io/badge/DuckDB-161B22?style=flat-square&logo=duckdb&logoColor=FFF000)

![Terraform](https://img.shields.io/badge/Terraform-161B22?style=flat-square&logo=terraform&logoColor=844FBA) ![Docker](https://img.shields.io/badge/Docker-161B22?style=flat-square&logo=docker&logoColor=2496ED) ![Kubernetes](https://img.shields.io/badge/Kubernetes-161B22?style=flat-square&logo=kubernetes&logoColor=326CE5) ![Git](https://img.shields.io/badge/Git-161B22?style=flat-square&logo=git&logoColor=F05032) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-161B22?style=flat-square&logo=githubactions&logoColor=2088FF) ![Prometheus](https://img.shields.io/badge/Prometheus-161B22?style=flat-square&logo=prometheus&logoColor=E6522C) ![Grafana](https://img.shields.io/badge/Grafana-161B22?style=flat-square&logo=grafana&logoColor=F46800) ![scikit-learn](https://img.shields.io/badge/scikit--learn-161B22?style=flat-square&logo=scikitlearn&logoColor=F7931E)

| Domain | Technologies and Concepts |
|---|---|
| Programming | Python, SQL |
| Data Processing | PySpark, Apache Flink SQL |
| Data Integration | Meltano, Debezium CDC, ELT |
| Streaming | Apache Kafka, Confluent Cloud |
| Data Platforms | Databricks, Delta Lake, Apache Paimon |
| Analytics Engineering | dbt, dimensional modeling |
| Orchestration | Apache Airflow |
| Data Governance | Unity Catalog, data quality, lineage, data contracts |
| Infrastructure | Terraform, Docker, Kubernetes |
| Databases | PostgreSQL, DuckDB |
| Cloud & DevOps | Git, GitHub Actions, CI/CD |
| Observability | Prometheus, Grafana |
| Machine Learning | scikit-learn, feature engineering, anomaly detection |

---

## 🏅 Certifications

- **Claude Certified Architect — Foundation**
- **Databricks Certified Data Engineer Associate**

These certifications complement my practical development in software architecture, data engineering, lakehouse technologies, and modern data platforms.

---

## 🤖 Current Development

I'm also developing an **[AI Data Engineering PR Reviewer](https://github.com/fabiodonizetibaptista/ai-data-engineering-pr-reviewer)**, an AI-assisted tool designed to analyze pull requests, identify potential engineering issues, and support code review workflows.

The goal is to improve development quality by combining automated analysis with human technical judgment.

I also explore other AI engineering projects involving agents, LLM applications, and automation.

---

## 📚 Professional Development

I believe effective Data Engineering requires more than knowing individual tools.

My current focus is strengthening my ability to:

- Design and implement end-to-end data pipelines.
- Understand architectural trade-offs and technology choices.
- Build reliable, testable, and reproducible solutions.
- Apply security and data quality principles throughout the data lifecycle.
- Translate business requirements into technical solutions.
- Troubleshoot, document, and maintain data systems.

I'm continuously learning and looking forward to contributing to real-world engineering challenges.

---

## 📫 Let's Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/fabiobaptistagti/) [![GitHub](https://img.shields.io/badge/GitHub-161B22?style=for-the-badge&logo=github&logoColor=white)](https://github.com/fabiodonizetibaptista) [![Credly](https://img.shields.io/badge/Credly-FF6B00?style=for-the-badge&logo=credly&logoColor=white)](https://www.credly.com/users/fabio-donizeti-baptista) [![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/5518981952809) [![Email](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:fabiobaptistagti@gmail.com)

---

*Building, learning, testing, and improving — one data solution at a time.*
