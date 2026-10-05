# Architecture vision

Who uses the running companion, which containers and components exist, and where they run. This version matches `FinalProject/app` as of 2026-10-05.

The companion is a LangGraph inside the agent container. A keyword guard runs first. A safe message is classified without a model call. A knowledge question searches the ebook once, then the public web, then answers from general knowledge. BMI is a deterministic reading and does not continue into search.

C4 diagrams below are the context, container, and component views. The graph flowchart is the code-level path. Mermaid in this page is the source. PNGs in `assets/` are the figures. The context view also has a Lucidchart board. There is no Figma file for this wiki.

## Context

| | |
|---|---|
| **Project** | Clinical Companion |
| **ID** | VC-001 |
| **Authors** | Daniel Tejada, Elizeth Castellanos, John Guerrero |
| **Version** | 1.3 |
| **View** | C4 — System context |
| **Model** | Context |

The end user reaches the companion through the browser. Hugging Face and Tavily stay outside the system. The ebook PDF stays inside the agent container. Login is issued by RBAC, which is inside Clinical Companion, not an external identity provider.

```mermaid
C4Context
title System context — Clinical Companion
Person(user, "End user", "Asks about diet, exercise, sleep, habits, or BMI")
System(companion, "Clinical Companion", "Refuses diagnosis and treatment. Answers from the ebook, the web, or general knowledge")
System_Ext(hf, "Hugging Face Inference", "LLM completions for greetings, search planning, grading, and answers")
System_Ext(tavily, "Tavily", "Public web search when the ebook does not cover the question")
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
| End user | Web chat | Request a diagnosis, a medication, or a treatment plan. The companion refuses and records the question |

| External system | Relationship |
| --- | --- |
| LLM inference (Hugging Face) | Greetings, the Spanish search plan, the passage grade, the book answer, the web answer, and the general-knowledge answer call the model. The guard, the classifier, a BMI reading, and both refusals do not |
| Tavily | Called only after the ebook grade is a miss. Returns up to five sources. The answer lists those links |

Open WebUI itself has `WEBUI_AUTH` off. It signs in to RBAC once at start and sends that JWT as `OPENAI_API_KEY`. A separate login view and user home are specified in the repo backlog and are not containers in this Compose stack.

## Containers

| | |
|---|---|
| **Project** | Clinical Companion |
| **ID** | VB-001 |
| **Authors** | Daniel Tejada, Elizeth Castellanos, John Guerrero |
| **Version** | 1.0 |
| **View** | C4 — Container |
| **Model** | Containers |

```mermaid
C4Container
title Containers — Clinical Companion
Person(user, "End user", "Uses the web chat")
System_Ext(hf, "Hugging Face Inference", "Default model Qwen/Qwen2.5-72B-Instruct")
System_Ext(tavily, "Tavily", "Advanced search, up to five results")
Container_Boundary(host, "Docker Compose clinical-companion") {
  Container(ui, "Open WebUI", "v0.11.3, port 3000", "Chat page. Signs in to RBAC at start and calls the agent as an OpenAI API")
  Container(agent, "Agent", "FastAPI and LangGraph, port 8000", "Verifies the JWT, runs the graph, holds the ebook and in-memory threads")
  Container(rbac, "RBAC", "fastapi_rbac, port 8001", "Username and password login. Issues an HS256 JWT with sub, role, and permissions")
  ContainerDb(db, "Identity store", "SQLite on volume rbac-data", "Users, roles, and password hashes")
}
Rel(user, ui, "Uses", "browser")
Rel(ui, rbac, "POST /auth/login at start", "HTTP")
Rel(ui, agent, "POST /v1/chat/completions", "HTTP, Bearer JWT")
Rel(rbac, db, "Reads and writes")
Rel(agent, hf, "complete()", "HTTPS")
Rel(agent, tavily, "search()", "HTTPS")
```

![Clinical Companion — containers](./assets/c4-container.png)

The agent does not call RBAC on each chat request. Both services share `JWT_SECRET`. `/health` on the agent and on RBAC is public. `/v1/models` and `/v1/chat/completions` require a bearer token with `sub`, `role`, `permissions`, `exp`, and `iat`.

`HF_TOKEN`, `JWT_SECRET`, `ADMIN_PASSWORD`, and `TAVILY_API_KEY` come from `.env`. No model weights are stored in the agent image.

## Domain

| | |
|---|---|
| **Project** | Clinical Companion |
| **ID** | VD-001 |
| **Authors** | Daniel Tejada, Elizeth Castellanos, John Guerrero |
| **Version** | 1.3 |
| **View** | Information |
| **Model** | Domain |

A session owns the thread. A query is classified before any search. A BMI reading is its own reply. A book answer cites pages. A web answer cites links. A refusal records the question. A general-knowledge answer is labeled as such and has no citation.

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
class Route {
  label
  owner RouterAgent
}
class Message {
  text
  owner End user or system
}
class Issue {
  question
  owner DangerousAgent or HabitBoundaryAgent
}
class BmiReading {
  value
  category
  owner BmiTool
}
class Ebook {
  title
  owner Companion
}
class Passage {
  page
  text
  owner BookIndex
}
class PageQuote {
  english answer
  owner RagAgent
}
class WebSource {
  title
  url
  owner Tavily
}
class WebCitation {
  links
  owner WebSearchAgent
}
Session "1" --> "*" Query : queries
Session "1" --> "*" Message : messages
Query --> Route : classified
Query ..> BmiReading : optional
Message ..> Issue : records on refusal
Message ..> PageQuote : cites
Message ..> WebCitation : cites
PageQuote --> Passage : anchors
Passage --> Ebook : belongs to
WebCitation --> WebSource : links
```

