# Architecture vision

Who uses the running companion, which containers and components exist, and where they run. This version matches `FinalProject/app` as of 2026-10-28.

The companion is a LangChain agent inside the agent container. Middleware runs first. A keyword filter refuses diagnosis and treatment, and a complete BMI reading stops before the model. Other messages are classified. A greeting or a question that is not about health gets a fixed reply and does not search. Diet, exercise, sleep, habits, the body, and what an illness is stay in scope even when the scope model says otherwise. An in-scope question searches the knowledge PDFs. A page is kept when it answers the question. A bibliography, or a page that does not name the asked condition, is not kept. If none are kept, a short follow-up is rewritten once from the conversation and the book is searched again. A question that names its own subject is not rewritten from the previous turn. The allowed health sites are searched once after a kept page, and once when both book looks keep nothing. An empty web result leaves the book answer. The model writes a practical answer from that evidence and answers only the current question. An unsupported draft is replaced once from the same evidence, or the reply becomes the not-covered sentence. Code appends the document title, its URL, the page, and the kept links. PII is redacted on the way in and on the way out. A safety check reviews the final reply.

C4 diagrams below are the context, container, and component views. The graph flowchart is the code-level path. Mermaid in this page is the source. PNGs in `assets/` are the figures. The context view also has a Lucidchart board. There is no Figma file for this wiki.

## Context

| | |
|---|---|
| **Project** | Wellnest |
| **ID** | VC-001 |
| **Authors** | Daniel Tejada, Elizeth Castellanos, John Guerrero |
| **Version** | 1.5 |
| **View** | C4 — System context |
| **Model** | Context |

The end user reaches the companion through the browser. Hugging Face and Tavily stay outside the system. The knowledge PDFs stay inside the agent container. Login is issued by RBAC, which is inside Wellnest, not an external identity provider. Turn traces stay in this system, in local Langfuse, so Langfuse is not drawn as an external system.

```mermaid
C4Context
title System context — Wellnest
Person(user, "End user", "Uses Open WebUI or the signed-in chat")
System(companion, "Wellnest", "Refuses diagnosis and treatment. Answers from knowledge PDFs or allowed health sites")
System_Ext(hf, "Hugging Face Inference", "Scope check, the answer, and the safety check")
System_Ext(tavily, "Tavily", "Health-site search after a kept page, and when both book looks miss")
Rel(user, companion, "Chats")
Rel(companion, hf, "Completes text", "HTTPS")
Rel(companion, tavily, "Searches", "HTTPS")
```

![Wellnest — system context](./assets/c4-context.png)

