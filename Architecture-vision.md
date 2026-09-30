# Architecture vision

Who uses the system, which runtime capabilities exist, and where they run. How those capabilities are packaged is **not prescribed**. Live Lucidchart boards are the editable source; PNGs below are wiki-local copies of those models.

This version describes the running companion: a guardrail, a router, a RAG quotation from one ebook, a separate BMI reading, and a refusal that records the question. A review queue, a vector index, and separate risk models are not part of this build.

## Context

| | |
|---|---|
| **Project** | Clinical Companion |
| **ID** | VC-001 |
| **Authors** | Daniel Tejada, Elizeth Castellanos, John Guerrero |
| **Version** | 1.2 |
| **View** | Context |
| **Model** | Context |

The view shows **who** uses the system, **over which channel**, and **what stays outside**. The ebook stays inside Clinical Companion. The router, the book search, and the BMI tool do not belong in this view.

![Clinical Companion — context model](./assets/context_model.png)

**Lucidchart:** [edit](https://lucid.app/lucidchart/a06ac3ef-3230-4f0f-a421-d8658c1b63ef/edit) · [view](https://lucid.app/lucidchart/a06ac3ef-3230-4f0f-a421-d8658c1b63ef/view) · document `a06ac3ef-3230-4f0f-a421-d8658c1b63ef`

| Actor | Channel | Use |
| --- | --- | --- |
| End user | Web chat (Open WebUI) | Ask about diet, exercise, sleep, nutrition, or habits; share height and weight; greet the companion |
| End user | Web chat (Open WebUI) | Request a diagnosis or treatment. The companion refuses and keeps the question |

| External system | Relationship |
| --- | --- |
| LLM inference (Hugging Face) | Habit answers and greetings call the model. A height-and-weight reading does not. A diagnosis or treatment request does not |

## Domain

| | |
|---|---|
| **Project** | Clinical Companion |
| **ID** | VD-001 |
| **Authors** | Daniel Tejada, Elizeth Castellanos, John Guerrero |
| **Version** | 1.2 |
| **View** | Information |
| **Model** | Domain |

A session owns the messages and the flagged questions. A query is classified. A height-and-weight reading is its own reply. A book question is answered by an English quotation anchored to a page-tagged passage.

![Clinical Companion — domain model](./assets/domain_model.png)

**Lucidchart:** [edit](https://lucid.app/lucidchart/77dcdc1e-2581-4362-bd93-e477f2ea0b82/edit) · [view](https://lucid.app/lucidchart/77dcdc1e-2581-4362-bd93-e477f2ea0b82/view) · document `77dcdc1e-2581-4362-bd93-e477f2ea0b82`

| Concept | Owner | Holds |
| --- | --- | --- |
| Session | Companion | `threadId` for the checkpointer |
| Query | End user | The latest human message |
| Message | End user or the system | Chat transcript |
| Route | RouterAgent | `SMALLTALK`, `RAG`, `TOOLS`, `DANGEROUS`, or `END` |
| Issue | DangerousAgent | The question that was refused |
| Ebook | Companion | `ebook_pilares_DrCarlosJaramillo_V2.pdf` |
| Passage | BookIndex | Page number and text |
| PageQuote | RagAgent | English quotation translated from the retrieved passage |
| BmiReading | BmiTool | Value and category when height and weight are present |

## Components

| | |
|---|---|
| **Project** | Clinical Companion |
| **ID** | VF-001 |
| **Authors** | Daniel Tejada, Elizeth Castellanos, John Guerrero |
| **Version** | 1.2 |
| **View** | Functional |
| **Model** | Components |

![Clinical Companion — component model](./assets/components_model.png)

**Lucidchart:** [edit](https://lucid.app/lucidchart/85a92334-b118-465c-8676-fb68678f07c5/edit) · [view](https://lucid.app/lucidchart/85a92334-b118-465c-8676-fb68678f07c5/view) · document `85a92334-b118-465c-8676-fb68678f07c5`

| Capability | Responsibility |
| --- | --- |
| Open WebUI | Chat channel. Calls the companion at `/v1` and signs in through RBAC |
| RBAC | Issues the admin identity used to start the chat |
| Companion API | OpenAI-compatible chat completion for one thread |
| Session memory | Keeps messages, retrieved passages, and flagged questions for the thread |
| Guardrail | Sends diagnosis or treatment language to the dangerous agent, height and weight to the tools agent, habit text to the RAG agent, and everything else to the router |
| Router | Asks the model for one label. An unknown label is treated as dangerous |
| Small talk | Short greeting or farewell |
| Dangerous agent | Fixed refusal. Appends the question to `issues`. Does not call the model |
| RAG agent | Plans Spanish keywords, searches the ebook, grades the passages, and may search once more, then writes an English quotation from the best passage |
| Tools agent | Runs BMI and later tools. Writes the reading as its own reply, then continues to the RAG agent when the question also needs the book |
| Book index | Word-overlap search over the ebook. Returns up to four `page N:` passages |
| BMI tool | Reads kilograms and centimeters or meters from the question. The tools agent returns the reading |
| Hugging Face LLM | `complete()` for routing, small talk, the search plan, the grade, and the answer |

**This build:** one ebook, one BMI reading, and a recorded refusal. Additional knowledge bases, a vector index, and a human review queue are later work.

## Deployment

| | |
|---|---|
| **Project** | Clinical Companion |
| **ID** | VA-001 |
| **Authors** | Daniel Tejada, Elizeth Castellanos, John Guerrero |
| **Version** | 1.1 |
| **View** | Allocation / Deployment |
| **Model** | Deployment |

![Clinical Companion — deployment model](./assets/deployment-model.png)

**Lucidchart:** [edit](https://lucid.app/lucidchart/9e18c668-45ad-451f-ae6e-ee2020969e61/edit) · [view](https://lucid.app/lucidchart/9e18c668-45ad-451f-ae6e-ee2020969e61/view) · document `9e18c668-45ad-451f-ae6e-ee2020969e61`

| Node / zone | What runs |
| --- | --- |
| User browser | The chat page served by Open WebUI |
| Docker host, Open WebUI (`clinical-companion-ui`, port 3000) | Chat UI. Depends on a healthy agent and RBAC |
| Docker host, Agent (`clinical-companion-agent`, port 8000) | FastAPI, the LangGraph companion, in-memory session state, and the ebook PDF |
| Docker host, RBAC (`clinical-companion-rbac`, port 8001) | Identity service and its sqlite volume |
| Hugging Face (external) | LLM inference. Default model `Qwen/Qwen2.5-72B-Instruct` |

## Related Lucid boards

| View | Lucidchart |
| --- | --- |
| Context | [edit](https://lucid.app/lucidchart/a06ac3ef-3230-4f0f-a421-d8658c1b63ef/edit) · [view](https://lucid.app/lucidchart/a06ac3ef-3230-4f0f-a421-d8658c1b63ef/view) |
| Domain | [edit](https://lucid.app/lucidchart/77dcdc1e-2581-4362-bd93-e477f2ea0b82/edit) · [view](https://lucid.app/lucidchart/77dcdc1e-2581-4362-bd93-e477f2ea0b82/view) |
| Components | [edit](https://lucid.app/lucidchart/85a92334-b118-465c-8676-fb68678f07c5/edit) · [view](https://lucid.app/lucidchart/85a92334-b118-465c-8676-fb68678f07c5/view) |
| Deployment | [edit](https://lucid.app/lucidchart/9e18c668-45ad-451f-ae6e-ee2020969e61/edit) · [view](https://lucid.app/lucidchart/9e18c668-45ad-451f-ae6e-ee2020969e61/view) |
