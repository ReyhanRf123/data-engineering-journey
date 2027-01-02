# My Data Engineering Journey

I am an Informatics student preparing to graduate in 2027. This repository documents my learning process as I work toward becoming a **Data Engineer**, with a long-term interest in **AI Data Engineering** and reliable data platforms.

## Learning Goals

- Strengthen Python programming for data workflows.
- Build practical SQL and PostgreSQL skills.
- Understand data ingestion, cleaning, validation, and ETL/ELT.
- Learn data modeling and data warehousing.
- Build and orchestrate pipelines with tools such as dbt and Apache Airflow.
- Use Docker, Linux, and cloud fundamentals.
- Design data pipelines that are reliable, observable, and maintainable.

## Learning Roadmap

| Stage | Topics | Status |
|---|---|---|
| 1 | Python fundamentals and programming practice | In progress |
| 2 | SQL and PostgreSQL | Not started |
| 3 | Pandas, APIs, and ETL fundamentals | Not started |
| 4 | Data modeling and data warehousing | Not started |
| 5 | dbt and data quality | Not started |
| 6 | Apache Airflow and orchestration | Not started |
| 7 | Docker, Linux, and cloud fundamentals | Not started |
| 8 | End-to-end portfolio project | Not started |
| 9 | Interview preparation and job applications | Not started |

Python topics covered so far: variables, data types, operators, conditionals, loops, lists, tuples, sets, dictionaries, nested records, reusable functions, built-in modules, exception handling, TXT/CSV/JSON file handling, a basic file-based ETL pipeline, list/dictionary/set comprehensions, and generator expressions.

I will update these statuses as I complete each stage.

## Main Portfolio Project

### Real-Time Flood Detection Data Pipeline

A portfolio project based on the flood-detection thesis work I am developing with YOLOv11 and CCTV data.

The planned data engineering focus is to:

1. Receive detection events produced by the computer vision component.
2. Validate and normalize event data.
3. Store structured events in PostgreSQL.
4. Transform data for analytics.
5. Orchestrate pipeline tasks and monitor failures.
6. Present useful summaries through a dashboard or analytics layer.

**Scope note:** Detecting visible flood conditions is different from predicting future floods. Project claims will reflect what the system actually measures. CCTV footage and event data will be handled with privacy and security in mind.

## Repository Structure

~~~text
data-engineering-journey/
├── README.md
├── 00-roadmap/
│   └── learning-roadmap.md
├── 01-python/
│   ├── notes.md
│   ├── examples/
│   └── exercises/
└── projects/
    └── flood-detection-data-pipeline/
~~~

## How I Study

My learning cycle:

1. **Learn** — understand a concept.
2. **Practice** — solve exercises independently.
3. **Review** — inspect mistakes, code, and reasoning.
4. **Document** — write concise notes and save useful examples.
5. **Build** — apply the knowledge in small projects.

## Purpose

This repository is a public record of my learning, practical exercises, experiments, and portfolio development. The goal is to demonstrate consistent progress and the ability to explain and apply what I learn.
