# Sales Sampling Performance Dashboard (Real Project)


---

## 1. Business Context & Analytical questions

This project was developed during the nationwide launch campaign of Nabati Strawberry Wafer at Nabati Vietnam.

As Project Lead, I was responsible for coordinating execution with Sales team and Trade team, monitoring campaign performance, and reporting progress to executive management.

To automaticcally execute these tasks and accelerate tackles, I developed a Power BI dashboard that synthesize internal sales data, sampling execution and post-sampling sales performance into a single monitoring solution.

The dashboard helped answer two critical questions:

* Are sales teams executing the sampling program as planned?
* Is the new product gaining consumer acceptance after sampling activities?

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
1. Marketing launches the sampling program and defines KPIs

        ↓

2. Sales teams load products into registered stores
   to ensure sufficient stock for sampling activities

        ↓

3. Stores with sufficient stock load are defined to be
   eligible

        ↓

4. Sales Supervisors execute sampling events
   and submit execution reports

        ↓

4. Marketing consolidates sampling results
   and tracks post-sampling sales performance

        ↓

5. Dashboard monitors:

   - Execution progress
   - Sampling effectiveness
   - Sales uplift after sampling
   - Regional performance gaps

        ↓

6. Marketing follows up delayed teams,
   tracks post-performance, and reports results to executive leadership
```

---

## 5. Key Capabilities

* Track sampling execution progress against KPI
* Monitor event-level effectiveness:
    * Samples distributed
    * Orders generated
    * Conversion rate
    * Revenue
* Monitor performance from Region → Area → Distributor
* Drill down to Sales Supervisor level
* Flag underperforming teams for follow-up
* Support weekly executive reporting

---

## 6. Business Impacts

* Ensured the sampling program was executed consistently across the organization and aligned with the product launch strategy
* Increased transparency and accountability from Region Manager to frontline Sales Supervisor
* Enabled sales leadership to use fact-based performance data to follow up and correct underperforming teams
* Provided early signals on consumer acceptance of the new product through post-sampling sales tracking

---

## 7. Techical stacks

* **ETL:** Data Query by SQL, Data Clean & Formatting (M-language)
* Data Modeling & Data Schema
* Visualization: Power BI, DAX language
