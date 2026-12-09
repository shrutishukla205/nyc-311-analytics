# nyc-311-analytics
# 🏙️ NYC 311 Service Requests Analytics
### Team Neural Ninjas | End-to-End Data Analytics Case Study

An end-to-end **Exploratory Data Analysis (EDA), Business Intelligence and Data Visualization project** analyzing New York City's October 2026 311 Service Requests.

The project investigates service demand, agency performance, borough-wise disparities, resolution efficiency and aging backlogs to identify operational bottlenecks and recommend data-driven improvements.

**Reporting Period:** October 2026  
**Status & Aging Snapshot:** December 3, 2026

---

## 🚀 Live Interactive Dashboard

🔗 **[Launch NYC 311 Interactive Dashboard](https://shrutishukla205.github.io/nyc-311-analytics/)**

Explore the interactive dashboard featuring dynamic KPIs, visual analytics, global filters and a priority backlog triage queue.

---

## 📌 Project Overview

NYC 311 is the city's primary platform for residents to report non-emergency issues and request municipal services.

This project analyzes approximately 229K raw service-request records to understand:

- Which city agencies receive the highest service demand?
- Which boroughs demonstrate better closure performance?
- How do submission channels affect resolution rates?
- Which service categories contribute most to the unresolved backlog?
- How many requests remain unresolved for extended periods?
- What operational improvements could help reduce service delays?

---

## 📊 Executive Summary & Key Metrics

| Performance Indicator | Result |
|---|---:|
| Raw Service Request Records | 229,172 |
| Estimated Weighted Requests | 347,156 |
| Overall Closure Rate | 91.7% |
| Closed Requests | 318,287 |
| Open / In-Progress Requests | 28,869 |
| Backlog Aged 45+ Days | 48.9% |
| NYPD Share of Total Demand | 45.3% |
| HPD Share of Total Demand | 23.1% |

*Weighted counts are estimates based on the NYPD sampling adjustment described in the methodology.*

---

## 🔍 Key Business Insights

### 1. Agency-wise Demand Concentration
- NYPD accounts for approximately 45.3% of weighted service demand.
- HPD contributes approximately 23.1%.
- Together, these two agencies represent 68.4% of total estimated demand.

### 2. Channel-wise Closure Performance

| Submission Channel | Closure Rate |
|---|---:|
| Mobile | 97.0% |
| Phone | 89.3% |

Mobile submissions demonstrate a higher observed closure rate than phone submissions.

### 3. Borough-wise Performance

| Borough | Closure Rate |
|---|---:|
| Bronx | 94.2% |
| Staten Island | 88.3% |

The difference highlights potential variations in service delivery and operational efficiency across boroughs.

### 4. Backlog & Aging Analysis
- 28,869 requests remain open or in progress.
- 13,929 requests are untouched.
- 13,315 requests are in progress.
- 1,625 requests fall under other open statuses.
- 48.9% of the open backlog has remained unresolved for 45+ days.
- No open tickets in the analyzed snapshot are younger than 32 days.

### 5. High-Aging Service Categories

| Complaint Category | Open Requests |
|---|---:|
| Heat / Hot Water | 2,717 |
| Unsanitary Condition | 2,113 |

These categories represent significant areas for backlog monitoring and operational prioritization.

### 6. Resolution Time Analysis

- Mean resolution time: approximately 128 hours.
- Median resolution time: approximately 44.4 hours.
- Resolution durations are strongly right-skewed.

Median resolution time is therefore used as a more representative directional measure when comparing agency workflows.

---

## 🛠️ Technology Stack

| Category | Tools & Technologies |
|---|---|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Development Environment | Google Colab, Jupyter Notebook |
| Dashboard | HTML, CSS, JavaScript |
| Deployment | GitHub Pages |
| Version Control | Git, GitHub |

---

## ⚙️ Methodology

### Step 1: Data Collection
Obtained the NYC 311 October 2026 service-request dataset.

### Step 2: Data Cleaning
- Inspected dataset structure and data types.
- Audited missing values and anomalies.
- Handled date and resolution-duration fields.
- Preserved missing closure dates for genuinely unresolved requests.

### Step 3: NYPD Sampling Adjustment
The raw extract contains an apparent 25% sample of NYPD records. A 4× weighting factor was applied to estimate the corresponding citywide NYPD volume.

This adjustment restores the estimated NYPD share to approximately 45.3%.

### Step 4: Exploratory Data Analysis
Analyzed:
- Agency-wise service demand.
- Borough-wise performance.
- Submission channel distribution.
- Closure rates.
- Resolution time distribution.
- Backlog aging and unresolved requests.

### Step 5: Data Visualization
Created charts and comparative visualizations to communicate service patterns, performance gaps and operational bottlenecks.

### Step 6: Dashboard Development
Developed an interactive dashboard with:
- Agency filters.
- Borough filters.
- Submission channel filters.
- Backlog age bucket filters.
- Dynamic KPI cards.
- Interactive charts.
- Priority triage queue.

---

## 📁 Repository Structure

```text
nyc-311-analytics/
│
├── index.html
│   └── Interactive analytics dashboard
│
├── nyc_311_analysis.ipynb
│   └── Data cleaning, EDA and visualizations
│
├── Team - NEURAL NINJAS.pptx
│   └── Executive case study presentation
│
└── README.md
    └── Project documentation
```

---

## 💡 Business Recommendations

1. **Prioritize Aging Backlogs:** Establish escalation mechanisms for requests unresolved beyond 45 days.
2. **Improve Agency Coordination:** Focus on NYPD and HPD due to their substantial share of overall service demand.
3. **Monitor High-Demand Categories:** Strengthen monitoring of Heat / Hot Water and Unsanitary Condition complaints.
4. **Improve Borough-level Operations:** Investigate the reasons behind differences in closure performance.
5. **Optimize Resolution Workflows:** Track median resolution times and identify delays within agency-specific processes.

---

## ⚠️ Data Limitations & Methodological Notes

- Missing Closed Date and resolution-duration values represent requests without recorded closure and were not artificially imputed.
- Approximately 12.6% of unweighted records have missing closure-related information.
- NYPD weighted counts are estimates, not additional observed records.
- Resolution times across agencies are not directly comparable because agencies operate under different statutory requirements,