![Clinical Companion — domain model](./assets/domain_model.png)

| Concept | Owner | Holds |
| --- | --- | --- |
| Session | Companion | `threadId` for the in-memory checkpointer. Open WebUI may send `X-Session-Id`. Without it, each completion uses a new thread |
| Query | End user | The latest human message |
| Message | End user or the system | Chat transcript returned to `/v1/chat/completions` |
| Route | RouterAgent | Guard: `DANGEROUS`, `TREATMENT`, or `SAFE`. Then `SMALLTALK`, `BMI`, or `KNOWLEDGE` |
| Coverage | RagAgent | `SUFFICIENT` or `MISS` after one ebook search |
| Issue | DangerousAgent or HabitBoundaryAgent | The question that was refused |
| Ebook | Companion | `ebook_pilares_DrCarlosJaramillo_V2.pdf` |
| Passage | BookIndex | Page number and text. Up to four passages |
| PageQuote | RagAgent | English answer plus a `### Reference` footer of book pages |
| WebSource | Tavily | Title, URL, and snippet |
| WebCitation | WebSearchAgent | `### Sources` footer of markdown links |
| BmiReading | BmiTool | Value and category (`underweight`, and the bands above it) when kilograms and centimeters or meters are both present |

## Components

| | |
|---|---|
| **Project** | Clinical Companion |
| **ID** | VF-001 |
| **Authors** | Daniel Tejada, Elizeth Castellanos, John Guerrero |
| **Version** | 1.3 |
| **View** | C4 — Component |
| **Model** | Components inside the agent container |

```mermaid
C4Component
title Components — agent container
Container_Boundary(agent, "Agent") {
  Component(api, "Companion API", "FastAPI", "GET /health. GET /v1/models and POST /v1/chat/completions")
  Component(authn, "Token check", "PyJWT", "HS256. Requires sub, role, permissions, exp, iat")
  Component(guard, "Guardrail", "keyword lists", "DANGEROUS, TREATMENT, or SAFE. No model call")
  Component(refuse, "Dangerous agent", "fixed refusal", "Diagnosis requests. Records the question")
  Component(habits, "Habit boundary", "fixed refusal", "Medication and treatment. Offers lifestyle habits only")
  Component(classify, "Classifier", "rules", "SMALLTALK, BMI, or KNOWLEDGE. No model call")
  Component(talk, "Small talk", "LLM", "Greeting, or a request for the missing weight and height")
  Component(bmi, "BMI tool", "deterministic", "Own reply, then stop. Does not search the book")
  Component(rag, "RAG agent", "LLM and BookIndex", "Spanish keywords, one search, grade, English answer and page reference")
  Component(book, "Book index", "PyPDFLoader", "Word-overlap search. Chunks of 1024 with overlap 256")
  Component(web, "Web search agent", "Tavily and LLM", "Search, then an answer with source links")
  Component(general, "General agent", "LLM", "Labels the reply as general knowledge, not a citation")
  Component(memory, "Session memory", "MemorySaver", "In-process checkpoint keyed by thread id")
}
System_Ext(hf, "Hugging Face", "LLM")
System_Ext(tavily, "Tavily", "Web search")
Rel(api, authn, "Checks the bearer token")
Rel(api, memory, "Loads the thread")
Rel(api, guard, "Starts the graph")
Rel(guard, refuse, "DANGEROUS")
Rel(guard, habits, "TREATMENT")
Rel(guard, classify, "SAFE")
Rel(classify, talk, "SMALLTALK")
Rel(classify, bmi, "BMI")
Rel(classify, rag, "KNOWLEDGE")
Rel(rag, book, "Searches once")
Rel(rag, web, "MISS")
Rel(web, general, "No sources")
Rel(talk, hf, "complete")
Rel(rag, hf, "plan, grade, answer")
Rel(web, tavily, "search")
Rel(web, hf, "answer")
Rel(general, hf, "complete")
```

