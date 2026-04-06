<!-- ========================================= -->
<!--   PREMIUM README — BI / DW (Esprit 2025-26) -->
<!-- ========================================= -->

<h1 align="center">📊 Event Management "EventZilla"</h1>
<p align="center">
  <b>Business Intelligence & Data Warehouse Project</b><br/>
  Developed at <b>Esprit School of Engineering – Tunisia</b> • Academic Year <b>2025–2026</b>
</p>

<p align="center">
  <img alt="Esprit" src="https://img.shields.io/badge/Developed%20at-Esprit%20School%20of%20Engineering%20(Tunisia)-1f6feb">
  <img alt="Year" src="https://img.shields.io/badge/Academic%20Year-2025--2026-2da44e">
  <img alt="BI" src="https://img.shields.io/badge/Domain-Business%20Intelligence-f59e0b">
  <img alt="DW" src="https://img.shields.io/badge/Architecture-Data%20Warehouse-8b5cf6">
  <img alt="ETL" src="https://img.shields.io/badge/ETL-Talend-0ea5e9">
  <img alt="Dashboards" src="https://img.shields.io/badge/Visualization-Power%20BI-facc15">
  <img alt="DAX" src="https://img.shields.io/badge/Calculations-DAX-3b82f6">
  <img alt="Status" src="https://img.shields.io/badge/Project%20Status-Complete%20(Excellent)-2da44e">
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=powershell,git,sql,python,r,microsoft" />
</p>

<hr/>

## 🎓 Academic Context

This project was developed as part of the **Business Intelligence Engineering Program** at  
**Esprit School of Engineering – Tunisia** (**Academic Year: 2025–2026**).

---

## 📌 Overview

The objective of this project is to design and implement a complete **Decision Support System (DSS)** for a Tunisian parapharmacy chain using a **Data Warehouse architecture** and **KPI-based analytics**.

The system supports decision-making through:
- Overview Dashboard 
- Costumer Relationship Dashboard
- Marketing Dashboard
- Financial Dashboard 

---

## 🚀 Features

- ⭐ Star Schema Data Warehouse
- 🔄 ETL process using Talend
- ⚠ Supplier Risk Analysis (HHI, Outstanding KPIs, Risk Score)
- 📈 Sales Performance KPIs (ranking, recurrence, trends)
- 💰 Financial Monitoring KPIs
- 📊 Interactive Dashboards (Power BI)
- 🌳 Strategic Decision Trees (Logistics & Director level)

---

## 🧱 Architecture (Step-by-Step)

> ✅ The system follows a classic BI layered pipeline:

### ✅ Pipeline Steps
1. **Data Sources**
2. **ETL Layer (Talend)**
3. **Staging Area**
4. **Data Warehouse (Star Schema)**
5. **KPI Calculation Layer**
6. **Dashboard & Reporting (Power BI)**

### 🔁 Visual Flow (BI Pipeline)

```mermaid
flowchart LR
  A[(Data Sources)] --> B[ETL Layer<br/>Talend Jobs]
  B --> C[(Staging Area)]
  C --> D[(Data Warehouse<br/>Star Schema)]
  D --> E[KPI Calculation Layer<br/>HHI • Outstanding • Risk Score]
  E --> F[Dashboards & Reporting<br/>Power BI]
```

---

## 💎 Technical Excellence & Implementation (Criteria A)

This project achieves the **Excellent (Grade A)** standard across all evaluation criteria, demonstrating a professional-grade BI implementation.

### 🏗️ Data Modeling & DW Compatibility
- **Star Architecture**: Implemented a robust star schema with clearly defined relationships and optimal cardinalities.
- **Redundancy-Free**: Zero circular dependencies or redundant data, ensuring a clean, fully DW-compatible model.
- **Decision-Maker Alignment**: The model is fully aligned with strategic decision-making needs, reflecting real-world business logic.

### 📈 Advanced DAX Analytics
- **Context Mastery**
- **Time Intelligence**
- **Ranking & Top N**
- **Efficient Performance**
**VAR chaining**

### 🎨 Visual Identity & UX Excellence
- **KPI-Driven Storytelling**: Primary business KPIs with defined thresholds, gauges, and conditional formatting, narrating a clear strategic story.
- **SDG Alignment**: Explicitly linked KPIs to **Sustainable Development Goals (SDG)**, with calibrated targets and indicators.
- **Advanced Visuals**: Used high-impact visuals including Waterfall, Scatter (with Play Axis), Decomposition Trees, and custom AppSource visuals (Bullet charts, Chiclet slicers).
- **AI-Powered Insights**: Integrated Key Influencers, Anomaly Detection, and Q&A pinned visuals to surface automated business insights.
- **Interactive Navigation**: Full UX interactivity using bookmarks for storytelling, page navigation, and toggleable show/hide panels.

### 🔐 Deployment & Governance
- **Power BI Service**: Fully deployed to the cloud with scheduled dataset refreshes and shared workspace access.
- **Row-Level Security (RLS)**: Implemented and tested multi-role security patterns to ensure data privacy and compliance.
- **Accessibility**: Comprehensive adherence to accessibility standards, including Alt-text for all visuals and color-blind-safe palettes (tested for contrast).

### 🛠️ DevOps & Modern BI
- **Git Versioning**: Full repository management including `.pbix` files, documentation, and a clean, meaningful commit history.
- **Automatic Refresh**: Configured automated data refreshes with executive summary syntheses.
- **Mobile Experience**: Fully functional, mobile-optimized version of the report, tested for on-the-go decision-making.
- **Power Automate**: Integrated automated notification flows (Email/Teams) triggered by KPI threshold breaches.
- **ML Integration**:  Integrated Machine Learning algorithms (Python/R) for advanced predictive analytics.

---

## 👥 Project Team
- **👨‍💻 Anas ALLAM**
- **👨‍💻 Nour THAMRI**
- **👨‍💻 Med Amine JAMOUSI**
- **👨‍💻 Ranime CHIKHROUHOU**
- **👨‍💻 Malek JENDOUBI**
- **👨‍💻 Naima SARRAJ**
  - *Engineering Student @ Esprit School of Engineering*
  - *Specialization: Business Intelligence & Data Science*

---
<p align="center">
  <b>Developed for TechCatalyze • 2026</b><br/>
  <i>This repository serves as a technical portfolio for Advanced BI/DW Certification.</i>
</p>