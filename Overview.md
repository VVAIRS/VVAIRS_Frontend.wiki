# 📘 Overview

## 🎯 Purpose

The **AI Resume Screening System** automates candidate evaluation by accepting bulk resume uploads, extracting essential information, and returning AI-generated scores and summaries matched to a specific job description.

It helps recruiters process large volumes of resumes efficiently and consistently, without revealing any internal backend logic or models.

---

## 🧩 Core Functions (API-Level Summary)

1. **Resume Upload**
   - Frontend uploads one or multiple files (PDF/DOCX).
   - Backend processes them and returns status + processed candidate entries.

2. **Candidate Information Extraction**
   - The system extracts skills, experience, education, and summary.
   - These fields are returned via API in a clean JSON structure.

3. **AI Scoring**
   - Resume content is compared with the job description.
   - API returns:
     - Candidate score
     - Match summary
     - Strengths / risks

4. **Ranking and Results**
   - API returns a ranked list of candidates based on match quality.
   - Frontend can display tables, cards, or charts.

5. **Export Support**
   - Frontend can trigger export APIs (CSV/Excel) to download the results.

> ⚠️ All internal processing like parsing methods, embeddings, scoring logic, and search algorithms are private and not included in the documentation.

---

## 🧠 Why It Matters

Traditional resume screening is slow and inconsistent.  
This system:

- Handles **bulk uploads**
- Automates **information extraction**
- Provides **consistent AI-based scoring**
- Lets teams integrate via a simple **REST API**
- Works with any frontend UI (React, dashboard, ATS, etc.)

---

## 📊 High-Level Workflow

1. User uploads resumes + job description using the frontend.
2. Backend processes the files internally.
3. API exposes:
   - Candidate list
   - Scores
   - Summaries
   - Status updates
4. Frontend displays results or downloads exports.

> This workflow hides backend implementation details while still giving contributors a clear understanding of system behavior.

---

## 🧭 Next Steps

Continue to **[[API Reference]]** to explore available endpoints and their usage.

