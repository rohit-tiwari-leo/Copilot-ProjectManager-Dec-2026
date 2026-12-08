# Exercise 3: Risk and Dependency Analysis

**Time:** 10 minutes  
**You'll learn to:** identify project risks, dependencies and trends  
**Apps:** Microsoft 365 Copilot app, Whiteboard (optional)

---

## Scenario

The project is moving into planning. The CIO wants a structured view of what could derail the schedule, budget, security or operations, and which dependencies the project relies on. You'll build a risk register with Copilot, then (optionally) run a risk brainstorm in Whiteboard.

---

## Part A – Risk register in Copilot

1. Start a **new chat** with **Work** mode on.
2. Attach these files from **PM-Copilot-Lab**:
   - Network Modernization – Project Charter Draft v0.1 (from Exercise 1)
   - BI Security Risk Memo.docx

### Task 3.1 – Build the risk register

```text
Act as an experienced project risk manager. Using the attached charter and security risk memo, create a risk register for the Network Modernization project.
Columns: Risk ID | Category (Schedule, Budget, Security, Operations, Vendor, People/Change) | Risk description (cause → event → impact) | Probability (1–5) | Impact (1–5) | Score (P×I) | Owner (role) | Mitigation | Contingency | Trigger/early warning sign.
Include at least 12 risks, sorted by score (highest first). Mark which risks come from the documents and which are your additions.
```

### Task 3.2 – Dependencies

```text
Identify the key dependencies for this project (internal teams, vendor deliveries, change freezes, security approvals, procurement, downtime windows).
Present as a table: Dependency | Type (internal/external) | Depends on | Impacted milestone | Risk if late | Suggested mitigation.
Then name the 3 dependencies most likely to affect the critical path and explain why.
```

### Task 3.3 – Trends and gaps

```text
Looking at the risk register, what patterns or trends do you see (for example clusters around vendor or downtime)?
What risk categories are under-represented compared with similar network modernization projects?
Suggest 3 leading indicators I should track weekly in my status report.
```

### Task 3.4 – Save the risk register

```text
Create a formatted Word document titled "Network Modernization – Risk Register v0.1" containing the risk register, the dependency table and the leading indicators.
```

Download it and save it to **PM-Copilot-Lab**. You'll use it in Exercise 5.

**Check it:** Copilot's probability and impact scores are a starting point. Would you score any risk differently?

---

## Part B – Team risk brainstorm in Whiteboard (optional)

1. From the Microsoft 365 app launcher, open **Whiteboard** > **New Whiteboard**. Name it **Project Risks – Network Modernization**.
2. In the bottom toolbar, select **Copilot** > **Suggest**, and enter:

```text
Possible risks of upgrading a company's corporate network infrastructure to improve performance, enhance cybersecurity and support hybrid work
```

3. Select **Generate more** until you have at least 18 ideas, then select **Insert**.
4. Run **Suggest** again to fill a gap:

```text
Risks associated with network and system downtime during the cutover
```

5. Select all the sticky notes, then select **Copilot** > **Categorize** to group them into themes.
6. Ask Copilot to **Summarize** the board. How does it compare with your risk register from Part A?

---

## ✅ What you should have

- **Network Modernization – Risk Register v0.1** (Word) with a scored risk register and dependency table
- (Optional) a categorized risk board in Whiteboard

## 💡 Try it on your own project

```text
Review /<your project plan or status report> and list the top 10 risks to delivery as a table with probability, impact, owner and mitigation. Include risks hidden in dependencies on other teams.
```

---

⬅️ [Exercise 2](02-Exercise-Project-Insights-and-Stakeholder-Comms.md) | ➡️ [Exercise 4: Portfolio Health Analysis in Excel](04-Exercise-Portfolio-Health-in-Excel.md)
