## **ReadySetHire** 

## Multi-Agent Backend Architecture 

_LangChain · LangGraph · FastAPI · Python · PostgreSQL + PGVector_ Technical Design Document — v2.1 (Expert Review Modifications Applied) 

## **Modification Index** 

_The following modifications from the Final Approved Modifications document have been integrated into this architecture. Red [MOD: N] tags in the body indicate exactly where each change was applied._ 

|**#**|**Modification**|**Sections Affected**|
|---|---|---|
|1|Vector DB Migration|Section 1.2, 2.3, 3, 5.3, 9 — FAISS/Pinecone → PostgreSQL<br>+ PGVector|
|2|Human-in-the-Loop Role<br>Refinement|Section 2.1, 4, 3 — new conditional HITL node in graph|
|3|User Profile vs Market<br>Profile|Section 2.5, 3, 8 — replaces direct Resume vs Job<br>comparison|
|4|Market Profile Enhancement|Section 2.4, 3 — Market Profile now includes hiring freq,<br>demand & salary trends|
|5|Cache Validation Strategy|Section 2.3 — course_code + syllabus_hash replaces<br>semester/year/code|
|6|Hierarchical Chunking<br>Strategy|Section 2.3 — Course→Module→Topic→Subtopic with<br>parent-child metadata|
|7|User Persistence & Auth|Section 6, 3 — session invalidation keeps stored data|
|8|Analysis History|Section 6, 3 — store & retrieve historical analysis runs|
|9|Roadmap History|Section 6, 3 — store & retrieve roadmap versions|
|1<br>0|Score History|Section 6, 3 — store score history for trend visualization|
|1<br>1|Uploaded Document<br>Persistence|Section 6, 3 — document metadata persisted across sessions|
|1<br>2|State Schema Extensions|Section 3 — analysis_id, role_clarification_required,<br>refined_target_role, market_profile,<br>market_profile_last_updated|
|1<br>3|LangGraph Workflow<br>Update|Section 4 — Ingestion → Market Profile → Role Clarification<br>(HITL) → Gap → Roadmap+Score|



|1<br>4|Market Refresh Engine|Section 7, 10 — periodic market refresh workflow (Phase 3)|
|---|---|---|
|1<br>5|Re-analysis Engine|Section 7, 10 — re-analysis trigger on resume/role/market<br>change (Phase 3)|
|1<br>6|Deployment Updates|Section 9 — Pinecone removed, PGVector added|
|1<br>7|Work Split Confirmation|Appendix — confirmed split between Rudransh and friend|
|1<br>8|Independent Embedding<br>Comparisons|Section 2.5 — combined embedding formula removed; Gap<br>Analyzer now performs two independent comparisons:<br>Resume Skills vs Market Skills and Syllabus Topics vs Market<br>Skills, then classifies each skill as Present, Syllabus-Covered,<br>or Absent  [MOD 18]|
|1<br>9|Salary Trends at Role Level|Section 2.4, 3 — salary_trends tracked at role level (not per-<br>skill); market_profile salary_trends schema updated to role-<br>keyed dict: {role: {average, high, trend}}  [MOD 19]|
|2<br>0|Structured LLM Calls for<br>Simple Components|Section 2.6, 2.7 — Roadmap Generator and Scorer may be<br>implemented as structured LLM calls rather than full<br>AgentExecutors; full agent pattern reserved for Market<br>Scraper, Retrieval, and tool-using components  [MOD 20]|
|2<br>1|Schema Freeze<br>Requirement|Priority action before coding: Market Profile Schema,<br>ReadySetHireState Schema, and Database Schema must be<br>finalized as shared contracts; both developers depend on all<br>three  [MOD 21]|
|2<br>2|User Dashboard Section|Section 11 (new) — User Dashboard added clarifying how<br>stored history surfaces to the user: Latest Score, Score Trend,<br>Current Roadmap, Previous Roadmaps, Previous Analyses,<br>Market Updates  [MOD 22]|



## **1. System Overview** 

ReadySetHire is a career intelligence platform that evaluates a student&#x2019;s job readiness by analyzing their resume, academic syllabus, and desired role against live job market data. The backend is a LangChain multi-agent system orchestrated by a LangGraph StateGraph, running on Python FastAPI, with Spring Boot handling authentication and the REST API surface. 

## **1.1 Design Philosophy** 

- Each agent owns exactly one domain of responsibility — no agent does two unrelated things. 

- Agents communicate exclusively through a shared typed state object, never by calling each other directly. 

- I/O-heavy ingestion steps (resume parsing, syllabus analysis, market data collection) run in parallel before analysis begins. 

- Every agent call is traced via LangSmith for full observability, token accounting, and replay on failure. 

- The orchestrator is the only agent that reads the full state and decides routing — sub-agents are stateless workers. 

- **A Human-in-the-Loop step is introduced after ingestion to resolve ambiguous role targets before analysis.** 

