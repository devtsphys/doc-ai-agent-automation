# AI Agent Automation – Reference Card & Cheat Sheet

> Scope: concepts, structures, commands, processes, functions, sample code, best practices, use cases, and a comparison of Make, n8n, Zapier, Temporal and Prefect.
> Note: tool features and pricing change often. Verify details in the official docs before committing to an architecture.

---

## Table of Contents

1. [Core Concepts](#1-core-concepts)
2. [Anatomy of an Agent](#2-anatomy-of-an-agent)
3. [The Agent Loop (Process)](#3-the-agent-loop-process)
4. [Agent Patterns & Architectures](#4-agent-patterns--architectures)
5. [Tool / Function Calling](#5-tool--function-calling)
6. [Prompting for Agents](#6-prompting-for-agents)
7. [Memory & Context Management](#7-memory--context-management)
8. [RAG & Data Handling](#8-rag--data-handling)
9. [Structured Output & Validation](#9-structured-output--validation)
10. [Multi-Agent Systems](#10-multi-agent-systems)
11. [MCP & Protocols](#11-mcp--protocols)
12. [Workflow Automation vs. Agents](#12-workflow-automation-vs-agents)
13. [Tool Deep Dives: Make, n8n, Zapier, Temporal, Prefect](#13-tool-deep-dives)
14. [Comparison Matrix & Decision Guide](#14-comparison-matrix--decision-guide)
15. [Sample Project Code](#15-sample-project-code)
16. [Reliability, Security & Guardrails](#16-reliability-security--guardrails)
17. [Evaluation & Observability](#17-evaluation--observability)
18. [Cost & Latency Optimization](#18-cost--latency-optimization)
19. [Best Practices Checklist](#19-best-practices-checklist)
20. [Use Cases](#20-use-cases)
21. [Common Failure Modes & Fixes](#21-common-failure-modes--fixes)
22. [Glossary & Quick Commands](#22-glossary--quick-commands)

---

## 1. Core Concepts

| Term | Definition |
|---|---|
| **LLM** | Language model that predicts tokens; the "reasoning engine". |
| **Agent** | System where an LLM decides dynamically which actions (tools) to take to reach a goal, looping until done. |
| **Workflow** | Predefined path of steps; LLM calls may be inside, but control flow is fixed by code/graph. |
| **Tool** | A function the model may request to call (API, DB query, code execution, search). |
| **Action / Observation** | The tool call and its result fed back to the model. |
| **Context window** | Max tokens the model can see at once (system prompt + history + tool results). |
| **Orchestrator** | Code/runtime that runs the loop, executes tools, and manages state. |
| **Autonomy** | Degree to which the system decides its own steps (low = workflow, high = agent). |
| **Human-in-the-loop (HITL)** | Approval or input checkpoint before risky actions. |
| **Idempotency** | Re-running an operation gives the same effect as running once. Critical for retries. |

**Rule of thumb:** use the *least* autonomy that solves the problem. Workflow first, agent only where branching is unpredictable.

**Spectrum of autonomy**

```
Single LLM call → Prompt chain → Routing → Parallel/Orchestrator-workers → Autonomous agent
 (deterministic, cheap, testable)  ───────────────►  (flexible, costly, harder to test)
```

---

## 2. Anatomy of an Agent

```
┌─────────────────────────────────────────────┐
│                  AGENT                      │
│  ┌──────────┐  ┌───────────┐  ┌──────────┐  │
│  │  Model   │  │ Instruct. │  │  Tools   │  │
│  │ (LLM)    │  │ (system)  │  │(functions)│ │
│  └──────────┘  └───────────┘  └──────────┘  │
│  ┌──────────┐  ┌───────────┐  ┌──────────┐  │
│  │ Memory   │  │ Planner   │  │Guardrails│  │
│  │(short/   │  │(optional) │  │(in/out)  │  │
│  │ long)    │  │           │  │          │  │
│  └──────────┘  └───────────┘  └──────────┘  │
└──────────────────────┬──────────────────────┘
                       │
   Orchestrator: loop · state · retries · tracing · budgets
```

### Elements

1. **Model** – pick by task: small/fast for routing & extraction, large for planning & hard reasoning.
2. **Instructions (system prompt)** – role, goals, constraints, tool-use policy, output format, stop conditions.
3. **Tools** – name, description, JSON-schema parameters, implementation, error contract.
4. **Memory** – short-term (conversation/scratchpad), long-term (vector store, DB, files).
5. **Planner** – explicit plan step (plan-and-execute) or implicit (ReAct).
6. **State** – typed object persisted between steps (messages, plan, artifacts, counters).
7. **Guardrails** – input validation, output checks, permission scopes, budget limits.
8. **Observability** – traces, logs, metrics, evaluations.

---

## 3. The Agent Loop (Process)

```text
1. Receive goal / event (user message, webhook, schedule)
2. Build context: system prompt + state + memory + tool definitions
3. Call model
4. If model returns tool call(s):
      a. Validate arguments (schema, permissions)
      b. Execute tool (timeout, retry, sandbox)
      c. Append result (or error) as observation
      d. Go to 3
5. If model returns final answer:
      a. Validate output (schema, policy)
      b. Persist state / log / notify
      c. Return
6. Stop conditions: max steps, max tokens/cost, timeout, repeated-action detection, HITL stop
```

### Pseudocode

```python
def run_agent(goal, tools, max_steps=10):
    messages = [system_prompt, user(goal)]
    for step in range(max_steps):
        response = llm(messages, tools=tools)
        messages.append(response)
        if not response.tool_calls:
            return response.text                      # final answer
        for call in response.tool_calls:
            result = safe_execute(call)               # validate, timeout, catch errors
            messages.append(tool_result(call.id, result))
    return "Stopped: step limit reached"
```

---

## 4. Agent Patterns & Architectures

| Pattern | How it works | Use when | Watch out |
|---|---|---|---|
| **Prompt chaining** | Output of step N → input of step N+1, with checks between | Task decomposes cleanly (draft → critique → rewrite) | Error propagation; add gates |
| **Routing** | Classifier picks the specialized path/prompt/model | Distinct input categories (support: billing/tech/sales) | Misrouting; add fallback |
| **Parallelization** | Run sub-tasks concurrently (sectioning) or run same task multiple times (voting) | Independent subtasks, need confidence | Cost multiplies |
| **Orchestrator-workers** | Lead LLM dynamically splits tasks, delegates to workers, merges | Unknown number/type of subtasks (code across files) | Orchestrator bottleneck |
| **Evaluator-optimizer** | Generator + critic loop until criteria met | Clear quality criteria (translation, code tests) | Infinite loops; cap iterations |
| **ReAct** | Reason → Act → Observe, repeated | General tool-using agent | Verbose; can wander |
| **Plan-and-Execute** | Plan first, execute steps, re-plan on failure | Long tasks with stable structure | Stale plans; allow replanning |
| **Reflection / Self-critique** | Model reviews own output | Quality-sensitive generation | Limited gains without external feedback (tests, tools) |
| **Tree/graph search** | Explore multiple branches, score, prune | Hard reasoning, planning | Expensive |
| **Human-in-the-loop** | Pause for approval on risky actions | Payments, deletions, external comms | Latency; design durable waiting |

### Graph/State-machine view (LangGraph style)

```
 START → [classify] ─┬─► [research] ─► [draft] ─► [review] ─┬─► END
                     │                                       │ (fail)
                     └─► [clarify] ◄────────────────────────┘
```

Nodes = functions; edges = transitions (static or conditional); state = shared typed dict; checkpointer = persistence for resume/HITL.

---

## 5. Tool / Function Calling

### Tool definition anatomy (JSON Schema)

```json
{
  "name": "get_order_status",
  "description": "Look up the status of a customer order by its ID. Use when the user asks where their order is. Returns status, carrier and ETA. Does not modify the order.",
  "input_schema": {
    "type": "object",
    "properties": {
      "order_id": { "type": "string", "description": "Order ID, format ORD-12345" }
    },
    "required": ["order_id"]
  }
}
```

(OpenAI-style uses `parameters` under a `function` object; Anthropic uses `input_schema`. Concept is identical.)

### Request / response cycle

```
Client → model: messages + tools
Model → client: assistant message containing tool_use {id, name, input}
Client: executes function
Client → model: tool_result {tool_use_id, content, is_error?}
Model → client: final text (or more tool calls)
```

### Tool design rules

- **Name & describe for the model**, not the human: when to use, when not to, units, formats, examples.
- **Few, focused tools** beat many overlapping ones. Merge near-duplicates.
- **Return concise, relevant data** (IDs, names, key fields), not raw 10k-line payloads. Paginate/truncate with hints.
- **Errors must be actionable**: `"Invalid date. Expected YYYY-MM-DD, got 'tomorrow'."`
- **Make destructive tools explicit** (`delete_*`) and gate with approval.
- **Idempotency keys** for writes.
- **Least privilege**: scoped credentials per tool.
- **Strict schemas**: enums, required fields, min/max, patterns.
- **Namespacing**: `crm_search_contact`, `crm_update_contact`.

### Tool choice controls (API level)

| Setting | Effect |
|---|---|
| `auto` | Model decides whether to call a tool |
| `any` / `required` | Must call some tool |
| `tool: {name}` / specific function | Force a specific tool |
| `none` | Disable tools |
| Parallel tool calls | Model may emit multiple calls in one turn; execute concurrently |

### Common tool categories

- **Retrieval**: web search, vector search, SQL, file read
- **Action**: email, calendar, tickets, CRM, payments, deploy
- **Compute**: code interpreter / sandbox, calculators
- **Agentic**: sub-agent invocation, handoff
- **Meta**: ask_user, plan_update, memory_write

---

## 6. Prompting for Agents

### System prompt template

```text
# Role
You are <role> for <org/product>.

# Goal
<primary objective and success criteria>

# Tools
- Use `search_kb` for product questions BEFORE answering.
- Use `create_ticket` only if the issue cannot be resolved in chat.
- Never call `refund` without explicit user confirmation.

# Process
1. Clarify ambiguity (max 1 question).
2. Gather facts with tools.
3. Act or answer.
4. Verify result.

# Constraints
- Do not invent data; say "I don't know" if tools return nothing.
- Cite source IDs.
- Stop after 8 tool calls and summarize progress.

# Output format
<JSON schema / template>
```

### Tips

- State **when to stop**; state **what to do when stuck**.
- Provide 1–3 **few-shot examples** of tool usage for tricky cases.
- Use delimiters/XML tags for sections (`<context>`, `<rules>`).
- Put stable content first (enables **prompt caching**), variable content last.
- Prefer **positive instructions** with reasons over long lists of "don'ts".
- Encourage **brief reasoning before action** (extended/visible thinking where available).
- Keep prompts versioned and tested like code.

---

## 7. Memory & Context Management

| Type | Storage | Typical content | Pattern |
|---|---|---|---|
| **Working / short-term** | Message list, state object | Current conversation, tool results, plan | Trim, summarize, compact |
| **Episodic** | DB / vector store | Past interactions, outcomes | Retrieve by similarity/recency |
| **Semantic** | Vector DB / KB / graph | Facts, docs, user profile | RAG |
| **Procedural** | Prompts / skills / playbooks | How to perform tasks | Load on demand |
| **Scratchpad / files** | File system, notes | Intermediate artifacts, TODOs | Agent writes & rereads |

### Context engineering techniques

- **Compaction**: summarize old turns when nearing the limit; keep decisions, IDs, open TODOs.
- **Tool-result clearing**: drop stale raw outputs after they are used.
- **Just-in-time retrieval**: keep references (paths, IDs, URLs) and load details only when needed.
- **Sub-agents with clean contexts**: delegate a deep dive; receive only a condensed result.
- **Structured notes**: persist progress file (`progress.md`) for long-running tasks.
- **Prompt caching**: reuse static prefixes to cut cost and latency.
- **Sliding window + pinned facts**: keep system prompt and key facts always.

---

## 8. RAG & Data Handling

### Pipeline

```
Ingest → Clean → Chunk → Embed → Index → (Query) → Retrieve → Rerank → Augment prompt → Generate → Cite
```

| Stage | Options / Tips |
|---|---|
| **Chunking** | 200–1000 tokens, 10–20% overlap; respect headings/semantic boundaries; add contextual headers |
| **Embedding** | Choose domain-appropriate model; keep same model for index & query |
| **Index** | pgvector, Qdrant, Weaviate, Pinecone, Milvus, Elasticsearch/OpenSearch, Chroma, FAISS |
| **Retrieval** | Dense + BM25 (hybrid), metadata filters, top-k 5–20 |
| **Rerank** | Cross-encoder/reranker model to pick top 3–8 |
| **Query transform** | Rewrite, decompose, HyDE, multi-query |
| **Agentic RAG** | Agent decides when/what to search, iterates, uses multiple sources |
| **Evaluation** | Recall@k, MRR, faithfulness, answer relevance, groundedness |

### Data hygiene for agents

- Deduplicate, normalize dates/units/IDs.
- Keep **metadata** (source, timestamp, permissions); enforce **row/document-level access control** at retrieval time.
- Treat retrieved text as **untrusted** (prompt-injection risk).
- Prefer **SQL/structured tools** for exact numeric questions rather than embeddings.
- Text-to-SQL: provide schema + sample rows, read-only DB role, query timeout, row limits.

---

## 9. Structured Output & Validation

| Method | Notes |
|---|---|
| **Native structured outputs / JSON schema mode** | Strongest guarantee where available |
| **Tool-call as output** | Define a "submit_result" tool with the schema |
| **Prompted JSON + parser** | Add repair/retry loop |
| **Pydantic / Zod** | Validate, coerce, produce helpful error for retry |

```python
from pydantic import BaseModel, Field, ValidationError
from typing import Literal

class Ticket(BaseModel):
    category: Literal["billing", "technical", "sales", "other"]
    priority: int = Field(ge=1, le=4)
    summary: str = Field(max_length=200)

def parse_with_retry(raw: str, retries=2):
    for _ in range(retries + 1):
        try:
            return Ticket.model_validate_json(raw)
        except ValidationError as e:
            raw = llm(f"Fix this JSON to match the schema. Errors: {e}\n{raw}")
    raise ValueError("Could not obtain valid output")
```

---

## 10. Multi-Agent Systems

| Topology | Description | Pros | Cons |
|---|---|---|---|
| **Supervisor / manager** | Central agent delegates to specialists | Clear control | Single point of failure |
| **Hierarchical** | Managers of managers | Scales to large tasks | Overhead |
| **Handoff / swarm** | Agents transfer control to each other | Natural for support flows | Harder to trace |
| **Peer / debate** | Agents critique each other | Better answers on ambiguous tasks | Cost |
| **Pipeline** | Fixed sequence of specialists | Predictable | Rigid |

**When multi-agent helps:** parallelizable research, separation of tool sets/permissions, context isolation, distinct expertise.
**When it hurts:** tightly coupled tasks (e.g. many coding edits depending on each other), shared state conflicts, cost sensitivity. Start with a single agent + good tools.

**Communication contract:** each sub-agent gets a clear objective, output format, tool limits, and a boundary; returns a concise structured result (not full transcripts).

---

## 11. MCP & Protocols

- **MCP (Model Context Protocol)**: open standard for connecting AI apps to tools, data and prompts via servers. Core primitives: **Tools** (actions), **Resources** (readable data), **Prompts** (templates). Transports: stdio (local), streamable HTTP (remote). Many automation platforms (n8n, Zapier and others) can expose or consume MCP servers.
- **A2A (Agent2Agent)**: protocol for agent-to-agent interoperability (agent cards, tasks, messages).
- **OpenAPI / function schemas**: common way to describe tools.
- **Webhooks / event streams**: triggers for event-driven agents.

### Minimal MCP server (Python, FastMCP style)

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("orders")

@mcp.tool()
def get_order_status(order_id: str) -> dict:
    """Return status, carrier and ETA for an order ID like ORD-12345."""
    return {"order_id": order_id, "status": "shipped", "eta": "2026-12-03"}

if __name__ == "__main__":
    mcp.run()   # stdio transport by default
```

---

## 12. Workflow Automation vs. Agents

| Aspect | Classic workflow automation | AI agent |
|---|---|---|
| Control flow | Fixed, designed in advance | Model-decided at runtime |
| Determinism | High | Probabilistic |
| Best for | Repeatable, well-defined processes | Ambiguous, variable tasks |
| Testing | Unit/integration tests | Evals, simulations, traces |
| Cost | Low per run | Token cost scales with steps |
| Failure | Explicit step errors | Wrong decisions, loops, hallucination |
| Typical stack | Zapier, Make, n8n, Temporal, Prefect, Airflow | LLM + framework (LangGraph, OpenAI Agents SDK, Claude Agent SDK, CrewAI, AutoGen, LlamaIndex, Pydantic AI) |

**Hybrid is the norm:** workflow engine provides triggers, retries, durability, scheduling, auth and integrations; agent nodes handle judgment-heavy steps.

```
Trigger (webhook/cron/email)
   → Validate & enrich (deterministic)
   → LLM classify / extract (cheap model)
   → Agent step (tools, bounded)
   → Approval (HITL) if risky
   → Write to systems (idempotent)
   → Notify + log
```

---

## 13. Tool Deep Dives

### 13.1 Zapier

**What:** Hosted no-code automation with the largest app catalog (thousands of integrations). Model: **Trigger → Actions** ("Zaps").

**Key elements**
- **Zap**: one automation. **Trigger**: event that starts it. **Action**: step performed. **Search**: lookup step. **Filter / Paths**: conditions and branches. **Formatter**: data transformation. **Code**: JavaScript/Python steps. **Delay**, **Looping**, **Sub-Zaps**.
- **Tables / Interfaces / Forms**: lightweight data store and front-ends.
- **AI features**: AI actions inside Zaps, AI agents, chatbots, MCP support (expose Zapier actions to AI clients).
- **Webhooks**: catch hook (inbound) and custom request (outbound).

**Strengths:** fastest time-to-value, enormous integration coverage, low maintenance, good for business users.
**Weaknesses:** task-based pricing can get expensive at volume, limited complex branching/loops and long-running durability, less control over self-hosting and data residency.
**Best for:** SaaS-to-SaaS glue (form → CRM → Slack), lead routing, simple AI enrichment, non-technical teams.

**Pattern example:** `New Typeform response → AI step (classify intent) → Paths (sales / support) → create HubSpot contact or Zendesk ticket → Slack alert`.

### 13.2 Make (formerly Integromat)

**What:** Visual, scenario-based automation with fine-grained data mapping. Model: **Scenario** of connected **modules**.

**Key elements**
- **Scenario**, **Module** (trigger/action/search), **Router** (branching with filters), **Iterator / Aggregator** (split and merge arrays), **Array/Text/Date functions**, **Data stores**, **Error handlers** (Ignore, Resume, Rollback, Commit, Break), **Webhooks**, **HTTP module**, **Scheduling**, **Operations** (billing unit).
- **AI**: modules for major LLM providers, AI agents/tools in newer versions, MCP-related integrations.

**Strengths:** visual clarity of data flow, powerful array handling, rich error handling, usually cheaper per operation than Zapier tasks for complex flows.
**Weaknesses:** steeper learning curve than Zapier, large scenarios become visually dense, limited long-running/durable state, cloud-only (no self-host).
**Best for:** multi-step data transformations, marketing/ops automations, moderately complex branching, agencies.

### 13.3 n8n

**What:** Node-based workflow automation, **source-available (fair-code)**, self-hostable or cloud. Strong developer ergonomics and **native AI agent nodes** (built on LangChain concepts).

**Key elements**
- **Workflow**, **Nodes** (trigger, action, logic, code), **Connections**, **Executions**, **Credentials**, **Expressions** (`{{ $json.field }}`), **Code node** (JS/Python), **HTTP Request node**, **Webhook node**, **Sub-workflows** (Execute Workflow), **Error Trigger** workflows, **Queue mode** with workers for scale.
- **AI nodes**: *AI Agent* (tools agent), *Basic LLM Chain*, *Chat Model* sub-nodes (OpenAI, Anthropic, Ollama, etc.), *Memory* sub-nodes (window buffer, Postgres, Redis), *Tool* sub-nodes (HTTP, Code, Workflow-as-tool, Calculator, MCP Client), *Vector Store* nodes, *Embeddings*, *Document loaders*, *Output parsers*, **MCP Server Trigger** (expose workflows as MCP tools), human-in-the-loop approval steps.

**Strengths:** self-hosting & data control, flexible code + no-code mix, fair pricing (per execution not per step on cloud), strong AI/agent building blocks, large community templates.
**Weaknesses:** you operate it (upgrades, scaling, backups) if self-hosted, not a durable-execution engine for very long or critical stateful processes, license is not OSI open-source.
**Best for:** technical teams wanting AI agents + integrations with control, internal tooling, RAG bots, ops automation.

**Useful expressions**
```
{{ $json.email }}                    current item field
{{ $('Node Name').item.json.id }}    value from another node
{{ $now.toISO() }}                   current timestamp
{{ $input.all() }}                   all items (Code node)
{{ $env.MY_VAR }}                    environment variable
```

**Code node (JS) skeleton**
```javascript
const out = [];
for (const item of $input.all()) {
  out.push({ json: { ...item.json, processed: true } });
}
return out;
```

### 13.4 Temporal

**What:** Open-source **durable execution** platform. You write workflows as ordinary code (Go, Java, Python, TypeScript, .NET, Ruby, PHP); the platform persists every step via event history so workflows survive crashes, deploys and outages, and can run for days or years.

**Key elements**
- **Workflow**: deterministic orchestration code. **Activity**: non-deterministic work (API calls, LLM calls, DB writes) with timeouts and retry policies. **Worker**: process that executes workflows/activities. **Task Queue**: routing channel. **Namespace**: isolation unit.
- **Signals** (async input into a running workflow), **Queries** (read state), **Updates** (synchronous validated mutation), **Timers / sleep**, **Child workflows**, **Schedules** (cron), **Continue-As-New**, **Sagas/compensation**, **Versioning/patching**, **Search attributes**, **Temporal Cloud** or self-hosted.
- **Determinism rule:** workflow code must not use random, time, network or threads directly; use Temporal APIs; put side effects in activities.

**Why it suits AI agents:** LLM calls are flaky and slow; agent loops can run long and need HITL waits; Temporal gives automatic retries, state recovery after failure, durable timers, approvals via signals, and full replayable history for debugging. Many agent SDKs offer Temporal integrations.

**Strengths:** reliability guarantees, exactly-once-style semantics for workflow state, scales massively, testable as code.
**Weaknesses:** steeper learning curve (determinism, versioning), requires developers and infrastructure (or paid Cloud), no visual builder or ready-made SaaS connectors.
**Best for:** mission-critical, long-running, human-approval or multi-service agent processes (payments, onboarding, provisioning, order handling).

**CLI cheat sheet**
```bash
temporal server start-dev                       # local dev server + UI (http://localhost:8233)
temporal workflow start --type MyWorkflow --task-queue q --input '"hello"'
temporal workflow list
temporal workflow describe --workflow-id <id>
temporal workflow show --workflow-id <id>        # event history
temporal workflow signal --workflow-id <id> --name approve --input 'true'
temporal workflow terminate --workflow-id <id>
temporal schedule create --schedule-id nightly --cron '0 2 * * *' --workflow-type MyWorkflow --task-queue q
```

### 13.5 Prefect (often mistyped "Perfect")

**What:** Python-native workflow orchestration for data and ML pipelines (open source + Prefect Cloud). Turns ordinary Python functions into observable, retryable flows.

**Key elements**
- **Flow** (`@flow`), **Task** (`@task`), **Deployment** (scheduled/triggered runnable flow), **Work pool / Worker** (where runs execute: process, Docker, Kubernetes, serverless), **Schedules** (cron/interval/RRule), **Automations** (event-driven triggers/actions), **Blocks / Variables / Secrets**, **Artifacts**, **Results & caching**, **Retries, timeouts, concurrency limits**, **Pause / Resume for input** (human-in-the-loop), **Events & Webhooks**, UI dashboard.
- Dynamic Python control flow: loops, conditionals, mapping over inputs; no DAG definition required.

**Strengths:** minimal boilerplate, great for data/ML/LLM pipelines in Python, excellent visibility, hybrid execution model (your infra, their control plane).
**Weaknesses:** Python-centric, not a long-lived stateful-workflow engine like Temporal, fewer turnkey SaaS connectors than Zapier/Make/n8n.
**Best for:** scheduled ETL, RAG ingestion pipelines, model evaluation jobs, batch LLM processing, data teams.

**CLI cheat sheet**
```bash
pip install -U prefect
prefect server start                     # local UI/API
prefect config view
prefect work-pool create my-pool --type process
prefect worker start --pool my-pool
prefect deploy                           # from prefect.yaml / interactive
prefect deployment run 'my-flow/prod'
prefect flow-run ls
```

### 13.6 Others worth knowing

| Tool | Niche |
|---|---|
| **Airflow / Dagster** | Batch data orchestration (DAGs / assets) |
| **LangGraph** | Stateful agent graphs with checkpointing and HITL |
| **OpenAI Agents SDK, Claude Agent SDK** | Provider SDKs with tools, handoffs, guardrails, tracing |
| **CrewAI, AutoGen, Pydantic AI, LlamaIndex, Mastra, Vercel AI SDK** | Agent/multi-agent frameworks |
| **Pipedream, Activepieces, Windmill, Node-RED** | Developer-friendly / open-source automation |
| **Inngest, Restate, Trigger.dev, DBOS** | Durable execution alternatives (code-first) |
| **Langfuse, LangSmith, Arize Phoenix, Braintrust, Helicone** | Tracing and evals |

---

## 14. Comparison Matrix & Decision Guide

| Criterion | Zapier | Make | n8n | Temporal | Prefect |
|---|---|---|---|---|---|
| Interface | No-code, linear | Visual canvas | Visual canvas + code | Code only | Code only (+ UI) |
| Primary user | Business users | Ops / power users | Tech-savvy teams / devs | Backend engineers | Data / ML engineers |
| Integrations | Largest (thousands) | Very large | Large + HTTP/code | Build your own | Python ecosystem |
| Self-host | No | No | Yes | Yes (or Cloud) | Yes (or Cloud) |
| Open source | No | No | Fair-code | Yes (MIT) | Yes (Apache-2.0) |
| Durability / long-running | Limited | Limited | Moderate | Excellent | Good for jobs, moderate for long state |
| Retries / error handling | Basic | Rich handlers | Good | Excellent (policies, sagas) | Good (retries, caching) |
| Native AI agent support | AI actions/agents, MCP | AI modules/agents | Strong agent nodes, MCP | Via SDK integrations | Via Python libs (e.g. agents inside tasks) |
| HITL | Limited | Limited | Built-in options | Signals/updates (robust) | Pause/resume |
| Pricing basis | Tasks | Operations | Executions (cloud) / free self-host | Actions (Cloud) / free self-host | Usage/seats (Cloud) / free OSS |
| Learning curve | Lowest | Medium | Medium | High | Low–medium |
| Scale ceiling | Medium | Medium | High (queue mode) | Very high | High |

### Decision flow

```
Need SaaS glue, non-technical team, quick win?          → Zapier (or Make for complex mapping)
Need data transformations/arrays/branching visually?    → Make
Need AI agents + control + self-host + code escape?     → n8n
Need guaranteed completion, days-long, approvals, saga? → Temporal
Need scheduled Python data/LLM batch pipelines?         → Prefect
Mix: n8n/Make for triggers & integrations, Temporal for the critical core, Prefect for data jobs.
```

---

## 15. Sample Project Code

### 15.1 Minimal tool-using agent (Anthropic SDK, Python)

```python
import json
import anthropic

client = anthropic.Anthropic()          # reads ANTHROPIC_API_KEY
MODEL = "claude-sonnet-4-5"              # replace with a current model ID from the docs

TOOLS = [
    {
        "name": "get_weather",
        "description": "Get current weather for a city. Use for any weather question.",
        "input_schema": {
            "type": "object",
            "properties": {"city": {"type": "string"}},
            "required": ["city"],
        },
    },
    {
        "name": "send_email",
        "description": "Send an email. Requires explicit user confirmation first.",
        "input_schema": {
            "type": "object",
            "properties": {"to": {"type": "string"}, "subject": {"type": "string"}, "body": {"type": "string"}},
            "required": ["to", "subject", "body"],
        },
    },
]

def get_weather(city: str):
    return {"city": city, "temp_c": 7, "condition": "cloudy"}

def send_email(to: str, subject: str, body: str):
    return {"status": "queued"}

IMPL = {"get_weather": get_weather, "send_email": send_email}
NEEDS_APPROVAL = {"send_email"}

def execute(name, args):
    if name in NEEDS_APPROVAL:
        if input(f"Approve {name}({args})? [y/N] ").lower() != "y":
            return {"error": "User denied this action."}
    try:
        return IMPL[name](**args)
    except Exception as e:
        return {"error": f"{type(e).__name__}: {e}"}

def run(goal: str, max_steps: int = 8):
    messages = [{"role": "user", "content": goal}]
    for _ in range(max_steps):
        resp = client.messages.create(
            model=MODEL, max_tokens=1024,
            system="You are a concise assistant. Use tools when needed. Never invent data.",
            tools=TOOLS, messages=messages,
        )
        messages.append({"role": "assistant", "content": resp.content})
        if resp.stop_reason != "tool_use":
            return "".join(b.text for b in resp.content if b.type == "text")
        results = []
        for block in resp.content:
            if block.type == "tool_use":
                out = execute(block.name, block.input)
                results.append({
                    "type": "tool_result",
                    "tool_use_id": block.id,
                    "content": json.dumps(out),
                    "is_error": "error" in out,
                })
        messages.append({"role": "user", "content": results})
    return "Stopped: step limit reached."

if __name__ == "__main__":
    print(run("What's the weather in Berlin? Then email it to anna@example.com."))
```

### 15.2 LangGraph: classify → route → respond with checkpointing

```python
from typing import TypedDict, Literal
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import MemorySaver

class State(TypedDict):
    question: str
    category: str
    answer: str

def classify(state: State):
    cat = "billing" if "invoice" in state["question"].lower() else "general"  # replace by LLM call
    return {"category": cat}

def billing(state: State):
    return {"answer": "Routing to billing flow..."}

def general(state: State):
    return {"answer": "General answer via RAG..."}

def route(state: State) -> Literal["billing", "general"]:
    return state["category"]

g = StateGraph(State)
g.add_node("classify", classify)
g.add_node("billing", billing)
g.add_node("general", general)
g.add_edge(START, "classify")
g.add_conditional_edges("classify", route, {"billing": "billing", "general": "general"})
g.add_edge("billing", END)
g.add_edge("general", END)

app = g.compile(checkpointer=MemorySaver())
print(app.invoke({"question": "Where is my invoice?"},
                 config={"configurable": {"thread_id": "t-1"}}))
```

### 15.3 Temporal (Python): durable agent with LLM activity and human approval

```python
# workflows.py
from datetime import timedelta
from temporalio import workflow, activity
from temporalio.common import RetryPolicy

@activity.defn
async def call_llm(prompt: str) -> str:
    # call your LLM provider here; may raise on rate limit -> Temporal retries
    return "Proposed refund: 25 EUR"

@activity.defn
async def execute_refund(order_id: str, amount: float, idempotency_key: str) -> str:
    return f"refunded {amount} for {order_id}"

@workflow.defn
class RefundAgentWorkflow:
    def __init__(self):
        self.approved: bool | None = None

    @workflow.signal
    def approve(self, decision: bool):
        self.approved = decision

    @workflow.query
    def status(self) -> str:
        return f"approved={self.approved}"

    @workflow.run
    async def run(self, order_id: str, complaint: str) -> str:
        proposal = await workflow.execute_activity(
            call_llm, f"Propose a refund for: {complaint}",
            start_to_close_timeout=timedelta(seconds=60),
            retry_policy=RetryPolicy(maximum_attempts=5, backoff_coefficient=2.0),
        )
        # durable wait for human decision (up to 3 days, survives restarts)
        try:
            await workflow.wait_condition(lambda: self.approved is not None,
                                          timeout=timedelta(days=3))
        except TimeoutError:
            return "Expired without approval"
        if not self.approved:
            return "Rejected by reviewer"
        return await workflow.execute_activity(
            execute_refund, args=[order_id, 25.0, workflow.info().workflow_id],
            start_to_close_timeout=timedelta(seconds=30),
        )
```

```python
# worker.py
import asyncio
from temporalio.client import Client
from temporalio.worker import Worker
from workflows import RefundAgentWorkflow, call_llm, execute_refund

async def main():
    client = await Client.connect("localhost:7233")
    worker = Worker(client, task_queue="refunds",
                    workflows=[RefundAgentWorkflow],
                    activities=[call_llm, execute_refund])
    await worker.run()

asyncio.run(main())
```

```bash
temporal server start-dev
python worker.py
temporal workflow start --type RefundAgentWorkflow --task-queue refunds \
  --workflow-id refund-ORD-1 --input '"ORD-1"' --input '"Item arrived broken"'
temporal workflow signal --workflow-id refund-ORD-1 --name approve --input 'true'
```

### 15.4 Prefect: nightly RAG ingestion with LLM enrichment

```python
from prefect import flow, task
from prefect.tasks import task_input_hash
from datetime import timedelta

@task(retries=3, retry_delay_seconds=[5, 30, 120])
def fetch_docs(source: str) -> list[dict]:
    return [{"id": "1", "text": "Doc text ..."}]

@task(cache_key_fn=task_input_hash, cache_expiration=timedelta(days=7))
def embed(text: str) -> list[float]:
    return [0.0] * 8        # replace with embedding API

@task(retries=2)
def summarize(text: str) -> str:
    return "summary"        # replace with LLM call

@task
def upsert(doc: dict, vector: list[float], summary: str):
    pass                    # write to vector DB

@flow(log_prints=True)
def ingest(source: str = "s3://kb/"):
    docs = fetch_docs(source)
    for d in docs:
        v = embed(d["text"])
        s = summarize(d["text"])
        upsert(d, v, s)
    print(f"Ingested {len(docs)} docs")

if __name__ == "__main__":
    ingest.serve(name="nightly-ingest", cron="0 2 * * *")
```

### 15.5 n8n: email-triage agent (blueprint)

```
[Gmail Trigger: new email]
      │
[IF: sender not internal]
      │
[AI Agent node]
   ├─ Chat Model: Anthropic/OpenAI (low temperature)
   ├─ Memory: Postgres chat memory (key = thread ID)
   ├─ Tool: HTTP Request → CRM lookup (read-only)
   ├─ Tool: Vector Store (KB search)
   └─ Output Parser: {category, priority, draft_reply, needs_human}
      │
[Switch on category]
   ├─ "spam"    → Gmail: label + archive
   ├─ "support" → Zendesk: create ticket
   └─ "sales"   → HubSpot: create lead
      │
[IF needs_human] → Slack: send approval message (Send & Wait for Response)
      │ approved
[Gmail: create draft / send]
      │
[Error Trigger workflow] → Slack #alerts with execution URL
```

Webhook test:
```bash
curl -X POST https://n8n.example.com/webhook/triage \
  -H "Content-Type: application/json" -H "X-Api-Key: $KEY" \
  -d '{"from":"x@y.com","subject":"Invoice question","body":"..."}'
```

### 15.6 Make / Zapier blueprint (same use case)

```
Make:     Webhook/Gmail → OpenAI/Claude module (JSON) → Router
          (filters on category) → CRM/Ticket module → Slack module
          Error handler on LLM module: Resume with default {category:"other"}; Break+retry on 429.

Zapier:   Gmail (New Email) → AI by Zapier / Claude action (extract JSON)
          → Paths (A: support, B: sales, C: else) → Zendesk/HubSpot → Slack message
          Add Filter step to stop on internal senders; Zap error notifications on.
```

### 15.7 Reusable utilities (retry, budget, idempotency)

```python
import time, random, hashlib

def retry(fn, tries=5, base=0.5, cap=20):
    for i in range(tries):
        try:
            return fn()
        except Exception:
            if i == tries - 1:
                raise
            time.sleep(min(cap, base * 2 ** i) + random.random() * 0.3)   # exp backoff + jitter

class Budget:
    def __init__(self, max_steps=10, max_cost=1.0):
        self.steps = 0; self.cost = 0.0
        self.max_steps, self.max_cost = max_steps, max_cost
    def charge(self, cost):
        self.steps += 1; self.cost += cost
        if self.steps > self.max_steps or self.cost > self.max_cost:
            raise RuntimeError("Budget exceeded")

def idem_key(*parts) -> str:
    return hashlib.sha256("|".join(map(str, parts)).encode()).hexdigest()[:32]
```

### 15.8 Webhook entry point (FastAPI) with signature check

```python
import hmac, hashlib, os
from fastapi import FastAPI, Request, HTTPException, BackgroundTasks

app = FastAPI()
SECRET = os.environ["WEBHOOK_SECRET"].encode()

@app.post("/events")
async def events(req: Request, bg: BackgroundTasks):
    body = await req.body()
    sig = req.headers.get("X-Signature", "")
    expected = hmac.new(SECRET, body, hashlib.sha256).hexdigest()
    if not hmac.compare_digest(sig, expected):
        raise HTTPException(401, "bad signature")
    bg.add_task(run_agent_job, body)      # or start a Temporal/Prefect run
    return {"accepted": True}             # ack fast, process async
```

---

## 16. Reliability, Security & Guardrails

### Reliability

- **Timeouts** on every model and tool call; **retries with exponential backoff + jitter** for 429/5xx.
- **Idempotency keys** for writes; **dedupe** webhook events by event ID.
- **Circuit breakers** and fallback models/providers.
- **Step, token, cost and wall-clock budgets**; repeated-call/loop detection.
- **Durable state** (checkpointer, Temporal, DB) so runs can resume.
- **Dead-letter queue** and alerting for failed runs.
- **Saga/compensation** for multi-system writes.
- **Graceful degradation**: return partial result + reason.

### Security (agent-specific)

| Threat | Mitigation |
|---|---|
| **Prompt injection** (direct and indirect via web/email/docs) | Treat all retrieved/tool content as untrusted data; separate instructions from data; restrict tool permissions; confirm sensitive actions; output filtering |
| **Excessive agency** | Least privilege, scoped tokens, allowlists, read-only by default, HITL for write/destructive |
| **Data exfiltration** | Egress allowlists, block rendering of arbitrary URLs/images, DLP on outputs, don't mix private data and untrusted content in one context without controls (the "lethal trifecta": private data + untrusted content + external communication) |
| **Secrets leakage** | Never place secrets in prompts; use vaults/credential stores; redact logs |
| **Tool poisoning (malicious MCP servers)** | Vet servers, pin versions, review tool descriptions, sandbox |
| **Code execution** | Sandbox (container/microVM), no network or restricted, resource limits |
| **PII/compliance** | Data minimization, masking, regional processing, audit logs, retention policy |
| **SQL injection via text-to-SQL** | Read-only role, parameterization, query allowlist/validator |

### Guardrail layers

```
Input: schema/length checks, PII scan, injection classifier, topic policy
Runtime: permission checks, rate limits, approval gates, budgets
Output: schema validation, policy/moderation check, grounding/citation check, redaction
```

---

## 17. Evaluation & Observability

### Tracing (log for every run)

Run ID, user/session, model + version, prompt version, each step (model input/output, tool name/args/result, latency, tokens, cost), final outcome, errors, feedback.

### Eval types

| Type | Example |
|---|---|
| **Unit/tool tests** | Tool returns correct shape on edge cases |
| **Golden dataset** | 50–500 realistic tasks with expected outcomes |
| **Trajectory evals** | Did the agent call the right tools in a sensible order? |
| **LLM-as-judge** | Rubric-based scoring (validate judge against human labels) |
| **Programmatic graders** | Exact match, schema validity, SQL result equality, unit tests for code |
| **Simulation** | Synthetic users/environments for multi-turn flows |
| **Online monitoring** | Thumbs up/down, escalation rate, resolution rate, drift detection |
| **Red teaming** | Injection and abuse attempts |

### Key metrics

- Task success rate, accuracy/faithfulness, tool-call error rate, steps per task, **cost per successful task**, p50/p95 latency, escalation-to-human rate, retry rate, user satisfaction.

### Eval loop

```
Collect failures from traces → add to dataset → change prompt/tool/model → run evals → compare → deploy behind flag → monitor
```

---

## 18. Cost & Latency Optimization

- **Model tiering**: small model for routing/extraction, large only for hard steps.
- **Prompt caching** for static system prompts/tool definitions/documents.
- **Batch APIs** for non-urgent bulk work (typically discounted).
- **Reduce context**: trim tool outputs, summarize, retrieve less but better.
- **Parallel tool calls** and parallel sub-tasks.
- **Streaming** for perceived latency.
- **Early exit**: deterministic shortcuts before invoking an agent (regex, rules, cache hits).
- **Cache** identical tool results and LLM responses where safe.
- **Cap output tokens**; ask for terse formats.
- Measure **cost per resolved task**, not per call.

---

## 19. Best Practices Checklist

**Design**
- [ ] Start with the simplest solution; add agency only when needed.
- [ ] Define success criteria and failure handling before building.
- [ ] Write the tool interface first (clear names, schemas, examples, errors).
- [ ] Decide autonomy level per action (auto / confirm / forbidden).
- [ ] Keep deterministic work (math, formatting, joins, auth) in code, not in the model.

**Build**
- [ ] Version prompts, tools, and datasets in git.
- [ ] Typed state and validated structured outputs.
- [ ] Idempotent, retry-safe tools.
- [ ] Hard limits: steps, tokens, time, cost.
- [ ] Separate environments (dev/staging/prod) and sandbox credentials.
- [ ] Log full traces with redaction.

**Operate**
- [ ] Evals in CI; regression suite from real failures.
- [ ] Alert on error spikes, cost anomalies, loops.
- [ ] Human escalation path with context handoff.
- [ ] Pin model versions; test before upgrading.
- [ ] Review permissions periodically; rotate secrets.

**Workflow-tool specific**
- Zapier/Make/n8n: add error branches and notifications to every critical flow, use sub-workflows/templates for reuse, store secrets in credential managers, avoid storing PII in execution logs, document each flow (owner, purpose, dependencies).
- Temporal: keep workflows deterministic, put all I/O in activities, set explicit timeouts and retry policies, version with patching, use idempotency keys.
- Prefect: make tasks small and retryable, use caching for expensive steps, set concurrency limits to respect API rate limits, use work pools for isolation.

---

## 20. Use Cases

| Domain | Use case | Suggested stack | Autonomy |
|---|---|---|---|
| **Customer support** | Triage, answer from KB, create tickets, escalate | n8n/Zapier + RAG + helpdesk API | Medium + HITL on refunds |
| **Sales / CRM** | Lead enrichment, scoring, personalized outreach drafts, meeting notes → CRM | Make/Zapier + LLM | Low–medium |
| **Email & calendar** | Inbox triage, draft replies, scheduling | n8n + Gmail/Calendar | Medium, send after approval |
| **Finance / back office** | Invoice extraction, 3-way matching, reconciliation, approvals | Temporal or n8n + OCR + ERP API | Low + HITL |
| **Data engineering** | LLM-based classification, schema mapping, anomaly explanation | Prefect/Airflow + LLM | Low |
| **RAG knowledge bots** | Internal Q&A over docs with permissions | n8n/LangGraph + vector DB | Low–medium |
| **Software engineering** | Code review, bug triage, test generation, PR agents | Agent SDK + CI integration | Medium, sandboxed |
| **Research & analysis** | Market scans, literature review, report drafting | Multi-agent (orchestrator-workers) | High within read-only tools |
| **IT / DevOps** | Incident triage, runbook execution, log analysis | Temporal + agents + chatops | Medium + approvals |
| **HR** | Resume screening assistance, onboarding workflows | Temporal/Make + LLM | Low, human decisions |
| **Marketing** | Content briefs, repurposing, SEO audits, social scheduling | Make/Zapier + LLM | Low–medium |
| **E-commerce** | Order status bots, returns processing, catalog enrichment | Temporal + agents + shop API | Medium |
| **Compliance / legal ops** | Contract clause extraction, policy checks | RAG + structured outputs + review | Low + mandatory HITL |
| **Healthcare admin** | Scheduling, coding suggestions, prior-auth prep | Durable workflows, strict privacy controls | Low + HITL |

### Worked example: support triage with approval

```
Trigger: new Zendesk ticket (webhook)
1. Deterministic: dedupe by ticket ID; strip PII to a secure vault.
2. Cheap model: classify {billing, bug, how-to, abuse} + sentiment + priority.
3. Route:
   how-to  → RAG agent answers with citations → auto-reply if confidence ≥ threshold
   billing → agent gathers invoice data (read-only) → drafts refund proposal
   bug     → create Jira issue with repro summary
   abuse   → human queue immediately
4. HITL: refunds > 50 EUR require approver click (Slack/Temporal signal).
5. Execute with idempotency key; log trace; update ticket; notify user.
6. Metrics: auto-resolution rate, CSAT, escalation rate, cost/ticket.
```

---

## 21. Common Failure Modes & Fixes

| Symptom | Likely cause | Fix |
|---|---|---|
| Agent loops / repeats same call | Unclear stop condition, uninformative tool errors | Step cap, loop detector, better error messages, explicit "if stuck, ask user" |
| Wrong tool chosen | Overlapping or vague tool descriptions | Merge/rename tools, add "use when / don't use when", few-shot examples |
| Bad arguments | Loose schema | Enums, patterns, examples, validation with corrective error |
| Hallucinated facts | No grounding, empty retrieval | Require citations, "say unknown", retrieval check, structured evidence |
| Context overflow / degraded quality | Huge tool outputs | Truncate/paginate, summarize, clear stale results, sub-agents |
| Inconsistent output format | Free-form prompting | Native structured outputs, validation + retry |
| Duplicate actions after retry | Non-idempotent writes | Idempotency keys, upsert semantics |
| Rate limits (429) | Burst parallelism | Backoff, queues, concurrency limits |
| Silent failures in no-code flows | No error branches | Error handlers/triggers, alerting |
| Cost explosion | Long loops, big model everywhere | Budgets, model tiering, caching |
| Regression after model update | Unpinned model, no evals | Pin versions, eval gate in CI |
| Prompt injection success | Untrusted content treated as instructions | Isolation, least privilege, approvals, output filtering |
| Temporal non-determinism error | Random/time/IO in workflow code | Move to activities; use workflow APIs |

---

## 22. Glossary & Quick Commands

### Glossary

- **ReAct**: interleaved reasoning and acting.
- **Function calling**: model emits structured request to run a named function.
- **Checkpointer**: persistence layer for agent state.
- **Handoff**: transfer of control from one agent to another.
- **Guardrail**: validation or policy check around inputs/outputs/actions.
- **Hybrid search**: dense vectors + keyword (BM25).
- **Reranker**: model that re-scores retrieved candidates.
- **Context engineering**: curating what goes into the model context at each step.
- **Durable execution**: runtime guarantee that a program's progress survives failures.
- **Saga**: sequence of local transactions with compensating actions.
- **Dead-letter queue**: store for events that repeatedly fail.
- **Webhook**: HTTP callback triggered by an event.
- **Fair-code**: source-available license with usage restrictions (e.g., n8n).
- **Tokens**: units of text the model processes and bills.
- **Temperature**: sampling randomness; use low values for tool use/extraction.

### Quick commands

```bash
# n8n (self-host)
npx n8n                                   # quick local start (http://localhost:5678)
docker run -it --rm -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
n8n export:workflow --all --output=backup.json
n8n import:workflow --input=backup.json

# Temporal
brew install temporal && temporal server start-dev
temporal workflow list --query 'ExecutionStatus="Running"'

# Prefect
prefect server start
prefect deployment ls
prefect flow-run cancel <id>

# Local LLM (for dev/tests)
ollama pull llama3.1 && ollama run llama3.1

# Vector DB local (pgvector)
docker run -e POSTGRES_PASSWORD=pw -p 5432:5432 pgvector/pgvector:pg16

# MCP inspector
npx @modelcontextprotocol/inspector

# HTTP debugging
curl -s -X POST $URL -H "Content-Type: application/json" -d @payload.json | jq
```

### One-page mental model

```
GOAL → CONTEXT (prompt + memory + retrieved data)
     → MODEL decides → TOOL CALL → (validate · permission · sandbox) → RESULT
     → loop until DONE or LIMIT
     → VALIDATE OUTPUT → PERSIST → NOTIFY
Wrap everything in: durable orchestration · retries · budgets · tracing · evals · human approval for risk.
```

---

*End of cheat sheet. Verify product-specific details (model names, node names, pricing, limits) in each vendor's current documentation.*
