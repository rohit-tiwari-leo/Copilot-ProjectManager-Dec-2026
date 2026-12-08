# Exercise 6: Advanced Agents – Planner, Researcher and Analyst

**Time:** 15 minutes (about 5 minutes per agent)  
**You'll learn to:** use agents for project planning, research and analysis  
**Apps:** Planner, Microsoft 365 Copilot app (Researcher and Analyst agents)

> **Note:** These agents depend on your licence and your organization's settings. Your instructor will demonstrate each one. If the agents are available in your account, follow along. If not, keep these prompts to try later.
>
> Researcher and Analyst can take several minutes to answer. Start a prompt, then move on to the next part while it works.

---

## Part A – Planner: turn the WBS into a tracked plan

**Goal:** Move from the WBS in your charter (Exercise 1) to a plan with tasks, buckets and owners that the team can work from.

1. Open **Planner** (in Teams or at https://planner.cloud.microsoft) and create a **New plan**. Name it **Network Modernization – Execution Plan**.
2. Open **Copilot** (or the **Project Manager** agent) in the plan. Where it appears depends on your plan type and tenant.
3. Submit:

```text
Create a project plan for the Network Modernization and Security Upgrade project with buckets for Initiate, Plan, Execute, Validate and Close.
Under each bucket create tasks for the key deliverables: network assessment, vendor selection and contract, security architecture design, pilot site deployment, phased rollout, cutover and downtime management, user communication, security testing, handover to operations, and lessons learned.
Add a realistic duration for each task, mark dependencies, and highlight milestones.
```

4. Follow up:

```text
Assign the security-related tasks to the Security Lead role and add a checklist to "Cutover and downtime management".
```
```text
Which tasks are on the critical path and which are overdue or at risk? Summarize the plan status for my weekly report.
```

**Why it matters:** Copilot Chat drafts a plan; the Planner agent creates and tracks the actual tasks.

---

## Part B – Researcher: cited research for the business case

**Goal:** Use multi-step research with sources to support steering committee decisions.

1. In the Microsoft 365 Copilot app, select **Researcher** from the agents list. If you don't see it, look under **All agents**.
2. Submit:

```text
I'm the Project Manager for a corporate network modernization and security upgrade (SD-WAN, Zero Trust network access, Wi-Fi 6E/7, hybrid-work support) at a mid-size enterprise.
Research and report:
1) Common reasons these projects run over schedule or budget, and proven mitigations
2) Industry best practices for planning network cutovers with minimal downtime
3) Typical success KPIs used to measure network modernization outcomes
4) Lessons learned from published case studies
Cite all sources. End with 5 recommendations for our steering committee.
```

3. If Researcher asks clarifying questions, answer them (for example: global, 12-month timeline, 20 sites).
4. Optional – compare with your own project files:

```text
Compare these best practices with our project charter and risk register in my OneDrive (Network Modernization – Project Charter Draft v0.1, Network Modernization – Risk Register v0.1). Which recommendations are missing from our plan?
```

**Why it matters:** Researcher plans and runs several searches across the web and your work files, then gives you a cited report.

---

## Part C – Analyst: deep-dive the portfolio data

**Goal:** Use Analyst's reasoning and data analysis on the portfolio tracker from Exercise 4.

1. In the Microsoft 365 Copilot app, select **Analyst** from the agents list.
2. Attach **BI IT Portfolio Tracker** (Exercise 4).
3. Submit:

```text
Analyze the attached IT project portfolio tracker and produce:
1) A five-bullet executive summary of portfolio health (top 3 positives, top 2 concerns)
2) Three charts: schedule slip by project, budget consumed % vs actual % complete (scatter), and count of high risks by sponsor
3) A list of projects where reported Status does not match the underlying numbers
4) Any correlation between the number of high risks and schedule slip
5) Five prioritized PMO actions (quick wins first)
```

4. Follow up:

```text
Forecast the likely final cost of each Execute-phase project, assuming the current cost-to-progress ratio continues. Show which projects are likely to exceed budget and by how much.
```
```text
Create a downloadable one-page portfolio health report and a 5-slide deck with these insights for the PMO review.
```

**Why it matters:** Copilot in Excel works inside the workbook. Analyst reasons step by step and runs code to find correlations, forecasts and anomalies across the whole dataset.

---

## ✅ What you should have

- A Planner plan built from the project scope
- A cited research report with recommendations for the steering committee
- A portfolio analysis with charts, forecasts and PMO actions

---

## Which Copilot should I use?

| When you need to… | Use |
|---|---|
| Draft, structure or summarize quickly | Copilot Chat |
| Get answers from your own mail, meetings and chats | Microsoft 365 Copilot (Work mode) |
| Work inside a document, workbook or deck | Copilot in Word, Excel or PowerPoint |
| Turn a plan into tracked tasks | Planner (Project Manager agent) |
| Do deep, cited, multi-source research | Researcher |
| Run advanced data analysis and forecasts | Analyst |

---

🎉 **You've completed the lab.** Take the prompts with you and adapt them to your own projects.

⬅️ [Exercise 5](05-Exercise-Governance-Deck-in-PowerPoint.md) | 🏠 [README](README.md)
