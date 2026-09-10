# Architecture vision

Who uses the system, which runtime capabilities exist, and where they run. How those capabilities are packaged is **not prescribed**. Live Lucidchart boards are the editable source; PNGs below are wiki-local copies of those models.

## Context

| | |
|---|---|
| **Project** | Clinical Companion |
| **ID** | VC-001 |
| **Authors** | Daniel Tejada, Elizeth Castellanos, John Guerrero |
| **Version** | 1.0 |
| **View** | Context |
| **Model** | Context (UML use cases) |

This view must make evident **who** uses the system, **over which channel**, and **what stays outside** (LLM, vector index, specialized models, knowledge bases). The interior (router, ReAct, evaluator) **does not** belong here.

UML use-case diagram: stick figures = human actors; gray boxes = external systems; ellipses = use cases; rectangle = system boundary. Solid association with no arrow. Invocation: dashed line with an open arrow toward the external system.

![Clinical Companion — context model](assets/context_model.png)

**Lucidchart:** [edit](https://lucid.app/lucidchart/a06ac3ef-3230-4f0f-a421-d8658c1b63ef/edit) · [view](https://lucid.app/lucidchart/a06ac3ef-3230-4f0f-a421-d8658c1b63ef/view) · document `a06ac3ef-3230-4f0f-a421-d8658c1b63ef`

| Actor | Channel | Use |
| --- | --- | --- |
| End user (patient or caregiver) | Web chat | Consult evidence and risk score; receives citations and an educational label |
| Clinician reviewer | Review queue | Approve, edit, or reject advice-like text |
| Knowledge curator | Ingest (notebook / job) | Load papers/guidelines and reindex knowledge bases |

| External system | Relationship |
| --- | --- |
| LLM inference (Hugging Face) | The companion plans, synthesizes, and evaluates text |
| Vector store | Retrieves chunks; ingest writes indexes |
| Specialized models (risk / classifiers) | Scores or classifies; does not write the user-facing narrative |
| Knowledge bases (open guidelines and papers) | The companion **reads and indexes** (external system, not an actor) |

## Components

| | |
|---|---|
| **Project** | Clinical Companion |
| **ID** | VF-001 |
| **Authors** | Daniel Tejada, Elizeth Castellanos, John Guerrero |
| **Version** | 1.0 |
| **View** | Functional |
| **Model** | Components |

UML component diagram: packages, tabbed components, dashed open-arrow dependency (`«use»` toward RAG/NN tools).

![Clinical Companion — component model](assets/components_model.png)

**Lucidchart:** [edit](https://lucid.app/lucidchart/85a92334-b118-465c-8676-fb68678f07c5/edit) · [view](https://lucid.app/lucidchart/85a92334-b118-465c-8676-fb68678f07c5/view) · document `85a92334-b118-465c-8676-fb68678f07c5`

| Capability | Responsibility |
| --- | --- |
| Chat UI | User messages, visible citations, non-diagnosis notice |
| Session / thread memory | Keeps tool observations and compact context |
| Intent routing | One gate: HF evidence, diet, habits, papers, or risk |
| Tool loop | Chooses and calls RAG or NN until evidence is enough |
| RAG tools (per knowledge base) | Retrieval (and rerank if added) over one index |
| NN tools | Structured scores |
| Evidence fusion | Merges parallel results into a brief |
| Draft evaluation | Citations, grounding, education vs advice label |
| Human review gate | Blocks advice until a review decision |
| Ingest | Chunk, embed, index |
| Traces and eval | Golden questions and run logs |

**First increment:** Chat UI + trivial routing + one heart-failure RAG + cited synthesis. The rest is added by sprint.

Course practice (not stakeholder objectives): routing, ReAct-style loop, orchestrator–workers fusion, evaluate–optimize, HITL gate, optional specialist handoff, workflow as a graph. Candidate frameworks (undecided): LangGraph or another graph; LlamaIndex or Haystack for RAG; HF Inference for the LLM.

## Deployment

| | |
|---|---|
| **Project** | Clinical Companion |
| **ID** | VA-001 |
| **Authors** | Daniel Tejada, Elizeth Castellanos, John Guerrero |
| **Version** | 1.0 |
| **View** | Allocation / Deployment |
| **Model** | Deployment |

UML deployment: 3D nodes `«device»` / `«executionEnvironment»`, deployed components inside, `«HTTPS»` paths. Cloud provider is named only where the course already uses it (Hugging Face Inference).

![Clinical Companion — deployment model](assets/deployment-model.png)

**Lucidchart:** [edit](https://lucid.app/lucidchart/9e18c668-45ad-451f-ae6e-ee2020969e61/edit) · [view](https://lucid.app/lucidchart/9e18c668-45ad-451f-ae6e-ee2020969e61/view) · document `9e18c668-45ad-451f-ae6e-ee2020969e61`

| Node / zone | What runs |
| --- | --- |
| User browser | Chat UI |
| Reviewer browser or queue | HITL review (same app, different role) |
| Team workstation (local / notebook) | Orchestration, ingest, local or embedded index, eval |
| Hugging Face (external) | LLM inference and, if used, published models |
| Vector store | Co-located on the workstation in the first cycle unless the team chooses otherwise |

## Related Lucid boards

| View | Lucidchart |
| --- | --- |
| Domain | [edit](https://lucid.app/lucidchart/77dcdc1e-2581-4362-bd93-e477f2ea0b82/edit) · [view](https://lucid.app/lucidchart/77dcdc1e-2581-4362-bd93-e477f2ea0b82/view) |
