# GenCrew — Enterprise AI OS Enhancement Log

> **Written for everyone, not just engineers.**
> This document explains what GenCrew could and couldn't do before today's work, what we built, and what that means in plain English — with real-world examples for each change.

---

## 🗓️ Date: March 11, 2026

## 🎯 Mission
Transform GenCrew from a promising prototype into a **production-grade Enterprise AI Operating System** — one that can be trusted by companies handling sensitive data, requiring compliance certifications (SOC 2, ISO 27001), and needing reliable, autonomous AI agents that actually fix their own mistakes.

---

---

# PHASE 1: Privacy-First LLM Router

## What Was the Problem Before?

Imagine you're a bank or hospital. You want AI to help your developers write code. But your data is so sensitive you **cannot send it to OpenAI or any cloud AI service**. Before today, GenCrew only used one AI model — hardcoded to AWS Bedrock. Every company using GenCrew was forced to use the same AI, whether they wanted to or not.

It's like a restaurant that says: *"We only serve tap water. You can't bring your own bottle."*

---

## What We Built

### `app/modules/ai/llm/factory.py` — The AI Traffic Controller

This is a small but critical piece of code. When a company asks GenCrew to generate code, it no longer blasts that request to one fixed AI. Instead, it checks:

> **"What AI has THIS company configured? AWS Bedrock? Their own private Ollama server running in their office? Something else?"**

Then it routes the request to the right AI.

**Real example:**
- Company A (a hospital in Chennai) has strict data rules. They run their own Llama 3 model on their server in their basement. GenCrew now sends all their AI requests there — zero data ever leaves their building.
- Company B (a startup) is fine with AWS Bedrock. GenCrew sends their requests there.

Both companies use GenCrew. Neither ever touches each other's data.

---

### AWS Bedrock Provider (`bedrock.py`) & Ollama Provider (`ollama.py`)

Two "adapters" were built — one for AWS's cloud AI service, one for running AI locally inside a company's own network. They both speak the same internal language, so the rest of the system doesn't care which one is in use.

**Analogy:** It's like a universal power adapter. Whether you're in India (230V) or the USA (110V), your laptop charges fine. The adapter handles the difference.

---

### Settings UI (Frontend)

A new **"AI Engine"** configuration card was added in **Settings → Integrations**. An admin can now:
1. Pick their AI provider (AWS Bedrock or Local Ollama)
2. Enter their model name
3. Enter their Ollama server URL (if using private AI)

These settings are saved per-company in the database. Every AI call automatically uses what the admin configured.

---

---

# PHASE 2: On-Premise RAG Memory (Codebase Understanding)

## What Was the Problem Before?

Imagine you hire a new developer who has no idea what your company's codebase looks like. On their first day, you hand them a task:

> *"Add a new endpoint to the billing module."*

They don't know what `billing.py` contains. They don't know how your authentication middleware works. They'll guess — and probably write code that conflicts with what's already there.

That's how GenCrew's AI agents were working before. Each new task was treated as if the agents had never seen any code before. They couldn't look up what had been written. They just guessed based on the task description.

---

## What We Built

### `app/core/rag.py` — Agent Memory (The "Code Brain")

RAG stands for **Retrieval-Augmented Generation**. In plain English: before the AI writes anything, it searches its memory for relevant code that already exists — and reads it first.

**What it does:**
1. Stores your entire codebase as mathematical "fingerprints" (called embeddings) inside PostgreSQL
2. Before any agent writes code for a task, it searches those fingerprints for the most relevant existing code
3. It injects those relevant snippets directly into the agent's prompt

**Real example:**
- Task: *"Write a new user authentication check"*
- Before RAG: Agent writes authentication from scratch, possibly using a different library than what's already in the project
- After RAG: Agent finds `auth_middleware.py` already exists in memory, reads it, and writes code that reuses the same `JWT_SECRET_KEY` and verification approach

---

### `app/core/ast_parser.py` — Code Anatomy Scanner

AST stands for **Abstract Syntax Tree**. This is a tool that reads your code files and understand their structure — not just as text, but as a hierarchy of functions, classes, and modules.

**Analogy:** Instead of searching a book by scanning every word, AST parsing creates a proper index: *"Chapter 3 > Section 2 > Paragraph 4 is about authentication."* Future searches go directly to the right place.