- **User data (analyses, roadmaps, scores, documents) persists across sessions — session logout does not delete stored data.** 

## **1.2 High-Level Architecture** 

**MOD 1:** _FAISS and Pinecone replaced with PostgreSQL + PGVector throughout._ **MOD 16:** _Deployment references updated to reflect PGVector._ 

|**Layer**|**Technology**|
|---|---|
|Agent orchestration|LangGraph StateGraph (Python)|
|Agent framework|LangChain AgentExecutor + Tools|
|LLM provider|OpenAI GPT-4o / Google Gemini|
|Vector database|PostgreSQL + PGVector (dev & prod)  [MOD 1]|
|Embeddings|OpenAI text-embedding-3-small|
|PDF parsing|LlamaParse / UnstructuredPDF|
|Web search / scraping|Serper API + Selenium|
|Async tasks|Celery + Redis broker|
|Tracing|LangSmith + Langfuse|
|Guardrails|NeMo Guardrails / LLM-Guard|
|API layer|FastAPI (AI) + Spring Boot (REST/Auth)|
|Persistent store|PostgreSQL + Redis cache|



## **2. Agent Definitions** 

The system is composed of one orchestrator, one HITL clarification node, and six specialized subagents. Each sub-agent is an independent LangChain AgentExecutor with its own tool set and prompt template. 

## **2.1 Orchestrator Agent** 

**MOD 2:** _Orchestrator now includes a conditional edge for HITL role clarification after ingestion._ 

**MOD 13:** _Pipeline flow updated: Ingestion → Market Profile Generation → Role Clarification (conditional) → Gap Analysis → Roadmap + Score._ 

- Implemented as: LangGraph StateGraph with conditional edges 

- Inputs: user_id, target_role, semester, file paths for resume and syllabus PDFs 

- Responsibility: planning, parallel dispatch, HITL routing, error handling, final aggregation 

- Routing logic: 

   - Parallel ingestion (Resume Parser, Syllabus Analyzer, Job Market Scraper) 

   - → Market Profile Generator 

   - → Role Clarification check (conditional — if role is ambiguous, pause for user input) 

   - → Skill Gap Analyzer 

   - → Roadmap Generator + Scorer (parallel) 

## **2.2 Resume Parser Agent** 

- Receives PDF file path from shared state 

- Calls LlamaParse tool to extract raw text with layout awareness 

- Uses LLM chain to normalize extracted text into structured fields: education, tech stack, projects, work experience, certifications 

- Computes embeddings for the extracted skill set 

- Writes resume_skills (list of strings) and resume_embedding to shared state 

- Tools: LlamaParse, OpenAI Embeddings, UnstructuredPDF 

## **2.3 Syllabus Analyzer Agent** 

**MOD 5:** _Cache validation now uses course_code + syllabus_hash. Hash change triggers re-parse and embedding regeneration._ 

**MOD 6:** _Chunking strategy is now hierarchical: Course → Module → Topic → Subtopic, retaining parent-child metadata._ 

- Receives one or more syllabus PDF paths tagged with (semester, year, course_code) 

- Computes a hash of the syllabus file content and checks PGVector for cached embeddings matching course_code + syllabus_hash  [MOD 5] 

- If hash matches cached entry: uses cached embeddings (skip re-parse) 

- If hash differs or no cache: re-parses using hierarchical chunking strategy  [MOD 6]: 

   - Course → Module → Topic → Subtopic 

   - Each chunk retains parent-child metadata for precise retrieval 

- LLM chain extracts a structured coverage map: {topic: coverage_depth} (0.0–1.0 scale) 

- Writes syllabus_coverage dict to shared state 

- Tools: LlamaParse, OpenAI Embeddings, PGVector Tool  [MOD 1] 

## **2.4 Job Market Scraper Agent** 

**MOD 4:** _Job market data now explicitly captures required_skills, hiring_frequency, demand_trends, and salary_trends to form the Market Profile._ 

- Receives target_role (or refined_target_role if HITL was triggered) from shared state 

- Checks PGVector for recent market data (< 7 days) for the role before scraping  [MOD 1] 

- If stale or absent: calls Serper API or Selenium to fetch 10–20 live job postings 

- LLM chain normalizes each posting into structured objects containing:  [MOD 4] 

   - required_skills with urgency tags 

   - hiring_frequency (how often skill appears across postings) 

   - demand_trends (rising / stable / declining) 

   - salary_trends tracked at role level — not per skill (e.g. AI Engineer: {average, high, trend})  [MOD 19] 

- Upserts data to PGVector with role + date metadata  [MOD 1] 

- Writes job_descriptions, required_skills, and market_profile fields to shared state 

- Long-running scrapes are dispatched as Celery background tasks 

- Tools: Serper API, Selenium, OpenAI Embeddings, PGVector Tool  [MOD 1] 

## **2.5 Skill Gap Analyzer Agent** 

