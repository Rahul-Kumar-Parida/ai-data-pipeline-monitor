# ai-data-pipeline-monitor
# AI Pipeline Monitoring & Incident Diagnosis Agent

An AI-powered Data Engineering project that monitors data pipelines, detects failures, investigates their causes, and recommends recovery actions with human approval.

## 1. Project Overview

In an e-commerce company, data comes from different sources, such as customers, products, orders, and payments.

This data needs to be collected, processed, and stored in a database for business reporting and analytics.

But sometimes data pipelines fail because of:

- Database connection problems.
- API failures.
- Invalid or missing data.
- Duplicate records.
- Unexpected changes in data structure (schema changes).

When these failures happen, Data Engineers need to investigate logs, identify the problem, and fix the pipeline manually.

This project aims to make that process easier by building an intelligent monitoring system that can detect failures, analyse errors using AI, and suggest possible solutions.

## 2. Project Objectives

The main objectives are:

1. Build an e-commerce data ingestion pipeline using Python.
2. Store source data and pipeline information in PostgreSQL.
3. Automate pipeline execution using Apache Airflow.
4. Implement data quality checks to identify invalid records.
5. Monitor pipeline execution and detect failures.
6. Use an AI agent to investigate pipeline failures.
7. Recommend recovery actions based on available evidence.
8. Require human approval before executing recovery actions.
9. Build a dashboard to monitor pipeline health and incidents.
10. Implement testing, logging, Docker, and documentation.

## 3. How Does the Project Work?

The project follows this workflow:

1. Collect e-commerce data (customers, products, orders, and payments).
2. Use Python to read and load the data.
3. Store the data in PostgreSQL.
4. Use Apache Airflow to schedule and manage pipeline tasks.
5. Perform data transformations and quality checks.
6. If everything works, mark the pipeline as successful.
7. If something fails, create an incident and collect relevant logs.
8. Send the failure evidence to the AI diagnosis agent.
9. AI analyses the evidence and recommends a solution.
10. A Data Engineer reviews and approves the recovery action.
11. The system executes an approved, controlled retry.
12. Display pipeline status, incidents, and recovery history in a dashboard.

## 4. Project Architecture

The following diagram shows the planned architecture of the project.

```mermaid
flowchart TD
    A["E-commerce Source Data"] --> B["Python Ingestion"]
    B --> C[("PostgreSQL Database")]
    C --> D["Apache Airflow"]
    D --> E["Data Transformation"]
    E --> F["Data Quality Checks"]

    F --> G{"Validation Passed?"}

    G -->|Yes| H["Pipeline Success"]
    G -->|No| I["Create Incident"]

    I --> J["Collect Logs and Evidence"]
    J --> K["LangGraph AI Agent"]
    K --> L["Ollama + Qwen Model"]
    L --> M["Failure Diagnosis"]
    M --> N["Recovery Recommendation"]
    N --> O{"Human Approval"}

    O -->|Approved| P["Controlled Retry"]
    O -->|Rejected| Q["Record Rejection"]

    P --> R["Audit History"]
    Q --> R
    H --> S["Streamlit Dashboard"]
    R --> S
```

## 5. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Data ingestion, processing, and error handling |
| PostgreSQL | Store business data and monitoring information |
| SQL | Query and manage database records |
| Apache Airflow | Schedule and orchestrate data pipelines |
| LangGraph | Build the AI diagnosis workflow |
| Ollama | Run AI models locally |
| Qwen | Analyse pipeline errors and generate diagnoses |
| FastAPI | Build backend APIs |
| Streamlit | Create the monitoring dashboard |
| Docker | Run application services in containers |
| pytest | Perform unit and integration testing |
| Git & GitHub | Version control and project management |
| GitHub Actions | Automate testing and CI workflows |

## 6. Main Features

### A. Data Ingestion

- Read e-commerce source data.
- Load customers, products, orders, and payments.
- Connect Python with PostgreSQL.
- Handle ingestion errors.
- Support safe repeated execution.

### B. Pipeline Orchestration

- Create workflows using Apache Airflow.
- Schedule pipeline execution.
- Manage task dependencies.
- Monitor task status.
- Configure controlled retries.

### C. Data Quality Checks

- Check for missing values.
- Detect duplicate records.
- Validate required columns.
- Check invalid payment amounts.
- Identify unexpected schema changes.

### D. Pipeline Monitoring

- Track pipeline execution.
- Record successful and failed runs.
- Store execution logs.
- Generate incident records.
- Track recovery attempts.