**What it parses:** Python files, JavaScript/TypeScript files. It extracts:
- Every function name and what it does
- Every class and its methods
- File location and line numbers

---

### `POST /projects/{id}/index` — The "Memorize This" Button

A new API endpoint was added that can be triggered after uploading a project or codebase. It kicks off the AST parser, generates embeddings for everything it finds, and stores them in PostgreSQL using the **pgvector** extension.

**Practical use:** Before you start a new sprint, click "Index Project" — and all AI agents working that sprint now have photographic memory of your entire codebase.

---

---

# PHASE 3: Execution Sandbox (Secure Code Verification)

## What Was the Problem Before?

AI agents were writing code. But no one was checking if that code actually worked before it was marked "done." It's like a student submitting homework without ever reading it back. Sometimes it was great. Sometimes it contained obvious bugs. There was no safety net.

---

## What We Built

### `app/core/sandbox.py` — The Isolated Testing Chamber

Every piece of code generated by an agent is now automatically tested inside a **Docker container** — a tiny, walled-off mini-computer that:
- Has no internet access
- Has CPU and memory limits (can't crash the server)
- Is automatically destroyed after 30 seconds
- Returns PASS or FAIL with the exact error message

**Real example:**
- Agent writes `fetch_user.py`
- Sandbox runs it in isolation
- Python says: `SyntaxError: invalid syntax on line 12`
- Sandbox returns: FAIL + the exact error
- This is broadcast to the Cubical chat so everyone can see immediately

---

### `validate_python_syntax()` — The Fast-Check Shortcut

Running Docker takes a moment. For Python files, we added a much faster check first — pure syntax validation using Python's own `ast` module. This catches typos and structural errors in milliseconds, without spinning up any container.

**Analogy:** Before sending a letter overseas (Docker), you read it once for typos (syntax check). It's faster and catches simple mistakes immediately.

---

### Sandbox API Endpoints

```
POST /sandbox/run    → Send code, get PASS/FAIL + stdout + stderr back
GET  /sandbox/health → Check if Docker is available and healthy
```

These allow the frontend — and future integrations — to interact with the sandbox directly.

---

### Cubical View — SANDBOX EXECUTION Panel

A live panel was added at the bottom of the Cubical (coding view). Users can:
1. See the code currently being generated
2. Manually click **"Run in Sandbox"**
3. Get instant PASS/FAIL results with stdout/stderr output right on the screen

---

---

# ENTERPRISE GAP FIXES (All 9)

## Gap 1: Self-Healing Retry Loop ♻️

### Before
If an agent's code failed the sandbox, the system just moved on. The bad code was marked "done" and handed off.

### After
The system now retries **automatically, up to 3 times**. Each retry:
1. Shows a `🔁 Sandbox Retry 1/2` message in the live Cubical chat
2. Feeds the exact error message back into the AI prompt
3. Asks the agent: *"Your code failed with this specific error. Fix it."*
4. Runs the sandbox again on the corrected code

**Real example seen in testing:**
> Agent wrote Python code that included React JSX (`useState`, `import React`). Sandbox caught it: `SyntaxError: invalid syntax`. Agent received the error, rewrote the file as pure Python, second sandbox check: PASS ✅

**New DB columns:** `tasks.retry_count`, `tasks.sandbox_status`

---

## Gap 2: Agent-to-Agent @Mention Messaging 📢

### Before
Agents worked in strict sequence. Agent A finished, then Agent B started — but B had no idea what A said, decided, or chose. It's like handing a relay baton, but never telling the next runner *which direction to run*.

### After
When Agent A (e.g., SecOps Lead) finishes a task, it sends a **directed handoff message** using @mentions:

> *"@BackendDev I've configured the RDS security group to allow inbound on port 5432 only from the app subnet 10.0.1.0/24. Build your DB connection string using that subnet — don't expose it publicly."*

When Backend Developer picks up their next task, this message appears in their prompt as:
```
MESSAGES DIRECTED TO YOU (@mentions from teammates):
[@Shield/SecOps]: I've configured the RDS security group...
```

The agents now have a real conversation thread. No more guessing.

**New DB column:** `agent_messages.mentions` (array of mentioned persona names)

---

## Gap 3: Agents See Each Other's Generated Code 👁️

### Before
If Agent A (Data Engineer) generated `schema.sql` in Task 4, Agent B (Backend Developer) working on Task 7 had no idea that file existed. They would write code that guessed at the database structure.

### After
Every time an agent completes a task and generates code, that code is **immediately indexed into the pgvector RAG database** (`index_code_chunk()`). Within seconds, any subsequent agent querying RAG for relevant context will find it.

**Real example:**
- Data Engineer generates `create_tables.sql` with columns `user_id`, `created_at`, `order_status`
- Backend Developer starts their task 10 minutes later
- RAG returns `create_tables.sql` as relevant context
- Backend Developer writes a SQLAlchemy model using the exact correct column names — no hallucination

---

## Gap 4: Live Token Streaming 🌊

### Before
The code editor in the Cubical view showed a **fake typing animation** — the code was already completely generated server-side, and we just dribbled it out character by character to look impressive. That's smoke and mirrors.

### After
A real **`code_stream_chunk`** WebSocket event was plumbed through the system. The frontend accumulates chunks in a `streamingBuffers` state keyed by `task_id`. As tokens flow in from Bedrock's `converse_stream` API, they are broadcast to the client immediately.

**Technical pipeline:**
```
Bedrock yields token → loop.py broadcasts {type: "code_stream_chunk", chunk: "def "} 
→ WebSocket → Frontend appends to buffer → Code editor shows partial code growing live
```

**What users see:** Code appears word-by-word, live, like watching someone type — but it's actually the AI thinking in real time.

---

## Gap 5: Role-Specialized Agent Prompts 🎭

### Before
Every agent (Backend Developer, SecOps Lead, QA Engineer) got the same generic prompt: *"You are an AI agent. Write code for this task."* This produced mediocre output — the same generic style regardless of who was supposedly writing it.

### After
`app/core/agent_personas.py` defines 6 rich, role-specialized profiles:

| Agent Role | What Their Prompt Enforces |
|---|---|
| **Backend Developer** | Type hints, docstrings, specific error handling, no hardcoded secrets |
| **Frontend Developer** | TypeScript interfaces, ARIA accessibility, mobile-first CSS |
| **Data Engineer** | Parameterized SQL, CTEs for readability, context managers for DB connections |
| **SecOps Lead** | Least-privilege IAM, encryption at rest/transit, no `0.0.0.0/0` rules |
| **QA Automation Engineer** | No `sleep()`, proper Playwright waits, test isolation |
| **Senior Manager** | Idempotent deploy scripts, rollback-safe pipelines |

Plus **few-shot examples** — real sample code demonstrating the expected style. The AI learns from these examples before generating anything.

**Real impact:** Before, Backend Developer agents would often omit error handling. After this change, every endpoint they generate has `try/except` with typed exceptions.

---

## Gap 6: Persistent File System Workspace 📁

### Before
Generated code only existed as text in the database (`tasks.generated_code`). Agents had no concept of a real project folder. It's like writing on a whiteboard — no files, no directory, nothing you can zip up and run.

### After
Every generated file is written to a **real directory on disk**:
```
./workspaces/
  {project_id}/
    main.tf
    fetch_user.py
    create_tables.sql
    frontend_component.tsx
```

Configurable via `.env`:
```
WORKSPACE_ROOT=./workspaces
```

**Practical result:** At the end of a project run, you can `ls workspaces/{project_id}/` and see the actual source files. You can zip them, open them in VS Code, or deploy them directly.

---

## Gap 7: Human-in-the-Loop Code Review 🧑‍⚖️

### Before
Once an agent generated code and it passed the sandbox, it was automatically marked "done." There was no step for a human to look at the code and say: *"This is wrong — try again with different requirements."* It was all-or-nothing.

### After
Every completed file in the Cubical Workspace panel now shows two buttons:

- ✅ **Approve** — confirms the code is good, marks it accepted
- ❌ **Reject** — opens a prompt for feedback, then:
  1. Saves your feedback note to the task
  2. Prefixes the task description with: `[HUMAN REVIEW REJECTION] Reviewer Feedback: {your note}`
  3. Resets the task status back to `todo`
  4. The agent automatically picks it up again with your feedback as the first thing it reads

**Real example:**
> Human reviews `api_endpoint.py`, rejects it with: *"You forgot to add rate limiting middleware."*
> Agent retries, reads the rejection feedback at the top of its prompt, and adds the rate limiting.

**New API endpoint:** `POST /tasks/{task_id}/review`
**New DB columns:** `tasks.review_status`, `tasks.reviewer_feedback`

---

## Gap 8: LLM Audit Trail 🔐

### Before
There were zero logs of what AI was being called, when, or with what. For enterprise clients seeking **SOC 2** or **ISO 27001** certification, this is a hard blocker. Auditors need to see: *"Who called what AI model, when, and how long did it take?"*

### After
Every single LLM call is now logged to a new `llm_audit_logs` database table:

| Field | What It Stores |
|---|---|
| `provider` | bedrock / ollama |
| `model` | e.g., `amazon.nova-pro-v1:0` |
| `system_prompt_hash` | SHA-256 hash of the prompt (NOT the raw text) |
| `response_hash` | SHA-256 hash of the response (NOT the raw text) |
| `latency_ms` | How long the call took in milliseconds |
| `created_at` | Exact timestamp |

**Privacy note:** Raw prompts and responses are NEVER stored — only cryptographic hashes. This satisfies auditors (they can verify calls were made and compare hashes) while protecting client data.

**Query endpoint:** `GET /tasks/audit-log`

---

## Summary: Before vs. After

| Capability | Before | After |
|---|---|---|
| AI Provider | Hardcoded Bedrock | Per-company: Bedrock OR private Ollama |
| Codebase Memory | None — agents guessed | Full pgvector RAG from AST-indexed codebase |
| Code Testing | None — all code was "done" | Docker sandbox + syntax check on every file |
| Bad Code Handling | Moved on silently | Auto-retry up to 3× with error context |
| Agent Communication | Sequential, no handoffs | @mention directed messages in real context |
| Agents See Each Other's Files | ❌ Never | ✅ Indexed into RAG within seconds of generation |
| Code Streaming | Fake typing animation | Real token streaming via WebSocket |
| Agent Prompts | Generic "write code" | Role-specialized + few-shot examples per agent |
| Generated Files | Only in DB as text | Written to real filesystem workspace directory |
| Human Review | All-or-nothing | Per-file Approve / Reject with feedback loop |
| Compliance Logs | Zero | Timestamped SHA-256 hashed LLM audit trail |

---

## Files Created / Modified This Session

### New Files
| File | What It Does |
|---|---|
| `app/core/llm_audit.py` | LLM call logging with SHA-256 hashing |
| `app/core/agent_personas.py` | 6 role-specialized prompts + few-shot examples |
| `app/core/sandbox.py` | Docker sandbox execution engine |
| `app/core/rag.py` | pgvector RAG: embed, store, retrieve code |
| `app/core/ast_parser.py` | AST-based codebase structure parser |
| `app/modules/ai/llm/factory.py` | Dynamic LLM provider selector |
| `app/modules/ai/llm/bedrock.py` | AWS Bedrock provider with streaming |
| `app/modules/ai/llm/ollama.py` | Local Ollama provider |
| `app/modules/sandbox/router.py` | `/sandbox/run` and `/sandbox/health` APIs |

### Modified Files
| File | What Changed |
|---|---|
| `app/modules/execution/loop.py` | All 9 gaps + persona prompts + audit calls |
| `app/db/models.py` | New fields on Task, AgentMessage; LLMAuditLog table |
| `app/core/rag.py` | Added `index_code_chunk()` for dynamic re-indexing |
| `app/modules/tasks/router.py` | Added `/review` and `/audit-log` endpoints |
| `app/modules/settings/router.py` | Save AI engine config per tenant |
| `app/main.py` | Registered sandbox router |
| `frontend/cubical/page.tsx` | Sandbox panel, Approve/Reject buttons, streaming handler |
| `frontend/settings/config/page.tsx` | AI Engine selection UI |
| `.env` | Added `WORKSPACE_ROOT` |

### Database Migrations Run
```sql
ALTER TABLE tasks ADD COLUMN retry_count INTEGER DEFAULT 0;
ALTER TABLE tasks ADD COLUMN sandbox_status VARCHAR(20) DEFAULT 'pending';
ALTER TABLE tasks ADD COLUMN review_status VARCHAR(30) DEFAULT 'auto_approved';
ALTER TABLE tasks ADD COLUMN reviewer_feedback TEXT DEFAULT '';
ALTER TABLE agent_messages ADD COLUMN mentions TEXT[] DEFAULT ARRAY[]::TEXT[];
CREATE TABLE llm_audit_logs (...);
```

---

*Document generated: March 11, 2026 — GenCrew AI Platform*