**MOD 3:** _Comparison model changed: now compares User Profile (Resume + Syllabus) vs Market Profile (Required Skills + Hiring Frequency + Demand Trends + Salary Trends)._ 

- Reads resume_skills, resume_embedding, syllabus_coverage, and market_profile from shared state  [MOD 3] 

- Constructs a User Profile by combining resume signals and syllabus coverage 

- Performs two independent comparisons against Market Skills  [MOD 18]: (1) Resume Skills vs Market Skills — checks what the candidate already has; (2) Syllabus Topics vs Market Skills — checks what has been taught but may not be practiced 

- Classifies each required skill into: Present, Syllabus-covered (not practiced), Absent 

- Ranks gaps by urgency using hiring_frequency and demand_trends from Market Profile  [MOD 4] 

- LLM chain adds contextual explanation for each gap, including salary impact context  [MOD 4] 

- Writes skill_gaps list to shared state: [{skill, status, urgency, context, demand_trend, salary_impact}] 

- Tools: PGVector Tool, PostgreSQL DB Tool, OpenAI Embeddings  [MOD 1] 

## **2.6 Roadmap Generator Agent** 

**MOD 20:** _This component does not require a full AgentExecutor. Prefer a structured LLM call (ChatOpenAI + with_structured_output) for lower latency, lower cost, and simpler debugging. Use AgentExecutor only if tool-calling (e.g. course URL search) is added._ 

- Reads skill_gaps from shared state 

- Uses a structured prompt template with gap data injected as context 

- Generates a weekly study plan prioritizing high-urgency, high-demand gaps first 

- Optionally calls Serper to fetch current course URLs for each skill 

- Output wrapped through NeMo Guardrails to filter hallucinated course names 

- Writes roadmap (markdown string) to shared state 

- Roadmap version is persisted to PostgreSQL for history tracking  [MOD 9] 

- Tools: GPT-4o LLM Tool, Serper API, NeMo Guardrails 

## **2.7 Scorer Agent** 

**MOD 20:** _This component does not require a full AgentExecutor. The scoring formula runs in Python; only the LLM rating component needs a single structured LLM call. Implementing as a plain function with one ChatOpenAI call is simpler and lower-cost than a full ReAct loop._ 

- Reads skill_gaps, resume_skills, syllabus_coverage, market_profile, and job_descriptions from shared state  [MOD 3] 

- Computes four component scores: skill match %, tools/tech alignment %, resume signal strength, LLM contextual rating 

- Applies weighted formula: 40% skill match + 25% tools alignment + 20% resume signal + 15% LLM rating 

- Persists score to PostgreSQL score history table for trend tracking  [MOD 10] 

- Writes readiness_score (int) and score_breakdown (dict) to shared state 

- Tools: PostgreSQL DB Tool, GPT-4o LLM Tool 

## **3. LangGraph State Schema** 

**MOD 12:** _New fields added: analysis_id, role_clarification_required, refined_target_role, market_profile, market_profile_last_updated._ 

**MOD 7:** _Fields for user persistence and session management added._ 

**MOD 8:** _Analysis history retrievable via analysis_id stored in state._ 

**MOD 9:** _Roadmap history linked through analysis_id._ 

**MOD 10:** _Score history persisted to DB, referenced via user_id._ 

**MOD 11:** _Document metadata (resume_path, syllabus_paths) persisted across sessions._ 

All agents read from and write to a single TypedDict state object. No agent calls another agent directly — the orchestrator manages all transitions. 

```
from typing import TypedDict, List, Optional, Dict
from langgraph.graph import StateGraph, END
class ReadySetHireState(TypedDict):
    # Identity
    user_id:                      str
    analysis_id:                  str          # [MOD 12] Unique run ID for
history lookup
    target_role:                  str
    role_clarification_required:  bool         # [MOD 2, 12] True if role is
ambiguous
    refined_target_role:          Optional[str]# [MOD 2, 12] Set after HITL
clarification
    semester:                     str
    year:                         int
    # File inputs (persisted across sessions)  [MOD 11]
    resume_path:                  str
    syllabus_paths:               List[str]
    # Parsed outputs
    resume_skills:                List[str]
    resume_embedding:             List[float]
    syllabus_coverage:            Dict[str, float]   # {topic: 0.0-1.0}
    # Market data  [MOD 3, 4]
    job_descriptions:             List[Dict]
    required_skills:              List[str]
    market_profile:               Optional[Dict]     # [MOD 12]
    # market_profile structure:
    #   required_skills:    List[str]
    #   hiring_frequency:   Dict[str, float]   # skill → frequency 0.0-1.0
    #   demand_trends:      Dict[str, str]     # skill → rising/stable/declining
    #   salary_trends:      Dict[str, Dict]    # role → {average, high, trend}
[MOD 19]
    market_profile_last_updated:  Optional[str]      # [MOD 12] ISO timestamp
    # Analysis outputs
    skill_gaps:                   List[Dict]
    # skill_gaps item: {skill, status, urgency, context, demand_trend,
salary_impact}
    readiness_score:              Optional[int]
```

