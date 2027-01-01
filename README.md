<div align="center">

# 🟠 Orange Pulse

### From customer complaints to actionable service intelligence

**Residential Fibre · Casablanca · Human-validated incident intelligence**

Project proposed for the **Orange Digital Center Hackathon PFE 2027**

**📋 Planning & design** · **👥 Five-person team** · **🧪 Simulated-data prototype**

[📘 Project Reference](Orange-Pulse-Architecture-Illustrated.pdf) · [🗺️ Development Roadmap](Roadmap.png)

</div>

---

## 💡 Project Overview

**Orange Pulse connects individual Fibre connectivity reports with evidence-backed incident suggestions and clear customer updates.**

A customer reports a problem and receives a traceable case. The platform suggests a symptom category, compares related reports and flags unusual activity. A support supervisor reviews the evidence before confirming an incident or publishing an update.

The project explores how this workflow could improve customer visibility and support-team coordination. These benefits remain hypotheses until validated through research and an appropriate pilot.

> **Our product promise:** Make every customer report contribute to a clearer understanding of service quality and a more transparent support experience.

### 🎯 Who is it for?

| User | What Orange Pulse should help them do |
| --- | --- |
| **Residential Fibre customer in Casablanca** | Report symptoms, retain a reference, follow progress and confirm recovery. |
| **Support adviser** | Review individual complaints and correct suggested classifications. |
| **Support supervisor** | Investigate related reports, validate incident suggestions and approve communication. |
| **Technical investigator** | Review supporting evidence without treating correlation as a verified network diagnosis. |

Orange already provides digital assistance channels. Orange Pulse is a proposed complementary capability; the team does not assume knowledge of Orange’s internal systems or claim an official integration or endorsement.

## 🔄 The Customer-to-Incident Journey

```mermaid
flowchart LR
    A[Customer reports symptoms] --> B[Core saves case and reference]
    B --> C[Triage suggests a category]
    C --> D[Incident service examines related reports]
    D --> E{Supervisor review}
    E -->|Accept| F[Confirm incident and approve update]
    E -->|Reject| G[Continue individual case handling]
    F --> H[Customer follows progress]
    H --> I{Recovery confirmed?}
    I -->|Yes| J[Close individual case]
    I -->|No| G
```

**AI suggests; people decide.** A suspected incident is not a confirmed network failure. Resolving a shared incident does not automatically prove that every customer has recovered.

## ✨ Focused MVP

| Module | Planned capability |
| --- | --- |
| 📝 **Complaint reporting** | Short report form, approximate area, symptom timing and unique case reference. |
| 📍 **Case tracking** | Individual status history, progress updates, recovery confirmation and reopening. |
| 🏷️ **Assisted triage** | Symptom classification, missing-information prompts, uncertainty and human correction. |
| 🔎 **Incident intelligence** | Related-report grouping and unusual-activity suggestions with supporting evidence. |
| 👤 **Human review** | Accept or reject suggestions, correct case membership and record decisions. |
| 🔔 **Approved updates** | Publish reviewed in-app messages to linked demo customers. |
| 📊 **Operational visibility** | Open cases, case age, incident suggestions, review outcomes and relevant timestamps. |

### 🚧 Outside the MVP

- Mobile, enterprise and non-Casablanca service journeys.
- Billing disputes and commercial account management.
- Live Orange, Max it, WhatsApp, SMS or network-system integrations.
- Network-failure prediction, automatic root-cause diagnosis or autonomous repair.
- Guaranteed restoration estimates, churn prediction and open-ended chatbot support.

A small reviewed troubleshooting library is an optional enhancement after the complete core journey works.

## 🏗️ Proposed Architecture

**Three backend services, one web application and one independent evaluation workstream.**

```mermaid
flowchart TB
    WEB[Web application — Fatima] -->|Authorized requests| CORE[Core Case Service — Mohammed]
    IDP[Existing identity provider] -.->|Identity validation| CORE
    CORE -->|Minimized complaint text| TRIAGE[Triage Service — Hiba]
    TRIAGE -->|Category and uncertainty| CORE
    CORE -->|Case history and triage results| INCIDENT[Incident Service — Chaimae]
    INCIDENT -->|Suggestions and evidence| CORE
    CORE --> DB[(Core-owned operational database)]
```

| Component | Owns | Boundary |
| --- | --- | --- |
| **Core Case Service** | Cases, access checks, authoritative incident state, approvals, customer messages and audit history. | AI output cannot directly authorize publication. |
| **Triage Service** | Symptom qualification and uncertainty handling. | Does not diagnose the network or own case status. |
| **Incident Service** | Grouping and unusual-activity suggestions. | Does not confirm incidents or publish customer updates. |
| **Web application** | Customer, supervisor and dashboard screens. | Uses Core APIs; does not access service databases directly. |
| **Evaluation workstream** | Independent evidence, metrics and unseen evaluation cases. | Is not an additional runtime microservice. |

### 🛡️ Reliability Rules

- Save the complaint **before** AI processing.
- Continue individual case handling when an AI service is unavailable.
- Require human approval for collective incident updates.
- Keep each customer’s case private and independently traceable.
- Use versioned contracts, correlation IDs and idempotent processing.
- Preserve uncertainty; never invent a diagnosis or restoration promise.

## 👥 Meet the Team

Assignments below are the proposed ownership baseline, subject to each member’s availability and team confirmation.