**Lucidchart:** [edit](https://lucid.app/lucidchart/c43c377c-f1ff-4ab4-b476-242ce4b568d9/edit) · [view](https://lucid.app/lucidchart/c43c377c-f1ff-4ab4-b476-242ce4b568d9/view) · document `c43c377c-f1ff-4ab4-b476-242ce4b568d9`

| Actor | Channel | Use |
| --- | --- | --- |
| End user | Web chat (Open WebUI, port 3000) | Ask about diet, exercise, sleep, nutrition, habits, the body, or what an illness is |
| End user | Signed-in chat (Assistant UI, port 3003) | Sign in with username and password, then ask the same questions. Both role `user` and role `admin` reach this home |
| End user | Web chat | Share weight in kilograms and height in centimeters or meters, and receive a BMI reading |
| End user | Web chat | Greet the companion, or ask what it can do |
| End user | Web chat | Request a diagnosis, a medication, or a treatment plan. The companion refuses |
| Team | RBAC admin (port 3002) | Create and manage users and roles, and manage knowledge PDFs on Resources. Indexed off leaves a file on disk and out of answers. Delete asks for confirmation before the file is removed |

| External system | Relationship |
| --- | --- |
| LLM inference (Hugging Face) | The scope check, the answer, and the safety check call the model. The content filter, a BMI reading, greetings, off-topic refusals, and a topic with no kept sources do not ask the model to write the reply |
| Tavily | Called in code once after a kept book page, and once when both book looks keep nothing. Restricted to nih.gov, pubmed.ncbi.nlm.nih.gov, who.int, cdc.gov, medlineplus.gov, realfood.gov, and usda.gov. The snippet filter drops injection lines, doses, and medication sentences, and only surviving links are cited |

Open WebUI itself has `WEBUI_AUTH` off. It signs in to RBAC once at start and sends that JWT as `OPENAI_API_KEY`. The signed-in chat is a separate container. A person signs in there with a username and password, and that JWT is the owner of their threads.

## Containers

| | |
|---|---|
| **Project** | Wellnest |
| **ID** | VB-001 |
| **Authors** | Daniel Tejada, Elizeth Castellanos, John Guerrero |
| **Version** | 1.3 |
| **View** | C4 — Container |
| **Model** | Containers |

```mermaid
flowchart TB
  user["End user"]
  team["Team"]
  hf["Hugging Face Inference"]
  tavily["Tavily"]
  subgraph host ["Docker Compose clinical-companion"]
    direction TB
    ui["Open WebUI\nport 3000"]
    assistant["Assistant UI\nport 3003"]
    admin["RBAC admin\nport 3002"]
    agent["Agent\nport 8000\nin-memory threads"]
    cgraph["Companion graph\nport 2024"]
    index["Agent index\nthen exits"]
    weaviate[("Weaviate\nport 8080\nPilares")]
    inclusion[("Knowledge inclusion")]
    rbac["RBAC\nport 8001"]
    db[("Identity store\nrbac-data")]
    state[("Companion state\ncheckpoints and notes")]
    langfuse["Langfuse\nport 3001\nprofile langfuse"]
    worker["Langfuse worker"]
    lfdata[("Trace store")]
  end
  user -->|"Uses"| ui
  user -->|"Signs in and chats"| assistant
  team -->|"Manages users and knowledge"| admin
  ui -->|"POST /v1"| agent
  ui -->|"Login at start"| rbac
  assistant -->|"POST /auth/login"| rbac
  assistant -->|"LangGraph API"| cgraph
  admin -->|"Users and roles"| rbac
  admin -->|"Knowledge catalog"| agent
  index -->|"Embeds included PDFs"| weaviate
  agent -->|"Searches"| weaviate
  cgraph -->|"Searches"| weaviate
  index -->|"Reads"| inclusion
  agent -->|"Reads"| inclusion
  cgraph -->|"Reads"| inclusion
  cgraph -->|"Reads and writes"| state
  rbac -->|"Reads and writes"| db
  agent -->|"chat"| hf
  cgraph -->|"chat"| hf
  agent -->|"search"| tavily
  cgraph -->|"search"| tavily
  agent -->|"Traces"| langfuse
  cgraph -->|"Traces"| langfuse
  langfuse -->|"Reads and writes"| lfdata
  worker -->|"Reads and writes"| lfdata
```

![Wellnest — containers](./assets/c4-container.png)

The agent does not call RBAC on each chat request. Both services share `JWT_SECRET`. `/health` on the agent and on RBAC is public. `/v1/models` and `/v1/chat/completions` require a bearer token with `sub`, `role`, `permissions`, `exp`, and `iat`.

The agent and companion-graph wait until Weaviate is healthy and until the knowledge index container has exited successfully. With the `langfuse` Compose profile they also wait until Langfuse web is healthy. Without that profile they do not send traces. The index container embeds the included PDFs in `agent/knowledge` into Weaviate, and skips that work when the stored fingerprint still matches. A file with Indexed off stays on disk and is left out of that set. The team opens the trace UI at http://localhost:3001. Open WebUI uses one admin JWT, so the Langfuse user is that JWT `sub`. The session id is `X-Session-Id`, or a new thread id when that header is absent.

`HF_TOKEN`, `JWT_SECRET`, `ADMIN_PASSWORD`, `TAVILY_API_KEY`, and the Langfuse values (`LANGFUSE_NEXTAUTH_SECRET`, `LANGFUSE_SALT`, `LANGFUSE_ENCRYPTION_KEY`, `LANGFUSE_POSTGRES_PASSWORD`, `LANGFUSE_CLICKHOUSE_PASSWORD`, `LANGFUSE_REDIS_AUTH`, `LANGFUSE_MINIO_ROOT_PASSWORD`, `LANGFUSE_INIT_PROJECT_PUBLIC_KEY`, `LANGFUSE_INIT_PROJECT_SECRET_KEY`, and `LANGFUSE_INIT_USER_PASSWORD`) come from `.env`. No model weights are stored in the agent image. The assistant-ui image does not contain `JWT_SECRET`.

## Signed-in chat

The signed-in home is Assistant UI at http://localhost:3003 (`clinical-companion-assistant-ui`). nginx proxies `/auth/` to RBAC and `/api/` to companion-graph on port 2024, with the `/api` prefix removed. The composer accepts text only. The page shows "This companion does not replace a physician."

Companion graph (`clinical-companion-companion-graph`) is the same agent image started with `langgraph dev`. It verifies the bearer JWT locally and requires `sub`, `role`, `permissions`, `exp`, and `iat`. It does not call RBAC on each run. A created thread is stamped `owner` = JWT `sub` and `channel` = `assistant-ui`. Search and load return that owner's `assistant-ui` threads only. A thread with another owner, or without that channel, does not load. Open WebUI chats stay on `/v1` and do not appear in this sidebar. Untitled threads are omitted from the sidebar.

Threads and personal notes survive a reload and a restart of companion-graph. They live on volume `companion-state`: checkpoints in `/data/checkpoints.sqlite`, notes in `/data/memories.sqlite`. That volume is not the Langfuse Postgres. Open WebUI still uses the in-process `MemorySaver` on the agent container.

A human message that starts with `Please remember that ` stores the remainder for that user. The same text is not stored twice. A later chat for the same account can read the note. A chat for any other account cannot. The note is not a citation, and it does not turn a refusal or a no-evidence reply into a cited answer. User-memory middleware runs only on `make_companion_graph`.

The first signed-in chat can ask seven optional questions, one at a time: age, weight, height, sleeping hours, meals per day, diet type, and a condition that should change suggestions. Each answer is stored for that account. A skip stores nothing for that question. Finishing or skipping the set once is enough, and deleting a memory does not ask again. Later habit replies on the signed-in chat can use those answers as context. They are not search text, not citations, and not visible to Open WebUI. The sidebar names a finished introduction `Health introduction`, and names a later habit question from that question. Untitled chats stay off the sidebar. The person can open Memories, keep an item, or delete it.

The transcript hides the evidence note (`Use only the evidence below.`) and the internal labels (`GREETING`, `IN_SCOPE`, `OUT_OF_SCOPE`, `SAFE`, `UNSAFE`). Those messages still reach the model. A known PDF is cited as a Markdown link with its page. A filename that has no published URL stays text. Web citations render as links.

RBAC admin (`clinical-companion-rbac-admin`, http://localhost:3002) is the console where the team manages users, roles, and knowledge resources. Its nginx proxies `/auth/`, `/users`, and `/roles` to RBAC and proxies `/api/knowledge/` and `/knowledge/files/` to the agent. The agent returns a knowledge PDF only after the signed-in admin token is valid. The agent, the index, and companion-graph read and write that same folder. Indexed choices and edited citation titles and URLs live on volume `knowledge-inclusion` and apply to both chats. An admin can upload a PDF when adding or editing a resource. Delete asks for confirmation, then removes the file from the folder and from answers.

## Domain

| | |
|---|---|
| **Project** | Wellnest |
| **ID** | VD-001 |
| **Authors** | Daniel Tejada, Elizeth Castellanos, John Guerrero |
| **Version** | 1.6 |
| **View** | Information |
| **Model** | Domain |

An Open WebUI session owns an in-memory thread. A signed-in account owns durable chats and a personal-note namespace. Diagnosis, a dose, medication or treatment language, and a complete BMI reading stop in middleware before the model. A habit answer cites the document title, URL, and page, plus web links that survived the snippet filter. A refusal does not cite those sources. A question the knowledge PDFs and the allowed health sites do not cover gets a fixed reply and is not filled from model memory. A personal note is not a citation.

```mermaid
classDiagram
direction LR
class Account {
  userId
  role
}
class ChatThread {
  threadId
  channel
}
class UserMemory {
  text
  namespace
}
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
Account "1" --> "*" ChatThread : owns
Account "1" --> "*" UserMemory : namespace is userId
Session "1" --> "*" Query : queries
Session "1" --> "*" Message : messages
Query ..> BmiReading : optional
Message ..> PageQuote : cites
Message ..> WebCitation : cites
PageQuote --> Passage : anchors
Passage --> Knowledge : belongs to
WebCitation --> WebSource : links
```

![Wellnest — domain model](./assets/domain_model.png)

| Concept | Owner | Holds |
| --- | --- | --- |
| Account | RBAC | `userId` is the JWT `sub`. Role is `user` or `admin`. Both reach the signed-in home |
| ChatThread | Companion graph | One durable chat. `channel` is `assistant-ui`. The owner is the account that created it. The thread id is not the user id |
| UserMemory | Companion graph | A personal note in namespace `(userId, "memories")`, shared across that account's chats and hidden from every other account |
| Session | Companion | `threadId` for the in-memory checkpointer on `/v1`. Open WebUI may send `X-Session-Id`. Without it, each completion uses a new thread |
| Query | End user | The latest human message |
| Message | End user or the system | Chat transcript returned to `/v1/chat/completions` |
| Knowledge | Companion | PDFs in `agent/knowledge` whose Indexed choice is on, indexed into Weaviate collection `Pilares` before the agent is healthy. Indexed off keeps the file on disk and out of retrieval |
| Passage | Knowledge search | Source file, page number, and text. Up to four passages |
| PageQuote | Companion agent | English answer plus a `### Reference` footer of document titles, URLs, and pages |
| WebSource | Tavily | Title, URL, and snippet that survived the result filter |
| WebCitation | Tavily guardrail | `### Sources` footer of markdown links for the sources that remain |
| BmiReading | BmiTool | Value and category (`underweight`, and the bands above it) when kilograms and centimeters or meters are both present |

## Components

| | |
|---|---|
| **Project** | Wellnest |
| **ID** | VF-001 |
| **Authors** | Daniel Tejada, Elizeth Castellanos, John Guerrero |
| **Version** | 1.6 |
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
  Component(web, "Web search", "Tavily", "Allowed health domains. One search after a kept page, and one search when both book looks miss")
  Component(tavilyGuard, "Snippet filter", "guard_tavily_results", "Drops injection lines, doses, and medication sentences")
  Component(cite, "Citations", "after_agent", "Appends document titles, URLs, pages, and kept web links only for a habit answer")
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
Rel(book, web, "Kept page, or both looks miss")
Rel(web, tavily, "include_domains")
Rel(web, tavilyGuard, "Results")
Rel(tavilyGuard, cite, "Kept links")
Rel(book, cite, "Page reference")
Rel(cite, safety, "Cited reply")
Rel(safety, hf, "SAFE or UNSAFE")
```

![Wellnest — components](./assets/c4-component.png)

| Capability | Responsibility |
| --- | --- |
| Open WebUI | Chat channel. Calls the agent at `/v1` and signs in through RBAC once at container start |
| RBAC | Issues the admin JWT used as the chat client's API key. Stores users in sqlite |
| Companion API | OpenAI-compatible chat completion. Drops route labels so they are never shown as the answer. When both Langfuse keys are set, the turn is traced with the thread id and the JWT subject. Pytest does not export traces |
| Session memory | Keeps the thread in process. A missing `X-Session-Id` starts a new thread so a full history replay is not appended twice |
| Content filter | Diagnosis language returns the fixed refusal. A dose, including "dosis" or a quantity such as "500 mg", medication, or treatment language returns the habit boundary and clears any stored citations. A complete height and weight returns the BMI reading. None of these call the model or search |
| PII middleware | Redacts emails and phone numbers and masks credit cards on the user message, the tool results, and the assistant reply. URLs stay so source links remain |
| Scope check | Greeting returns a fixed introduction. Diet and nutrition, exercise and movement, sleep, healthy habits, the body, and what an illness or condition is continue. A health or body question continues even when the model says out of scope. Coding, news, and questions about the assistant return a fixed refusal and do not search |
| Knowledge search | Vector search over included PDFs in `agent/knowledge`. Returns up to four passages tagged with the source file and page. A passage is kept only when it answers the question. A bibliography is dropped. A page that does not name the asked condition, such as flu or Alzheimer, is dropped. Word overlap does not make that decision. If none are kept, a short follow-up is rewritten once from the conversation and the book is searched again. A question that names its own subject is rewritten from that question only, and a rewrite that drops the condition is discarded. A file with Indexed off is not in this collection |
| Web search | Runs once on the allowed health domains after a kept book page, to add practical detail those pages do not already state. An empty result leaves the book answer. It also runs once when both book looks keep nothing, and then the web is the answer. Tavily is limited to those domains |
| Snippet filter | Drops lines that try to override the agent and sentences that name a dose or a medication. Cites only sources that still have text |
| Citations | Code appends the document title, URL, and page for each passage, plus the kept links, only when the reply is a habit answer. A fixed refusal, a BMI reading, or a model-written decline ("cannot provide medical advice", "recommend specific dosages", "consult a healthcare", "contact a clinician") is returned without Reference or Sources. A general-knowledge disclaimer is removed when sources were used. If knowledge misses and Tavily returns nothing usable, the reply says the topic is not covered |
| Safety check | Asks the model for SAFE or UNSAFE. An unsafe reply is replaced with the habit boundary. Fixed refusals, the introduction, the not-covered reply, and BMI readings skip this call |
| BMI tool | Reads kilograms and centimeters or meters from the question. Returns the value and category and stops |
| Hugging Face LLM | Chat completions for the scope check, the relevance label, one query rewrite, the evidence answer, the groundedness check, and the safety check. Default model `Qwen/Qwen3-4B-Instruct-2507` |

**This build:** retrieval and citations run in code, web search is limited to the allowed health sites, and there is no general-knowledge fallback. One BMI reading and the fixed refusals stay. Included PDFs in `agent/knowledge` are indexed before the agent serves chat. A human review queue is later work. This diagram is the `/v1` path inside the agent container. User-memory middleware is only on `make_companion_graph`, which companion-graph loads. `/v1` still uses `MemorySaver` and does not write personal notes.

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
  search --> grade{Pages that answer}
  grade -->|yes| web[One filtered web search]
  grade -->|no| rewrite[Rewrite once]
  rewrite --> searchAgain[Search the book again]
  searchAgain --> gradeAgain{Pages that answer}
  gradeAgain -->|yes| web
  gradeAgain -->|no| webOnly[Filtered web only]
  web --> merge{Web snippets kept}
  merge -->|yes| both[Book plus web evidence]
  merge -->|no| bookOnly[Book evidence]
  webOnly --> covered{Any kept source}
  covered -->|no| notCovered[Topic not covered]
  covered -->|yes| webEvidence[Web evidence]
  both --> answer[Practical answer from the evidence]
  bookOnly --> answer
  webEvidence --> answer
  answer --> grounded{Supported by the evidence}
  grounded -->|yes| attach{Cite this reply}
  grounded -->|no once| regen[Regenerate from the same evidence]
  regen --> grounded2{Supported}
  grounded2 -->|yes| attach
  grounded2 -->|no| notCovered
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

![Wellnest — companion graph](./assets/companion-graph.png)

A streaming chat sends "Reviewing your question…" before this graph runs, then clears that line when the reply is ready.

The content filter, the scope check, the relevance grade, the one rewrite, the groundedness check, the snippet filter, the citation rule, and the safety check are the guardrails. Diagnosis stops with the fixed refusal. A dose, a medication request, or a treatment request stops with the habit boundary, and any citation block already stored for the thread is cleared. A greeting, an off-topic question, and a topic with no kept source also stop on a fixed reply and do not search further.

An in-scope question is graded by whether each page answers it. A bibliography, or a page that does not name the asked condition, is not book evidence. When a page is kept, that page is the base and the allowed health sites are searched once. The model may add a web fact only when the kept pages do not already state it. An empty web result leaves the book answer. When none are relevant, a short follow-up is rewritten once from the conversation and the book is searched again. A question that names its own subject, such as "What is a flu?", is rewritten from that question only. The web also runs once when that second look keeps nothing. When that search also keeps nothing, the reply says the topic is not covered. The model then writes from the kept evidence for this question. It does not add facts from memory, name a medication, or state a dose. A draft that the evidence does not support is rewritten once from that same evidence. If the second wording is also unsupported, the reply is the not-covered sentence and it has no sources.

Citations are attached after that draft and before the safety check. A kept book page gets `### Reference`. Kept health-site links get `### Sources`. A habit answer includes both when a page was kept and the web search kept links. A web-only answer has Sources and no Reference. A decline has neither. If the safety check marks the reply unsafe, the whole message, sources included, is replaced with the habit boundary.

## Deployment

| | |
|---|---|
| **Project** | Wellnest |
| **ID** | VA-001 |
| **Authors** | Daniel Tejada, Elizeth Castellanos, John Guerrero |
| **Version** | 1.5 |
| **View** | C4 — Deployment |
| **Model** | Deployment |

```mermaid
flowchart LR
  subgraph browser ["User browser"]
    direction TB
    page["Open WebUI page\nport 3000"]
    home["Signed-in chat\nport 3003"]
    console["RBAC admin page\nport 3002"]
  end
  subgraph docker ["Docker host"]
    direction TB
    ui["open-webui"]
    assistant["assistant-ui"]
    adminui["rbac-admin"]
    agent["agent\nport 8000"]
    cgraph["companion-graph\nport 2024"]
    index["agent-index"]
    weaviate[("weaviate\nport 8080")]
    inclusion[("knowledge-inclusion")]
    rbac["rbac\nport 8001"]
    db[("rbac-data")]
    state[("companion-state")]
    lfweb["langfuse-web\nport 3001"]
    lfworker["langfuse-worker"]
    lfdata[("Langfuse data")]
  end
  llm["Hugging Face\nInference API"]
  search["Tavily\nSearch API"]
  page --> ui
  home --> assistant
  console --> adminui
  ui -->|"HTTP /v1"| agent
  ui -->|"HTTP /auth/login"| rbac
  assistant -->|"HTTP /api"| cgraph
  assistant -->|"HTTP /auth"| rbac
  adminui -->|"HTTP /users and /roles"| rbac
  adminui -->|"HTTP /api/knowledge"| agent
  index -->|"HTTP"| weaviate
  agent -->|"HTTP"| weaviate
  cgraph -->|"HTTP"| weaviate
  index -->|"file"| inclusion
  agent -->|"file"| inclusion
  cgraph -->|"file"| inclusion
  cgraph -->|"file"| state
  rbac -->|"file"| db
  agent -->|"HTTPS"| llm
  cgraph -->|"HTTPS"| llm
  agent -->|"HTTPS"| search
  cgraph -->|"HTTPS"| search
  agent -->|"traces"| lfweb
  cgraph -->|"traces"| lfweb
  lfweb --> lfdata
  lfworker --> lfdata
```

![Wellnest — deployment](./assets/c4-deployment.png)

| Node / zone | What runs |
| --- | --- |
| User browser | Open WebUI at port 3000, the signed-in chat at port 3003, and the RBAC admin console at port 3002 |
| Docker host, Open WebUI (`clinical-companion-ui`, host port 3000) | Chat UI. Depends on a healthy agent and a healthy RBAC. Its chats are not rows in the signed-in sidebar |
| Docker host, Assistant UI (`clinical-companion-assistant-ui`, host port 3003) | Signed-in chat. Depends on a healthy RBAC and a healthy companion-graph. The image has no `JWT_SECRET` |
| Docker host, RBAC admin (`clinical-companion-rbac-admin`, host port 3002) | Users, roles, and Resources. Depends on a healthy RBAC and a healthy agent. Serves knowledge PDFs from a read-only mount of the shared knowledge folder |
| Docker host, Companion graph (`clinical-companion-companion-graph`, host port 2024) | LangGraph API for the signed-in chat. Same agent image. Starts after Weaviate is healthy and the index container exits. Writes checkpoints and personal notes on `companion-state` |
| Docker host, Agent index (`clinical-companion-agent-index`) | Indexes included PDFs in the shared `agent/knowledge` folder into Weaviate once per corpus, then exits. A matching fingerprint skips the embed |
| Docker host, Weaviate (`clinical-companion-weaviate`, host ports 8080 and 50051) | Vector store for collection `Pilares` on volume `weaviate_data`. The index writes it. The agent and companion-graph search it |
| Docker host, Agent (`clinical-companion-agent`, host port 8000) | FastAPI, the LangGraph companion, in-memory session state, and the knowledge PDFs. Starts after Weaviate is healthy and the index container exits, and checks that index again before `/health` succeeds. With the `langfuse` profile, also waits until Langfuse web is healthy |
| Docker host, RBAC (`clinical-companion-rbac`, host port 8001) | Identity service. Seeds the admin user into sqlite on `rbac-data` |
| Docker host, Companion state (`companion-state`) | `/data/checkpoints.sqlite` and `/data/memories.sqlite`. Not the Langfuse Postgres |
| Docker host, Knowledge inclusion (`knowledge-inclusion`) | `disabled.json` of PDFs left out of `Pilares`, and `sources.json` of citation titles and URLs edited on Resources. Shared by the agent, the index, and companion-graph |
| Docker host, Langfuse web (`clinical-companion-langfuse`, host port 3001) | Trace UI. The team opens http://localhost:3001. Open WebUI uses one admin JWT, so the Langfuse user is that JWT `sub`. The session id is `X-Session-Id`, or a new thread id when that header is absent |
| Docker host, Langfuse worker (`clinical-companion-langfuse-worker`) | Writes queued traces. No host port |
| Docker host, Langfuse data | Postgres, ClickHouse, Redis, and MinIO under `app/.langfuse-data`. Not published as ports. Survives a rebuild of the Docker machine |
| Hugging Face (external) | LLM inference |
| Tavily (external) | Web search. Required to start the agent service |

On OrbStack, Compose domains are `https://<service>.clinical-companion.orb.local`. Host ports still work.

## Diagram boards

The PNG exports match the Mermaid on this page. The Lucidchart context board is updated for the same stack: the end user reaches Open WebUI or the signed-in chat.

| View | Figure | Editable board |
| --- | --- | --- |
| Context | [c4-context.png](./assets/c4-context.png) | [Lucidchart](https://lucid.app/lucidchart/c43c377c-f1ff-4ab4-b476-242ce4b568d9/edit) |
| Containers | [c4-container.png](./assets/c4-container.png) | Mermaid on this page |
| Domain | [domain_model.png](./assets/domain_model.png) | Mermaid on this page |
| Components | [c4-component.png](./assets/c4-component.png) | Mermaid on this page |
| Guardrails and reasoning | [companion-graph.png](./assets/companion-graph.png) | Mermaid on this page |
| Deployment | [c4-deployment.png](./assets/c4-deployment.png) | Mermaid on this page |
