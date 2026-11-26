# Sales Sampling Performance Dashboard (Real Project)


---

## 1. Business Context & Analytical questions

This project was developed during the nationwide launch campaign of Nabati Strawberry Wafer at Nabati Vietnam.

During the nationwide launch of Nabati Strawberry Wafer, management lacked visibility into sampling execution and post-sampling sales performance.

To address this issue, I developed a Power BI monitoring system that integrated sales, sampling execution and reorder performance into a single reporting platform.

The dashboard was designed to answer three key business questions:

* Are sales teams executing the sampling program according to plan?
* How effective are sampling activities in generating sales and reorders?
* Which regions, distributors, or supervisors require management intervention?

---

## 2. Business Challenges

The company launched a large-scale sampling program to introduce a new product to consumers.

- 100+ Distributor Sales Teams
- 13 Areas
- 3 Regions
- More than 1 year of nationwide implementation (separated into 2 phases)

Management needed a reliable way to:

* Monitor execution progress across the country
* Identify regions and distributors falling behind plan
* Measure the effectiveness of each sampling event
* Track whether sales performance improved after sampling
* Provide fact-based updates to leadership on a weekly basis

---

## 3. Executive Summary & Implications

### Executive Report

<img src='./dashboard images/Executive Dashboard.png' width=800>

**Key Implications:**

* Sampling progress reached 92% of the nationwide target.
* Average revenue per event exceeded target, achieving 106% of KPI.
* 87% of sampled stores placed at least one reorder after sampling, indicating strong product adoption.
* Conversion rates were relatively low during the early weeks of the campaign but improved consistently from Week 20 onward across all regions.
* The South region has the highest share of non-reordering stores (31%) and requires immediate attention.

While execution reached 92% of plan, stores that completed sampling achieved an 87% reorder rate, highlighting execution coverage as the primary bottleneck rather than product acceptance.

**KPI Definitions:**

| KPI | Formula |
|---|---|
| Reorder Rate | Reordered Stores / Sampled Stores |
| Revenue per Event | Sampling Revenue / Events |
| Conversion Rate | Reordered Stores / Executed Stores |

### Operational Report

*Due to credentiality, the dashboard can not be shown completely to protect company and personal identity information.*

<img src='dashboard images/Operational Tracker.png' width=800>

**Key Implications:**

* Only 43% of registered stores (88/203) completed sampling activities, indicating that execution coverage remains the primary constraint to scaling consumer reach.
* Among executed stores, 87% generated repeat purchases, suggesting strong consumer acceptance once product trial was successfully delivered.
* Average Strawberry sales reached 1.34M VND/store, exceeding the target by 48%, while Pie sales exceeded target by 18%, validating the commercial effectiveness of the sampling model.
* Despite strong store-level performance, 13% of sampled stores (43 stores) had not reordered after an average of 7 weeks, representing the highest-priority group for field follow-up and root-cause investigation.

---

## 4. Project Workflow

```text
DMS Sales Data
Sampling Execution Logs
Store Master Data

      ↓

SQL Extraction

      ↓

Power Query ETL

      ↓

Data Modeling & KPI Standardization

      ↓

Executive Dashboard
Operational Dashboard
```

---

## 5. Analytical Features

* KPI Monitoring
* Geographic Performance Analysis
* Reorder Conversion Tracking
* Sales Uplift Measurement
* Root Cause Identification
* Supervisor-Level Drillthrough

---

## 6. Business Impacts

* Consolidated nationwide sampling execution and post-sampling sales performance into a single reporting platform.
* Enabled management to monitor campaign progress across 100+ distributor sales teams, 13 areas, and 3 regions through standardized KPI tracking.
* Reduced manual effort required for weekly campaign performance consolidation and executive reporting.
* Improved visibility into underperforming regions, distributors, and stores, enabling faster field follow-up actions.
* Quantified client adoption through post-sampling reorder tracking, providing objective evidence of product acceptance after trial.

---

## 7. Techical stacks

### Data Extraction & Transformation

* SQL for data extraction and business-rule filtering
* Power Query (M Language) for cleaning, transformation, and data preparation

### Data Modeling

* Relational data modeling for integrating sales, sampling execution, and KPI tracking datasets
* Business metric standardization for executive reporting

### Analytics & KPI Layer
* DAX measures for:
  * Sampling Completion Rate
  * Revenue per Event
  * Reorder Rate
  * Conversion Rate
  * Target Achievement %

### Visualization & Reporting

* Executive dashboard for management reporting
* Operational dashboard for performance monitoring and action tracking
* Multi-level drill-down: Region → Area → Distributor → Sales Supervisor

### Tools
* SQL
* Power BI
* Power Query (M)
* DAX
