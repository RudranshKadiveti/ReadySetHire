<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=40&duration=3000&pause=1000&color=6EE7B7&center=true&vCenter=true&width=600&lines=ReadySetHire+%F0%9F%8E%AF;Career+Intelligence+AI;Know+your+gaps.+Fix+them.">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=40&duration=3000&pause=1000&color=6EE7B7&center=true&vCenter=true&width=600&lines=ReadySetHire+%F0%9F%8E%AF;Career+Intelligence+AI;Know+your+gaps.+Fix+them." alt="ReadySetHire">
</picture>

<div align="center">
  <img src="assets/banner.png" alt="ReadySetHire Banner" width="900">
</div>

<br/>

*AI-powered career intelligence that tells students exactly how job-ready they are — and exactly what to do about it.*

<br/>

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![LangChain](https://img.shields.io/badge/LangChain-0.3-1C3C3C?style=for-the-badge&logo=chainlink&logoColor=white)](https://langchain.com)
[![LangGraph](https://img.shields.io/badge/LangGraph-StateGraph-FF6B6B?style=for-the-badge)](https://langchain-ai.github.io/langgraph)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io)

[![PostgreSQL](https://img.shields.io/badge/PostgreSQL+PGVector-16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://postgresql.org)
[![OpenAI](https://img.shields.io/badge/GPT--4o-Powered-412991?style=for-the-badge&logo=openai&logoColor=white)](https://openai.com)
[![Redis](https://img.shields.io/badge/Redis-7.x-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io)
[![Celery](https://img.shields.io/badge/Celery-5.x-37814A?style=for-the-badge&logo=celery&logoColor=white)](https://docs.celeryq.dev)
[![LangSmith](https://img.shields.io/badge/LangSmith-Traced-F97316?style=for-the-badge)](https://smith.langchain.com)

<br/>

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](CONTRIBUTING.md)
[![Status](https://img.shields.io/badge/Status-Active_Development-blue?style=flat-square)]()
[![Agents](https://img.shields.io/badge/Agents-6_Multi--Agent_System-purple?style=flat-square)]()

<br/>

[🚀 Quick Start](#-installation) · [🧠 How It Works](#-the-intelligence-behind-it) · [🏗️ Architecture](#%EF%B8%8F-system-architecture) · [🤖 Agents](#-the-six-agents) · [📐 State Schema](#-shared-state) · [🗄️ Database](#%EF%B8%8F-database-schema) · [📊 Dashboard](#-user-dashboard) · [🛣️ Phases](#-implementation-phases)

</div>

---

## 🧭 Overview

**ReadySetHire** is a production-grade, multi-agent AI platform built for students who want to stop guessing and start closing the gap between where they are and where the job market expects them to be.

Upload your resume and course syllabi. Specify a target role. ReadySetHire does the rest — fetching live job postings, extracting market skill demand, comparing it against everything you've studied and built, and returning a precise readiness score alongside a week-by-week study roadmap.

The core insight isn't just *"you're missing Python"* — it's *"Python appears in 91% of postings for your target role, you've been taught it in CS401 but have no project using it, and adding one project would lift your score by approximately 8 points."* That's the level of signal this system is designed to deliver.

### 🎯 The Problem It Solves

Most career readiness tools are binary and generic. They either match keywords on your resume against a job description (shallow) or give you advice like *"learn more SQL"* with no context on how urgent it is, how you compare to others, or what specifically to build next.

ReadySetHire is built differently:

| What Others Do | What ReadySetHire Does |
|---|---|
| Keyword match only | Three-category skill classification with nuance |
| One job description | 10–20 live postings aggregated into a Market Profile |
| Static advice | Dynamic roadmap recalculated on every run |
| No scoring transparency | Fully auditable, four-component readiness score |
| Ignores your coursework | Syllabus analysis — finds skills you know but haven't demonstrated |
| Generic links | Real course URLs fetched per skill before generation |

---

## ✨ What It Does — Step by Step

Upload your resume and syllabus. Tell it what role you want. **ReadySetHire does the rest.**

```
 ┌──────────────────────────────────────────────────────────────────┐
 │                                                                  │
 │   📄 Resume PDF    +    📚 Syllabus PDFs    +    🎯 Target Role  │
 │                                                                  │
 └────────────────────────────┬─────────────────────────────────────┘
                              │
              ┌───────────────▼───────────────┐
              │                               │
              │   Step 1 — Parse & Extract    │
              │   Your resume is read with    │
              │   layout-aware extraction.    │
              │   Skills, projects, work ex-  │
              │   perience → structured JSON. │
              │                               │
              └───────────────┬───────────────┘
                              │
              ┌───────────────▼───────────────┐
              │                               │
              │   Step 2 — Map Your Courses   │
              │   Each syllabus is chunked    │
              │   hierarchically and scored   │
              │   for coverage depth 0.0–1.0  │
              │   per topic per course.       │
              │                               │
              └───────────────┬───────────────┘
                              │
              ┌───────────────▼───────────────┐
              │                               │
              │   Step 3 — Scrape Live Jobs   │
              │   10–20 real postings fetched │
              │   via Serper. Aggregated into │
              │   a Market Profile with       │
              │   hiring_frequency per skill. │
              │                               │
              └───────────────┬───────────────┘
                              │
              ┌───────────────▼───────────────┐
              │                               │
              │   Step 4 — Classify Gaps      │
              │   Every required market skill │
              │   classified as Present,      │
              │   Syllabus-Covered, or Absent │
              │   and ranked by urgency.      │
              │                               │
              └───────────────┬───────────────┘
                              │
              ┌───────────────▼───────────────┐
              │                               │
              │   Step 5 — Score Readiness    │
              │   0–100. Four components.     │
              │   Fully auditable breakdown.  │
              │   Persisted for trend charts. │
              │                               │
              └───────────────┬───────────────┘
                              │
              ┌───────────────▼───────────────┐
              │                               │
              │   Step 6 — Build Your Roadmap │
              │   Week-by-week plan. Real     │
              │   course URLs. Highest-       │
              │   urgency gaps first.         │
              │                               │
              └───────────────────────────────┘
```

---

## 🧠 The Intelligence Behind It

### 🗂️ Three-Category Skill Classification

Most job-readiness tools give you a binary: you have a skill or you don't. ReadySetHire introduces a third category that is uniquely valuable for students who are still in coursework.

| Status | Badge | What It Means | How the Roadmap Treats It |
|:---:|:---:|---|---|
| **Present** | ✅ | Skill appears on your resume with signal (project, internship, cert) | No action needed |
| **Syllabus-Covered** | 📚 | You've been taught this in class — but haven't built anything with it yet | Fast-track: build a small project to convert this to Present |
| **Absent** | ❌ | Not on your resume, not in any syllabus you uploaded | Hard gap — learn from scratch, allocated more roadmap time |

> **💡 The Syllabus-Covered category is the core insight.**
>
> It changes the question from *"do you know this?"* to *"can you demonstrate this?"* — a distinction that matters enormously to hiring managers. If you've been taught Docker in your DevOps class but have no project using it, you don't need a course. You need a weekend and a Dockerfile. Your roadmap reflects that.

---

### 📈 Market Profile — Real Signal from Real Postings

ReadySetHire doesn't just match keywords against a single job description. It scrapes 10–20 live postings and aggregates them into a structured **Market Profile** — so your gap report is driven by actual market demand, not one company's wishlist.

```python
market_profile = {
    "required_skills": [
        "Python", "SQL", "Docker", "Kubernetes", "FastAPI",
        "PostgreSQL", "Redis", "AWS", "CI/CD", "Git"
    ],
    "hiring_frequency": {
        # How often this skill appears across all scraped postings
        "Python":     0.91,   # 91% of postings require this
        "SQL":        0.87,
        "Docker":     0.73,
        "FastAPI":    0.61,
        "Kubernetes": 0.34,   # Only 34% — lower urgency
        "AWS":        0.55,
    },
    "demand_trends": {
        "Python":  "stable",
        "Rust":    "rising",    # Worth noting for long-term planning
        "PHP":     "declining",
        "AWS":     "stable",
    },
    "salary_trends": {
        # Role-level, not per-skill — more accurate signal
        "average": "$112,000",
        "high":    "$165,000",
        "trend":   "rising"
    }
}
```

**Why role-level salary data instead of per-skill?** Per-skill salary estimates are notoriously noisy — they conflate seniority, geography, and industry. Role-level salary bands from actual postings are a more reliable signal for students making decisions about which roles to target.

---

### 🎯 Readiness Score — Fully Auditable, No Black Boxes

Your score is a **weighted composite of four components**, three of which are deterministic Python. You can always ask *"why did I score 62?"* and get a precise, component-level explanation.

```
╔══════════════════════════════════════════════════════════════════╗
║                    READINESS SCORE  (0–100)                      ║
╠══════════════════════════════════════════════════════════════════╣
║                                                                  ║
║  🔗  Skill Match %          ████████████████░░░░   40 pts max    ║
║      Overlap between your profile and market-required skills     ║
║                                                                  ║
║  🔧  Tools & Tech Alignment ██████████░░░░░░░░░░   25 pts max    ║
║      Framework/tool matches: React, Docker, AWS, etc.            ║
║                                                                  ║
║  📁  Resume Signal Strength ████████░░░░░░░░░░░░   20 pts max    ║
║      Projects on GitHub, internship mentions, certifications      ║
║                                                                  ║
║  🤖  LLM Contextual Rating  ██████░░░░░░░░░░░░░░   15 pts max    ║
║      GPT-4o holistic fit: narrative, trajectory, role alignment  ║
║                                                                  ║
╚══════════════════════════════════════════════════════════════════╝
```

The first three components are computed in **pure Python** — no LLM involvement, fully reproducible. The fourth component adds holistic nuance that rule-based formulas miss (e.g. a candidate who has clearly been building toward a role vs one with scattered experience). Because it's weighted at 15%, it can't dramatically inflate or deflate your score — it adds texture without creating opacity.

> **Score history is persisted.** Run ReadySetHire after every semester, after every internship, after every project you ship. The dashboard shows your trajectory over time.

---

## 🏗️ System Architecture

ReadySetHire is a **LangChain multi-agent system** orchestrated by a **LangGraph StateGraph**. The AI/analysis layer runs on **Python FastAPI**. Authentication and the public REST API surface run on **Spring Boot**. All agents communicate exclusively through a single shared typed state object — no agent calls another agent directly.

```
╔══════════════════════════════════════════════════════════════════════╗
║                                                                      ║
║   INPUT LAYER                                                        ║
║   ┌──────────────┐  ┌──────────────────┐  ┌────────────────────┐   ║
║   │  Resume PDF  │  │  Syllabus PDFs   │  │  Target Role Input  │   ║
║   └──────┬───────┘  └────────┬─────────┘  └──────────┬──────────┘   ║
║          └───────────────────┴────────────────────────┘             ║
║                               │                                      ║
║   ════════════════════════════╪══════════════════════════════════   ║
║   PARALLEL INGEST             │           asyncio.gather()           ║
║   ════════════════════════════╪══════════════════════════════════   ║
║                               │                                      ║
║         ┌─────────────────────┼─────────────────────┐               ║
║         │                     │                     │               ║
║  ┌──────▼──────┐    ┌─────────▼────────┐   ┌───────▼──────────┐   ║
║  │   RESUME    │    │    SYLLABUS      │   │   JOB MARKET     │   ║
║  │   PARSER    │    │    ANALYZER      │   │   SCRAPER        │   ║
║  │             │    │                  │   │                  │   ║
║  │ LlamaParse  │    │ Hierarchical     │   │ Serper API       │   ║
║  │ + LLM chain │    │ Chunking +       │   │ 10–20 postings   │   ║
║  │             │    │ SHA-256 Cache    │   │ Celery async     │   ║
║  └──────┬──────┘    └─────────┬────────┘   └───────┬──────────┘   ║
║         │                     │                     │               ║
║         └─────────────────────┴─────────────────────┘               ║
║                               │                                      ║
║                    ┌──────────▼──────────┐                          ║
║                    │   BUILD MARKET      │                          ║
║                    │   PROFILE           │                          ║
║                    │                     │                          ║
║                    │ Aggregate postings  │                          ║
║                    │ → hiring_frequency  │                          ║
║                    │ → demand_trends     │                          ║
║                    │ → salary_trends     │                          ║
║                    └──────────┬──────────┘                          ║
║                               │                                      ║
║                    ┌──────────▼──────────┐                          ║
║                    │   ROLE              │◄── HITL checkpoint:      ║
║                    │   CLARIFICATION?    │    "Software Engineer"   ║
║                    │                     │    is ambiguous → pause  ║
║                    │   If role is vague, │    graph & ask user to   ║
║                    │   pause and ask.    │    pick specialization   ║
║                    └──────────┬──────────┘                          ║
║                               │                                      ║
║                    ┌──────────▼──────────┐                          ║
║                    │   SKILL GAP         │                          ║
║                    │   ANALYZER          │                          ║
║                    │                     │                          ║
║                    │ Resume  ──► Market  │                          ║
║                    │ Syllabus ──► Market │                          ║
║                    │ (independent, not   │                          ║
║                    │  combined embeddings│                          ║
║                    │  — preserves signal)│                          ║
║                    └──────────┬──────────┘                          ║
║                               │                                      ║
║   ════════════════════════════╪══════════════════════════════════   ║
║   PARALLEL OUTPUT             │           asyncio.gather()           ║
║   ════════════════════════════╪══════════════════════════════════   ║
║                               │                                      ║
║               ┌───────────────┴───────────────┐                     ║
║               │                               │                     ║
║    ┌──────────▼────────┐         ┌────────────▼──────┐             ║
║    │   ROADMAP         │         │   SCORER           │             ║
║    │   GENERATOR       │         │                    │             ║
║    │                   │         │ Python formula     │             ║
║    │ Structured LLM    │         │ (deterministic)    │             ║
║    │ call. Real URLs   │         │ + 1 GPT-4o call    │             ║
║    │ injected before   │         │ for contextual     │             ║
║    │ generation.       │         │ rating component   │             ║
║    │ NeMo Guardrails   │         │                    │             ║
║    │ wraps output.     │         │ Persists to        │             ║
║    │                   │         │ score_history      │             ║
║    └──────────┬────────┘         └────────────┬───────┘             ║
║               │                               │                     ║
║               └───────────────┬───────────────┘                     ║
║                               │                                      ║
║                        ┌──────▼───────┐                             ║
║                        │     END      │                             ║
║                        └──────────────┘                             ║
╚══════════════════════════════════════════════════════════════════════╝
```

### 🛠️ Full Technology Stack

| Layer | Technology | Why |
|---|---|---|
| 🕸️ **Agent orchestration** | LangGraph StateGraph | Directed graph with typed state, conditional routing, HITL checkpoints, and PostgresSaver persistence |
| 🤖 **Agent framework** | LangChain AgentExecutor + Tools | ReAct loop with tool use for agents that need it; structured calls for agents that don't |
| 💬 **LLM provider** | OpenAI GPT-4o | Best-in-class reasoning for extraction, scoring, and roadmap generation |
| 🗄️ **Vector database** | PostgreSQL + PGVector | Same DB instance as relational data — no second service, no extra cost, `JSONB` + `vector` joinable |
| 🔢 **Embeddings** | OpenAI `text-embedding-3-small` | Fast, cheap, 1536-dim; appropriate for skill-level similarity tasks |
| 📄 **PDF parsing** | LlamaParse + UnstructuredPDF | Layout-aware extraction preserves table structure and multi-column resume formats |
| 🌐 **Web search** | Serper API | Reliable Google search API; used for job scraping and real course URL injection |
| ⚙️ **Async task queue** | Celery + Redis | Job scraping (30–60s) decoupled from API request lifecycle; weekly cron for market refresh |
| 🔍 **Tracing** | LangSmith | Full observability: every LLM call, tool invocation, and agent step traced and replayable |
| 🛡️ **Guardrails** | NeMo Guardrails + LLM-Guard | NeMo filters roadmap output; LLM-Guard sanitizes all user inputs |
| ⚡ **AI API layer** | FastAPI | Async Python, native Pydantic integration, ideal for LangChain/LangGraph interop |
| 🔐 **REST/Auth layer** | Spring Boot | Handles auth, user management, and the public API surface |
| 💾 **Persistent store** | PostgreSQL + Redis | PostgreSQL for all long-lived data; Redis for Celery broker and session cache |

---

## 🤖 The Six Agents

Each agent owns a specific domain of the pipeline, reads from shared state, and writes its results back. No agent calls another agent directly — all coordination happens through the StateGraph.

---

<details>
<summary><b>🗂️  Agent 1 — Resume Parser</b> &nbsp;&nbsp;&nbsp; Tools: <code>pdf_tool</code> · <code>embed_tool</code></summary>

<br/>

### What it does

Parses a resume PDF using **LlamaParse** — a layout-aware parser that correctly handles multi-column formats, tables, and non-standard section ordering that naive text extractors mangle. The raw extracted text is then passed through an LLM chain that normalizes it into a strict structured schema:

```python
resume_parsed = {
    "education":        [...],   # degrees, institutions, graduation years
    "tech_stack":       [...],   # languages, frameworks, tools explicitly mentioned
    "projects":         [...],   # project names, descriptions, tech used
    "work_experience":  [...],   # roles, companies, durations, tech mentioned
    "certifications":   [...],   # certs, platforms, dates
}
```

After extraction, **OpenAI embeddings** (`text-embedding-3-small`) are computed per skill and stored for downstream similarity queries.

### Why temperature=0

This is a structured extraction task. Creativity is a bug here, not a feature. Every run against the same resume should produce the same output.

### State writes

```python
state["resume_skills"]    = [...]          # flat list of all extracted skills
state["resume_embedding"] = [...]          # 1536-dim embedding vector
```

</details>

---

<details>
<summary><b>📚  Agent 2 — Syllabus Analyzer</b> &nbsp;&nbsp;&nbsp; Tools: <code>pdf_tool</code> · <code>embed_tool</code> · <code>vector_upsert_tool</code> · <code>vector_query_tool</code></summary>

<br/>

### What it does

The most architecturally interesting agent. Parses one or more course syllabi using **hierarchical chunking** — not flat paragraph splitting, but a tree structure that preserves parent-child relationships:

```
Course: CS401 — Distributed Systems
  └─ Module 3: Containerization
       └─ Topic: Docker
            ├─ Subtopic: Writing Dockerfiles
            ├─ Subtopic: Multi-stage builds
            └─ Subtopic: Docker Compose
```

This hierarchy is preserved in PGVector metadata so queries can find *"does this student's coursework cover Docker Compose specifically?"* rather than just *"does it mention Docker somewhere?"*

### Hash-based cache

Every syllabus is SHA-256 hashed on ingest. If the hash already exists in the `syllabus_cache` table, parsing is skipped entirely and coverage data is pulled directly from PGVector. This makes repeat runs (e.g. a returning student) fast.

### Coverage depth scoring

Each topic gets a `coverage_depth` float from 0.0 to 1.0, derived from how much of the syllabus is dedicated to it, whether it appears in assessments, and whether it's a primary or peripheral topic:

```python
syllabus_coverage = {
    "Docker":          0.85,  # Core topic, dedicated week, assessed
    "Kubernetes":      0.40,  # Mentioned in context of Docker, not primary
    "CI/CD":           0.60,  # Lab included, not fully assessed
    "Microservices":   0.90,  # Core theme of the course
}
```

### State writes

```python
state["syllabus_coverage"] = {"topic": coverage_depth, ...}
```

</details>

---

<details>
<summary><b>🌐  Agent 3 — Job Market Scraper</b> &nbsp;&nbsp;&nbsp; Tools: <code>search_tool</code> · <code>embed_tool</code> · <code>vector_upsert_tool</code> · <code>vector_query_tool</code></summary>

<br/>

### What it does

Fetches **10–20 live job postings** via the Serper API for the target role. Before scraping, it checks the `market_profiles` table for cached data less than 7 days old — if found, the scrape is skipped entirely. This saves API credits and latency for popular roles.

### Why Celery

Job scraping can take 30–60 seconds depending on search latency and the number of postings. That is far too long to block an HTTP request. The scraper dispatches its work as a **Celery background task** so the pipeline can return immediately while scraping continues asynchronously.

A **weekly cron job** (also Celery) keeps market profiles fresh without requiring user-triggered runs — so when you log back in, your market data is already current.

### Phase 2 addition: Selenium fallback

Some job boards block Serper's structured data. A Selenium-based fallback is implemented in Phase 2 for sites where Serper returns insufficient results.

### Aggregation logic

Each raw posting is parsed, skills are extracted, and frequencies are tallied:

```python
# Across 18 postings for "Backend Engineer":
hiring_frequency = {
    "Python":       16/18,  # → 0.89
    "PostgreSQL":   14/18,  # → 0.78
    "Redis":        11/18,  # → 0.61
    "Kubernetes":    6/18,  # → 0.33
}
```

### State writes

```python
state["job_descriptions"] = [...]   # raw scraped postings
state["required_skills"]  = [...]   # deduplicated skill list
state["market_profile"]   = {...}   # full structured Market Profile
```

</details>

---

<details>
<summary><b>🔍  Agent 4 — Skill Gap Analyzer</b> &nbsp;&nbsp;&nbsp; Tools: <code>vector_query_tool</code> · <code>embed_tool</code> · <code>db_tool</code></summary>

<br/>

### What it does

The core intelligence of the product. Performs **two independent vector similarity comparisons** — critically, *not* a combined embedding of resume + syllabus, which would destroy the signal needed for three-category classification:

```
Comparison A:  resume_skills  ──► market required_skills
               → classifies each market skill as Present or not

Comparison B:  syllabus_coverage ──► market required_skills
               → classifies each non-Present skill as Syllabus-Covered or Absent
```

### Output format

Each gap entry in the output list is fully annotated:

```python
skill_gaps = [
    {
        "skill":         "Kubernetes",
        "status":        "absent",            # Present | syllabus_covered | absent
        "urgency":       "medium",            # high | medium | low — driven by hiring_frequency
        "hiring_freq":   0.34,
        "demand_trend":  "rising",
        "context":       "Appears in 34% of postings; rising demand as companies containerize workloads.",
        "salary_impact": "Roles requiring Kubernetes average $18k higher than those that don't."
    },
    {
        "skill":         "Docker",
        "status":        "syllabus_covered",
        "urgency":       "high",
        "hiring_freq":   0.73,
        "demand_trend":  "stable",
        "context":       "Taught in CS401 (coverage: 0.85). No project on resume uses it. Build one.",
        "salary_impact": "Core containerization skill — effectively required for most backend roles."
    },
    ...
]
```

The list is sorted by urgency (derived from `hiring_frequency`) so the Roadmap Generator always puts the most impactful gaps at the top of Week 1.

### State writes

```python
state["skill_gaps"] = [...]   # sorted list of annotated gap dicts
```

</details>

---

<details>
<summary><b>🗺️  Agent 5 — Roadmap Generator</b> &nbsp;&nbsp;&nbsp; Tools: <code>search_tool</code> · Structured LLM call (<code>with_structured_output</code>)</summary>

<br/>

### What it does

Reads `skill_gaps` from state and generates a **week-by-week study plan**. Week 1 always addresses the highest-urgency gaps (highest `hiring_frequency`, `absent` status). Syllabus-covered skills get fast-track suggestions: *"Build a small project using X"* rather than *"take a course on X."*

### Hallucination prevention — real URL injection

LLMs confidently hallucinate plausible-looking course URLs. To prevent this, the Roadmap Generator:

1. **Searches** for real course URLs per skill using the `search_tool` *before* the LLM call
2. **Injects** those verified URLs into the prompt as context
3. **Generates** the roadmap with real links pre-seeded

This removes the opportunity to hallucinate because the LLM is selecting from real options, not inventing them.

### NeMo Guardrails

The final roadmap output is passed through **NeMo Guardrails** configured to block:
- Invented course names or platform names that don't exist
- Links not matching the pre-injected verified URLs
- Irrelevant or off-topic advice
- Any harmful or misleading content

### Persistence

The final roadmap is written as markdown to the `roadmaps` table keyed by `analysis_id`, creating a versioned history the user can browse.

### State writes

```python
state["roadmap"] = "# Week 1: Close Your Highest-Urgency Gaps\n\n..."
```

</details>

---

<details>
<summary><b>🎯  Agent 6 — Scorer</b> &nbsp;&nbsp;&nbsp; Tools: <code>db_tool</code> · Plain Python + one structured LLM call</summary>

<br/>

### What it does

Computes the four-component readiness score. The first three components are **deterministic Python** — same inputs always produce the same score:

```python
def compute_readiness_score(state: ReadySetHireState) -> dict:
    # Component 1: Skill match % (40 pts)
    present_skills  = [g for g in state["skill_gaps"] if g["status"] == "present"]
    skill_score     = (len(present_skills) / len(state["required_skills"])) * 40

    # Component 2: Tools & tech alignment (25 pts)
    tool_matches    = match_tools(state["resume_skills"], TOOL_KEYWORDS)
    tools_score     = min(tool_matches / TARGET_TOOL_COUNT, 1.0) * 25

    # Component 3: Resume signal strength (20 pts)
    signal_score    = score_resume_signal(state["resume_skills"]) * 20

    # Component 4: LLM contextual rating (15 pts)
    llm_score       = get_llm_contextual_rating(state) * 15

    total           = skill_score + tools_score + signal_score + llm_score
    return {"readiness_score": round(total), "score_breakdown": {...}}
```

### Score explainability

Because the formula is deterministic and per-component, the system can always answer *"why did I score X?"* by diffing the current score breakdown against the previous one and identifying which components changed and why.

### Persistence

Results are written to the `score_history` table with a timestamp, enabling the dashboard to render a score trend chart across all past runs.

### State writes

```python
state["readiness_score"]  = 67          # int 0–100
state["score_breakdown"]  = {
    "skill_match":    24.4,             # out of 40
    "tools_alignment": 16.2,            # out of 25
    "resume_signal":  14.8,             # out of 20
    "llm_contextual": 11.7,             # out of 15
}
```

</details>

---

## 📐 Shared State

All six agents share a single typed state object. This is the contract that makes parallel development possible — both the orchestration layer and the agent layer can be built independently as long as neither changes these fields without coordination.

```python
class ReadySetHireState(TypedDict):

    # ── Identity ────────────────────────────────────────────────────────────
    user_id:                      str
    analysis_id:                  str           # UUID4 — unique per run
    target_role:                  str           # e.g. "Backend Engineer"
    role_clarification_required:  bool          # True if role is too broad
    refined_target_role:          Optional[str] # Set after HITL clarification
    semester:                     str           # e.g. "Fall"
    year:                         int           # e.g. 2025

    # ── File Inputs (persisted across sessions) ─────────────────────────────
    resume_path:                  str           # Path in object storage
    syllabus_paths:               List[str]     # One or more syllabi

    # ── Parsed Outputs (written by Resume Parser + Syllabus Analyzer) ───────
    resume_skills:                List[str]
    resume_embedding:             List[float]   # 1536-dim
    syllabus_coverage:            Dict[str, float]    # {topic: 0.0–1.0}

    # ── Market Data (written by Job Market Scraper) ──────────────────────────
    job_descriptions:             List[Dict]
    required_skills:              List[str]
    market_profile:               Optional[Dict]
    # market_profile keys:
    #   required_skills:    List[str]
    #   hiring_frequency:   Dict[str, float]   # skill → 0.0–1.0
    #   demand_trends:      Dict[str, str]     # skill → rising|stable|declining
    #   salary_trends:      Dict[str, Dict]    # role-level salary bands
    market_profile_last_updated:  Optional[str]  # ISO 8601 timestamp

    # ── Analysis Outputs (written by Gap Analyzer, Scorer, Roadmap Generator)
    skill_gaps:                   List[Dict]    # sorted by urgency
    readiness_score:              Optional[int] # 0–100
    score_breakdown:              Optional[Dict]
    roadmap:                      Optional[str] # Markdown string

    # ── Control ─────────────────────────────────────────────────────────────
    errors:                       List[str]     # Non-fatal errors accumulate here
    next_agent:                   Optional[str] # Used for conditional routing
```

---

## 🗄️ Database Schema

All relational data, vector data, and cache data lives in a **single PostgreSQL instance** with the `pgvector` extension. No second vector database service — `JSONB` + `vector` columns are co-located and joinable.

| Table | Primary Key | Purpose |
|---|---|---|
| `users` | `user_id` (UUID) | User accounts, auth metadata |
| `analyses` | `analysis_id` (UUID) | Each pipeline run, linked to a user and role |
| `roadmaps` | `roadmap_id` (UUID) | Versioned roadmaps, FK to `analysis_id` |
| `score_history` | `score_id` (UUID) | Historical scores per user for trend charts |
| `document_metadata` | `doc_id` (UUID) | Resume and syllabus paths, persisted across sessions |
| `market_profiles` | `role` (text) | Role → Market Profile; includes `embedding vector(1536)` column |
| `syllabus_cache` | `course_code + hash` | Hash-based cache: skip re-parsing unchanged syllabi |
| `resume_embeddings` | `user_id` | Per-user resume embedding for similarity queries |

### Vector Index

All `vector` columns use `ivfflat` indexing with cosine distance for fast approximate nearest-neighbor search at production scale:

```sql
-- Market profiles vector index
CREATE INDEX ON market_profiles
  USING ivfflat (embedding vector_cosine_ops)
  WITH (lists = 100);

-- Resume embeddings index
CREATE INDEX ON resume_embeddings
  USING ivfflat (embedding vector_cosine_ops)
  WITH (lists = 100);
```

> **Why `ivfflat` and not `hnsw`?** `ivfflat` requires a training phase but has lower memory overhead and predictable query costs at this data scale. At millions of vectors, `hnsw` would be the better choice — but that's a Phase 3 concern.

---

## 🔌 API Reference

### Spring Boot — Public REST API

| Method | Endpoint | Auth | Description |
|:---:|---|:---:|---|
| `POST` | `/api/v1/analyze` | ✅ | Start a new analysis. Returns `run_id` immediately; pipeline runs async via Celery |
| `GET` | `/api/v1/analyze/{run_id}` | ✅ | Poll for results. Returns current status + results when complete |
| `POST` | `/api/v1/analyze/{run_id}/clarify` | ✅ | Resume pipeline after HITL role clarification |
| `GET` | `/api/v1/history/{user_id}` | ✅ | All past analysis runs for a user: role, date, score, analysis_id |
| `GET` | `/api/v1/history/{user_id}/{analysis_id}` | ✅ | Full detail for a specific past run including roadmap |
| `GET` | `/api/v1/market/{role}` | ✅ | Current Market Profile for a role with last-updated timestamp |
| `POST` | `/api/v1/market/{role}/refresh` | ✅ | Trigger an immediate market refresh for a role |

### FastAPI — Internal AI Layer

Internal only (not exposed publicly). Called by Spring Boot after auth is verified.

| Method | Endpoint | Description |
|:---:|---|---|
| `POST` | `/internal/run` | Kick off LangGraph pipeline |
| `GET` | `/internal/status/{run_id}` | Pipeline status and partial state |
| `POST` | `/internal/clarify/{run_id}` | Resume HITL-paused graph |

### Request / Response Examples

<details>
<summary>POST /api/v1/analyze — start a run</summary>

```json
// Request
{
  "user_id": "usr_01J2KX...",
  "target_role": "Backend Engineer",
  "resume_path": "s3://readysethire/resumes/usr_01J2KX_resume.pdf",
  "syllabus_paths": [
    "s3://readysethire/syllabi/CS401_Fall2025.pdf",
    "s3://readysethire/syllabi/CS450_Fall2025.pdf"
  ],
  "semester": "Fall",
  "year": 2025
}

// Response (immediate)
{
  "run_id": "run_9f3c2a...",
  "status": "queued",
  "estimated_duration_seconds": 45
}
```

</details>

<details>
<summary>GET /api/v1/analyze/{run_id} — poll for results</summary>

```json
// Response when complete
{
  "run_id": "run_9f3c2a...",
  "status": "complete",
  "readiness_score": 67,
  "score_breakdown": {
    "skill_match":     24.4,
    "tools_alignment": 16.2,
    "resume_signal":   14.8,
    "llm_contextual":  11.7
  },
  "skill_gaps": [
    {
      "skill": "Docker",
      "status": "syllabus_covered",
      "urgency": "high",
      "hiring_freq": 0.73,
      "context": "Taught in CS401 but no project demonstrates it. Build one."
    },
    ...
  ],
  "roadmap_preview": "# Week 1: Containerize Something\n\n...",
  "analysis_id": "ana_7d9ef1..."
}
```

</details>

---

## 📊 User Dashboard

Every analysis run is persisted to PostgreSQL, enabling a rich dashboard experience on every return visit.

```
┌──────────────────────────────────────────────────────────────────────────┐
│  ReadySetHire Dashboard                              @username            │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  🎯 Current Readiness Score                                              │
│  ┌────────────────────────────────────────────────┐                      │
│  │   67 / 100   Backend Engineer · Fall 2025      │                      │
│  │   ▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░░  67%       │                      │
│  │   Skill Match 24.4 · Tools 16.2 · Signal 14.8 │                      │
│  └────────────────────────────────────────────────┘                      │
│                                                                          │
│  📈 Score Trend                                                          │
│  ┌────────────────────────────────────────────────┐                      │
│  │  80 │                                    ·     │                      │
│  │  70 │                              ·     ·     │                      │
│  │  60 │                       ·      ·           │                      │
│  │  50 │                ·      ·                  │                      │
│  │  40 │         ·      ·                         │                      │
│  │     └─────────────────────────────────────     │                      │
│  │      Jan    Mar    May    Jul    Sep    Nov     │                      │
│  └────────────────────────────────────────────────┘                      │
│                                                                          │
│  🗺️ Active Roadmap          📂 Past Analyses    🔔 Market Updates        │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

**Dashboard features:**

- 🎯 **Latest Readiness Score** — current score with full component breakdown and change from last run
- 📈 **Score Trend Chart** — historical scores across all past runs with role labels
- 🗺️ **Current Roadmap** — the active week-by-week plan, expandable by week
- 📂 **Previous Roadmaps** — every past roadmap archived by `analysis_id`, comparable side-by-side
- 📋 **Analysis History** — full list of past runs: target role, date, score, skill gap summary
- 🔔 **Market Updates** — notification when the Market Profile for your role has been refreshed (weekly), with one-click re-analysis

---

## 🛡️ Guardrails & Safety

Security and reliability are layered at multiple levels:

| Layer | Technology | Coverage |
|---|---|---|
| **Output filtering** | NeMo Guardrails | Wraps Roadmap Generator — blocks hallucinated course names, invented platform links, irrelevant advice, harmful content |
| **Input sanitization** | LLM-Guard | All user-facing API endpoints — prompt injection, PII leakage, jailbreak attempts |
| **Schema enforcement** | Pydantic + `with_structured_output()` | Every agent's output is validated against a strict JSON schema before being written to state |
| **Observability** | LangSmith | Full trace of every LLM call, tool invocation, and agent step — replayable on failure |
| **Caching** | SHA-256 hash on syllabus content | Prevents redundant LLM calls and ensures cache coherence |
| **Async decoupling** | Celery + Redis | Long-running tasks can't block or crash the API layer |

---

## ⚙️ Key Design Decisions

<details>
<summary><b>🗄️ Why PGVector instead of Pinecone?</b></summary>
<br/>

All vector storage lives in the same PostgreSQL instance as the rest of the application data. This eliminates a second external service to manage, removes additional cost, and — critically — allows `JSONB` metadata columns and `vector` columns to be queried together in a single SQL statement.

The `ivfflat` index provides fast cosine similarity at production scale. If the dataset grows into the millions of vectors in a future phase, migrating to a dedicated vector DB is straightforward because the query interface is identical.

</details>

<details>
<summary><b>🔀 Why not a combined resume+syllabus embedding?</b></summary>
<br/>

Blending a resume embedding and a syllabus embedding into a single vector loses exactly the signal that makes the three-category output possible. If you average them, you can no longer distinguish *"I've studied this and built with it"* from *"I've studied this but not built with it"* from *"I've never encountered this."*

The Gap Analyzer performs two independent comparisons — Resume vs Market and Syllabus vs Market — and classifies each skill separately. The separation is non-negotiable.

</details>

<details>
<summary><b>🌡️ Why temperature=0 for extraction agents?</b></summary>
<br/>

Resume parsing, syllabus coverage mapping, and skill gap classification are structured extraction tasks. The LLM is being asked to identify facts from a document, not generate creative content. Deterministic output matters more than variety — two runs on the same resume should always produce the same `resume_skills` list.

Roadmap generation intentionally uses a slightly higher temperature (0.3–0.5). Study plans benefit from variation — the same gap shouldn't always produce the exact same sentence structure and project suggestion.

</details>

<details>
<summary><b>🏗️ Why stub-first development?</b></summary>
<br/>

The orchestration layer (LangGraph wiring, state routing, HITL logic) and the agent layer (actual LLM calls and tool use) are owned by different developers. Stubs — dummy functions with identical signatures to real agents that return valid fake data — let orchestration be fully wired, tested, and production-ready before a single real agent is complete.

Agents are swapped in one at a time, each verified against the live state schema. This means integration bugs surface early and in isolation, not all at once.

</details>

<details>
<summary><b>🔗 Why inject real course URLs before the LLM call?</b></summary>
<br/>

LLMs hallucinate URLs with high confidence. *"Coursera has a great Python course at coursera.org/learn/python-for-data-science"* — plausible, confident, wrong. The actual URL is different. The course may not even exist.

The Roadmap Generator uses the `search_tool` to fetch real, verified course URLs per skill *before* the LLM call, then injects them as context. The LLM selects from real options rather than inventing its own. Hallucination is prevented by removing the opportunity for it, not by adding post-hoc filtering.

</details>

<details>
<summary><b>⚙️ Why Celery for job scraping?</b></summary>
<br/>

Job scraping involves real HTTP requests to search APIs, HTML parsing, and aggregation across 10–20 results. This easily takes 30–60 seconds — far too long to hold an HTTP request open.

Celery decouples the scraping from the request lifecycle entirely. The API returns a `run_id` immediately, scraping happens in the background, and the client polls for completion. A separate weekly Celery cron job also runs market refreshes proactively, so most users hit a warm cache rather than a cold scrape.

</details>

---

## 🚀 Implementation Phases

### Phase 1 — Core Pipeline *(current)*

```
Goal: End-to-end working pipeline from upload to score+roadmap

✅ LangGraph StateGraph with all 6 nodes wired
✅ Stub-first: stubs for all agents, real agents swapped in one at a time
✅ Resume Parser (LlamaParse + LLM chain)
✅ Syllabus Analyzer (hierarchical chunking, coverage depth scoring)
✅ Job Market Scraper (Serper API, market profile aggregation)
✅ Skill Gap Analyzer (two independent comparisons, three-category output)
✅ Scorer (deterministic formula + single LLM call)
✅ Roadmap Generator (real URL injection, structured output)
✅ FastAPI endpoints + LangSmith tracing on every call
✅ Basic HITL role clarification pause/resume
✅ PostgreSQL persistence: analysis_id, roadmap, score, market_profile
```

### Phase 2 — Production Hardening

```
Goal: System ready for real users with reliability, observability, and safety

⬜ Celery + Redis for async job scraping (decoupled from API requests)
⬜ LangGraph PostgresSaver checkpointing (resume failed pipelines)
⬜ NeMo Guardrails wrapping Roadmap Generator
⬜ LLM-Guard on all user-facing endpoints
⬜ LLM scoring component (replace placeholder)
⬜ Selenium fallback for job boards that block Serper
⬜ Full user persistence: login → load history → re-view any past analysis
⬜ Syllabus hash-based cache validation (skip unchanged syllabi)
⬜ Score trend chart in dashboard
⬜ ConversationBufferWindowMemory for quiz sessions (Redis-backed)
```

### Phase 3 — Advanced Features

```
Goal: Differentiated capabilities beyond core job-readiness

⬜ Market Refresh Engine (weekly Celery cron, proactive profile updates)
⬜ Re-analysis Engine (auto-trigger on resume, role, or market change)
⬜ GitHub Profile Skill Analysis Agent (mine repos for demonstrated skills)
⬜ AI-Based Skill Assessment Quiz Agent (multi-turn, adaptive difficulty)
⬜ Peer Comparison Agent (college-wide percentile leaderboard)
⬜ LinkedIn API integration (live job alerts for your target role)
⬜ Mobile push notifications via Kafka
⬜ Employer-side dashboard (companies post target profiles, students match)
```

---

## 👥 Team & Work Split

### Rudransh — Orchestration Lead

Owns the entire pipeline layer:

- LangGraph `StateGraph` design and node wiring
- Conditional routing and HITL pause/resume implementation
- `asyncio.gather()` for parallel ingest and output nodes
- LangGraph `PostgresSaver` checkpointing
- Session management and user persistence hooks
- Celery task dispatch for async scraping
- FastAPI endpoints (`/internal/*`)
- LangSmith tracing setup and instrumentation

### Agent & Data Lead

Owns the domain intelligence layer:

- PostgreSQL schema design and PGVector setup
- All 6 `AgentExecutor` implementations
- All tool implementations (`pdf_tool`, `embed_tool`, `vector_tool`, `search_tool`, `db_tool`)
- Prompt engineering and structured output schemas (Pydantic models)
- NeMo Guardrails config for the Roadmap Generator
- LLM-Guard input sanitization config
- Syllabus hierarchical chunking logic
- Market profile aggregation algorithm

### 🤝 Frozen Contracts — Agreed Before Coding Begins

```
╔══════════════════════════════════════════════════════════════════╗
║  CONTRACT                          TYPE        STATUS            ║
╠══════════════════════════════════════════════════════════════════╣
║  market_profile dict structure     Dict[str]   🔒 FROZEN         ║
║  ReadySetHireState TypedDict        TypedDict   🔒 FROZEN         ║
║  Database schema                   SQL         🔒 FROZEN         ║
║  Embedding model                   str         text-emb-3-small  ║
║  analysis_id format                str         UUID4             ║
╚══════════════════════════════════════════════════════════════════╝
```

Changes to any frozen contract require sign-off from both developers.

---

## 📁 Project Structure

```
readysethire/
│
├── 🔗 orchestration/
│   ├── state.py              # ReadySetHireState TypedDict — the shared contract
│   ├── graph.py              # LangGraph StateGraph — node wiring + conditional edges
│   ├── nodes.py              # Node functions: ingest, market profile, HITL, etc.
│   └── stubs.py              # Agent stubs for parallel development
│
├── 🤖 agents/
│   ├── resume_parser.py      # LlamaParse + LLM extraction chain
│   ├── syllabus_analyzer.py  # Hierarchical chunking + SHA-256 cache + PGVector
│   ├── job_scraper.py        # Serper API + market profile aggregation
│   ├── gap_analyzer.py       # Two-comparison gap classification + urgency ranking
│   ├── roadmap_generator.py  # URL injection + structured LLM call + NeMo Guardrails
│   └── scorer.py             # Deterministic formula + single LLM call
│
├── 🔧 tools/
│   ├── pdf_tool.py           # LlamaParse + UnstructuredPDF wrapper
│   ├── embed_tool.py         # OpenAI text-embedding-3-small wrapper
│   ├── vector_tool.py        # PGVector upsert + cosine similarity query
│   ├── search_tool.py        # Serper API wrapper (job scraping + course URLs)
│   └── db_tool.py            # PostgreSQL CRUD wrappers for all tables
│
├── 🗄️ db/
│   └── schema.sql            # Full PostgreSQL + PGVector schema with indexes
│
├── 📝 prompts/
│   ├── resume_parser.txt     # System prompt for resume extraction
│   ├── syllabus_analyzer.txt # System prompt for syllabus coverage
│   ├── gap_analyzer.txt      # System prompt for gap classification
│   ├── roadmap_generator.txt # System prompt for roadmap generation
│   └── scorer.txt            # System prompt for LLM contextual rating
│
├── 🛡️ guardrails/
│   ├── config.yml            # NeMo Guardrails main config
│   └── roadmap_rails.co      # Colang rules for roadmap output filtering
│
├── ⚙️ workers/
│   └── tasks.py              # Celery tasks: job scraping + weekly market refresh
│
├── ⚡ api/
│   └── main.py               # FastAPI app + all /internal/* endpoints
│
├── tests/
│   ├── test_agents/          # Unit tests per agent (stub → real parity tests)
│   ├── test_graph/           # Integration tests for full pipeline
│   └── fixtures/             # Sample resumes, syllabi, mock market profiles
│
└── .env                      # API keys and connection strings (never commit)
```

---

## 📦 Installation

### Prerequisites

- Python 3.11+
- PostgreSQL 16 with the `pgvector` extension
- Redis 7.x
- Java 17+ (for Spring Boot auth layer)

### Quick Start

```bash
# 1. Clone
git clone https://github.com/your-org/readysethire.git
cd readysethire

# 2. Python environment
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install langchain langchain-openai langchain-postgres langgraph fastapi \
    psycopg2-binary llama-parse unstructured openai pgvector sqlalchemy \
    python-dotenv nemoguardrails llm-guard celery redis uvicorn

# 4. Configure environment
cp .env.example .env
# → Fill in your API keys (see Environment Variables below)

# 5. Database setup
psql -U postgres -c "CREATE DATABASE readysethire;"
psql -U postgres -c "CREATE EXTENSION IF NOT EXISTS vector;" -d readysethire
psql -U postgres -f db/schema.sql -d readysethire

# 6. Start FastAPI (AI layer)
uvicorn api.main:app --reload --port 8001

# 7. Start Celery worker (separate terminal)
celery -A workers.tasks worker --loglevel=info

# 8. Start Spring Boot (auth + public API)
cd spring-api && ./mvnw spring-boot:run
```

### 🔑 Environment Variables

```env
# LLM + Embeddings
OPENAI_API_KEY=sk-...

# PDF Parsing
LLAMA_CLOUD_API_KEY=llx-...

# Job Scraping + Course URLs
SERPER_API_KEY=...

# Database (PostgreSQL with pgvector)
DATABASE_URL=postgresql://user:password@localhost:5432/readysethire

# Async Task Queue
REDIS_URL=redis://localhost:6379/0

# Observability
LANGCHAIN_TRACING_V2=true
LANGCHAIN_API_KEY=ls__...
LANGCHAIN_PROJECT=readysethire-dev

# Spring Boot
JWT_SECRET=...
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/readysethire
```

---

## 🤝 Contributing

This is an active internal project. Before making changes:

1. **Never change frozen contracts** without coordinating with both leads
2. **Always write tests** against the state schema — stubs make this easy
3. **Never commit `.env`** — use `.env.example` with placeholder values
4. **Agents are swapped in one at a time** — don't merge multiple agents in one PR

---

<div align="center">

<br/>

```
  ____                _       ____       _   _   _ _
 |  _ \ ___  __ _  __| |_   _/ ___|  ___| |_| | | (_)_ __ ___
 | |_) / _ \/ _` |/ _` | | | \___ \ / _ \ __| |_| | | '__/ _ \
 |  _ <  __/ (_| | (_| | |_| |___) |  __/ |_|  _  | | | |  __/
 |_| \_\___|\__,_|\__,_|\__, |____/ \___|\__|_| |_|_|_|  \___|
                         |___/
```

**ReadySetHire** · Multi-Agent Career Intelligence Platform · v2.1

*Built with LangGraph · LangChain · GPT-4o · PGVector*

<br/>

</div>
