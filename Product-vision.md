# Product vision

Shared-vision document for leaving Inception (the *Stakeholder Vision* milestone). It follows the [DAD Inception process goals](https://www.pmi.org/disciplined-agile/inception-goals): product-owner interview → user story map → initial product backlog.

| Field | Value |
| --- | --- |
| Product | Clinical Companion |
| Organization / case | Clinical Companion (conversational health guidance) |
| Team | Daniel Tejada, Elizeth Castellanos, John Edwin Guerrero |
| Version | 0.3 |
| Date | 2026-09-12 |
| Phase | Inception |

---

## 1. Shared vision

*DAD: Develop Common Vision.* One page that aligns the team and stakeholders on what is being built, for whom, and what counts as success. Enough for the *Stakeholder Vision* milestone; this is not an SRS.

### 1.1 Vision statement

For people who want everyday guidance on diet, exercise, and healthy habits, Clinical Companion is a conversational application that answers with evidence retrieved from curated knowledge bases (RAG) and optional personal context the user chooses to share, so that guidance is both cited and relevant — clearly informational, not a diagnostic device.

### 1.2 Motivation and business objectives

Users looking for wellness guidance today hit three gaps: sources are fragmented and hard to verify; generic content ignores personal conditions and habits; and there is no reliable signal for when a lifestyle question is self-manageable versus when it needs a clinician.

Clinical Companion closes that gap with personalized, traceable, and scoped guidance. Product objectives already agreed in the project plan:

- Deliver cited answers from curated literature, papers, and public/synthetic datasets.
- Combine RAG retrieval with optional user-shared health context (conditions, habits, predispositions).
- Keep an explicit boundary: informational support, not medical care.
- Prove the architecture in short increments: one RAG index first, then more knowledge domains, then chat UX and an evaluation framework.

### 1.3 Success criteria

The vision is viable for Construction when:

- Stakeholders accept the in/out of scope below (chat + cited RAG; no diagnosis, EHR, wearables, or native apps).
- Sprint 1 can demonstrate web (or equivalent) chat + one RAG tool + a cited answer.
- By the Accuracy & Extensibility milestone (Sprint 4, ~4 weeks from kickoff): ≥90% of evaluation-set questions have at least one valid citation from the index, and a knowledge curator can reindex at least two additional knowledge bases without changing the conversation core.
- Disclaimers (“not diagnostic / does not replace a physician”) and a no-PHI training pipeline are explicit in the product stance.

---

## 2. Alignment with the enterprise

*DAD: Align with Enterprise Direction.* Constraints and assets the product cannot ignore (policies, existing systems, brand, security, data).

- Greenfield product: no inherited clinical core or hospital systems to wrap.
- Open guidelines and papers only for knowledge bases; no real patient records for ingest or training. Pitch constraint: **no PHI pipeline**.
- User-provided health context (optional) must follow applicable data-protection rules (e.g. HIPAA/GDPR depending on target market), including anonymization/handling of any personal health data used for training or evaluation.
- Product copy must state that the system is **not a diagnostic device** and does not replace a physician.
- Inference: Hugging Face Inference is sufficient; GPU only if embeddings or models run locally.
- Must-have tools: RAG retriever now; specialized health-risk or habit classifier later. Human-in-the-loop, extra knowledge bases, router, and evaluator are later sprints — not Sprint 1.

---

## 3. Initial team

*DAD: Form Team.* Who starts Inception and who will decide scope, architecture, and release. Typical DAD roles: Product Owner, Architecture Owner, Team Lead, team members.

Named on the project plan. DAD role split is not assigned in the brief.

| Role | Person | Responsibility in this document |
| --- | --- | --- |
| Product Owner | TBD (team) | Vision and backlog priority |
| Architecture Owner | TBD (team) | Technical strategy — see [Vision-de-arquitectura.md](../Vision-de-arquitectura.md) |
| Team Lead | TBD (team) | Facilitation of Inception |
| Team member | Daniel Tejada | Delivery of increments |
| Team member | Elizeth Castellanos | Delivery of increments |
| Team member | John Edwin Guerrero | Delivery of increments |

---

## 4. Explore scope

*DAD: Explore Scope.* Understand *just enough* of what stakeholders want so Construction can start with realistic expectations. Scope is explored in three steps.

### 4.1 Product-owner interview

*Step one.* Transcript or synthesis of the conversation (motivation, profiles, features, business rules, notifications, reports). Do not fill this with a sample case.

**Participants:** Project team (Daniel Tejada, Elizeth Castellanos, John Edwin Guerrero)  
**Date:** 2026-09 (kick-off / pitch; Clinical Companion Project brief)

There is no separate PO interview transcript. The following is the agreed brief (pitch + plan).

**Motivation.** Everyday health questions are answered from unreliable web content or generic LLMs. Users need cited, optionally personalized, non-diagnostic guidance.

**Product shape.** Conversational health-guidance app. RAG over curated reference content; optional personal context the user shares. Workloads: ingest + chunk + embeddings; vector index per knowledge base; retrieval at query time; LLM inference (plan / synthesize / evaluate); optional specialized-model inference; eval set with citation checks; logging / traces.

**First increment.** Smallest demo that proves the use case: chat + one RAG tool + cited answer. Router, extra KBs, NN tools, evaluator, and HITL come later.

**Business rules.** Open sources only; explicit “not a diagnostic device”; citations on answers; no diagnosis, treatment, or EHR/wearable integration.

**Notifications / reports.** Not specified in the brief. Quality is tracked via traces, evals, golden datasets, and run logs rather than operational report packs.

### 4.2 Purpose of the solution

Give a non-specialist a cited, optionally personalized answer about diet, exercise, habits, and related wellbeing indicators, while keeping a clear line between information and clinical care.

### 4.3 Personas and profiles

| Profile | Goal in the product | Notes |
| --- | --- | --- |
| App user | Understand and improve everyday health (habits, diet, wellbeing indicators) by asking questions and optionally sharing conditions/habits | Non-specialist; not fluent in medical jargon |
| Health specialist | Curate, update, and quality-check the knowledge that grounds answers | Promotes wellness education; curator of sources; later review/evaluation of responses |
| Knowledge curator (same specialist, ingest role) | Reindex additional knowledge bases without changing the conversation core | Success criterion of Sprint 4 |

### 4.4 Business processes and cadence

- **Delivery cadence:** Disciplined Agile Delivery + Scrum; **1-week sprints**.
- **Conversation:** user describes health status, habits, and pre-existing conditions and asks questions; persistent thread memory **within a single conversation/session**.
- **Knowledge lifecycle:** specialist selects/curates sources, ingests data, removes stale content, reindexes independently of the chat core.
- **Answer quality loop (later sprints):** generate cited draft → evaluate accuracy, citation validity, and escalation correctness → iterate until quality bar; optional HITL before treatment-like text.
- **BMI:** calculate BMI as a supporting wellbeing indicator (backlog item; not Sprint 1).

### 4.5 Quality and non-functional requirements

*Explore Scope asks for explicit NFRs (security, availability, notifications, audit, and so on).*

| Requirement | Description | Source |
| --- | --- | --- |
| Citation / evidence | Every user-facing answer includes explicit source citations from the retrieved index | Pitch / in-scope |
| Safety boundary | Consistent disclaimers: not diagnostic, does not replace a physician; no diagnosis or treatment on behalf of the user | Pitch / out of scope |
| Privacy | No PHI ingest pipeline for training; user-provided health data handled under applicable HIPAA/GDPR-style rules and anonymization where used for eval | Pitch + scope |
| Observability | Traces, evals, golden datasets, run logs to monitor answer quality and safety | In-scope |
| Extensibility | Additional knowledge bases can be reindexed without modifying the conversation core | Sprint 4 goal |
| Isolation | Development/runtime isolation via Docker sandboxing | Backlog |
| Channel | Web conversational UI in this cycle; no native mobile apps or multi-language unless a later phase | Out of scope |
| Accuracy (eval) | ≥90% of eval-set questions answered with at least one valid retrieved citation by Sprint 4 | Release plan |

### 4.6 User story map

*Step two.* Activities (horizontal) × stories (vertical) by profile. Link a Miro/board or embed an image. If there is no map yet, leave this block empty.

**See:** pending (not in the Clinical Companion Project brief)

The map, when created, should make evident: (1) app-user journey — share context → ask → receive cited answer → stay in-session; (2) specialist journey — curate → ingest → reindex → evaluate/iterate responses; (3) gap between Sprint 1 (one index + cited answer) and later HITL/evaluator/UI work.

### 4.7 Initial product backlog

*Step three.* Prioritizable list, stable IDs, short titles. The CC rows below are the DAD *work item list*: **epics**, **enablers**, and one **NFR** that is absorbed into story acceptance. They are not INVEST-ready user stories. Decomposed stories with INVEST and Gherkin live on the [Backlog](Backlog) page.

Order follows the release plan: foundation first, then knowledge expansion, then UI and evaluation.

#### Epics

| Epic | Title | Personas | Source items | Stories |
| --- | --- | --- | --- | --- |
| [E01](Backlog#e01--conversational-health-guidance-cc05-cc16) | Conversational health guidance | App user | CC05, CC16 | [US-E01-01 … 03](Backlog#e01--conversational-health-guidance-cc05-cc16) |
| [E02](Backlog#e02--optional-personal-health-context-cc06-cc22) | Optional personal health context | App user | CC06, CC22 | [US-E02-01 … 03](Backlog#e02--optional-personal-health-context-cc06-cc22) |
| [E03](Backlog#e03--cited-rag-retrieval-cc04-cc07) | Cited RAG retrieval | App user | CC04, CC07 | [US-E03-01 … 03](Backlog#e03--cited-rag-retrieval-cc04-cc07) |
| [E04](Backlog#e04--knowledge-base-lifecycle-cc03-cc10cc14) | Knowledge-base lifecycle | Health specialist, knowledge curator | CC03, CC10, CC11, CC12, CC13, CC14 | [US-E04-01 … 05](Backlog#e04--knowledge-base-lifecycle-cc03-cc10cc14) |
| [E05](Backlog#e05--bmi-wellbeing-indicator-cc09) | BMI wellbeing indicator | App user | CC09 | [US-E05-01, US-E05-02](Backlog#e05--bmi-wellbeing-indicator-cc09) |
| [E06](Backlog#e06--web-chat-and-session-memory-cc15-cc08) | Web chat and session memory | App user | CC15, CC08 | [US-E06-01 … 03](Backlog#e06--web-chat-and-session-memory-cc15-cc08) |
| [E07](Backlog#e07--answer-quality-and-evaluation-cc17cc19) | Answer quality and evaluation | Health specialist | CC17, CC18, CC19 | [US-E07-01 … 03](Backlog#e07--answer-quality-and-evaluation-cc17cc19) |
| [E08](Backlog#e08--observability-and-conversation-history-cc20-cc21) | Observability and conversation history | Team / specialist | CC20, CC21 | [US-E08-01, US-E08-02](Backlog#e08--observability-and-conversation-history-cc20-cc21) |

#### Work item list (stable CC IDs)

| ID | Title | Type | Epic | Notes |
| --- | --- | --- | --- | --- |
| CC01 | Select and implement the LLM | Enabler | — | Sprint 1; Hugging Face Inference is sufficient |
| CC02 | Configure the development environment | Enabler | — | Sprint 1; Docker isolation |
| CC03 | Curate medical information for the first index | Epic slice | E04 | Sprint 1; open guidelines/papers only |
| CC04 | Implement RAG | Epic | E03 | Sprint 1; first increment = chat + one RAG + citation |
| CC05 | Ask questions about health and good habits | Epic | E01 | Split on [Backlog](Backlog); was a single backlog row |
| CC06 | Share health condition and habits | Epic | E02 | Optional context; no PHI pipeline. This build stores a sentence that starts with "Please remember that " for that user. The note is not a citation |
| CC07 | Provide evidence-based information with indexes | NFR | E03 | Acceptance of US-E03-02, not a standalone story |
| CC08 | Persistent conversation memory | Epic slice | E06 | Assistant-ui threads persist on volume `companion-state`. Open WebUI threads stay in the agent process |
| CC09 | Calculate BMI | Epic | E05 | Later increment |
| CC10 | Knowledge bases: diet and habits | Epic slice | E04 | Sprint 2 |
| CC11 | Knowledge bases: reference literature | Epic slice | E04 | Sprint 3 |
| CC12 | Ingest and chunk data | Epic slice | E04 | Ingest + chunk + embed + index |
| CC13 | Remove outdated information | Epic | E04 | Split on [Backlog](Backlog); was a single backlog row |
| CC14 | Reindex additional knowledge bases | Epic slice | E04 | Sprint 4 extensibility |
| CC15 | Chat user interface | Epic | E06 | This build serves the signed-in chat at http://localhost:3003. Open WebUI stays on port 3000 |
| CC16 | Synthesize and stylize the final response | Epic slice | E01 | LLM synthesize |
| CC17 | Write and iterate specialist responses | Epic slice | E07 | HITL / later sprints |
| CC18 | Evaluate responses (accuracy, citations, escalation) | Epic | E07 | Sprint 6 evaluator |
| CC19 | LLM evaluation metrics | Epic slice | E07 | Sprint 4 / 6; ≥90% cited-answer bar |
| CC20 | Observability | Epic | E08 | This build stores traces in local Langfuse. Evals and golden datasets are still later work |
| CC21 | Conversation history | Epic slice | E08 | Assistant-ui transcripts on `companion-state` are scoped to the JWT subject. Privacy constraints apply |
| CC22 | Privacy and regulation | Epic slice | E02 | HIPAA/GDPR-style; no PHI pipeline |
| CC23 | Agent harness / sandbox | Enabler | — | Repeatable, contained agent development |
| CC24 | Optional specialized model | Enabler | — | After Sprint 1; not split into USs this cycle |
| CC25 | Train model on available datasets | Enabler | — | Public/synthetic data only; out of first increment |

**Enablers (not user stories):** CC01, CC02, CC23, CC24, CC25. They enable delivery; they are not split with INVEST/Gherkin here.

**Explicitly out of backlog (this cycle):** diagnosis or treatment; EHR/hospital integration; wearables/real-time monitoring; auto-sending treatment content without human review; multi-language; native mobile apps.

### 4.8 User stories

**See: [Backlog](Backlog).**

The eight epics in §4.7 are split there into 24 INVEST user stories with Gherkin acceptance criteria. This vision keeps the epic and work-item index only.

Sprint 1 thin slice: enablers CC01–CC02 plus [US-E03-01](Backlog#us-e03-01-get-an-answer-grounded-in-retrieved-chunks), [US-E03-02](Backlog#us-e03-02-see-source-citations-on-every-answer), and [US-E01-01](Backlog#us-e01-01-ask-about-diet-exercise-and-habits).

### 4.9 Work-management strategy

Scrum product backlog inside DAD: 1-week sprints, each with a measurable goal. Architectural risks are tracked against the Architecture Vision. Change is accepted by reordering epics and stories on the [Backlog](Backlog); Sprint 1 stays the thinnest slice (enablers CC01–CC02 + US-E03-01/US-E03-02 + US-E01-01). Tooling for the work item list is not named in the brief (Jira or equivalent is acceptable).

---

## 5. Architecture strategy (pointer only)

*DAD: Identify Architecture Strategy.* Do not develop context, domain, component, or deployment models here.

**See architecture vision:** [Architecture vision](Architecture-vision) (C4 models of the running app). The earlier course draft is [Vision-de-arquitectura.md](../Vision-de-arquitectura.md).

Greenfield build (not an extension of a clinical system). Prove retrieval-to-response traceability first (one vector index + LLM), then independent knowledge bases, then chat UI and an evaluator. Early risks to prove: citations actually come from retrieved chunks; conversation core stays decoupled from ingest/reindex; Hugging Face Inference is enough without a local GPU requirement.

---

## 6. Release plan

*DAD: Plan the Release.* Likely scope of the first release, cadence (sprints), and lightweight milestones (*Stakeholder Vision*, *Proven Architecture*, *Sufficient Functionality*, *Production Ready*).

Cadence: **1-week sprints**. First user-facing “foundation” is Sprint 1; Accuracy & Extensibility at Sprint 4; chat UI Sprint 5; evaluation framework Sprint 6.

| Milestone | Intent | Evidence | Target date |
| --- | --- | --- | --- |
| Stakeholder Vision | Initial vision and scope agreed | This document + (pending) story map + backlog | 2026-09-11 |
| Proven Architecture | Retrieval-to-response traceability; extensible indexes | Sprint 1 PoC; Sprint 4: ≥90% cited answers + reindex ≥2 KBs without changing chat core | ~4 weeks from kickoff (end of Sprint 4) |
| Sufficient Functionality | User-facing conversation with cited answers | Sprint 5 chat UI on LLM + RAG core | Sprint 5 |
| Production Ready | Repeatable quality/safety assessment | Sprint 6 evaluator (accuracy, citation validity, escalation) | Sprint 6 |

Sprint goals (from the project plan):

| Sprint | Goal | Deliverable |
| --- | --- | --- |
| 1 Foundation | LLM + single RAG index | Cited answer; E2E PoC of retrieval-to-response |
| 2 KB expansion | Diet & habits (and BMI) | Cited responses across those indices |
| 3 KB expansion | Reference literature | RAG over more technical papers |
| 4 Accuracy & extensibility | Quality + independent reindex | Eval bar + curator can add KBs |
| 5 Chat UI | Functional conversational interface | End-to-end user interaction with citations |
| 6 Evaluation framework | Ongoing QA | Evaluator for accuracy, citations, escalation |

---

## 7. Test strategy

*DAD: Develop Test Strategy.* Initial approach: what is tested, by whom, environments, automation. Minimum Inception detail.

- **What:** Retrieval quality and citation validity on a golden/eval set; later, escalation correctness and UI conversation flow. Sprint 4 bar: ≥90% of eval questions have at least one valid citation from the index.
- **Who:** Team during Construction; health specialist / curator as judge of source quality; evaluator component from Sprint 6 for repeatable checks.
- **How:** Eval set with citation checks; traces and run logs; no PHI in test corpora (public/synthetic/open papers only).
- **Environments:** Isolated/sandbox (Docker); Hugging Face Inference for LLM/embeddings unless models run locally. Turn traces are in local Langfuse at http://localhost:3001.
- Full test-strategy document: pending (`FinalProject/templates/Test-strategy.md` when filled).

---

## 8. Funding and viability

*DAD: Secure Funding.* What is being funded (Inception vs Construction), cost/schedule assumptions, and open questions for the sponsor.

Six-sprint construction cycle after this Inception snapshot, not a commercial budget. Cost assumption: team of three; Hugging Face Inference to avoid GPU spend. Open questions: target market for HIPAA vs GDPR wording; whether HITL review is required before any advice-like output in this cycle (pitch: later sprints; out of scope forbids automatic treatment content without human review).

---

## 9. Risks and impediments

Typical Inception output ([coaching inception](https://www.pmi.org/disciplined-agile/team-lead/practice-coaching-inception)): concerns that could sink the vision or the first release.

| ID | Risk / impediment | Impact | Initial mitigation |
| --- | --- | --- | --- |
| R1 | Retriever does not ground answers; model fabricates clinical-sounding text | Sprint 4 citation bar missed; unsafe guidance | Eval set with citation checks from Sprint 1; require a retrieved source on every answer |
| R2 | Education vs care boundary is unclear in prompts/UI | Product treated as a diagnostic device | Disclaimers; out-of-scope diagnosis/treatment; no automatic treatment content without review |
| R3 | Sprint 1 scope includes router, multiple KBs, NN tools, HITL, evaluator | No demo in one week | First increment = chat + one RAG + cited answer only |
| R4 | Ingest/index coupled to conversation core | Cannot reindex extra KBs without rewriting chat | Separate knowledge-base indexes; Sprint 4 extensibility goal |
| R5 | Real PHI or EHR-like data enters ingest or logs | Regulatory and ethical failure | Open sources only; no PHI pipeline; session data handling under privacy policy |
| R6 | User-story map and DAD roles still missing | Stakeholder Vision incomplete | Map in a later Inception session; assign PO / Architecture Owner / Team Lead |

---

## 10. Stakeholder Vision milestone checklist

Check only with evidence in this document or its links. Do not check as a courtesy.

- [x] Vision and success criteria agreed with the PO / stakeholders
- [x] Interview or scope brief captured
- [x] Profiles and business processes sketched
- [ ] User story map (or equivalent) available
- [x] Initial backlog sufficient for the first iterations
- [x] NFRs identified at least as a list
- [x] Architecture strategy linked or explicitly deferred
- [x] Risks visible and release sketched
