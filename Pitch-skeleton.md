# Pitch skeleton

Template from the course kick-off ([Scrum README](https://github.com/ingjohnguerrero/agentic-frameworks/blob/main/Topics/Scrum/README.md); 5 minutes, 9 Sep). Workloads: [AI workloads management](https://www.mirantis.com/blog/ai-workloads-management-and-best-practices/).

- **Use case:** Clinical Companion (idea from the [course README](https://github.com/ingjohnguerrero/agentic-frameworks/blob/main/README.md#agentic-ai-engineering--use-case-ideas)).
- **Product goal:** Clinical Companion is a conversational health-guidance application that provides users with evidence-based information on diet, exercise, and healthy habits. The application combines curated reference content, retrieved through a RAG (Retrieval-Augmented Generation) architecture, with optional personal health context that users choose to share, enabling responses that are both credible and relevant to the individual.
- **Workloads:** document ingest + chunking + embeddings; vector index per knowledge base; retrieval at query time; LLM inference (plan / synthesize / evaluate); optional specialized-model inference (health risks or habit classifier); eval set with citation checks; logging / traces. No PHI pipeline. GPU only if embeddings or models run locally; Hugging Face Inference is enough for class.
- **First increment (sprint 1):** A Proof of Concept (PoC) that proves the use case — web chat + one RAG tool + cited answer. Router, extra knowledge bases, NN tools, evaluator, and HITL come in later sprints.
- **Anything else:** open guidelines/papers only; explicit “not a diagnostic device”; HITL before advice-like output; must-have tools = RAG retriever + (later) risk-model tool.