```
    score_breakdown:              Optional[Dict]
    roadmap:                      Optional[str]
    # Control
    errors:                       List[str]
    next_agent:                   Optional[str]
```

## **4. LangGraph Wiring** 

**MOD 2:** _HITL role clarification node added as conditional branch after market profile generation._ **MOD 13:** _Updated pipeline flow: Ingestion → Market Profile → Role Clarification (conditional) → Gap Analysis → Roadmap + Score._ 

The graph runs ingestion nodes in parallel using asyncio, then sequences market profile generation, optional HITL role clarification, gap analysis, and parallel output generation. 

## **Pipeline Flow** 

```
[ingest (parallel)] → [build_market_profile] → [role_clarification?] →
[analyze_gaps] → [generate_roadmap + compute_score (parallel)] → END
```

```
import asyncio
```

```
from langgraph.graph import StateGraph, END
from langchain.agents import AgentExecutor, create_openai_tools_agent
```

```
# Each agent is a standalone AgentExecutor (implemented by Agent & Data Lead)
resume_agent         = AgentExecutor(agent=..., tools=[pdf_tool, embed_tool])
syllabus_agent       = AgentExecutor(agent=..., tools=[pdf_tool, embed_tool,
vector_tool])
```

```
scraper_agent        = AgentExecutor(agent=..., tools=[search_tool,
scraper_tool])
```

```
gap_agent            = AgentExecutor(agent=..., tools=[vector_tool, db_tool])
roadmap_agent        = AgentExecutor(agent=..., tools=[llm_tool, search_tool])
scorer_agent         = AgentExecutor(agent=..., tools=[db_tool, llm_tool])
```

```
# Parallel ingestion wrapper
async def run_ingestion(state: ReadySetHireState):
    results = await asyncio.gather(
        resume_agent.ainvoke(state),
        syllabus_agent.ainvoke(state),
        scraper_agent.ainvoke(state),
    )
    return {**results[0], **results[1], **results[2]}
# Market Profile node — builds structured market profile from scraped data [MOD
3, 4]
async def build_market_profile(state: ReadySetHireState):
    # Aggregates required_skills, hiring_frequency, demand_trends, salary_trends
    # from job_descriptions already in state
    # Sets market_profile and market_profile_last_updated in state
    ...
```

```
# HITL: check if role needs clarification [MOD 2]
def check_role_clarification(state: ReadySetHireState) -> str:
    if state.get('role_clarification_required', False):
        return 'await_role_clarification'
    return 'analyze_gaps'
```

```
# HITL node: interrupt graph and wait for user input [MOD 2]
async def await_role_clarification(state: ReadySetHireState):
    # Graph is interrupted here via LangGraph interrupt() mechanism
    # Frontend receives clarification_required: true + specialization options
```

**==> picture [461 x 458] intentionally omitted <==**

**----- Start of picture text -----**<br>
    # User selects specialization → resume() called with refined_target_role<br>    from langgraph.types import interrupt<br>    user_choice = interrupt({'options': ['Backend', 'Frontend', 'AI/ML',<br>'DevOps']})<br>    return {'refined_target_role': user_choice, 'role_clarification_required':<br>False}<br># Parallel output wrapper<br>async def run_outputs(state: ReadySetHireState):<br>    results = await asyncio.gather(<br>        roadmap_agent.ainvoke(state),<br>        scorer_agent.ainvoke(state),<br>    )<br>    return {**results[0], **results[1]}<br># StateGraph construction<br>graph = StateGraph(ReadySetHireState)<br>graph.add_node('ingest',                  run_ingestion)<br>graph.add_node('build_market_profile',    build_market_profile)  # [MOD 3, 13]<br>graph.add_node('await_role_clarification',await_role_clarification)  # [MOD 2]<br>graph.add_node('analyze_gaps',            lambda s: gap_agent.invoke(s))<br>graph.add_node('generate_roadmap',        lambda s: roadmap_agent.invoke(s))<br>graph.add_node('compute_score',           lambda s: scorer_agent.invoke(s))<br>graph.set_entry_point('ingest')<br>graph.add_edge('ingest', 'build_market_profile')<br>graph.add_conditional_edges(                             # [MOD 2, 13]<br>    'build_market_profile',<br>    check_role_clarification,<br>    {'await_role_clarification': 'await_role_clarification', 'analyze_gaps':<br>'analyze_gaps'}<br>)<br>graph.add_edge('await_role_clarification', 'analyze_gaps')  # [MOD 2]<br>graph.add_edge('analyze_gaps', 'generate_roadmap')<br>graph.add_edge('analyze_gaps', 'compute_score')<br>graph.add_edge('generate_roadmap', END)<br>graph.add_edge('compute_score',    END)<br>pipeline = graph.compile(checkpointer=SqliteSaver.from_conn_string(':memory:'))<br>**----- End of picture text -----**<br>


