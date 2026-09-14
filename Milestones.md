# Milestones

The project will follow the **[Discipline Agile Delivery (DAD)](https://www.pmi.org/disciplined-agile/process/introduction-to-dad)** framework, structured into 1-week sprints. Each sprint has a measurable goal, with architectural risks tracked and addressed against the Architecture Vision.

#### Sprint 1 — Foundation: LLM + Single RAG Index
**Goal:** Demonstrable increment combining the LLM with one RAG index, producing a cited answer to a user question.  
**Deliverable:** End-to-end proof of concept validating retrieval-to-response traceability.

#### Sprint 2 — Knowledge Base Expansion (Diet & Habits)
**Goal:** Extend retrieval to two additional knowledge domains.  
**Deliverable:** LLM integrated with RAG indices for Diet, Habits, and BMI, with cited responses across all three.

#### Sprint 3 — Knowledge Base Expansion (Reference Literature)
**Goal:** Incorporate scientific/reference material into the retrieval layer.  
**Deliverable:** LLM integrated with RAG indices for BMI and Reference Papers, validating retrieval quality across more technical content.

#### Sprint 4 — Accuracy & Evaluator Milestone (~4 weeks from kickoff)
**Goal:** Validate answer quality and architectural extensibility. And establish ongoing quality assurance.  
**Deliverables:**. 
* ≥90% of questions in the evaluation set are answered with at least one valid citation retrieved from the index.
* The knowledge curator can reindex at least two additional knowledge bases (e.g., diet/habits or reference papers) without modifying the conversation core, confirming the architecture supports independent content scaling.  
* Evaluator component enabling systematic, repeatable assessment of response accuracy, citation validity, and escalation correctness.  
_Milestone checkpoint: By the end of Sprint 4, the core retrieval-and-citation engine is validated for both accuracy and extensibility — establishing the technical foundation for the user-facing and evaluation layers built in Sprints 5–6._

#### Sprint 5 — Chat User Interface
**Goal:** Deliver a functional conversational interface.  
**Deliverable:** Chat UI integrated with the LLM + RAG core, enabling end-to-end user interaction with cited responses.

#### Sprint 6 — Observability
**Goal:** Establish end-to-end observability across the LLM + RAG pipeline using an observability platform (e.g., Langfuse), enabling the team to trace, monitor, and evaluate every user interaction — from question intake through retrieval, generation, citation, and any escalation decision — to support ongoing quality assurance, debugging, and compliance review.  
**Deliverable:** Evaluator component enabling systematic, repeatable assessment of response accuracy, citation validity, and escalation correctness.

