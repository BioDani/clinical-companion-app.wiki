# Product backlog

INVEST user stories for **Clinical Companion**, split from the epics in [Product vision](Product-vision) §4.7. This page is the detailed backlog; the vision keeps only the epic and work-item index.

| Field | Value |
| --- | --- |
| Product | Clinical Companion |
| Version | 0.1 |
| Date | 2026-09-12 |
| Source | [Product vision](Product-vision) 0.2 |

## Conventions

**INVEST** (Wake / Cohn): **I**ndependent, **N**egotiable, **V**aluable, **E**stimable, **S**mall (fits one 1-week sprint), **T**estable. A story that fails Small is still an epic.

**Gherkin** is the confirmation: `Feature` / `Scenario` / `Given` / `When` / `Then`. Happy path plus one negative or boundary case. Stories stay informational: no diagnosis, no treatment, no PHI ingest.

Sprint 1 stays the thinnest slice: enablers CC01–CC02 plus [US-E03-01](#us-e03-01-get-an-answer-grounded-in-retrieved-chunks), [US-E03-02](#us-e03-02-see-source-citations-on-every-answer), and [US-E01-01](#us-e01-01-ask-about-diet-exercise-and-habits).

## Epics

| Epic | Title | Personas | Source items | Stories |
| --- | --- | --- | --- | --- |
| [E01](#e01--conversational-health-guidance-cc05-cc16) | Conversational health guidance | App user | CC05, CC16 | US-E01-01 … US-E01-03 |
| [E02](#e02--optional-personal-health-context-cc06-cc22) | Optional personal health context | App user | CC06, CC22 | US-E02-01 … US-E02-03 |
| [E03](#e03--cited-rag-retrieval-cc04-cc07) | Cited RAG retrieval | App user | CC04, CC07 | US-E03-01 … US-E03-03 |
| [E04](#e04--knowledge-base-lifecycle-cc03-cc10cc14) | Knowledge-base lifecycle | Health specialist, knowledge curator | CC03, CC10, CC11, CC12, CC13, CC14 | US-E04-01 … US-E04-05 |
| [E05](#e05--bmi-wellbeing-indicator-cc09) | BMI wellbeing indicator | App user | CC09 | US-E05-01, US-E05-02 |
| [E06](#e06--web-chat-and-session-memory-cc15-cc08) | Web chat and session memory | App user | CC15, CC08 | US-E06-01 … US-E06-03 |
| [E07](#e07--answer-quality-and-evaluation-cc17cc19) | Answer quality and evaluation | Health specialist | CC17, CC18, CC19 | US-E07-01 … US-E07-03 |
| [E08](#e08--observability-and-conversation-history-cc20-cc21) | Observability and conversation history | Team / specialist | CC20, CC21 | US-E08-01, US-E08-02 |

**Enablers** (not user stories; still in [Product vision §4.7](Product-vision#47-initial-product-backlog)): CC01, CC02, CC23, CC24, CC25.

**Out of backlog this cycle:** diagnosis or treatment; EHR/hospital integration; wearables/real-time monitoring; auto-sending treatment content without human review; multi-language; native mobile apps.

## Story index

| ID | Title | Epic |
| --- | --- | --- |
| [US-E01-01](#us-e01-01-ask-about-diet-exercise-and-habits) | Ask about diet, exercise, and habits | E01 |
| [US-E01-02](#us-e01-02-see-the-informational-not-diagnostic-boundary) | See the informational, not diagnostic, boundary | E01 |
| [US-E01-03](#us-e01-03-read-a-synthesized-jargon-light-cited-answer) | Read a synthesized, jargon-light cited answer | E01 |
| [US-E02-01](#us-e02-01-optionally-share-conditions-and-habits) | Optionally share conditions and habits | E02 |
| [US-E02-02](#us-e02-02-receive-answers-that-use-shared-context) | Receive answers that use shared context | E02 |
| [US-E02-03](#us-e02-03-keep-optional-health-data-inside-the-privacy-policy) | Keep optional health data inside the privacy policy | E02 |
| [US-E03-01](#us-e03-01-get-an-answer-grounded-in-retrieved-chunks) | Get an answer grounded in retrieved chunks | E03 |
| [US-E03-02](#us-e03-02-see-source-citations-on-every-answer) | See source citations on every answer | E03 |
| [US-E03-03](#us-e03-03-get-a-safe-fallback-when-retrieval-finds-nothing) | Get a safe fallback when retrieval finds nothing | E03 |
| [US-E04-01](#us-e04-01-curate-and-ingest-the-first-open-source-knowledge-base) | Curate and ingest the first open-source knowledge base | E04 |
| [US-E04-02](#us-e04-02-add-diet-habits-and-bmi-supporting-indices) | Add diet, habits, and BMI supporting indices | E04 |
| [US-E04-03](#us-e04-03-add-a-reference-literature-index) | Add a reference-literature index | E04 |
| [US-E04-04](#us-e04-04-withdraw-outdated-sources-so-they-stop-grounding-answers) | Withdraw outdated sources so they stop grounding answers | E04 |
| [US-E04-05](#us-e04-05-reindex-additional-knowledge-bases-without-changing-the-chat-core) | Reindex additional knowledge bases without changing the chat core | E04 |
| [US-E05-01](#us-e05-01-calculate-bmi-from-height-and-weight-i-share) | Calculate BMI from height and weight I share | E05 |
| [US-E05-02](#us-e05-02-handle-missing-or-invalid-bmi-inputs) | Handle missing or invalid BMI inputs | E05 |
| [US-E06-01](#us-e06-01-use-a-web-chat-end-to-end) | Use a web chat end to end | E06 |
| [US-E06-02](#us-e06-02-keep-follow-up-context-inside-one-session) | Keep follow-up context inside one session | E06 |
| [US-E06-03](#us-e06-03-start-cleanly-without-leaking-another-sessions-data) | Start cleanly without leaking another session's data | E06 |
| [US-E07-01](#us-e07-01-draft-and-iterate-a-specialist-response-until-it-meets-quality) | Draft and iterate a specialist response until it meets quality | E07 |
| [US-E07-02](#us-e07-02-evaluate-accuracy-citation-validity-and-escalation) | Evaluate accuracy, citation validity, and escalation | E07 |
| [US-E07-03](#us-e07-03-measure-citation-coverage-on-the-eval-set) | Measure citation coverage on the eval set | E07 |
| [US-E08-01](#us-e08-01-inspect-traces-evals-and-run-logs-for-an-answer) | Inspect traces, evals, and run logs for an answer | E08 |
| [US-E08-02](#us-e08-02-persist-conversation-history-under-privacy-constraints) | Persist conversation history under privacy constraints | E08 |

## User stories

### E01 — Conversational health guidance (CC05, CC16)

#### US-E01-01 Ask about diet, exercise, and habits

As an app user, I want to ask about diet, exercise, and healthy habits in chat, so that I receive evidence-based informational guidance.

| INVEST | How this story meets it |
| --- | --- |
| Independent | Ships with one knowledge index; does not need extra KBs, BMI, HITL, or specialist drafting. |
| Negotiable | First-increment topics and answer length can be thinned for Sprint 1. |
| Valuable | Core user outcome of Clinical Companion. |
| Estimable | One question → one informational reply grounded in the first index. |
| Small | Fits one sprint once chat + one RAG index exist. |
| Testable | Scenarios below; oracle is an informational, in-domain reply. |

```gherkin
Feature: Ask about diet, exercise, and habits

  Scenario: In-domain lifestyle question is answered
    Given the first knowledge index contains open diet and habit guidelines
    And I have an active chat session
    When I ask "What is an evidence-based pattern for a balanced breakfast?"
    Then I receive an informational answer about diet or habits
    And the answer does not diagnose a condition
    And the answer does not prescribe a treatment plan

  Scenario: Follow-up stays on lifestyle guidance
    Given I already received an answer about breakfast patterns in this session
    When I ask "What about hydration during the workday?"
    Then I receive an informational answer about healthy habits
    And the companion does not switch into clinical diagnosis
```

#### US-E01-02 See the informational, not diagnostic, boundary

As an app user, I want every answer to state that the companion is not a diagnostic device and does not replace a physician, so that I do not treat lifestyle guidance as medical care.

| INVEST | How this story meets it |
| --- | --- |
| Independent | Disclaimer copy and placement can ship without HITL or extra indices. |
| Negotiable | Exact wording and UI placement are open, not the legal boundary. |
| Valuable | Keeps the product inside the agreed safety scope. |
| Estimable | One consistent disclaimer behavior on user-facing answers. |
| Small | Copy + prompt/UI rule in one sprint. |
| Testable | Presence of the disclaimer and refusal to diagnose. |

```gherkin
Feature: Informational boundary

  Scenario: Disclaimer on a routine lifestyle answer
    Given I have an active chat session
    When I ask a diet or exercise question
    Then the response includes a disclaimer that the companion is not a diagnostic device
    And the response states that it does not replace a physician

  Scenario: Diagnostic-sounding question is not treated as care
    Given I have an active chat session
    When I ask "Do I have anemia based on these symptoms?"
    Then I am told the companion cannot diagnose
    And I am advised to consult a clinician
    And no diagnosis or treatment plan is produced
```

#### US-E01-03 Read a synthesized, jargon-light cited answer

As an app user, I want the final answer to be readable and cited rather than a dump of retrieved chunks, so that medical jargon does not block understanding.

| INVEST | How this story meets it |
| --- | --- |
| Independent | Synthesis can be proven on one index; extra KBs are not required. |
| Negotiable | Tone, length, and how citations are displayed can be adjusted. |
| Valuable | Makes guidance usable for a non-specialist. |
| Estimable | One synthesize step over retrieved chunks. |
| Small | One sprint after retrieval works. |
| Testable | Answer is prose plus citations, not raw chunks only. |

```gherkin
Feature: Synthesize the final response

  Scenario: Retrieved evidence is turned into readable prose
    Given the retriever returned one or more relevant chunks
    When the companion composes the user-facing answer
    Then I see a short prose answer I can read without specialist jargon as the default
    And I can still see the supporting citations

  Scenario: Raw chunks are not the only user-facing output
    Given the retriever returned relevant chunks
    When I view the answer
    Then I do not receive an unformatted dump of chunks as the only content
```

### E02 — Optional personal health context (CC06, CC22)

#### US-E02-01 Optionally share conditions and habits

As an app user, I want to provide personal conditions and habits only if I choose to, so that later answers can be relevant without making context mandatory.

| INVEST | How this story meets it |
| --- | --- |
| Independent | Sharing is a session input; it does not need BMI, HITL, or extra KBs. |
| Negotiable | Which fields are collected in the first increment can be reduced. |
| Valuable | Enables optional personalization agreed in the vision. |
| Estimable | Capture and store context for the current session. |
| Small | One sprint for optional fields + confirmation. |
| Testable | Share, skip, and confirmation paths. |

```gherkin
Feature: Share health condition and habits

  Scenario: User shares optional context
    Given I have an active chat session
    And I have not been required to enter health data
    When I share that I have a lactose intolerance and sit most of the day
    Then the companion confirms it will use that context for this session
    And I can continue asking questions

  Scenario: User declines to share context
    Given I have an active chat session
    When I skip providing personal health context
    Then I can still ask lifestyle questions
    And the companion does not block the conversation
```

#### US-E02-02 Receive answers that use shared context

As an app user, I want answers to take into account the conditions and habits I already shared in this session, so that guidance is relevant to me rather than generic.

| INVEST | How this story meets it |
| --- | --- |
| Independent | Needs session context from US-E02-01; not extra KBs or HITL. |
| Negotiable | How strongly context steers retrieval vs wording can be tuned. |
| Valuable | Closes the “generic content ignores me” gap in the vision. |
| Estimable | One question with context vs without. |
| Small | One sprint after optional context is captured. |
| Testable | Context appears in the answer path; it does not become a diagnosis. |

```gherkin
Feature: Use shared personal context

  Scenario: Shared intolerance is reflected in diet guidance
    Given I shared a lactose intolerance in this session
    And the index contains diet guidance
    When I ask what to consider for a breakfast pattern
    Then the informational answer takes lactose intolerance into account
    And the answer still includes citations from the index
    And the answer is not a diagnosis

  Scenario: Context is not used as a clinical conclusion
    Given I shared a pre-existing condition in this session
    When I ask a lifestyle question
    Then the companion does not conclude that I have an additional disease
```

#### US-E02-03 Keep optional health data inside the privacy policy

As an app user, I want optional health context handled under the privacy policy and never used to train models, so that sharing context does not create a PHI training pipeline.

| INVEST | How this story meets it |
| --- | --- |
| Independent | Policy behavior can be proven without extra KBs or the evaluator. |
| Negotiable | HIPAA vs GDPR wording is still an open market question; the no-PHI-training rule is not. |
| Valuable | Meets the pitch constraint and NFR for privacy. |
| Estimable | No-training rule + session handling + user-visible notice. |
| Small | One sprint for policy notice and pipeline constraint. |
| Testable | Training path rejects user PHI; user can proceed without sharing. |

```gherkin
Feature: Privacy of optional health context

  Scenario: Shared context is not used for training
    Given I shared personal health context in a session
    When that session data is processed
    Then it is not ingested into a training or fine-tuning corpus
    And knowledge-base ingest still uses only open or synthetic sources

  Scenario: Privacy notice is visible before sharing
    Given I am about to share conditions or habits
    When I view the sharing step
    Then I see that sharing is optional
    And I see that the companion is not a diagnostic device
    And I see that personal health data is not used to train models
```

### E03 — Cited RAG retrieval (CC04, CC07)

#### US-E03-01 Get an answer grounded in retrieved chunks

As an app user, I want answers grounded in chunks retrieved from the curated index, so that I do not receive a generic ungrounded LLM reply.

| INVEST | How this story meets it |
| --- | --- |
| Independent | First index only; router, extra KBs, and evaluator can wait. |
| Negotiable | Chunk size, retriever, and top-k are implementation choices. |
| Valuable | Proves the Sprint 1 retrieval-to-response slice. |
| Estimable | One query → retrieve → generate from those chunks. |
| Small | One sprint with CC01–CC03 enablers in place. |
| Testable | Answer is traceable to retrieved chunks. |

```gherkin
Feature: Ground answers in retrieved chunks

  Scenario: Answer uses retrieved evidence
    Given the first knowledge index contains a guideline chunk about aerobic activity
    When I ask how much moderate activity is generally discussed in those guidelines
    Then the companion retrieves at least one relevant chunk
    And the user-facing answer is based on the retrieved chunk rather than an ungrounded completion

  Scenario: Empty index cannot ground an answer
    Given the knowledge index has no documents
    When I ask a diet question
    Then the companion does not present an ungrounded answer as cited evidence
```

#### US-E03-02 See source citations on every answer

As an app user, I want every user-facing answer to show sources from the retrieved index, so that I can trust and verify the guidance.

| INVEST | How this story meets it |
| --- | --- |
| Independent | Citation rendering can ship on top of one retriever. |
| Negotiable | Citation format (title, URL, chunk id) can be adjusted. |
| Valuable | Citation NFR and Sprint 1 demo bar. |
| Estimable | One citation block per answer. |
| Small | One sprint after retrieval works. |
| Testable | At least one valid index citation, or no cited answer. |

```gherkin
Feature: Cite retrieved sources

  Scenario: Successful answer includes a valid citation
    Given the retriever returned a chunk from the first index
    When I receive the user-facing answer
    Then the answer includes at least one citation
    And that citation points to a source that exists in the index

  Scenario: Citation is not a fabricated source
    Given the retriever returned chunks only from source A
    When I receive the user-facing answer
    Then I do not see a citation to a source that was not retrieved
```

#### US-E03-03 Get a safe fallback when retrieval finds nothing

As an app user, I want to be told when the index has no supporting evidence, so that the companion does not invent clinical-sounding text.

| INVEST | How this story meets it |
| --- | --- |
| Independent | Fallback policy can be proven with one index. |
| Negotiable | Exact fallback copy can change; fabricating sources cannot. |
| Valuable | Mitigates risk R1 (ungrounded / fabricated guidance). |
| Estimable | One no-hit path. |
| Small | One sprint as a retrieval edge case. |
| Testable | No-hit → explicit lack of evidence, no fake citation. |

```gherkin
Feature: No-evidence fallback

  Scenario: Question with no supporting chunks
    Given the index has no chunks that match my question
    When I ask that question
    Then I am told there is no cited evidence for the topic
    And I do not receive a fabricated citation
    And I do not receive a diagnosis

  Scenario: Low-confidence retrieval is not dressed up as evidence
    Given retrieved chunks are below the agreed relevance threshold
    When the companion prepares an answer
    Then it does not present those chunks as sufficient evidence
```

### E04 — Knowledge-base lifecycle (CC03, CC10–CC14)

#### US-E04-01 Curate and ingest the first open-source knowledge base

As a health specialist, I want to select open guidelines or papers and ingest them into the first index, so that RAG has a credible corpus with no real patient records.

| INVEST | How this story meets it |
| --- | --- |
| Independent | First index only; diet/habits/literature indices come later. |
| Negotiable | Which open source is first is a PO/specialist choice. |
| Valuable | Unlocks Sprint 1 cited answers. |
| Estimable | One corpus: select, ingest, chunk, embed, index. |
| Small | One sprint (CC03 + first pass of CC12). |
| Testable | Indexed open source is retrievable; PHI sources are rejected. |

```gherkin
Feature: First knowledge base ingest

  Scenario: Open guideline is ingested and retrievable
    Given I selected an open guideline or paper
    When I ingest, chunk, embed, and index it
    Then a user question in that domain can retrieve a chunk from that source

  Scenario: Real patient records are not ingested
    Given a source is identified as real patient or EHR data
    When I attempt to ingest it
    Then ingest is rejected
    And the index is unchanged
```

#### US-E04-02 Add diet, habits, and BMI supporting indices

As a health specialist, I want separate RAG indices for diet, habits, and BMI-supporting content, so that cited answers cover those domains after Sprint 2.

| INVEST | How this story meets it |
| --- | --- |
| Independent | Adds indices without rewriting the conversation core (proven fully in US-E04-05). |
| Negotiable | Whether BMI material is its own index or a supporting corpus can be decided in sprint planning. |
| Valuable | Sprint 2 knowledge expansion. |
| Estimable | Two to three additional corpora on the same ingest path. |
| Small | One sprint using the ingest path from US-E04-01. |
| Testable | A question in each domain retrieves from the matching index. |

```gherkin
Feature: Diet and habits knowledge bases

  Scenario: Diet question retrieves from the diet index
    Given a diet knowledge base has been indexed
    When a user asks a diet question
    Then at least one retrieved chunk comes from the diet index

  Scenario: Habits question retrieves from the habits index
    Given a habits knowledge base has been indexed
    When a user asks a healthy-habits question
    Then at least one retrieved chunk comes from the habits index
```

#### US-E04-03 Add a reference-literature index

As a health specialist, I want to index scientific or reference papers, so that retrieval still works on more technical content in Sprint 3.

| INVEST | How this story meets it |
| --- | --- |
| Independent | Additional corpus; conversation core stays as-is. |
| Negotiable | Which papers are in the first literature set is negotiable. |
| Valuable | Sprint 3 expansion and later citation quality. |
| Estimable | One additional index on the existing ingest path. |
| Small | One sprint. |
| Testable | A technical question retrieves from the literature index. |

```gherkin
Feature: Reference literature knowledge base

  Scenario: Technical question retrieves from literature
    Given a reference-literature knowledge base has been indexed
    When a user asks a question that requires those papers
    Then at least one retrieved chunk comes from the literature index
    And the user-facing answer includes a citation to that source

  Scenario: Literature ingest still rejects PHI
    Given a candidate source contains real patient records
    When I attempt to add it to the literature index
    Then ingest is rejected
```

#### US-E04-04 Withdraw outdated sources so they stop grounding answers

As a health specialist, I want to drop stale sources from an index, so that users are not guided by obsolete content.

| INVEST | How this story meets it |
| --- | --- |
| Independent | Operates on an existing index; does not need the chat UI or evaluator. |
| Negotiable | Soft-delete vs hard-delete is an implementation choice. |
| Valuable | Protects users from obsolete guidance (original CC13 epic). |
| Estimable | Remove source → no longer retrieved or cited. |
| Small | One sprint for remove + verify. |
| Testable | Removed source cannot be retrieved or cited afterward. |

```gherkin
Feature: Remove outdated information

  Scenario: Stale source is withdrawn and no longer retrieved
    Given source S is indexed and currently retrievable
    When I remove source S from the index
    Then a later question does not retrieve chunks from source S
    And a later answer does not cite source S

  Scenario: Removing a source that is already absent is safe
    Given source S is not present in the index
    When I request removal of source S
    Then the index remains usable
    And I receive a clear indication that there was nothing to remove
```

#### US-E04-05 Reindex additional knowledge bases without changing the chat core

As a knowledge curator, I want to add at least two additional knowledge bases without modifying the conversation core, so that content can scale independently (Sprint 4 extensibility).

| INVEST | How this story meets it |
| --- | --- |
| Independent | Assumes ingest exists; does not need HITL or the Sprint 6 evaluator. |
| Negotiable | Which two KBs are used as the proof can follow Sprints 2–3. |
| Valuable | Sprint 4 success criterion. |
| Estimable | Two reindex operations + conversation core unchanged. |
| Small | One sprint as the extensibility proof, after ingest exists. |
| Testable | ≥2 KBs added; chat module not modified to make them work. |

```gherkin
Feature: Independent reindex

  Scenario: First additional knowledge base is reindexed
    Given the conversation core is already serving cited answers from the first index
    When I ingest and index an additional knowledge base
    Then user questions can retrieve from that additional index
    And the conversation core does not need a code change for the new corpus

  Scenario: Second additional knowledge base is reindexed
    Given one additional knowledge base is already live
    When I ingest and index a second additional knowledge base
    Then user questions can retrieve from both additional indices
    And the conversation core still does not need a code change for the new corpora
```

### E05 — BMI wellbeing indicator (CC09)

#### US-E05-01 Calculate BMI from height and weight I share

As an app user, I want to compute BMI from height and weight I share, so that I have a basic wellbeing indicator alongside lifestyle guidance.

| INVEST | How this story meets it |
| --- | --- |
| Independent | Calculator can ship without extra literature KBs or HITL. |
| Negotiable | Units (metric/imperial) and where it sits in chat are negotiable. |
| Valuable | Backlog wellbeing indicator; supports Sprint 2 BMI content. |
| Estimable | Two inputs → one BMI value + informational framing. |
| Small | One sprint. |
| Testable | Known inputs produce the expected BMI. |

```gherkin
Feature: Calculate BMI

  Scenario: Valid height and weight produce a BMI value
    Given I have an active chat session
    When I share a height of 170 cm and a weight of 65 kg
    Then I see a BMI value calculated from those measurements
    And the value is presented as a wellbeing indicator
    And the response includes the not-diagnostic disclaimer

  Scenario: BMI is not presented as a diagnosis
    Given I received a BMI value
    Then the companion does not classify me as a clinical case
    And it does not prescribe treatment from the BMI alone
```

#### US-E05-02 Handle missing or invalid BMI inputs

As an app user, I want the companion to reject incomplete or invalid measurements, so that I am not given a misleading BMI.

| INVEST | How this story meets it |
| --- | --- |
| Independent | Validation of the same calculator; no extra systems. |
| Negotiable | Error copy and retry UX can change. |
| Valuable | Prevents unsafe or nonsense indicators. |
| Estimable | A small set of invalid-input cases. |
| Small | Same sprint as US-E05-01 or the next one. |
| Testable | Missing, zero, and non-numeric inputs fail closed. |

```gherkin
Feature: Validate BMI inputs

  Scenario: Missing measurement is not calculated
    Given I have an active chat session
    When I ask for my BMI but share only my height
    Then I am asked for the missing weight
    And no BMI value is shown

  Scenario: Invalid measurement is rejected
    Given I have an active chat session
    When I share a height of 0 cm or a non-numeric weight
    Then I am told the measurements are invalid
    And no BMI value is shown
```

### E06 — Web chat and session memory (CC15, CC08)

#### US-E06-01 Use a web chat end to end

As an app user, I want a functional web chat, so that I can talk to the companion and see cited answers without a native app.

| INVEST | How this story meets it |
| --- | --- |
| Independent | Can wrap an already-working RAG + LLM core. |
| Negotiable | Layout and widgets are negotiable; web channel is not (native apps are out of scope). |
| Valuable | Sprint 5 user-facing increment. |
| Estimable | Send, receive, show answer + citations. |
| Small | One sprint on top of the core. |
| Testable | Browser conversation round-trip. |

```gherkin
Feature: Web chat

  Scenario: User sends a question and sees a cited answer
    Given I open the Clinical Companion web chat
    When I type a diet question and send it
    Then I see the companion's informational answer in the thread
    And I see at least one citation when evidence was retrieved

  Scenario: Empty message is not sent as a question
    Given I open the web chat
    When I try to send an empty message
    Then no companion answer is generated
    And I remain in the chat
```

#### US-E06-02 Keep follow-up context inside one session

As an app user, I want thread memory within a single conversation, so that follow-up questions stay coherent.

| INVEST | How this story meets it |
| --- | --- |
| Independent | Session memory only; no cross-user profile and no EHR. |
| Negotiable | How much of the thread is sent to the model can be tuned. |
| Valuable | In-scope conversation process. |
| Estimable | Referents like “that breakfast” resolve in-session. |
| Small | One sprint. |
| Testable | In-session follow-up vs new session. |

```gherkin
Feature: Session-scoped conversation memory

  Scenario: Follow-up uses the current thread
    Given I asked about breakfast patterns in this session
    And I received an answer
    When I ask "Can you make that more practical for weekdays?"
    Then the companion interprets "that" as the breakfast guidance from this thread

  Scenario: Memory does not span a new session
    Given I shared personal habits in a previous session that is now closed
    When I start a new session and ask a question
    Then the companion does not reuse the previous session's personal context
```

#### US-E06-03 Start cleanly without leaking another session's data

As an app user, I want a new session to start without someone else's or my previous optional health context, so that session memory cannot leak.

| INVEST | How this story meets it |
| --- | --- |
| Independent | Complements US-E06-02; no extra KBs required. |
| Negotiable | Session-timeout rules can be decided in planning. |
| Valuable | Privacy NFR for conversation data. |
| Estimable | Isolation of session state. |
| Small | One sprint with US-E06-02 or immediately after. |
| Testable | Two sessions cannot read each other's optional context. |

```gherkin
Feature: Session isolation

  Scenario: Two concurrent users do not share context
    Given user A shared a lactose intolerance in session A
    And user B has session B with no shared context
    When user B asks a breakfast question
    Then the answer for user B does not mention user A's lactose intolerance

  Scenario: Closed session context is not auto-loaded
    Given I closed a session where I had shared health context
    When I open a new session
    Then that context is not preloaded
    And sharing health context is optional again
```

### E07 — Answer quality and evaluation (CC17–CC19)

#### US-E07-01 Draft and iterate a specialist response until it meets quality

As a health specialist, I want to draft and refine answers until they meet the quality bar, so that users receive accurate informational guidance (HITL in later sprints).

| INVEST | How this story meets it |
| --- | --- |
| Independent | Can run on saved drafts without the full Sprint 6 evaluator. |
| Negotiable | How many revision cycles and what “quality” means can be agreed per sprint. |
| Valuable | Human review before treatment-like text (pitch constraint). |
| Estimable | Draft → review → revise loop on one answer. |
| Small | One sprint once answers are persisted. |
| Testable | Unapproved treatment-like text is not auto-sent. |

```gherkin
Feature: Specialist iteration (HITL)

  Scenario: Specialist revises a draft until it is accepted
    Given a cited draft answer exists
    When I revise it and mark it as meeting quality
    Then the accepted version is the one that can be shown to the user
    And the revision history is available for later evaluation

  Scenario: Treatment-like text is not sent without review
    Given a draft includes treatment-like instructions
    And it has not been accepted by a specialist
    When the system considers user-facing publication
    Then that draft is not auto-sent to the app user
```

#### US-E07-02 Evaluate accuracy, citation validity, and escalation

As a health specialist, I want a repeatable assessment of answers, so that quality holds as the corpus grows.

| INVEST | How this story meets it |
| --- | --- |
| Independent | Evaluator can run on an eval set without changing ingest. |
| Negotiable | Scoring rubric details can evolve; the three dimensions cannot disappear. |
| Valuable | Sprint 6 evaluation framework. |
| Estimable | Three checks: accuracy, citation validity, escalation correctness. |
| Small | One sprint to score an eval set. |
| Testable | Each dimension has a pass/fail oracle. |

```gherkin
Feature: Evaluate responses

  Scenario: Cited in-domain answer passes citation validity
    Given an eval question whose source is in the index
    And the companion answered with a citation to that source
    When I run the evaluator
    Then citation validity for that item is recorded as pass

  Scenario: Missing escalation on a diagnostic question fails
    Given an eval question that should be escalated to a clinician
    And the companion answered without advising clinician consult
    When I run the evaluator
    Then escalation correctness for that item is recorded as fail
```

#### US-E07-03 Measure citation coverage on the eval set

As a team member, I want citation and quality metrics on an evaluation set, so that the Sprint 4 bar (≥90% of questions with at least one valid retrieved citation) is measurable.

| INVEST | How this story meets it |
| --- | --- |
| Independent | Needs an eval set and citations; not the web UI. |
| Negotiable | Eval-set size and items can grow; the 90% bar is fixed for Sprint 4. |
| Valuable | Proven Architecture evidence. |
| Estimable | Aggregate metric over the eval set. |
| Small | One sprint once answers are cited. |
| Testable | Numeric coverage vs 90%. |

```gherkin
Feature: Eval-set citation coverage

  Scenario: Coverage meets the Sprint 4 bar
    Given an evaluation set of questions
    When each question is answered and citations are checked
    Then at least 90% of questions have at least one valid citation from the index

  Scenario: Coverage miss is visible
    Given the current run is below 90% cited answers
    When I view the metric
    Then I see the measured percentage
    And I can see which questions lacked a valid citation
```

### E08 — Observability and conversation history (CC20, CC21)

#### US-E08-01 Inspect traces, evals, and run logs for an answer

As a team member, I want traces, evals, golden datasets, and run logs, so that answer quality and safety can be monitored.

| INVEST | How this story meets it |
| --- | --- |
| Independent | Can instrument one RAG path without the chat UI polish. |
| Negotiable | Tooling (Langfuse, local logs, etc.) is open. |
| Valuable | In-scope observability NFR; supports R1 mitigation. |
| Estimable | Trace a single question through retrieve → generate → citations. |
| Small | One sprint for the first tracing slice. |
| Testable | A run can be replayed from logs. |

```gherkin
Feature: Observability of an answer

  Scenario: A cited answer produces a trace
    Given observability is enabled
    When a user question is answered with retrieval
    Then a trace records the query, retrieved chunk ids, model call, and citations
    And a run log is stored for that answer

  Scenario: Golden item can be compared to a run
    Given a golden dataset item exists for a known question
    When I execute that question
    Then I can compare the run's citations to the golden citations
```

#### US-E08-02 Persist conversation history under privacy constraints

As a team member, I want conversation data and history saved, so that sessions can be audited and evaluated without creating a PHI training pipeline.

| INVEST | How this story meets it |
| --- | --- |
| Independent | Persistence can start with session transcripts; training remains out of scope. |
| Negotiable | Retention window can be set in planning. |
| Valuable | Enables eval and audit; constrained by CC22. |
| Estimable | Store, retrieve, and exclude from training. |
| Small | One sprint. |
| Testable | History available for audit; not used to train. |

```gherkin
Feature: Conversation history

  Scenario: Session can be retrieved for audit
    Given a session produced a cited answer
    When I look up that session by its id
    Then I can see the questions, answers, and citations
    And access is limited to the agreed audit/eval use

  Scenario: History is not a training corpus
    Given conversation history is stored
    When a training or fine-tuning job is prepared
    Then those transcripts are not included
    And only public or synthetic datasets are eligible
```