## **5. Tool Definitions** 

Each tool is a @tool-decorated Python function registered to the relevant agent. Tools are the only way agents interact with external services. 

## **5.1 PDF Tool** 

```
from langchain.tools import tool
from llama_parse import LlamaParse
@tool
def pdf_tool(file_path: str) -> str:
    '''Parse a PDF and return raw extracted text with layout awareness.'''
    parser = LlamaParse(result_type='markdown')
    documents = parser.load_data(file_path)
    return '\n\n'.join([d.text for d in documents])
```

## **5.2 Embedding Tool** 

```
from langchain_openai import OpenAIEmbeddings
@tool
def embed_tool(text: str) -> list:
    '''Generate an embedding vector for the given text.'''
    embeddings = OpenAIEmbeddings(model='text-embedding-3-small')
    return embeddings.embed_query(text)
```

## **5.3 Vector Tool (PGVector)** 

**MOD 1:** _Pinecone replaced with PostgreSQL + PGVector. All vector upserts and queries go through PGVector._ 

```
# [MOD 1] — Pinecone replaced with PGVector
from langchain.tools import tool
from langchain_postgres import PGVector
from langchain_openai import OpenAIEmbeddings
import os
def get_vector_store():
    return PGVector(
        connection=os.getenv('DATABASE_URL'),
        collection_name='readysethire',
        embedding_function=OpenAIEmbeddings(model='text-embedding-3-small')
    )
@tool
def vector_upsert_tool(id: str, embedding: list, metadata: dict) -> str:
    '''Upsert an embedding into PGVector with metadata.'''
    store = get_vector_store()
    store.add_embeddings(texts=[''], embeddings=[embedding],
metadatas=[metadata], ids=[id])
```

```
    return 'upserted'
```

```
@tool
```

```
def vector_query_tool(embedding: list, top_k: int = 20, filter: dict = None) ->
list:
```

```
    '''Query PGVector for the most similar embeddings.'''
    store = get_vector_store()
    results = store.similarity_search_by_vector(embedding, k=top_k,
filter=filter)
    return results
```

## **5.4 Search Tool (Serper)** 

```
import requests
```

```
@tool
def search_tool(query: str, num_results: int = 10) -> list:
    '''Search the web for job postings or course resources.'''
    resp = requests.post(
        'https://google.serper.dev/search',
        headers={'X-API-KEY': os.getenv('SERPER_API_KEY')},
        json={'q': query, 'num': num_results}
    )
    return resp.json().get('organic', [])
```

## **6. Memory, Checkpointing & Observability** 

## **6.1 Conversation Memory** 

For multi-turn chat interactions (e.g. the skill assessment quiz or HITL role clarification), use LangChain's ConversationBufferWindowMemory backed by Redis. Each session is keyed by user_id + session_id. 

**==> picture [461 x 128] intentionally omitted <==**

