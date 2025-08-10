# 👋 Hi, I’m Danni Chen — Data Analyst with Engineering Superpowers ⚡

Welcome to my analytics portfolio!  
I specialize in building robust data models, financial dashboards, and automation solutions that drive business impact — especially in finance, accounting, and cross-functional business reporting.

---

## 💼 About Me

I’m a data analyst with strong technical foundations and hands-on experience in:

- 🔁 Data transformation and pipeline design (SQL, PySpark, Delta Lake)
- 🧱 Financial data modeling for accounting and advisory teams
- 🚀 Workflow automation and orchestration in cloud platforms
- 📊 BI dashboard development with Power BI and DAX
- 🤝 Stakeholder collaboration across accounting, creditors, and finance teams

I love solving messy data problems and turning them into clean, insightful reporting systems.

---

## 📚 Projects Overview

| Project | Description | Tools & Skills |
|---------|-------------|----------------|
| [📊 Financial Analytics Pipeline](#-project-1-financial-analytics-pipeline-xero-inspired) | Designed a universal, parameterized financial data model to transform raw Xero data into reporting-ready structures, reducing client onboarding time from weeks to 1–2 days. | Fivetran, dbt, Databricks, PySpark, SQL, Power BI |
| [🔍 Large-Scale Reporting Migration](#-project-2-migration-of-large-scale-reporting-from-legacy-platform-to-microsoft-fabric) | Migrated high-volume legacy BI reports to Microsoft Fabric, implementing a medallion architecture that cut refresh time from 7–8 hours to ~2.5 hours. | Microsoft Fabric, SQL, PySpark, Power BI, Azure Data Lake |
| [📦 Project 3: (Coming Soon)](#) | *(Placeholder — new project coming soon)* | *To be added* |

> Each project focuses on solving real-world data challenges using modern analytics & engineering tools.

---

## 🚀 Project 1: Financial Analytics Pipeline (Xero-Inspired)

### 📌 Background & Problem

Our accounting advisory team works with many clients who use Xero as their accounting platform. Previously, we relied on the **Xero API**, but due to limitations, it became no longer usable. We switched to using **Fivetran**, which provides access to Xero’s raw data tables (such as `journal_lines`, `invoices`, `credit_notes`), but **these tables were not report-ready**.

Although we introduced **dbt** to generate a general ledger, we still lacked a usable **trial balance**, and additional tables were needed to meet financial reporting standards.  

At the same time, our existing **Power BI model** had major drawbacks:
- It was **not parameterized**, requiring manual duplication per client
- Could not adapt to the **wide variety of client data structures**
- Onboarding new clients took **weeks** of manual work

---

### ✅ Solution

I designed and implemented a **universal, reusable data model** that could:
- Work with **raw Fivetran Xero tables**, regardless of client complexity
- Improvement on existing **dbt** model
- Handle **edge cases** and data anomalies from different clients
- Generate **trial balance**, **AP/AR**, and other key financial tables using PySpark Notebook
- Be applied to **any client** through a parameterized architecture

Key improvements:
- 🧱 Created a **modular modeling layer** that could scale across clients
- ⚙️ Developed a **parameterized notebooks and workflow in Databricks** that handles ingestion, transformation, and reporting
- 📊 Built a **Power BI semantic model and report** that dynamically adapts to any onboarded client

---

### 🎯 Business Impact

- ⏱️ Reduced **client onboarding time** from weeks → just **1–2 days**
- 🧩 Delivered a **single source of truth** financial model used by accounting advisory teams
- 🔁 Enabled consistent, refreshable, and scalable Power BI reporting across the portfolio
- ✅ Allowed for better **data accuracy checks** during onboarding
- 🌍 Provided a **standardized reporting experience** for internal teams and clients

---

> This project demonstrates my ability to combine analytical thinking with engineering workflows to solve messy data challenges, improve efficiency, and create scalable solutions across the business.

---

### 🧱 Architecture Overview

```text
Xero → Fivetran → (dbt) → Databricks → Power BI → Client
```

---

## 🛠️ Tools & Technologies

| Category         | Tools & Technologies                        |
|------------------|---------------------------------------------|
| Data Ingestion   | Fivetran (cloud-based connector)            |
| Data Platform    | Databricks (SQL, PySpark, Delta Lake)       |
| Automation       | Databricks Workflows                        |
| BI & Reporting   | Power BI, DAX, Semantic Layer               |
| Version Control  | Azure DevOps                                |

---

## 🧠 Learnings & Highlights

- ✅ Built near-real-time (6-hourly-refresh) reporting pipelines
- ✅ Supported multi-model logic for different client types
- ✅ Designed semantic model and helped designing visualization report and financial metrics in Power BI
- ✅ Worked across analytics + engineering boundaries

---

## 🚀 Project 2: Migration of Large-Scale Reporting from Legacy Platform to Microsoft Fabric

### 📌 Background & Problem

Our creditor team maintained multiple large-scale client reports on a legacy BI platform. These reports were powered by SQL queries and processed within the BI tool itself, generating results client-by-client.  

This setup caused several pain points:
- ⚠️ **Extremely slow refresh cycles**: Full model refresh could take 7–8 hours due to sequential client-by-client processing
- 💾 **Excessive resource usage**: Heavy data volumes (1–2M rows per large table) often exhausted on-premise gateway capacity, causing refresh failures
- 🛠️ **Cumbersome and risky updates**: Any modification to logic required long load times, slowing down iteration. Without source control, all changes to dataflows were made directly in the production environment, increasing the risk of errors, making it difficult to track changes, and preventing quick rollbacks.
- 🚫 **Platform limitation**: The legacy BI tool could not publish directly to our internal client portal, creating additional operational hurdles

The goal was to migrate all reporting workflows to **Microsoft Fabric** and Power BI to enable:
- Direct publishing to our internal client portal
- Better performance and scalability
- More maintainable data architecture

---

### ✅ Solution

We implemented a modernized data architecture to handle large-scale reporting needs, improve refresh performance, and ensure scalability for future growth.

My contributions included:

- 🧱 **Data modeling & transformation**: Designed and implemented logic to produce clean, consistent, and analysis-ready datasets for reporting
- ⚙️ **Workflow orchestration**: Built automated refresh processes to ensure timely data updates across multiple clients
- 🔍 **Data quality assurance**: Verified the accuracy and completeness of migrated data
- 🔄 **Pipeline enhancement**: Learned the existing ingestion framework and extended it to accommodate new data sources
- 📚 **Team enablement**: Provided best practices and technical guidance to business teams on building and maintaining data transformation workflows
- 🚀 **End-to-end delivery**: Help delivered a full pipeline from data ingestion through transformation to reporting, ensuring smooth deployment across environments

---

### 🎯 Business Impact

- ⏱️ **Refresh time reduced**: From 7–8 hours → ~2.5 hours for a full model refresh
- 🔄 **Parallel processing**: Client data now refreshes concurrently instead of sequentially
- 🧩 **Modular, reusable architecture**: Standardized transformations across clients while allowing for parameterized feature sets
- 📈 **Improved maintainability**: Logic changes can now be deployed faster and with less risk
- 🌐 **Client portal integration**: Reports are now directly published to the internal portal via Power BI
- 🎓 **Upskilled team**: Provided best practices and technical knowledge transfer to the creditor team

---

### 🧱 Architecture Overview

```text
SQL Database → Fabric → Power BI → Client
```

---

## 🛠️ Tools & Technologies

| Category       | Tools & Technologies                        |
| -------------- | ------------------------------------------- |
| Data Ingestion | Microsoft Fabric Lakehouse (Parquet)        |
| Data Platform  | Fabric (Bronze/Silver/Gold Medallion Arch)  |
| Transformation | PySpark Notebooks in Fabric, Delta Tables   |
| Automation     | Fabric Data Pipelines, Deployment Pipelines |
| BI & Reporting | Power BI, DAX                               |
| Database       | SQL                                         |
| Storage        | Azure Data Lake (via Fabric Lakehouse)      |

---

## 🧠 Learnings & Highlights

- ✅ Learned Microsoft Fabric from scratch and successfully implemented a full end-to-end pipeline
- ✅ Delivered significant performance improvements through architectural redesign
- ✅ Enabled smoother deployment cycles via Fabric deployment pipelines
- ✅ Provided technical mentorship and best practice guidance to business teams

---

## 🙌 Let’s Connect

- [LinkedIn](https://www.linkedin.com/in/danni-chen-423443194/)
- [Email](chen3d@cmich.edu)

---

Thanks for visiting! 👋

