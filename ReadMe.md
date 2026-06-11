# 🚀 ReadySetHire  
### AI-Powered Job Readiness Analyzer for Students

---

## 📌 Problem Statement

Students often struggle with a critical question:  
**“Am I actually job-ready?”**

While college syllabi provide theoretical knowledge, they often lag behind real-world industry requirements. This creates a gap between what students learn and what companies expect.

**ReadySetHire** bridges this gap by:
- Analyzing academic syllabus + resume + skills
- Comparing them with live job market data
- Providing clear, actionable insights

---

## 🎯 Objectives

- Evaluate a student’s job readiness level (0–100)
- Identify specific skill gaps
- Provide a personalized learning roadmap
- Align academic learning with real-world job demands
- Reduce student anxiety with data-driven insights

---

## 🧠 Key Features

### 🔍 Core Features (Phase 1)
- Skill Gap Analysis  
- Job Readiness Score (0–100)  
- Personalized Learning Roadmap  
- Recommended Courses & Resources  
- Role-Based Comparison (dynamic roles)  
- Visualization Dashboard (graphs, heatmaps, progress tracking)

---

### 🚀 Advanced Features (Phase 2 & 3)
- Resume Analysis + Gap Mapping  
- Internship vs Full-Time Readiness  
- GitHub Profile Skill Analysis  
- AI-Based Skill Assessment Quiz  
- Personalized Weekly Study Plan  
- Peer Comparison Leaderboard (college-wide)

---

## 🧾 User Inputs

The system accepts:
- Resume (CV)
- Syllabus PDFs (dynamic, semester-based)
- Desired Job Role (free input)
- Current Year & Semester
- Optional Skill Self-Rating
- AI-Based Skill Assessment (if unsure)

---

## 🌐 System Architecture

### 🧩 Microservices Design

- Auth Service – User authentication & login  
- User/Profile Service – Stores user data & preferences  
- Scraper Service – Collects job data (weekly/manual trigger)  
- AI Processing Service – LLM + embeddings + PDF parsing  
- Recommendation Engine – Generates roadmap & suggestions  
- Analytics Service – Computes readiness score & insights  
- API Gateway – Central communication layer  
- Frontend (Web App) – User interface  

---

## ⚙️ Tech Stack

### 🖥️ Frontend
- React (Next.js)
- Tailwind CSS
- Recharts / D3.js

### 🔙 Backend
- Spring Boot (Java)

### 🤖 AI/ML Layer
- Python (FastAPI)
- LLM (OpenAI / Gemini)
- Embeddings (OpenAI)

### 🧠 Vector Database
- FAISS (development)
- Pinecone (production)

### 🗄️ Database
- PostgreSQL

### ☁️ Deployment
- Frontend: Vercel  
- Backend: AWS / Render  
- DB: Supabase / AWS RDS  
- Vector DB: Pinecone  

---

## 🔄 Workflow

1. User logs in and uploads:
   - Resume + Syllabus PDFs + Role

2. Scraper Service:
   - Fetches latest job descriptions
   - Extracts skills, tools, requirements

3. AI Processing:
   - Parses PDFs using LLM
   - Converts data into embeddings
   - Stores in vector database

4. Matching Engine:
   - Compares:
     - User skills vs job requirements
     - Syllabus coverage vs industry needs

5. Output Generation:
   - Job Readiness Score
   - Skill Gap Analysis
   - Learning Roadmap
   - Visual Dashboard

---

## 📊 Job Readiness Score

A hybrid scoring system ensures accuracy:

- Skill Match Percentage  
- Tools & Technology Alignment  
- Experience Indicators (Resume/GitHub)  
- LLM Contextual Understanding  

---

## 🤖 AI Components

### LLM Responsibilities:
- Parse syllabus PDFs
- Extract and normalize skills
- Understand job descriptions
- Generate insights & recommendations

### Vector DB Usage:
- Store embeddings of:
  - Job descriptions
  - Syllabus content
  - Skills
- Enable semantic similarity matching

---

## 🌍 Dynamic Role System

- Users input any role
- System groups similar roles using embeddings
- Enables flexible and scalable analysis

---

## 🧪 Evaluation Strategy

- Show real job postings used for comparison  
- Display required vs available skills  
- Use benchmark datasets (10–20 curated jobs)  
- Optional validation via seniors/placed students  

---

## 📦 Syllabus Handling

- No permanent storage (avoids outdated data)
- Temporary embedding cache:
  - Tagged by semester/year
- Ensures accuracy and performance

---

## 🧠 Unique Highlights

- AI-generated skill assessment quiz  
- Real-time job market alignment  
- Microservices + distributed scraping  
- Hybrid AI + rule-based scoring  
- Dynamic role intelligence  

---

## 🚀 Future Scope

- Real-time job alerts  
- LinkedIn/GitHub API integration  
- Mobile application  
- Advanced analytics dashboard  
- Cross-college benchmarking  

---

## 👥 Team

- 3 Developers (scalable team structure)  
- Designed as a long-term, high-impact system  

---

## 📌 Conclusion

**ReadySetHire** is a career intelligence system that empowers students with clarity, direction, and confidence in their job preparation journey.
