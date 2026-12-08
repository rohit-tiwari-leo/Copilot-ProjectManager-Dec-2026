# Exercise 1: Project Planning with Copilot Chat

**Time:** 15 minutes  
**You'll learn to:** structure milestones, priorities, a WBS and a RACI with Copilot  
**Apps:** Microsoft 365 Copilot app, Word

---

## Scenario

Before any work can start, the CIO wants a clear understanding of the Network Modernization and Security Upgrade Project: its purpose, goals, deliverables and stakeholders. The information is spread across a proposal, email threads, a Teams chat and meeting notes. You'll use Copilot to turn it into a project framework, a milestone plan, a WBS and a RACI.

## Before you start

- The six **BI** lab files are in your OneDrive folder **PM-Copilot-Lab** (see the [lab guide](00-README.md)).
- Open https://m365.cloud.microsoft and sign in.
- Turn on **Work** mode. Leave the response mode on **Auto**.

---

## Task 1.1 – Build the project framework

1. In the prompt box, select **+ (Add)** and attach all six BI files.
2. Copy and submit this prompt:

```text
You are supporting me as the Project Manager for Boulder Innovations' "Network Modernization and Security Upgrade" project.
Using only the attached documents, create a concise project framework for the CIO that covers:
purpose and scope (in scope / out of scope), top 5 objectives, key deliverables, high-level milestones with target dates, budget summary, and key stakeholders with their interests.
Cite the source file for each point and call out any conflicting or missing information as "Open questions".
Use short headings and bullet points.
```

3. Review the response. Does **Open questions** list any conflicts between the sources, such as different budget figures or dates?

## Task 1.2 – Milestones and priorities

In the same chat, submit:

```text
Based on the framework above, build a milestone plan as a table with columns:
Phase | Milestone | Target date | Owner (role) | Entry/Exit criteria | Priority (Must/Should/Could).
Group milestones into Initiate, Plan, Execute, Validate and Close.
Then list the top 3 priorities for the first 30 days and explain why in one line each.
```

## Task 1.3 – Work Breakdown Structure (WBS)

```text
Create a 3-level Work Breakdown Structure (WBS) for this project.
Use numbered WBS codes (1.0, 1.1, 1.1.1). Level 1 = phases, Level 2 = deliverables, Level 3 = work packages.
Include a project management workstream (governance, reporting, change control).
Present it as an indented list, then add an estimate column (in person-days) for each Level 3 work package and mark estimates as assumptions.
```

## Task 1.4 – RACI matrix

> **What's a RACI?** For each deliverable, it shows who is **R**esponsible (does the work), **A**ccountable (owns the outcome – exactly one person), **C**onsulted (gives input) and **I**nformed (kept updated).

```text
Using the stakeholders and roles found in the attached files, create a RACI matrix for the Level 2 deliverables of the WBS.
Columns should be the roles (for example CIO, Project Manager, Network Lead, Security Lead, Vendor, Finance, Business Unit Leads).
Rules: exactly one "A" per row, at least one "R" per row.
After the table, flag any deliverable with no clear owner and any person who is overloaded with "R"s.
```

**Check it:** Did Copilot make the Project Manager accountable for everything? Would you change any of the A's?

## Task 1.5 – Save it as a Word document

```text
Combine the project framework, milestone plan, WBS and RACI into one formatted Word document titled
"Network Modernization – Project Charter Draft v0.1". Add a one-paragraph executive summary at the top and an "Open questions" section at the end.
```

1. Download the document Copilot creates and save it to **PM-Copilot-Lab** in OneDrive.
2. You'll use this charter again in Exercises 3 and 5.

---

## ✅ What you should have

- **Network Modernization – Project Charter Draft v0.1** (Word) with the framework, milestones, WBS and RACI

## ⭐ Stretch (if you finish early)

Open the charter in Word. Open the **Copilot** pane, make sure **Allow editing** is on, and submit:

```text
Add a "Leadership Q&A" section at the end with 5 challenging questions the CIO is likely to ask about this charter, and a suggested answer for each. Avoid questions that simply restate existing bullets.
```

## 💡 Try it on your own project

```text
Using /<your project document>, create a milestone plan, a 3-level WBS and a RACI for the key deliverables. Flag any gaps or unclear ownership.
```

---

⬅️ [Lab guide](00-README.md) | ➡️ [Exercise 2: Project Insights and Stakeholder Communications](02-Exercise-Project-Insights-and-Stakeholder-Comms.md)
