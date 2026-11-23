# Insurance Analytics Project

## Project Overview

The **Insurance Analytics Project** analyzes insurance business data to understand policy activity, brokerage revenue, invoices, claims, payments, meetings, and sales opportunities. The project brings together data preparation, KPI analysis, SQL queries, and dashboard reporting using Microsoft Excel, Tableau, Power BI, and SQL.

The objective is to make insurance performance easier to monitor, identify business trends and opportunity gaps, compare performance indicators, and support data-driven decisions.

## Project Objectives

- Analyze insurance business performance.
- Track policies, sales activity, revenue, meetings, and opportunities.
- Review account executive performance.
- Compare targets and achieved amounts where budget data is available.
- Examine opportunity stages and revenue pipeline.
- Present key metrics through dashboards.

## Data Sources

The `Clean Data1.zip` archive contains the following source files:

| File | Main data covered |
|---|---|
| `Policy Details.csv` | Policy type, coverage, premium, dates, status, and customer ID |
| `Customer Information.csv` | Customer demographic and contact-related fields |
| `Claims.csv` | Claim amount, claim status, reason, and settlement information |
| `Payment History.csv` | Payment amount, method, status, and date |
| `brokerage.csv` | Policy and brokerage transaction information |
| `fees.csv` | Fee transaction information |
| `invoice.csv` | Invoice date, amount, income class, and account executive |
| `Meeting.csv` | Meeting dates, attendees, and account executive |
| `opportunity.csv` | Opportunity value, closing date, stage, and account executive |
| `Budget.csv` | Employee and branch budget information |
| `Additional Fields.csv` | Additional policy-related fields |
| `SQL PROJECT.sql` | SQL analysis queries used in the project |

The Excel workbook also includes `Raw_Data`, `Pivot_Models`, and `Dashboard` worksheets.

## Key Performance Indicators

The project presentation identifies these business KPIs:

- **Total invoices** – indicates sales activity and billing performance.
- **Total revenue** – indicates business growth and financial performance.
- **Target vs. achieved amount** – helps assess progress against targets.
- **Achievement percentage** – shows the proportion of targets achieved.
- **Meetings and opportunities** – reflects sales engagement and pipeline activity.
- **Open opportunities by stage** – helps identify pipeline bottlenecks and potential revenue conversion.

The Excel dashboard additionally displays measures such as total brokerage revenue, total policies, active policies, renewed policies, active policy percentage, renewal rate, and average revenue per policy.

## Tools and Technologies

- **Microsoft Excel** – raw data, pivot models, KPI calculations, and dashboard.
- **Tableau** – interactive data visualization (`INS.twbx`).
- **Microsoft Power BI** – business intelligence dashboard (`POWER BI DASHBOARD.pbix`).
- **SQL** – querying and aggregating insurance, invoice, meeting, and opportunity data.
- **CSV / XLSX** – source data and analysis files.

## Project Files

```text
Insurance Analytics, Group 4/
├── Clean Data1.zip
│   ├── Additional Fields.csv
│   ├── brokerage.csv
│   ├── Budget.csv
│   ├── Claims.csv
│   ├── Customer Information.csv
│   ├── fees.csv
│   ├── invoice.csv
│   ├── Meeting.csv
│   ├── opportunity.csv
│   ├── Payment History.csv
│   ├── Policy Details.csv
│   └── SQL PROJECT.sql
├── INS Excel.xlsx
├── INS.twbx
├── Insurance_Analytics_Project_Presentation1.pptx
└── POWER BI DASHBOARD.pbix
```

## How to Explore the Project

1. Extract `Clean Data1.zip` to access the CSV datasets and SQL script.
2. Open `INS Excel.xlsx` in Microsoft Excel and review the `Raw_Data`, `Pivot_Models`, and `Dashboard` worksheets.
3. Open `INS.twbx` in Tableau Desktop to explore the Tableau dashboard.
4. Open `POWER BI DASHBOARD.pbix` in Power BI Desktop to explore the Power BI report.
5. Review `SQL PROJECT.sql` and run the queries in a compatible SQL environment after loading the required tables and adapting table/column names to match your database schema.
6. Open the PowerPoint presentation for the project overview, KPI definitions, dashboard views, and key takeaways.

## SQL Analysis Included

The SQL script includes queries for:

- Invoice counts by account executive and income class.
- Yearly meeting counts.
- Revenue grouped by opportunity stage.
- Meetings by account executive.
- Open opportunities in selected pipeline stages.
- Total policy count and policy type counts.
- Policy expiry count.
- Claim status counts.
- Payment status counts.

**Note:** The SQL file creates and selects a database named `Insurance_Analytics`. The script refers to tables such as `invoice`, `meeting`, `opportunity`, `policy_data`, `claims_policy`, and `payments`. Create or import tables with matching schemas before executing the relevant queries; some column names or date formats may need adjustment for your SQL database.

## Key Takeaways

The project presentation highlights the following findings:

- Renewals contribute a major share of revenue.
- The dashboards provide visibility into top-performing account executives.
- Gaps in early-stage opportunities can be identified.
- Revenue is concentrated among a small number of top executives.
- Consolidated reporting supports better sales decisions and provides a foundation for scalable analytics.

## Team

The project presentation lists the following team members:

- Sri Charan
- Shaik Mainoddin
- Sowmya
- Ganesh Kumble
- Mujtaba Hussian
- Himanshu Chouhan

---

*This README is based on the files and project presentation included in the supplied project archive.*
