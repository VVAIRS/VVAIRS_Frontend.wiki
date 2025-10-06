# 📘 Overview

## 🎯 Purpose
The **AI Resume Screening** backend automates candidate evaluation by combining text extraction, embeddings, and intelligent scoring.  
It allows recruiters or HR systems to process **hundreds of resumes in bulk**, match them against a given **job description**, and output ranked candidates — saving hours of manual effort.

---

## 🧩 Core Functions
1. **Resume Parsing**  
   Extracts structured data such as name, email, skills, education, and work experience from uploaded resumes.

2. **Embeddings Generation**  
   Converts parsed resume text and job descriptions into **vector representations** using AI embedding models.

3. **Vector Search (FAISS)**  
   Uses FAISS (Facebook AI Similarity Search) to compare job vectors and resume vectors for similarity scoring.

4. **Custom Scoring Engine**  
   Applies additional logic (skills, experience, education weightage) to fine-tune the candidate matching.

5. **Export & Reporting**  
   Once ranked, the results can be exported as **CSV or Excel** for recruiter review.

---

## 🧠 Why It Matters
Traditional resume screening is slow and inconsistent.  
This backend:
- Handles **bulk uploads**
- Automates **parsing and scoring**
- Makes **AI-based ranking reproducible**
- Supports **integration** with any frontend or dashboard

---

## ⚙️ Key Modules (Backend)
| Module | Description |
|--------|--------------|
| `main.py` | FastAPI app entry point |
| `db.py` | SQLAlchemy database connection and table initialization |
| `models.py` | ORM models (User, Job, Resume, Payment, etc.) |
| `schemas.py` | Pydantic models for request/response validation |
| `routes/` | Contains grouped route files for auth, upload, job, billing, export |
| `processors/` | Core logic: parsing, embedding, FAISS search, scoring |
| `utils.py` | Helper utilities (e.g., file storage, email notifications) |

---

## 📊 Workflow Summary
1. User uploads resumes and a job description.  
2. The backend creates a **Job record**.  
3. Background process runs:
   - Parse resumes → create embeddings → run FAISS search → score candidates.  
4. Results are stored in the database.  
5. Recruiter exports results or views shortlist.

---

## 🧭 Next Steps
Continue to [[Quickstart]] for installation and local setup instructions.
