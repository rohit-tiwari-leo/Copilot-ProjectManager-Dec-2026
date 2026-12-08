# Exercise 4: Portfolio Health Analysis in Excel

**Time:** 12 minutes  
**You'll learn to:** analyze project and portfolio health with Copilot in Excel  
**Apps:** Excel for the web

---

## Scenario

As well as the Network Modernization project, you report on the health of Boulder Innovations' IT project portfolio at the monthly PMO review. You have an export from the project tracker and 12 minutes before the review. You'll use Copilot in Excel to calculate variances, flag at-risk projects, chart the portfolio and write the commentary.

> **Note:** The data below is fictitious and created for this lab.

---

## Setup

1. In OneDrive, open **PM-Copilot-Lab** > **New** > **Excel workbook**. Rename it **BI IT Portfolio Tracker**.
2. Copy the data block below and paste it into cell **A1**.
3. If all the data lands in column A, select column A and use **Data > Split Text to Columns** with **Comma** as the delimiter.
4. Select any cell in the data and press **Ctrl+T** to format it as a table. Check **My table has headers**.
5. Select **Copilot** on the **Home** ribbon.

> Copilot in Excel works best when your data is a formatted table and the file is saved in OneDrive or SharePoint.

```csv
Project,Project Manager,Sponsor,Phase,Start Date,Planned End,Forecast End,Budget (USD),Actual Cost to Date (USD),Planned % Complete,Actual % Complete,Open Risks,High Risks,Open Issues,Status
Network Modernization & Security Upgrade,A. Rao,CIO,Execute,2026-03-01,2026-12-31,2027-02-15,1850000,1320000,75,62,14,4,6,Amber
Cloud Migration Wave 2,J. Patel,CTO,Execute,2026-02-15,2026-11-30,2026-12-20,2400000,2150000,95,88,9,2,3,Amber
ERP Finance Module Upgrade,M. Chen,CFO,Validate,2026-01-10,2026-10-31,2026-10-31,980000,940000,100,96,4,0,1,Green
Service Desk Modernization,S. Kumar,COO,Plan,2026-08-01,2027-04-30,2027-04-30,620000,95000,20,22,5,1,1,Green
Zero Trust Identity Rollout,L. Garcia,CISO,Execute,2026-04-01,2027-01-31,2027-03-31,1200000,880000,70,51,12,5,7,Red
Data Platform Consolidation,R. Iyer,CDO,Execute,2026-05-15,2027-03-31,2027-04-15,1550000,760000,55,49,8,2,4,Amber
Endpoint Refresh 2026,K. Osei,CIO,Close,2026-01-05,2026-09-30,2026-10-15,2100000,2040000,100,100,1,0,0,Green
Hybrid Work Collaboration Suite,P. Novak,CHRO,Execute,2026-06-01,2027-02-28,2027-02-28,450000,210000,50,53,3,0,1,Green
Disaster Recovery Site Upgrade,D. Mehta,CIO,Plan,2026-09-01,2027-06-30,2027-08-31,1750000,180000,15,8,10,3,4,Red
Microsoft 365 Copilot Adoption,E. Rossi,COO,Execute,2026-07-01,2027-01-31,2027-01-31,300000,140000,60,64,2,0,0,Green
SD-WAN Branch Rollout,A. Rao,CIO,Execute,2026-04-15,2026-12-15,2027-01-31,890000,720000,85,70,7,2,5,Amber
Customer Portal Rebuild,T. Nguyen,CMO,Initiate,2026-11-01,2027-09-30,2027-09-30,1100000,25000,5,5,6,1,0,Green
```

---

## Task 4.1 – Add health calculations

Submit these prompts one at a time. When Copilot suggests a new column, select **Insert column** (or **Apply**).

```text
Add a column "Schedule Slip (days)" that calculates the number of days between Forecast End and Planned End.
```
```text
Add a column "Progress Gap (pts)" = Actual % Complete minus Planned % Complete.
```
```text
Add a column "Budget Consumed %" = Actual Cost to Date divided by Budget, formatted as a percentage.
```
```text
Add a column "Health Flag" that shows "At Risk" if Schedule Slip is more than 30 days, or Progress Gap is less than -10, or High Risks is 3 or more; otherwise "On Track".
```

**Check it:** Select a cell in one of the new columns and look at the formula bar. Copilot wrote a real Excel formula you can verify.

## Task 4.2 – Highlight and analyze

```text
Highlight rows where Health Flag is "At Risk" in light red, and bold any project where Budget Consumed % is greater than Actual % Complete.
```
```text
Which projects show the biggest gap between budget consumed and work completed? Explain what this could mean for the final cost.
```
```text
Create a PivotTable showing the count of projects and total Budget by Status and Phase.
```
```text
Create a chart comparing Planned % Complete and Actual % Complete for every project in the Execute phase.
```

## Task 4.3 – Trends and commentary

```text
Analyze this portfolio and give me the top 3 insights for the PMO review: patterns by sponsor, by phase, and by project manager workload. Are any reported Status values inconsistent with the numbers (for example "Green" but behind schedule)?
```
```text
Write a 5-bullet portfolio health commentary I can paste into the monthly PMO report: overall health, projects needing intervention, budget outlook, risk concentration, and recommended actions.
```

---

## ✅ What you should have

- **BI IT Portfolio Tracker** with calculated health columns, highlighting, a PivotTable and a chart
- Portfolio insights and a PMO commentary you can paste into a report

Keep this workbook – you'll use it with the Analyst agent in Exercise 6.

## ⭐ Stretch (if you finish early)

If your Copilot in Excel offers **Agent Mode** or **Allow editing**, try a multi-step prompt:

```text
Build a "Portfolio Dashboard" sheet with KPIs (total budget, total spend, number of at-risk projects), a RAG summary table and two charts, based on the tracker table.
```

## 💡 Try it on your own data

```text
Analyze my project tracker and flag projects that are behind schedule, over budget or carrying high risks. Summarize the top 3 concerns for my next review.
```

---

⬅️ [Exercise 3](03-Exercise-Risk-and-Dependency-Analysis.md) | ➡️ [Exercise 5: Steering Committee Deck in PowerPoint](05-Exercise-Governance-Deck-in-PowerPoint.md)
