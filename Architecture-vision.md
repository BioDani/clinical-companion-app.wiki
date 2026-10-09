# Architecture vision

Who uses the running companion, which containers and components exist, and where they run. This version matches `FinalProject/app` as of 2026-10-08.

The companion is a LangChain agent inside the agent container. Middleware runs first. A keyword filter refuses diagnosis and treatment, and a complete BMI reading stops before the model. Other messages are classified. A greeting or an off-topic question gets a fixed reply and does not search. An in-scope question searches the knowledge PDFs. The web runs only when that coverage is thin or missing, and only on the allowed health sites. The model writes from that evidence. Code appends the source file, the page, and the kept links. PII is redacted on the way in and on the way out. A safety check reviews the final reply.

C4 diagrams below are the context, container, and component views. The graph flowchart is the code-level path. Mermaid in this page is the source. PNGs in `assets/` are the figures. The context view also has a Lucidchart board. There is no Figma file for this wiki.

## Context

| | |
|---|---|
| **Project** | Clinical Companion |
| **ID** | VC-001 |
| **Authors** | Daniel Tejada, Elizeth Castellanos, John Guerrero |
| **Version** | 1.4 |
| **View** | C4 — System context |
| **Model** | Context |

The end user reaches the companion through the browser. Hugging Face and Tavily stay outside the system. The knowledge PDFs stay inside the agent container. Login is issued by RBAC, which is inside Clinical Companion, not an external identity provider. Turn traces stay in this system, in local Langfuse, so Langfuse is not drawn as an external system.

```mermaid
C4Context
title System context — Clinical Companion
Person(user, "End user", "Asks about diet, exercise, sleep, habits, or BMI")
System(companion, "Clinical Companion", "Refuses diagnosis, treatment, and off-topic questions. Answers from the knowledge PDFs or allowed health sites")
System_Ext(hf, "Hugging Face Inference", "Scope check, the answer, and the safety check")
System_Ext(tavily, "Tavily", "Health-site search when knowledge coverage is thin or missing")
Rel(user, companion, "Chats in the browser")
Rel(companion, hf, "Completes text", "HTTPS")
Rel(companion, tavily, "Searches", "HTTPS")
```

![Clinical Companion — system context](./assets/c4-context.png)