### E. AI Incident Diagnosis

- Collect pipeline logs and failure evidence.
- Analyse error messages using an AI model.
- Identify the likely failure category.
- Explain possible reasons.
- Recommend recovery actions.

### F. Human-Approved Recovery

- Display AI recommendations.
- Allow engineers to approve or reject actions.
- Execute only approved recovery operations.
- Maintain recovery history.
- Prevent unlimited retry attempts.

### G. Monitoring Dashboard

- Display pipeline health.
- Show successful and failed runs.
- Display active incidents.
- Show AI diagnosis results.
- Track recovery history.

## 7. Example Business Scenario

Imagine the company is processing 1,000 customer orders.

During ingestion, the PostgreSQL database becomes unavailable.

The pipeline fails and generates an error:

`Connection timeout while connecting to PostgreSQL`

Our monitoring system will:

1. Detect the pipeline failure.
2. Record the error and execution details.
3. Create an incident.
4. Collect relevant logs.
5. Send the evidence to the AI agent.
6. Analyse the possible cause.
7. Recommend checking database availability and retrying.
8. Wait for human approval.
9. Execute a controlled retry after approval.
10. Update the recovery status in the dashboard.

This helps Data Engineers investigate problems more efficiently.

## 8. Planned Project Structure

```text
ai-data-pipeline-monitor/
│
├── airflow/
│   └── dags/
│
├── config/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── database/
│   ├── schemas/
│   └── sql/
│
├── src/
│   ├── ingestion/
│   ├── transformations/
│   ├── validation/
│   ├── monitoring/
│   ├── incidents/
│   ├── ai_agent/
│   ├── recovery/
│   └── api/
│
├── dashboard/
│
├── tests/
│   ├── unit/
│   └── integration/
│
├── docs/
│   ├── architecture/
│   ├── database_design/
│   └── screenshots/
│
├── docker/
│
├── .env.example
├── .gitignore
├── docker-compose.yml
├── requirements.txt
└── README.md
```

*Note: This is our planned folder structure. We'll create and update it as we implement each milestone.*

## 9. Development Roadmap

We will build the project step by step.

| Milestone | Task |
|---|---|
| M1 | Generate synthetic e-commerce data |
| M2 | Design PostgreSQL database |
| M3 | Build Python ingestion pipeline |
| M4 | Implement idempotent data loading |
| M5 | Build data transformations |
| M6 | Create Airflow DAGs |
| M7 | Implement data quality checks |
| M8 | Build incident management |
| M9 | Develop AI diagnosis agent |
| M10 | Implement human-approved recovery |
| M11 | Build FastAPI and Streamlit dashboard |
| M12 | Testing, Docker, CI/CD and documentation |

## 10. Documentation and Screenshots

We will add screenshots as the project progresses.

Planned screenshots:

- [ ] Project architecture diagram
- [ ] PostgreSQL database tables
- [ ] Successful pipeline execution
- [ ] Failed pipeline execution
- [ ] Airflow DAG interface
- [ ] Data quality results
- [ ] AI incident diagnosis
- [ ] Human approval workflow
- [ ] Streamlit monitoring dashboard
- [ ] Test results

## 11. What Will I Learn?

By completing this project, I will gain practical experience with:

- Python programming for Data Engineering.
- SQL and PostgreSQL.
- ETL pipeline development.
- Data ingestion and transformation.
- Idempotent data loading.
- Apache Airflow orchestration.
- Data quality validation.
- Pipeline monitoring and logging.
- Error handling and recovery.
- AI agents using LangGraph.
- Local AI models using Ollama.
- API development using FastAPI.
- Dashboard development using Streamlit.
- Docker and automated testing.
- GitHub project management and documentation.

## 12. Important Notes

- This project uses synthetic e-commerce data.
- The project will initially run in a local development environment.
- AI diagnosis is based on collected evidence and may not always be correct.
- AI recommendations will not directly execute recovery actions.
- Human approval and application-level safety checks are required.
- Project performance and results will be documented using actual test results.

## 13. Final Goal

The final goal is to build a complete Data Engineering monitoring platform that demonstrates how modern data pipelines can be orchestrated, monitored, tested, and diagnosed using AI.

This project is designed to demonstrate practical Data Engineering skills through a real-world e-commerce use case.

---

**Project Name:** AI Pipeline Monitoring & Incident Diagnosis Agent

**Category:** End-to-End Data Engineering + AI

**Status:** In Development
