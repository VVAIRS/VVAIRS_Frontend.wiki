# 🎉 Congratulations & Welcome to AI Resume Screening!

Congratulations on reaching this stage of development!  
This project represents a modern **AI-driven Resume Screening System** — built to process and analyze bulk resumes intelligently and efficiently.

---

## 🚀 What This Project Does
- Accepts **multiple resumes** at once (PDF/DOCX formats)
- **Parses** each resume into structured data
- Generates **vector embeddings** and compares candidates against job descriptions
- Produces a **ranked shortlist** of the best-matched candidates
- Built using **Fast API**, **SQL Alchemy**, and **modular processors** for parsing, embedding, and scoring

---

## 🧠 Tech Highlights
- **Language:** Python 3.10+
- **Framework:** FastAPI  
- **Database:** SQLite (for local testing; easily switchable to PostgreSQL/MySQL)
- **Core Modules:**
  - `processors/parser.py` — resume parsing
  - `processors/embedding.py` — text embeddings
  - `processors/scoring.py` — match scoring
  - `processors/faiss_search.py` — vector similarity search

---

## 🗂️ Wiki Navigation
- [[Overview]] — learn what the system does and its workflow  
- [[QuickStart]] — setup & run locally  
- [[Architecture]] — internal design & data flow  
- [[API Reference]] — endpoints & usage  
- [[Database Schema]] — how data is stored  
- [[Contributing]] — how to help improve the project  

---

### 👥 For New Developers
If you’re joining the team or contributing for the first time, start with **[[Overview]]** to understand the system flow before diving into code.

---

*Author: Surendra Reddy*  
*Repository: AI Resume Screening*