| Team member | Role | Accountable deliverables |
| --- | --- | --- |
| **Mohammed Tahalla** · Captain | Product, Core Backend & Integration Lead | Product scope, core workflow, access control, approvals, end-to-end integration and release coordination. |
| **Fatima Ezzahra** | Frontend & Operational Visualization Engineer | Customer screens, supervisor screens, dashboard presentation and interface tests. |
| **Hiba Nadiri** | Triage & AI Integration Engineer | Symptom labels, development examples, classification API, uncertainty handling and triage integration checks. |
| **Chaimae Hasnaoui** | Incident Intelligence & Data Lead | Grouping, activity alerts, incident API and development simulation scenarios. |
| **Chayma** | Statistical Evaluation & Impact Analyst | Discovery synthesis, KPI definitions, independent evaluation scenarios and evidence report. |

### 🤝 How We Avoid Overlap

- **Mohammed** owns the connected workflow; each service owner owns their service contract, implementation and local tests.
- **Fatima** presents indicators; **Chayma** defines them; **Mohammed** exposes operational aggregates.
- **Chaimae** creates development simulations; **Chayma** controls unseen evaluation cases.
- **Hiba** qualifies individual symptoms; **Chaimae** examines patterns across reports.
- Every major deliverable has **one accountable owner**, with collaborators and a backup to be confirmed.


## 🗺️ Development Roadmap & Parallel Work

| Phase | Shared objective | Parallel execution |
| --- | --- | --- |
| **1 · Foundation** | Agree scope, states, interfaces and acceptance criteria. | Each owner defines their inputs, outputs, fixtures and test needs. |
| **2 · Build in parallel** | Make each component work independently. | Core workflow, mocked UI, triage API, incident API and evaluation cases progress together. |
| **3 · Integrate** | Connect one complete customer-to-update journey. | Replace mocks, connect services and check actual outputs. |
| **4 · Validate** | Verify correctness, resilience and usefulness. | Owners fix defects; Chayma evaluates frozen versions independently. |
| **5 · Demonstrate** | Deliver a reproducible, clearly explained prototype. | Freeze versions, prepare evidence, rehearse scenarios and retain a demo backup. |

> **Parallel-work rule:** Agree contracts first, then develop with mocks and fixtures. A teammate should not need to wait for another service to be complete before starting.

Phases describe dependency order, not promised dates. Durations depend on team availability and the confirmed prototype delivery window.

![Orange Pulse parallel development swimlane roadmap](Roadmap.png)

## 🧰 Proposed Technology Stack

These are architecture recommendations, **not finalized team decisions or installed dependencies**. Supported versions will be pinned during setup.

| Layer | Proposed technology | Purpose |
| --- | --- | --- |
| Web application | React + TypeScript | Customer and supervisor interfaces. |
| Core service | Java + Spring Boot | Transactional workflows, authorization and orchestration. |
| Intelligence services | Python + FastAPI | Triage and incident analysis APIs. |
| Persistence | PostgreSQL | Authoritative operational data with explicit service ownership. |
| Modelling | Rules, statistical baselines; scikit-learn where justified | Establish understandable, measurable intelligence. |
| Identity | Existing OIDC provider; Keycloak proposed | Authentication through an established implementation. |
| Local environment | Docker Compose | Reproducible multi-service demonstration. |
| API contracts | OpenAPI + JSON | Shared schemas, fixtures and compatibility checks. |
| Verification | JUnit, pytest, frontend and browser journey tests | Service, contract and end-to-end checks. |

Kafka, Kubernetes, service mesh and a separate BI platform are deferred unless an actual requirement justifies them.

## 🧪 Data, Evaluation & Responsible AI

The demonstration assumes **fictional customers and explicitly simulated operational events**. It does not require confidential Orange data or production telemetry.

We will distinguish public external data, team-authored examples and simulated events. Development and evaluation scenarios remain separate to reduce leakage and misleading results.

| Evaluation area | Evidence to collect |
| --- | --- |
| Classification | Per-category quality, correction rate, abstention and baseline comparison. |
| Grouping | Correct and incorrect incident links, including unrelated nearby complaints. |
| Alerts | Missed incidents, false alerts and delay from the first relevant report. |
| Customer usability | Task completion, errors and time without coaching. |
| Workflow control | Recorded approvals, correct audience selection and reopening behaviour. |
| Privacy & resilience | Access-isolation checks and service-outage fallback tests. |

No accuracy, financial savings, call reduction or customer-retention improvement has been established. Synthetic results demonstrate behaviour under stated scenarios, not production effectiveness.

## 📚 Project Documentation

| Resource | Purpose |
| --- | --- |
| [Illustrated project reference · PDF](Orange-Pulse-Architecture-Illustrated.pdf) | Requirements, modules, architecture, service communication, roles and five landscape visuals. |
| [Swimlane roadmap](Roadmap.png) | Development order and dependencies by teammate. |


## 🚀 Current Status & Next Steps

**This repository currently contains planning documents and visuals. Application code, installation commands and deployment instructions will be added after technical decisions are validated.**

- [x] Adopt the focused residential Fibre/Casablanca MVP.
- [x] Prepare the team validation reference.
- [x] Draft service boundaries and parallel workstreams.
- [x] Create the illustrated architecture document.
- [ ] Confirm individual ownership, availability and backups.
- [ ] Validate user needs and operational review assumptions.
- [ ] Approve the stack, taxonomy, languages and API contracts.
- [ ] Agree evaluation thresholds and data-handling rules.
- [ ] Build, integrate, evaluate and rehearse the MVP.

### ✅ Working Agreement

Use clear tasks with an owner, dependencies, deliverable and acceptance criteria. Review interface changes with affected teammates. Record scope decisions explicitly. Prioritize a complete, reliable customer journey over extra features.

---

<div align="center">

**🟠 Orange Pulse — Clear ownership. Explainable suggestions. Human-approved action.**

*Student project proposal · No official Orange endorsement or production integration claimed.*

</div>