**----- Start of picture text -----**<br>
from langchain.memory import ConversationBufferWindowMemory<br>from langchain_community.chat_message_histories import RedisChatMessageHistory<br>def get_memory(user_id: str, session_id: str):<br>    history = RedisChatMessageHistory(<br>        session_id=f'{user_id}:{session_id}',<br>        url=os.getenv('REDIS_URL'),<br>        ttl=3600  # 1 hour TTL<br>    )<br>    return ConversationBufferWindowMemory(k=10, chat_memory=history)<br>**----- End of picture text -----**<br>


## **6.2 User Persistence & Session Management** 

**MOD 7:** _Session logout invalidates session only — stored analyses, roadmaps, scores, and document metadata are retained in PostgreSQL._ 

**MOD 8:** _Historical analysis runs stored and retrievable by analysis_id._ **MOD 9:** _Roadmap versions stored per analysis_id for comparison and progress tracking._ **MOD 10:** _Score history stored per user_id to enable trend visualization._ **MOD 11:** _Uploaded document metadata (resume_path, syllabus_paths) persisted across sessions._ 

- On login: fetch user profile, previous analysis_ids, latest score, and document references from PostgreSQL 

- On analysis start: create a new analysis_id (UUID), associate with user_id 

- On analysis complete: persist analysis result, roadmap, score, and document metadata linked to analysis_id 

- On logout: invalidate Redis session key only — do not delete PostgreSQL records 

- On return visit: load previous analyses list, allow user to re-view any past roadmap or score 

## **6.3 Pipeline Checkpointing** 

LangGraph's built-in SqliteSaver (dev) or PostgresSaver (prod) checkpoints the state after every node. If a node fails mid-pipeline, the run can be resumed from the last checkpoint without re-running expensive steps. 

```
# Development
from langgraph.checkpoint.sqlite import SqliteSaver
checkpointer = SqliteSaver.from_conn_string('checkpoints.db')
# Production
from langgraph.checkpoint.postgres import PostgresSaver
```

```
checkpointer = PostgresSaver.from_conn_string(os.getenv('DATABASE_URL'))
```

```
pipeline = graph.compile(checkpointer=checkpointer)
```

```
# Resume from checkpoint
config = {'configurable': {'thread_id': run_id}}
result = await pipeline.ainvoke(state, config=config)
```

## **6.4 Tracing with LangSmith** 

```
# .env
LANGCHAIN_TRACING_V2=true
LANGCHAIN_API_KEY=ls__xxxx
LANGCHAIN_PROJECT=readysethire-prod
# No code changes required — tracing is automatic once env vars are set
```

## **6.5 Guardrails** 

NeMo Guardrails is applied to the Roadmap Generator Agent. LLM-Guard is used as a lightweight input sanitizer on user-facing endpoints. 

```
from nemoguardrails import LLMRails, RailsConfig
config = RailsConfig.from_path('./guardrails/roadmap_config')
rails = LLMRails(config)
```

```
async def safe_roadmap_generate(gap_report: str) -> str:
    response = await rails.generate_async(
        messages=[{'role': 'user', 'content': gap_report}]
    )
    return response['content']
```

## **7. Async & Background Processing** 

## **7.1 Celery Task Queue** 

Job scraping is decoupled from the synchronous pipeline via Celery. Results are written to PGVector and PostgreSQL; the frontend polls a /status endpoint. 

```
from celery import Celery
```

```
celery = Celery('readysethire', broker=os.getenv('REDIS_URL'))
```

```
@celery.task(name='refresh_job_market', bind=True, max_retries=3)
def refresh_job_market(self, role: str, user_id: str):
    try:
```

```
        result = scraper_agent.invoke({'target_role': role, 'user_id': user_id})
        return {'status': 'complete', 'count': len(result['job_descriptions'])}
    except Exception as exc:
```

```
        raise self.retry(exc=exc, countdown=60)
```

```
# Weekly cron schedule
@celery.on_after_configure.connect
def setup_periodic_tasks(sender, **kwargs):
    sender.add_periodic_task(
        crontab(day_of_week=0, hour=2),  # every Sunday 02:00
        refresh_all_roles.s(),
    )
```

## **7.2 Market Refresh Engine (Phase 3)** 

**MOD 14:** _Periodic workflow to refresh market profiles at scheduled intervals._ 

- Triggered on a weekly Celery cron schedule (Sunday 02:00) 

- Re-scrapes job postings for all tracked roles 

- Rebuilds market_profile per role and updates PGVector 

- Flags analyses older than the refresh date for potential re-analysis 

## **7.3 Re-analysis Engine (Phase 3)** 

**MOD 15:** _Re-analysis triggered when resume changes, target role changes, or market profile changes._ 

- Resume change: user uploads new resume → analysis_id invalidated → new run triggered 

- Role change: user updates target_role → HITL check re-runs → new gap analysis 

- Market profile change: after Market Refresh, users who opted in receive re-analysis 

## **7.4 FastAPI Endpoint Integration** 

```
from fastapi import FastAPI, BackgroundTasks, UploadFile
from fastapi.responses import JSONResponse
```

**==> picture [461 x 509] intentionally omitted <==**

**----- Start of picture text -----**<br>
app = FastAPI()<br>@app.post('/api/v1/analyze')<br>async def analyze(<br>    resume: UploadFile,<br>    syllabus: UploadFile,<br>    role: str,<br>    semester: str,<br>    background_tasks: BackgroundTasks<br>):<br>    run_id = str(uuid4())<br>    state = ReadySetHireState(<br>        user_id=current_user.id,<br>        analysis_id=run_id,                    # [MOD 12]<br>        target_role=role,<br>        role_clarification_required=is_ambiguous(role),  # [MOD 2]<br>        semester=semester,<br>        resume_path=await save_upload(resume),<br>        syllabus_paths=[await save_upload(syllabus)],<br>        errors=[]<br>    )<br>    background_tasks.add_task(pipeline.ainvoke, state,<br>        {'configurable': {'thread_id': run_id}})<br>    return JSONResponse({'run_id': run_id, 'status': 'processing'})<br>@app.get('/api/v1/analyze/{run_id}')<br>async def get_result(run_id: str):<br>    state = await pipeline.aget_state(<br>        {'configurable': {'thread_id': run_id}})<br>    return state.values<br>@app.post('/api/v1/analyze/{run_id}/clarify')  # [MOD 2] HITL resume endpoint<br>async def clarify_role(run_id: str, refined_role: str):<br>    config = {'configurable': {'thread_id': run_id}}<br>    await pipeline.aupdate_state(config, {'refined_target_role': refined_role})<br>    await pipeline.ainvoke(None, config)  # resume graph<br>    return JSONResponse({'status': 'resumed'})<br>@app.get('/api/v1/history/{user_id}')  # [MOD 8] analysis history<br>async def get_history(user_id: str):<br>    # Returns list of past analysis_ids with timestamps<br>    ...<br>**----- End of picture text -----**<br>


## **8. Scoring Formula** 

The readiness score is a weighted hybrid of four measurable dimensions. The Market Profile comparison (MOD 3) ensures gaps are ranked by actual market demand, not just skill presence. 

|**Component**|**Weight**|**What it measures**|
|---|---|---|
|Skill match %|40%|Cosine similarity between User Profile and Market<br>Profile required skills  [MOD 3]|
|Tools & tech alignment|25%|Direct match of specific tools/frameworks mentioned<br>in Market Profile  [MOD 3]|
|Resume signal strength|20%|Project count, GitHub indicators, internship mentions|
|LLM contextual rating|15%|Holistic GPT-4o evaluation of full User Profile vs<br>Market Profile fit  [MOD 3]|



```
def compute_score(
    skill_match: float,      # 0.0-1.0  (User Profile vs Market Profile
similarity)
    tools_align: float,      # 0.0-1.0
    resume_signal: float,    # 0.0-1.0
    llm_rating: float        # 0.0-1.0
) -> int:
    raw = (
        skill_match   * 0.40 +
        tools_align   * 0.25 +
        resume_signal * 0.20 +
        llm_rating    * 0.15
    )
    return min(100, round(raw * 100))
```

## **9. Deployment & Service Boundaries** 

**MOD 1:** _Pinecone removed from deployment; PostgreSQL + PGVector used for all vector workloads._ **MOD 16:** _Deployment table updated accordingly._ 

The AI/ML layer (Python FastAPI + LangGraph) is deployed independently from the REST/Auth layer (Spring Boot). Spring Boot communicates with FastAPI via an internal HTTP API over private networking. The React frontend communicates only with Spring Boot. 

|**Service**|**Deployment Target**|
|---|---|
|FastAPI + LangGraph agents|AWS ECS (Fargate) or Render|
|Spring Boot REST/Auth|AWS ECS or Render|
|Celery workers|AWS ECS (auto-scaled by queue depth)|
|Redis (broker + session memory)|AWS ElastiCache or Upstash|
|PostgreSQL + PGVector  [MOD 1]|Supabase or AWS RDS (with pgvector<br>extension)|
|LangSmith tracing|LangSmith cloud (SaaS)|



## **10. Implementation Phases** 

## **Phase 1 — Core Pipeline** 

- Set up LangGraph StateGraph with Orchestrator + 6 agent stubs 

- Implement Resume Parser and Syllabus Analyzer with LlamaParse + hierarchical chunking [MOD 6] 

- Implement Job Scraper with Serper API (no Selenium yet) 

- Implement market_profile build step  [MOD 3, 4] 

- Implement Skill Gap Analyzer with PGVector (User Profile vs Market Profile)  [MOD 1, 3] 

- Implement Scorer with rule-based formula (no LLM component yet) 

- Implement Roadmap Generator with GPT-4o + basic prompt template 

- Wire FastAPI endpoints + LangSmith tracing 

- Basic HITL role clarification (interrupt + resume)  [MOD 2] 

- Persist analysis_id, roadmap, score to PostgreSQL  [MOD 8, 9, 10] 

## **Phase 2 — Production Hardening** 

- Add Celery + Redis for async job scraping 

- Add LangGraph checkpointing (PostgresSaver) 

- Add ConversationBufferWindowMemory for quiz sessions 

- Add NeMo Guardrails on Roadmap Generator 

- Add LLM component to Scorer 

- Add Selenium fallback to Job Scraper 

- Full user persistence flow: login → load history → re-view past analyses  [MOD 7, 8, 9, 10, 11] 

- Syllabus hash-based cache validation  [MOD 5] 

## **Phase 3 — Advanced Features** 

- Market Refresh Engine (scheduled Celery cron)  [MOD 14] 

- Re-analysis Engine (on resume/role/market change)  [MOD 15] 

- GitHub Profile Skill Analysis Agent (new sub-agent) 

- AI-Based Skill Assessment Quiz Agent (stateful, multi-turn) 

- Peer Comparison Agent (college-wide leaderboard) 

- LinkedIn API integration for live job alerts 

- Mobile push notifications via event bus (Kafka) 

## **11. User Dashboard** 

**MOD 22:** _Dashboard section added to clarify how persisted history (analysis, roadmap, score, market) is surfaced to the user._ 

The architecture already stores analysis history, roadmap versions, score history, and market profile history. The User Dashboard is the product surface that exposes this data to the user after each pipeline run and on return visits. 

## **11.1 Dashboard Structure** 

- Latest Readiness Score — current score with score_breakdown breakdown (skill match, tools alignment, resume signal, LLM rating)  [MOD 10] 

- Score Trend — historical chart of readiness_score across past analysis runs (from score_history table)  [MOD 10] 

- Current Roadmap — the active week-by-week study plan from the latest analysis run  [MOD 9] 

- Previous Roadmaps — archived roadmap versions linked by analysis_id for comparison over time  [MOD 9] 

- Previous Analyses — list of past analysis runs (analysis_id, target_role, date, score) for reviewing gap reports  [MOD 8] 

- Market Updates — notification when market_profile for the user’s target role has been refreshed, with option to trigger re-analysis  [MOD 14, 15] 

## **Appendix — Work Split** 

**MOD 17:** _Confirmed split from Final Approved Modifications._ 

## **Rudransh — Orchestration Lead** 

|**Responsibility**|**Description**|
|---|---|
|LangGraph StateGraph Design|Design overall workflow graph and node structure|
|Workflow Architecture|Define end-to-end execution flow|
|Graph Wiring & Routing|Connect agents and determine execution order|
|Conditional Flows|Implement dynamic paths: role clarification, cache check,<br>re-analysis triggers|
|Parallel Execution|Run ingestion agents concurrently using asyncio.gather|
|State Schema Design|Define ReadySetHireState TypedDict including all MOD 12<br>fields|
|State Lifecycle Management|Control how state evolves through each node|
|Session Management|Manage user sessions, Redis session keys, logout flow|
|Checkpointing & Recovery|SqliteSaver (dev) / PostgresSaver (prod), resume on failure|
|Retry & Error Handling|Handle failed nodes, retry logic, errors list in state|
|Human-in-the-Loop Workflow|interrupt() node, /clarify endpoint, resume pipeline  [MOD 2]|
|Market Profile Workflow Integration|build_market_profile node and its place in graph  [MOD 3,<br>4, 13]|
|Cache Lifecycle & Invalidation|syllabus_hash comparison logic, cache expiry strategy<br>[MOD 5]|
|User Persistence Flow|Load past analyses on login, link analysis_id to user  [MOD<br>7, 8]|
|Analysis / Roadmap / Score History<br>Flows|Persistence hooks after each pipeline completion  [MOD 8,<br>9, 10]|
|Market Refresh Workflow (Phase 3)|Periodic Celery cron + state update  [MOD 14]|
|Re-analysis Workflow (Phase 3)|Trigger reruns on profile or market change  [MOD 15]|



## **Friend — Agent & Data Lead** 

|**Responsibility**|**Description**|
|---|---|
|Database Design|PostgreSQL schema: users, analyses, roadmaps, scores,<br>documents, market_profiles|
|PGVector Integration|pgvector extension setup, vector column types, similarity<br>queries  [MOD 1]|
|Resume Parser Agent|LlamaParse extraction, LLM normalization, embedding<br>write to state|



|Syllabus Analyzer Agent|Hierarchical chunking, hash generation, coverage map,<br>PGVector upsert  [MOD 5, 6]|
|---|---|
|Job Market Scraper Agent|Serper/Selenium scraping, market_profile fields extraction<br>[MOD 4]|
|Skill Gap Analyzer Agent|User Profile vs Market Profile comparison, gap<br>classification  [MOD 3]|
|Roadmap Generator Agent|Gap-driven weekly plan, course search, guardrails|
|Scorer Agent|Weighted score formula, PostgreSQL history insert  [MOD<br>10]|
|PDF Parsing Tools|LlamaParse + UnstructuredPDF wrappers|
|Embedding Tools|embed_tool, OpenAI embeddings integration|
|Search/Scraping Tools|search_tool (Serper), Selenium scraper|
|Vector Tools (PGVector)|vector_upsert_tool, vector_query_tool via langchain-<br>postgres  [MOD 1]|
|Database Tools|PostgreSQL CRUD tool wrappers for agents|
|Prompt Engineering|All agent system prompts and few-shot examples|
|Structured Outputs|Output schemas for skill_gaps, market_profile,<br>score_breakdown  [MOD 3, 4]|
|Guardrails|NeMo Guardrails config for roadmap, LLM-Guard for input<br>sanitization|



## **Shared Boundaries** 

|**Shared Area**|**Reason**|
|---|---|
|Market Profile Schema|Used by both orchestration (state fields) and agents (output<br>structure)  [MOD 3, 4]|
|Chunking Strategy|Affects both retrieval quality (agents) and cache logic<br>(orchestration)  [MOD 6]|
|Embedding Model|Impacts cost and retrieval accuracy — must be agreed|
|Cache Strategy|Hash logic defined by orchestration, implemented by<br>agents  [MOD 5]|
|Readiness Scoring Methodology|Product-level decision affecting both score agent and state<br>schema|
|Memory Design|Session keys defined by orchestration, memory objects<br>used by agents|
|Future GitHub Analysis Feature|Future ownership and architecture decision|



_ReadySetHire — Multi-Agent Backend Architecture v2.0  |  Internal Technical Document_ 