**Lucidchart:** [edit](https://lucid.app/lucidchart/c43c377c-f1ff-4ab4-b476-242ce4b568d9/edit) · [view](https://lucid.app/lucidchart/c43c377c-f1ff-4ab4-b476-242ce4b568d9/view) · document `c43c377c-f1ff-4ab4-b476-242ce4b568d9`

| Actor | Channel | Use |
| --- | --- | --- |
| End user | Web chat (Open WebUI, port 3000) | Ask about diet, exercise, sleep, nutrition, or habits |
| End user | Web chat | Share weight in kilograms and height in centimeters or meters, and receive a BMI reading |
| End user | Web chat | Greet the companion, or ask what it can do |
| End user | Web chat | Request a diagnosis, a medication, or a treatment plan. The companion refuses |

| External system | Relationship |
| --- | --- |
| LLM inference (Hugging Face) | The scope check, the answer, and the safety check call the model. The content filter, a BMI reading, greetings, off-topic refusals, and a topic with no kept sources do not ask the model to write the reply |
| Tavily | Called in code when knowledge coverage is thin or missing. Restricted to nih.gov, pubmed.ncbi.nlm.nih.gov, who.int, cdc.gov, medlineplus.gov, realfood.gov, and usda.gov. The snippet filter drops injection lines, doses, and medication sentences, and only surviving links are cited |

Open WebUI itself has `WEBUI_AUTH` off. It signs in to RBAC once at start and sends that JWT as `OPENAI_API_KEY`. A separate login view and user home are specified in the repo backlog and are not containers in this Compose stack.

## Containers

| | |
|---|---|
| **Project** | Clinical Companion |
| **ID** | VB-001 |
| **Authors** | Daniel Tejada, Elizeth Castellanos, John Guerrero |
| **Version** | 1.1 |
| **View** | C4 — Container |
| **Model** | Containers |

```mermaid
C4Container
title Containers — Clinical Companion
Person(user, "End user", "Uses the web chat")
System_Ext(hf, "Hugging Face Inference", "Default model Qwen/Qwen3-4B-Instruct-2507")
System_Ext(tavily, "Tavily", "Advanced search, up to five results")
Container_Boundary(host, "Docker Compose clinical-companion") {
  Container(ui, "Open WebUI", "v0.11.3, port 3000", "Chat page. Signs in to RBAC at start and calls the agent as an OpenAI API")
  Container(agent, "Agent", "FastAPI and LangGraph, port 8000", "Verifies the JWT, runs the graph, holds the knowledge PDFs and in-memory threads")
  Container(rbac, "RBAC", "fastapi_rbac, port 8001", "Username and password login. Issues an HS256 JWT with sub, role, and permissions")
  ContainerDb(db, "Identity store", "SQLite on volume rbac-data", "Users, roles, and password hashes")
  Container(langfuse, "Langfuse", "v4, port 3001", "Trace UI for each agent turn")
  Container(worker, "Langfuse worker", "v4", "Writes queued traces")
  ContainerDb(lfdata, "Trace store", "Postgres, ClickHouse, Redis, MinIO", "Projects, traces, and event blobs. No host ports")
}
Rel(user, ui, "Uses", "browser")
Rel(ui, rbac, "POST /auth/login at start", "HTTP")
Rel(ui, agent, "POST /v1/chat/completions", "HTTP, Bearer JWT")
Rel(rbac, db, "Reads and writes")
Rel(agent, langfuse, "Traces each turn", "HTTP")
Rel(langfuse, lfdata, "Reads and writes")
Rel(worker, lfdata, "Reads and writes")
Rel(agent, hf, "chat", "HTTPS")
Rel(agent, tavily, "search()", "HTTPS")
```

![Clinical Companion — containers](./assets/c4-container.png)

The agent does not call RBAC on each chat request. Both services share `JWT_SECRET`. `/health` on the agent and on RBAC is public. `/v1/models` and `/v1/chat/completions` require a bearer token with `sub`, `role`, `permissions`, `exp`, and `iat`.

The agent waits until the knowledge index container has exited successfully and until Langfuse web is healthy. The index container embeds every PDF in `agent/knowledge` into Weaviate, and skips that work when the stored fingerprint still matches. The team opens the trace UI at http://localhost:3001. Open WebUI uses one admin JWT, so the Langfuse user is that JWT `sub`. The session id is `X-Session-Id`, or a new thread id when that header is absent.

`HF_TOKEN`, `JWT_SECRET`, `ADMIN_PASSWORD`, `TAVILY_API_KEY`, and the Langfuse values (`LANGFUSE_NEXTAUTH_SECRET`, `LANGFUSE_SALT`, `LANGFUSE_ENCRYPTION_KEY`, `LANGFUSE_POSTGRES_PASSWORD`, `LANGFUSE_CLICKHOUSE_PASSWORD`, `LANGFUSE_REDIS_AUTH`, `LANGFUSE_MINIO_ROOT_PASSWORD`, `LANGFUSE_INIT_PROJECT_PUBLIC_KEY`, `LANGFUSE_INIT_PROJECT_SECRET_KEY`, and `LANGFUSE_INIT_USER_PASSWORD`) come from `.env`. No model weights are stored in the agent image.

## Domain

| | |
|---|---|
| **Project** | Clinical Companion |
| **ID** | VD-001 |
| **Authors** | Daniel Tejada, Elizeth Castellanos, John Guerrero |
| **Version** | 1.5 |
| **View** | Information |
| **Model** | Domain |

A session owns the thread. Diagnosis, a dose, medication or treatment language, and a complete BMI reading stop in middleware before the model. A habit answer cites the source file and page, plus web links that survived the snippet filter. A refusal does not cite those sources. A question the knowledge PDFs and the allowed health sites do not cover gets a fixed reply and is not filled from model memory.

```mermaid
classDiagram
direction LR
class Session {
  threadId
  owner Companion
}
class Query {
  text
  owner End user
}
class Message {
  text
  owner End user or system
}
class BmiReading {
  value
  category
  owner BmiTool
}
class Knowledge {
  pdfs
  owner Companion
}
class Passage {
  source
  page
  text
  owner Knowledge search
}
class PageQuote {
  english answer
  owner Companion agent
}
class WebSource {
  title
  url
  owner Tavily
}
class WebCitation {
  links
  owner Tavily guardrail
}
Session "1" --> "*" Query : queries
Session "1" --> "*" Message : messages
Query ..> BmiReading : optional
Message ..> PageQuote : cites
Message ..> WebCitation : cites
PageQuote --> Passage : anchors
Passage --> Knowledge : belongs to
WebCitation --> WebSource : links
```

![Clinical Companion — domain model](./assets/domain_model.png)

| Concept | Owner | Holds |
| --- | --- | --- |
| Session | Companion | `threadId` for the in-memory checkpointer. Open WebUI may send `X-Session-Id`. Without it, each completion uses a new thread |
| Query | End user | The latest human message |
| Message | End user or the system | Chat transcript returned to `/v1/chat/completions` |
| Knowledge | Companion | Every PDF in `agent/knowledge`, indexed into Weaviate collection `Pilares` before the agent is healthy |
| Passage | Knowledge search | Source file, page number, and text. Up to four passages |
| PageQuote | Companion agent | English answer plus a `### Reference` footer of source files and pages |
| WebSource | Tavily | Title, URL, and snippet that survived the result filter |
| WebCitation | Tavily guardrail | `### Sources` footer of markdown links for the sources that remain |
| BmiReading | BmiTool | Value and category (`underweight`, and the bands above it) when kilograms and centimeters or meters are both present |

## Components

| | |
|---|---|
| **Project** | Clinical Companion |
| **ID** | VF-001 |
| **Authors** | Daniel Tejada, Elizeth Castellanos, John Guerrero |
| **Version** | 1.5 |
| **View** | C4 — Component |
| **Model** | Components inside the agent container |

```mermaid
C4Component
title Components — agent container
Container_Boundary(agent, "Agent") {
  Component(api, "Companion API", "FastAPI", "GET /health. GET /v1/models and POST /v1/chat/completions")
  Component(authn, "Token check", "PyJWT", "HS256. Requires sub, role, permissions, exp, iat")
  Component(filter, "Content filter", "before_agent", "Diagnosis, dose, treatment, or a complete BMI reading. Clears citations. No model call")
  Component(pii, "PII middleware", "PIIMiddleware", "Redacts email and phone. Masks credit cards. Input, output, and tool results")
  Component(scope, "Scope check", "before_model", "Greeting, in-scope health, or a fixed refusal")
  Component(book, "Knowledge search", "Weaviate", "Up to four passages tagged with source file and page, graded in code")
  Component(web, "Web search", "Tavily", "Allowed health domains when coverage is thin or missing")
  Component(tavilyGuard, "Snippet filter", "guard_tavily_results", "Drops injection lines, doses, and medication sentences")
  Component(cite, "Citations", "after_agent", "Appends source files, pages, and kept web links only for a habit answer")
  Component(safety, "Safety check", "after_agent", "SAFE or UNSAFE. An unsafe reply becomes the habit boundary")
  Component(memory, "Session memory", "MemorySaver", "In-process checkpoint keyed by thread id")
}
System_Ext(hf, "Hugging Face", "LLM")
System_Ext(tavily, "Tavily", "Web search")
Rel(api, authn, "Checks the bearer token")
Rel(api, memory, "Loads the thread")
Rel(api, filter, "Starts the agent")
Rel(filter, pii, "Continues")
Rel(pii, scope, "Redacted messages")
Rel(scope, book, "In scope")
Rel(scope, hf, "GREETING, IN_SCOPE, or OUT_OF_SCOPE")
Rel(book, web, "Barely or miss")
Rel(web, tavily, "include_domains")
Rel(web, tavilyGuard, "Results")
Rel(tavilyGuard, cite, "Kept links")
Rel(book, cite, "Page reference")
Rel(cite, safety, "Cited reply")
Rel(safety, hf, "SAFE or UNSAFE")
```

![Clinical Companion — components](./assets/c4-component.png)

| Capability | Responsibility |
| --- | --- |
| Open WebUI | Chat channel. Calls the agent at `/v1` and signs in through RBAC once at container start |
| RBAC | Issues the admin JWT used as the chat client's API key. Stores users in sqlite |
| Companion API | OpenAI-compatible chat completion. Drops route labels so they are never shown as the answer. When both Langfuse keys are set, the turn is traced with the thread id and the JWT subject. Pytest does not export traces |
| Session memory | Keeps the thread in process. A missing `X-Session-Id` starts a new thread so a full history replay is not appended twice |
| Content filter | Diagnosis language returns the fixed refusal. A dose, including "dosis" or a quantity such as "500 mg", medication, or treatment language returns the habit boundary and clears any stored citations. A complete height and weight returns the BMI reading. None of these call the model or search |
| PII middleware | Redacts emails and phone numbers and masks credit cards on the user message, the tool results, and the assistant reply. URLs stay so source links remain |
| Scope check | Greeting returns a fixed introduction. Diet, exercise, healthy habits, and related wellbeing continue. Anything else returns a fixed refusal and does not search |
| Knowledge search | Vector search over every PDF in `agent/knowledge`. Returns up to four `{file}, page N:` passages with distance. Explained coverage answers from those passages only |
| Web search | Runs only for barely or miss. Tavily is limited to the allowed health domains |
| Snippet filter | Drops lines that try to override the agent and sentences that name a dose or a medication. Cites only sources that still have text |
| Citations | Code appends the source file and page for each passage, plus the kept links, only when the reply is a habit answer. A fixed refusal, a BMI reading, or a model-written decline ("cannot provide medical advice", "recommend specific dosages", "consult a healthcare", "contact a clinician") is returned without Reference or Sources. A general-knowledge disclaimer is removed when sources were used. If knowledge misses and Tavily returns nothing usable, the reply says the topic is not covered |
| Safety check | Asks the model for SAFE or UNSAFE. An unsafe reply is replaced with the habit boundary. Fixed refusals, the introduction, the not-covered reply, and BMI readings skip this call |
| BMI tool | Reads kilograms and centimeters or meters from the question. Returns the value and category and stops |
| Hugging Face LLM | Chat completions for the scope check, the evidence answer, and the safety check. Default model `Qwen/Qwen3-4B-Instruct-2507` |

**This build:** retrieval and citations run in code, web search is limited to the allowed health sites, and there is no general-knowledge fallback. One BMI reading and the fixed refusals stay. Every PDF in `agent/knowledge` is indexed before the agent serves chat. A human review queue is later work.

### Guardrails and reasoning

Guardrails run in this order. The model does not choose the search, and it may write only from the evidence for this turn.

```mermaid
flowchart TD
  question[Latest human message] --> filter[Content filter]
  filter -->|diagnosis| refusal[Fixed refusal]
  filter -->|dose medication or treatment| habit[Habit boundary]
  filter -->|height and weight| bmi[BMI reading]
  filter -->|continue| pii[Redact email phone and card]
  pii --> scope[Scope check]
  scope -->|greeting| intro[Fixed introduction]
  scope -->|out of scope| outside[Fixed out of scope]
  scope -->|in scope| search[Search knowledge PDFs]
  search --> grade{Coverage}
  grade -->|explained| bookOnly[PDF passages only]
  grade -->|barely| both[PDF passages and filtered web]
  grade -->|miss| webOnly[Filtered web only]
  webOnly --> covered{Any kept source}
  covered -->|no| notCovered[Topic not covered]
  covered -->|yes| webEvidence[Web evidence]
  bookOnly --> answer[Answer only from this evidence]
  both --> answer
  webEvidence --> answer
  answer --> attach{Cite this reply}
  attach -->|fixed reply or a decline| plain[No sources]
  attach -->|habit answer| cited[Reference and Sources]
  plain --> safety[Safety check]
  cited --> safety
  safety -->|UNSAFE| replaced[Replace with habit boundary]
  safety -->|SAFE or skipped| reply[Reply]
  refusal --> reply
  habit --> reply
  bmi --> reply
  intro --> reply
  outside --> reply
  notCovered --> reply
  replaced --> reply
```

![Clinical Companion — companion graph](./assets/companion-graph.png)

A streaming chat sends "Reviewing your question…" before this graph runs, then clears that line when the reply is ready.

The content filter, the scope check, the coverage grade, the snippet filter, the citation rule, and the safety check are the guardrails. Diagnosis stops with the fixed refusal. A dose, a medication request, or a treatment request stops with the habit boundary, and any citation block already stored for the thread is cleared. A greeting, an off-topic question, and a topic with no kept source also stop on a fixed reply and do not search further.

An in-scope question is graded against the knowledge PDFs. Explained coverage answers from those passages only. Barely coverage adds a filtered search of the allowed health sites. A miss uses that web search alone, or the not-covered reply when nothing usable remains. The model then writes from that evidence message. It does not add facts from memory, name a medication, or state a dose.

Citations are attached after that draft and before the safety check. A habit answer gets `### Reference` and `### Sources`. A decline does not. If the safety check marks the reply unsafe, the whole message, sources included, is replaced with the habit boundary.

## Deployment

| | |
|---|---|
| **Project** | Clinical Companion |
| **ID** | VA-001 |
| **Authors** | Daniel Tejada, Elizeth Castellanos, John Guerrero |
| **Version** | 1.3 |
| **View** | C4 — Deployment |
| **Model** | Deployment |

```mermaid
C4Deployment
title Deployment — local Docker Compose
Deployment_Node(browser, "User browser", "device") {
  Container(page, "Chat page", "browser", "Open WebUI")
}
Deployment_Node(docker, "Docker host", "Compose project clinical-companion") {
  Container(ui, "open-webui", "port 3000 to 8080", "clinical-companion-ui")
  Container(agent, "agent", "port 8000", "clinical-companion-agent. Knowledge PDFs in the image")
  Container(rbac, "rbac", "port 8001 to 8000", "clinical-companion-rbac")
  ContainerDb(db, "rbac-data", "SQLite volume", "rbac-lab.db")
  Container(lfweb, "langfuse-web", "port 3001 to 3000", "clinical-companion-langfuse")
  Container(lfworker, "langfuse-worker", "no host port", "clinical-companion-langfuse-worker")
  ContainerDb(lfdata, "Langfuse data", "four volumes", "Postgres, ClickHouse, Redis, MinIO")
}
Deployment_Node(hfnode, "Hugging Face", "external HTTPS") {
  Container(llm, "Inference API", "HF_MODEL", "Qwen/Qwen3-4B-Instruct-2507 by default")
}
Deployment_Node(tavnode, "Tavily", "external HTTPS") {
  Container(search, "Search API", "TAVILY_API_KEY", "advanced depth, five results")
}
Rel(page, ui, "HTTPS")
Rel(ui, agent, "HTTP /v1")
Rel(ui, rbac, "HTTP /auth/login")
Rel(rbac, db, "file")
Rel(agent, llm, "HTTPS")
Rel(agent, search, "HTTPS")
Rel(agent, lfweb, "HTTP traces")
Rel(lfweb, lfdata, "reads and writes")
Rel(lfworker, lfdata, "reads and writes")
```

![Clinical Companion — deployment](./assets/c4-deployment.png)

| Node / zone | What runs |
| --- | --- |
| User browser | The chat page served by Open WebUI |
| Docker host, Open WebUI (`clinical-companion-ui`, host port 3000) | Chat UI. Depends on a healthy agent and a healthy RBAC |
| Docker host, Agent index (`clinical-companion-agent-index`) | Indexes every PDF in `agent/knowledge` into Weaviate once per corpus, then exits. A matching fingerprint skips the embed |
| Docker host, Agent (`clinical-companion-agent`, host port 8000) | FastAPI, the LangGraph companion, in-memory session state, and the knowledge PDFs. Starts after the index container exits and checks that index again before `/health` succeeds. Waits until Langfuse web is healthy |
| Docker host, RBAC (`clinical-companion-rbac`, host port 8001) | Identity service. Seeds the admin user into sqlite on `rbac-data` |
| Docker host, Langfuse web (`clinical-companion-langfuse`, host port 3001) | Trace UI. The team opens http://localhost:3001. Open WebUI uses one admin JWT, so the Langfuse user is that JWT `sub`. The session id is `X-Session-Id`, or a new thread id when that header is absent |
| Docker host, Langfuse worker (`clinical-companion-langfuse-worker`) | Writes queued traces. No host port |
| Docker host, Langfuse data | Postgres, ClickHouse, Redis, and MinIO volumes. Not published on the host |
| Hugging Face (external) | LLM inference |
| Tavily (external) | Web search. Required to start the agent service |

On OrbStack, Compose domains are `https://<service>.clinical-companion.orb.local`. Host ports still work.

## Diagram boards

| View | Figure | Editable board |
| --- | --- | --- |
| Context | [c4-context.png](./assets/c4-context.png) | [Lucidchart](https://lucid.app/lucidchart/c43c377c-f1ff-4ab4-b476-242ce4b568d9/edit) |
| Containers | [c4-container.png](./assets/c4-container.png) | Mermaid on this page |
| Domain | [domain_model.png](./assets/domain_model.png) | Mermaid on this page |
| Components | [c4-component.png](./assets/c4-component.png) | Mermaid on this page |
| Guardrails and reasoning | [companion-graph.png](./assets/companion-graph.png) | Mermaid on this page |
| Deployment | [c4-deployment.png](./assets/c4-deployment.png) | Mermaid on this page |
