# Product vision

Shared-vision document for leaving Inception (the *Stakeholder Vision* milestone). It combines the [DAD Inception process goals](https://www.pmi.org/disciplined-agile/inception-goals) with the course flow: product-owner interview → user story map → initial product backlog ([scope example](https://misw-4201-procesosdesarrolloagil.github.io/mt2_procesos_guias_proyecto/semanas/inception/semana2/s2_ejemplo_alcance)).

| Field | Value |
| --- | --- |
| Product | Clinical Companion |
| Organization / case | Agentic Frameworks laboratory (course use case: conversational health guidance) |
| Team | Daniel Tejada, Elizeth Castellanos, John Edwin Guerrero |
| Version | 0.1 |
| Date | 2026-09-11 |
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

- Academic / laboratory product: greenfield; no inherited clinical core or hospital systems to wrap.
- Open guidelines and papers only for knowledge bases; no real patient records for ingest or training. Pitch constraint: **no PHI pipeline**.
- User-provided health context (optional) must follow applicable data-protection rules (e.g. HIPAA/GDPR depending on target market), including anonymization/handling of any personal health data used for training or evaluation.
- Product copy must state that the system is **not a diagnostic device** and does not replace a physician.
- Inference for class: Hugging Face Inference is sufficient; GPU only if embeddings or models run locally.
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

*DAD: Explore Scope.* Understand *just enough* of what stakeholders want so Construction can start with realistic expectations. The course works this in three steps.

### 4.1 Product-owner interview

*Course: step one.* Transcript or synthesis of the conversation (motivation, profiles, features, business rules, notifications, reports). Do not fill this with a sample case.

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

*Course: step two.* Activities (horizontal) × stories (vertical) by profile. Link a Miro/board or embed an image. If there is no map yet, leave this block empty.

**See:** pending (not in the Clinical Companion Project brief)

The map, when created, should make evident: (1) app-user journey — share context → ask → receive cited answer → stay in-session; (2) specialist journey — curate → ingest → reindex → evaluate/iterate responses; (3) gap between Sprint 1 (one index + cited answer) and later HITL/evaluator/UI work.

### 4.7 Initial product backlog

*Course: step three.* Prioritizable list, stable IDs, short titles. Use *As a / I want / so that* when detail already exists (as in the Jira example). Treat this as a DAD *work item list* later if spikes, defects, or technical work are added.

Order below follows the release plan: foundation first, then knowledge expansion, then UI and evaluation. Sprint 1 items are marked.

| ID | Title | As a | I want | So that | Notes |
| --- | --- | --- | --- | --- | --- |
| CC01 | Select and implement the LLM | team | choose and wire an LLM for class (e.g. Hugging Face Inference) | the companion can plan/synthesize answers | Sprint 1 |
| CC02 | Configure the development environment | team | a runnable, isolated (Docker) workspace | increments can be built and demoed | Sprint 1 |
| CC03 | Curate medical information for the first index | health specialist | select open guidelines/papers for one knowledge base | RAG has a credible corpus | Sprint 1 |
| CC04 | Implement RAG | app user | answers grounded in retrieved chunks | I get a cited, non-generic reply | Sprint 1; first increment = chat + one RAG + citation |
| CC05 | Ask questions about health and good habits | app user | ask about diet, exercise, and habits in chat | I get evidence-based guidance | Epic |
| CC06 | Share health condition and habits | app user | optionally provide personal context | answers are relevant to me | Optional context; no PHI pipeline |
| CC07 | Provide evidence-based information with indexes | app user | see sources on every response | I can trust and verify the answer | NFR |
| CC08 | Persistent conversation memory | app user | keep thread context in one session | follow-up questions stay coherent | In-scope; session-scoped |
| CC09 | Calculate BMI | app user | compute BMI from data I share | I have a basic wellbeing indicator | Later increment |
| CC10 | Knowledge bases: diet and habits | health specialist | RAG indices for Diet, Habits, and BMI | cited answers cover those domains | Sprint 2 |
| CC11 | Knowledge bases: reference literature | health specialist | index scientific/reference papers | retrieval works on more technical content | Sprint 3 |
| CC12 | Ingest and chunk data | health specialist | ingest, chunk, embed, and index sources | new material is retrievable | Workload |
| CC13 | Remove outdated information | health specialist | drop stale sources from the index | users are not guided by obsolete content | Epic |
| CC14 | Reindex additional knowledge bases | knowledge curator | add ≥2 KBs without changing the chat core | content scales independently | Sprint 4 extensibility |
| CC15 | Chat user interface | app user | a functional web chat | I can talk to the companion end to end | Sprint 5 (PoC chat may appear earlier) |
| CC16 | Synthesize and stylize the final response | app user | a readable, cited answer | jargon does not block understanding | LLM synthesize/evaluate |
| CC17 | Write and iterate specialist responses | health specialist | draft and refine answers until they meet quality | users receive accurate guidance | HITL / later sprints |
| CC18 | Evaluate responses (accuracy, citations, escalation) | health specialist | systematic, repeatable assessment | quality holds as the corpus grows | Sprint 6 evaluator |
| CC19 | LLM evaluation metrics | team | citation and quality metrics on an eval set | Sprint 4 ≥90% cited-answer bar is measurable | Sprint 4 / 6 |
| CC20 | Observability | team | traces, evals, golden datasets, run logs | answer quality and safety can be monitored | In-scope |
| CC21 | Conversation history | team | save conversation data and history | sessions can be audited and evaluated | Privacy constraints apply |
| CC22 | Privacy and regulation | team / app user | handling that matches the privacy policy | optional health context is not misused | HIPAA/GDPR-style; no PHI pipeline |
| CC23 | Agent harness / sandbox | team | documented harness and Docker isolation | agent development stays repeatable and contained | Backlog |
| CC24 | Optional specialized model | team | health-risk or habit classifier as a tool | later personalization beyond RAG | After Sprint 1 |
| CC25 | Train model on available datasets | team | optional model trained on public/synthetic data | risk/habit scoring is available | Out of first increment; no real PHI |

**Explicitly out of backlog (this cycle):** diagnosis or treatment; EHR/hospital integration; wearables/real-time monitoring; auto-sending treatment content without human review; multi-language; native mobile apps.

### 4.8 Work-management strategy

Scrum product backlog inside DAD: 1-week sprints, each with a measurable goal. Architectural risks are tracked against the Architecture Vision. Change is accepted by reordering the backlog; Sprint 1 stays the thinnest slice (LLM + one RAG + cited answer). Tooling for the work item list is not named in the brief (Jira or equivalent is acceptable).

---

## 5. Architecture strategy (pointer only)

*DAD: Identify Architecture Strategy.* Do not develop context, domain, component, or deployment models here.

**See architecture vision:** [FinalProject/Vision-de-arquitectura.md](../Vision-de-arquitectura.md)

Greenfield build (not an extension of a clinical system). Prove retrieval-to-response traceability first (one vector index + LLM), then independent knowledge bases, then chat UI and an evaluator. Early risks to prove: citations actually come from retrieved chunks; conversation core stays decoupled from ingest/reindex; class-scale inference (Hugging Face) is enough without a local GPU requirement.

---

## 6. Release plan

*DAD: Plan the Release.* Likely scope of the first release, cadence (sprints), and lightweight milestones (*Stakeholder Vision*, *Proven Architecture*, *Sufficient Functionality*, *Production Ready*).

Cadence: **1-week sprints**. First user-facing “foundation” is Sprint 1; Accuracy & Extensibility at Sprint 4; chat UI Sprint 5; evaluation framework Sprint 6.

| Milestone | Intent | Evidence | Target date |
| --- | --- | --- | --- |
| Stakeholder Vision | Initial vision and scope agreed | This document + (pending) story map + backlog | 2026-09-11 |
| Proven Architecture | Retrieval-to-response traceability; extensible indexes | Sprint 1 PoC; Sprint 4: ≥90% cited answers + reindex ≥2 KBs without changing chat core | ~4 weeks from kickoff (end of Sprint 4) |
| Sufficient Functionality | User-facing conversation with cited answers | Sprint 5 chat UI on LLM + RAG core | Sprint 5 |
| Production Ready (lab) | Repeatable quality/safety assessment | Sprint 6 evaluator (accuracy, citation validity, escalation) | Sprint 6 |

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
- **Environments:** Isolated/sandbox (Docker); Hugging Face Inference for class-scale LLM/embeddings unless models run locally.
- Full test-strategy document: pending (`FinalProject/templates/Test-strategy.md` when filled).

---

## 8. Funding and viability

*DAD: Secure Funding.* What is being funded (Inception vs Construction), cost/schedule assumptions, and open questions for the sponsor.

Academic laboratory cycle, not a commercial budget. Construction is six 1-week sprints after this Inception snapshot. Cost assumption: team of three; class-scale inference (Hugging Face) to avoid GPU spend. Open questions: target market for HIPAA vs GDPR wording; whether HITL review is required before any advice-like output in this cycle (pitch: later sprints; out of scope forbids automatic treatment content without human review).

---

## 9. Risks and impediments

Typical Inception output ([coaching inception](https://www.pmi.org/disciplined-agile/team-lead/practice-coaching-inception)): concerns that could sink the vision or the first release.

| ID | Risk / impediment | Impact | Initial mitigation |
| --- | --- | --- | --- |
| R1 | Retriever does not ground answers; model fabricates clinical-sounding text | Sprint 4 citation bar missed; unsafe guidance | Eval set with citation checks from Sprint 1; require a retrieved source on every answer |
| R2 | Education vs care boundary is unclear in prompts/UI | Product treated as a diagnostic device | Disclaimers; out-of-scope diagnosis/treatment; no automatic treatment content without review |
| R3 | Sprint 1 scope includes router, multiple KBs, NN tools, HITL, evaluator | No demo in one week | First increment = chat + one RAG + cited answer only |
| R4 | Ingest/index coupled to conversation core | Cannot reindex extra KBs without rewriting chat | Separate knowledge-base indexes; Sprint 4 extensibility goal |
| R5 | Real PHI or EHR-like data enters ingest or logs | Regulatory and ethical failure of the lab | Open sources only; no PHI pipeline; session data handling under privacy policy |
| R6 | User-story map and DAD roles still missing | Stakeholder Vision incomplete for the course checklist | Map in a later Inception session; assign PO / Architecture Owner / Team Lead |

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
