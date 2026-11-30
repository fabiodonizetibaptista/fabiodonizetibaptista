# Hi, I'm Fabio Donizeti 👋

### Data Engineer | Data Platforms, Analytics Engineering & Real-Time Streaming

I'm a Data Engineering professional focused on building reliable, scalable, and reproducible data solutions.

My work combines data engineering fundamentals, modern data stack technologies, and practical software engineering principles to transform raw data into trusted information that supports business decisions.

I enjoy working across the data lifecycle — from infrastructure provisioning and ingestion to transformation, data quality, orchestration, and analytical consumption.

My goal is to continuously develop the technical foundation and autonomy required to solve real-world data challenges.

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

I'm also developing an **AI Data Engineering PR Reviewer**, an AI-assisted tool designed to analyze pull requests, identify potential engineering issues, and support code review workflows.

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

- **LinkedIn:** [Fabio Batista](https://www.linkedin.com/in/fabiobaptistagti/)
- **GitHub:** [@fabiodonizetibaptista](https://github.com/fabiodonizetibaptista)
- **Credly:** [Certifications and Credentials](https://www.credly.com/users/fabio-donizeti-baptista)

---

*Building, learning, testing, and improving — one data solution at a time.*
