# Pitch skeleton

Template from the course kick-off ([Scrum README](https://github.com/ingjohnguerrero/agentic-frameworks/blob/main/Topics/Scrum/README.md); 5 minutes, 9 Sep). Workloads: [AI workloads management](https://www.mirantis.com/blog/ai-workloads-management-and-best-practices/).

- **Use case:** Clinical Companion (idea from the [course README](https://github.com/ingjohnguerrero/agentic-frameworks/blob/main/README.md#agentic-ai-engineering--use-case-ideas)).
- **Product goal:** For **a person with (or at risk of) heart failure, and their caregiver**, the system will **answer questions with retrieved evidence and optional risk scores, and hold back treatment-like text until a clinician reviews it**, so that **they can prepare the visit without treating a generic LLM as a doctor**.
- **Workloads:** document ingest + chunking + embeddings; vector index per knowledge base; retrieval at query time; LLM inference (plan / synthesize / evaluate); optional specialized-model inference (heart-failure risk or habit classifier); eval set with citation checks; logging / traces. No PHI pipeline. GPU only if embeddings or models run locally; Hugging Face Inference is enough for class.
- **First increment (sprint 1):** the smallest demo that proves the use case — web chat + one heart-failure RAG tool + cited answer. Router, extra knowledge bases, NN tools, evaluator, and HITL come in later sprints.
- **Anything else:** open guidelines/papers only; explicit “not a diagnostic device”; HITL before advice-like output; must-have tools = RAG retriever + (later) risk-model tool.