![Clinical Companion — components](./assets/c4-component.png)

| Capability | Responsibility |
| --- | --- |
| Open WebUI | Chat channel. Calls the agent at `/v1` and signs in through RBAC once at container start |
| RBAC | Issues the admin JWT used as the chat client's API key. Stores users in sqlite |
| Companion API | OpenAI-compatible chat completion. Drops route labels so they are never shown as the answer |
| Session memory | Keeps the thread in process. A missing `X-Session-Id` starts a new thread so a full history replay is not appended twice |
| Guardrail | Diagnosis language goes to the dangerous agent. Medication or treatment language goes to the habit boundary. Everything else is safe |
| Classifier | A complete height-and-weight reading goes to BMI. A greeting, or a BMI ask without both measurements, goes to small talk. Every other safe question goes to the book |
| Small talk | Short greeting, or a request for kilograms and centimeters or meters. Does not estimate the numbers |
| Dangerous agent | Fixed refusal. Appends the question to `issues`. Does not call the model |
| Habit boundary | Fixed refusal of medication and treatment, plus an offer to discuss sleep, movement, and eating patterns. Records the question. Does not call the model |
| RAG agent | Plans Spanish keywords, searches the ebook once, grades the passages, and writes an English answer with a page reference when the grade is sufficient |
| Book index | Word-overlap search over the ebook. Returns up to four `page N:` passages |
| Web search agent | Asks Tavily with the user's question. Writes an answer from those sources and appends the links. Does not name a medication, a dose, or a regimen |
| General agent | Used when Tavily returns nothing. Says the answer is general knowledge, not a book or web citation |
| BMI tool | Reads kilograms and centimeters or meters from the question. Returns the value and category and stops |
| Hugging Face LLM | `complete()` for small talk, the search plan, the grade, the book answer, the web answer, and general knowledge. Default model `Qwen/Qwen2.5-72B-Instruct` |

**This build:** one ebook, one web-search fallback, one general-knowledge fallback, one BMI reading, and two recorded refusals. Additional knowledge bases, a vector index, and a human review queue are later work.

### Graph

```mermaid
flowchart TD
  start([Latest human message]) --> guard{Guardrail}
  guard -->|DANGEROUS| refuse[Dangerous agent]
  guard -->|TREATMENT| habits[Habit boundary]
  guard -->|SAFE| classify{Classifier}
  classify -->|SMALLTALK| smalltalk[Small talk]
  classify -->|BMI| bmi[BMI tool]
  classify -->|KNOWLEDGE| search[Plan keywords and search the ebook]
  search --> grade{Grade passages}
  grade -->|SUFFICIENT| bookAnswer[Book answer and page reference]
  grade -->|MISS| web[Tavily search]
  web -->|sources| webAnswer[Web answer and source links]
  web -->|none| general[General knowledge]
  refuse --> stop([Reply])
  habits --> stop
  smalltalk --> stop
  bmi --> stop
  bookAnswer --> stop
  webAnswer --> stop
  general --> stop
```

![Clinical Companion — companion graph](./assets/companion-graph.png)

## Deployment

| | |
|---|---|
| **Project** | Clinical Companion |
| **ID** | VA-001 |
| **Authors** | Daniel Tejada, Elizeth Castellanos, John Guerrero |
| **Version** | 1.2 |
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
  Container(agent, "agent", "port 8000", "clinical-companion-agent. Ebook in the image")
  Container(rbac, "rbac", "port 8001 to 8000", "clinical-companion-rbac")
  ContainerDb(db, "rbac-data", "SQLite volume", "rbac-lab.db")
}
Deployment_Node(hfnode, "Hugging Face", "external HTTPS") {
  Container(llm, "Inference API", "HF_MODEL", "Qwen/Qwen2.5-72B-Instruct by default")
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
```

![Clinical Companion — deployment](./assets/c4-deployment.png)

| Node / zone | What runs |
| --- | --- |
| User browser | The chat page served by Open WebUI |
| Docker host, Open WebUI (`clinical-companion-ui`, host port 3000) | Chat UI. Depends on a healthy agent and a healthy RBAC |
| Docker host, Agent (`clinical-companion-agent`, host port 8000) | FastAPI, the LangGraph companion, in-memory session state, and the ebook PDF |
| Docker host, RBAC (`clinical-companion-rbac`, host port 8001) | Identity service. Seeds the admin user into sqlite on `rbac-data` |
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
| Graph | [companion-graph.png](./assets/companion-graph.png) | Mermaid on this page |
| Deployment | [c4-deployment.png](./assets/c4-deployment.png) | Mermaid on this page |
