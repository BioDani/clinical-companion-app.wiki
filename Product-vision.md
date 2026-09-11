# Product vision

Shared-vision document for leaving Inception (the *Stakeholder Vision* milestone). It combines the [DAD Inception process goals](https://www.pmi.org/disciplined-agile/inception-goals) with the course flow: product-owner interview → user story map → initial product backlog ([scope example](https://misw-4201-procesosdesarrolloagil.github.io/mt2_procesos_guias_proyecto/semanas/inception/semana2/s2_ejemplo_alcance)).

| Field | Value |
| --- | --- |
| Product | {name} |
| Organization / case | {client or brief} |
| Team | {names} |
| Version | 0.1 |
| Date | {YYYY-MM-DD} |
| Phase | Inception |

---

## 1. Shared vision

*DAD: Develop Common Vision.* One page that aligns the team and stakeholders on what is being built, for whom, and what counts as success. Enough for the *Stakeholder Vision* milestone; this is not an SRS.

### 1.1 Vision statement

{One or two sentences: who, need, product, differentiation.}

### 1.2 Motivation and business objectives

{Why the product exists. Measurable objectives if already agreed.}

### 1.3 Success criteria

{How we will know the vision is viable and sufficient to enter Construction.}

---

## 2. Alignment with the enterprise

*DAD: Align with Enterprise Direction.* Constraints and assets the product cannot ignore (policies, existing systems, brand, security, data).

{Short list, or “not applicable / still unknown”.}

---

## 3. Initial team

*DAD: Form Team.* Who starts Inception and who will decide scope, architecture, and release. Typical DAD roles: Product Owner, Architecture Owner, Team Lead, team members.

| Role | Person | Responsibility in this document |
| --- | --- | --- |
| Product Owner | | Vision and backlog priority |
| Architecture Owner | | Technical strategy (link, not detail) |
| Team Lead | | Facilitation of Inception |
| {others} | | |

---

## 4. Explore scope

*DAD: Explore Scope.* Understand *just enough* of what stakeholders want so Construction can start with realistic expectations. The course works this in three steps.

### 4.1 Product-owner interview

*Course: step one.* Transcript or synthesis of the conversation (motivation, profiles, features, business rules, notifications, reports). Do not fill this with a sample case.

**Participants:** {PO / analyst / others}  
**Date:** { }

{Dialogue or notes by topic. Leave empty until there is an interview or brief.}

### 4.2 Purpose of the solution

{What problem the system solves, in one sentence. Distinct from the business vision if needed.}

### 4.3 Personas and profiles

{Administrator, producer, consumer, and so on. What each can do at a high level.}

| Profile | Goal in the product | Notes |
| --- | --- | --- |
| { } | { } | { } |

### 4.4 Business processes and cadence

{Operating cycles: for example weekly, offer windows, market opening, delivery. Empty if still unknown.}

### 4.5 Quality and non-functional requirements

*Explore Scope asks for explicit NFRs (security, availability, notifications, audit, and so on).*

| Requirement | Description | Source |
| --- | --- | --- |
| { } | { } | {interview / case} |

### 4.6 User story map

*Course: step two.* Activities (horizontal) × stories (vertical) by profile. Link a Miro/board or embed an image. If there is no map yet, leave this block empty.

**See:** {link or path to the map}

{What the map must make evident: journeys by profile and scope gaps.}

### 4.7 Initial product backlog

*Course: step three.* Prioritizable list, stable IDs, short titles. Use *As a / I want / so that* when detail already exists (as in the Jira example). Treat this as a DAD *work item list* later if spikes, defects, or technical work are added.

| ID | Title | As a | I want | So that | Notes |
| --- | --- | --- | --- | --- | --- |
| {AP01} | { } | { } | { } | { } | { } |

### 4.8 Work-management strategy

{How work is prioritized and how change is accepted: Scrum product backlog vs DAD work item list; tool (Jira, and so on).}

---

## 5. Architecture strategy (pointer only)

*DAD: Identify Architecture Strategy.* Do not develop context, domain, component, or deployment models here.

**See architecture vision:** {path or “pending”}

{One sentence: buy vs build, extend vs greenfield, technical risks to prove early.}

---

## 6. Release plan

*DAD: Plan the Release.* Likely scope of the first release, cadence (sprints), and lightweight milestones (*Stakeholder Vision*, *Proven Architecture*, *Sufficient Functionality*, *Production Ready*).

| Milestone | Intent | Evidence | Target date |
| --- | --- | --- | --- |
| Stakeholder Vision | Initial vision and scope agreed | This document + map + backlog | { } |
| Proven Architecture | { } | { } | { } |
| { } | { } | { } | { } |

---

## 7. Test strategy

*DAD: Develop Test Strategy.* Initial approach: what is tested, by whom, environments, automation. Minimum Inception detail.

{ }

---

## 8. Funding and viability

*DAD: Secure Funding.* What is being funded (Inception vs Construction), cost/schedule assumptions, and open questions for the sponsor.

{ }

---

## 9. Risks and impediments

Typical Inception output ([coaching inception](https://www.pmi.org/disciplined-agile/team-lead/practice-coaching-inception)): concerns that could sink the vision or the first release.

| ID | Risk / impediment | Impact | Initial mitigation |
| --- | --- | --- | --- |
| { } | { } | { } | { } |

---

## 10. Stakeholder Vision milestone checklist

Check only with evidence in this document or its links. Do not check as a courtesy.

- [ ] Vision and success criteria agreed with the PO / stakeholders
- [ ] Interview or scope brief captured
- [ ] Profiles and business processes sketched
- [ ] User story map (or equivalent) available
- [ ] Initial backlog sufficient for the first iterations
- [ ] NFRs identified at least as a list
- [ ] Architecture strategy linked or explicitly deferred
- [ ] Risks visible and release sketched
