
# 📊 Dashboard Development Guide (For Contributors)

This guide explains **exactly how to build the Dashboard UI** for the AI Resume Screening System.  
Your goal is to implement the dashboard using React, following the structure and behaviors described here.

---

# 🖼 Dashboard Image

<img src="https://github.com/user-attachments/assets/3c671af5-8f8e-4940-8bb1-4906be4b7eab" width="600" />

---

# 🎨 Dashboard Overview

The Dashboard is the **main workspace** for users to:
- View all jobs
- Upload resumes and job descriptions
- Track parsing and scoring progress
- View resume results in different formats (Cards / Table / Flagged)
- See analytics (Pie + Bar + Line charts)
- View credits and token usage per job
- Export XLS results

The dashboard layout is broken into **five major modules**.

---

# 🧩 1. Left Sidebar — Job List
Shows all jobs created by the user.

### Features
- Job Title
- Job Status (Queued / Processing / Completed)
- Click to load that job’s dashboard
- "New Job" button at bottom

### Behavior
- When user selects a job → load its data
- Highlight the active job

---

# 🧩 2. Top Middle — Upload & Progress Section
Two primary upload cards:

- **Upload JD**
- **Upload Resumes**

Below them:
```

1 — loading resumes
2 — parsing resumes
3 — scoring resumes

```
Each job has its **own lifecycle**, so progress is always job-specific.

---

# 🧩 3. Main Content Tabs (Cards / Table / Flagged)
The central dashboard area contains **three tabs**. These define what content is shown.

```

[CARD VIEW]  [TABLE VIEW]  [FLAGGED]

```

### ✔ Card View
Shows a grid of candidate cards:
- Name
- Score
- Experience
- Skills
- Status badge
- Resume preview/download

### ✔ Table View
Shows a full resume table:
- Name
- Email
- Experience
- Score
- Status

Includes **one export button:**
```

Export XLSX

```
Placed at **top-right** of the table.

### ✔ Flagged View
Shows resumes that:
- Failed parsing
- Are missing fields
- Are extremely low scoring
- Were detected as duplicates (future)
- Could be AI-generated (future)

---

# 🧩 4. Right Sidebar — Analytics
This area visualizes resume statistics.

### Included Charts
- **Pie Chart** — Good / Medium / Poor distribution
- **Bar Chart** — Score distribution (0–50, 50–70, 70–85, 85–100)
- **Line Chart** — Resumes processed over time

### Additional Stats
- Completed Jobs
- Total resumes
- Credits remaining
- **Tokens Consumed (This Job)**

---

# 🧩 5. Job Header Section
Displayed at the very top:
```

Software Engineer — Job Dashboard
Tokens Used (This Job): 12,432
Credits Remaining: $5.00

```
This reinforces that the dashboard is **job-specific**.

---

# 🔌 API Endpoints Used in the Dashboard

| Feature | Endpoint |
|--------|----------|
| Fetch all jobs | GET /job |
| Fetch job status | GET /job/{id}/status |
| Fetch candidates | GET /job/{id}/candidates |
| Export XLS | /export/job/{id}/all?format=xlsx |
| Upload JD/Resumes | POST /upload |
| Fetch user stats | GET /job/stats |

---

# 🏗 Component Structure (Recommended)
```

src/
components/
JobList.jsx
UploadSection.jsx
DashboardTabs.jsx
CandidateCards.jsx
CandidateTable.jsx
FlaggedCandidates.jsx
Charts/
PieChart.jsx
BarChart.jsx
LineChart.jsx
pages/
DashboardPage.jsx

```
---

# 🔄 Interaction Rules
To avoid bugs, follow these interaction guidelines:

### When user selects a job:
- Fetch job status
- Fetch candidates
- Fetch analytics
- Reset active tab to **Table**

### When user switches tabs:
- Do NOT refetch data
- Only switch the UI view

### When user uploads resumes:
- Show progress bar
- Poll backend every 3 seconds
- After completion → refresh candidates + charts

### When user clicks Export XLS:
- Call export endpoint
- Download file immediately

---

# 📌 Tasks for Contributors

## Phase 1 — Basic Structure
- [ ] Implement `JobList.jsx`
- [ ] Implement `UploadSection.jsx`
- [ ] Connect upload API

## Phase 2 — Tab Views
- [ ] Card View
- [ ] Table View
- [ ] Flagged View
- [ ] Tab switching logic

## Phase 3 — Analytics
- [ ] Pie Chart
- [ ] Bar Chart
- [ ] Line Chart
- [ ] Right panel stats

## Phase 4 — Polishing
- [ ] Add export button
- [ ] Improve responsive layout
- [ ] Add loading states

---

# 🎉 End of Dashboard Development Guide

This documentation gives contributors **everything they need** to build the dashboard consistently and correctly.
