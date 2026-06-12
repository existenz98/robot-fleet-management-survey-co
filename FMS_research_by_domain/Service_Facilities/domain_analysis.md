# Service / Facilities FMS Domain Analysis

Domain: Service robots / facilities / cleaning / delivery / telepresence  
Products covered: ugo Platform, BrainOS Fleet Management Tools, Relay Robotics ROC / API, Ava Robotics Platform  
Analysis date: 2026-06-12

## Product Shortcuts

- **ugo Platform**: [folder](01_ugo/) | [feature analysis](01_ugo/feature_analysis.md)
- **BrainOS Fleet Management Tools**: [folder](02_BrainOS/) | [feature analysis](02_BrainOS/feature_analysis.md)
- **Relay Robotics ROC / API**: [folder](03_Relay_Robotics/) | [feature analysis](03_Relay_Robotics/feature_analysis.md)
- **Ava Robotics Platform**: [folder](04_Ava_Robotics/) | [feature analysis](04_Ava_Robotics/feature_analysis.md)


## Overall Statement

Service and facilities FMS products manage robots that perform recurring indoor service workflows: cleaning, delivery, guidance, telepresence, remote assistance, and facility support. Compared with warehouse or security systems, this domain emphasizes simple operator workflows, task completion, proof-of-work, user/session management, facility integrations, and human-in-the-loop service operations.

The domain is broad and the products differ sharply. BrainOS is closest to a fleet monitoring/reporting platform for cleaning and retail/service robots. Relay Robotics centers on delivery workflows and API integration. Ava Robotics centers on telepresence sessions and enterprise integrations. ugo is a robot-integrated service platform with no-code automation, guidance, and facility/security service workflows.

## Products In This Domain

| Product | Main Service-FMS Role | Strongest Evidence Areas | Architecture Style |
|---|---|---|---|
| ugo Platform | Service/humanoid robot operations platform | No-code automation, guidance, patrol/service workflows, robot-integrated operation | Robot-integrated service platform with facility workflow tooling |
| BrainOS Fleet Management Tools | Cleaning/service robot fleet monitoring | Remote fleet performance monitoring, portal, proof-of-work/service reporting | Cloud/service fleet portal for autonomous service robots |
| Relay Robotics ROC / API | Indoor delivery robot operations and API | Delivery workflow, REST API docs, healthcare/facility delivery | Service delivery operations platform with integration API |
| Ava Robotics Platform | Telepresence and enterprise mobility operations | Integration pages, FAQ/support, remote presence sessions | Telepresence fleet/session platform with enterprise integrations |

## Domain Reference Architecture

```mermaid
flowchart LR
  Request["Service Demand<br/>staff request, guest request, schedule, API job, telepresence booking"]:::external
  Core["Service Workflow Core<br/>job queue, assignment, cleaning/delivery/session workflow, exception state"]:::core
  Facility["Facility Context<br/>rooms, service points, elevators, doors, calendars, helpdesk/PMS"]:::map
  Robots["Service Robot Execution<br/>cleaning, delivery, guidance, telepresence, dock/charger readiness"]:::robot
  UI["Facility Operator UI<br/>fleet portal, staff UI, mobile/kiosk, telepresence controls"]:::ui
  Reports["Completion and Support<br/>proof-of-work, delivery/session record, reports, remote support"]:::data

  Request --> Core
  Core --> Facility
  Core --> Robots
  Robots -. status / completion / exception .-> Core
  Facility -. access / destination / schedule context .-> Core
  Core --> UI
  UI -. user confirmation / intervention .-> Core
  Core --> Reports
  Reports -. completion / service evidence .-> Request

  classDef external fill:#eef0f3,stroke:#9aa3ad,color:#1d1d1d
  classDef core fill:#f4fbff,stroke:#2b8fcb,color:#1d1d1d
  classDef map fill:#fff6d8,stroke:#b8aa73,color:#1d1d1d
  classDef robot fill:#fff7f7,stroke:#d66b74,color:#1d1d1d
  classDef ui fill:#f3faef,stroke:#81aa62,color:#1d1d1d
  classDef data fill:#edf7f6,stroke:#8aa9a7,color:#1d1d1d
```

## Architectural Differences

- **Service robot platform**: ugo appears robot-integrated and workflow-oriented, with no-code automation and guidance/service workflows.
- **Cleaning/service fleet portal**: BrainOS is strongest for remote fleet performance monitoring and proof-of-work style reporting.
- **Delivery operations platform**: Relay Robotics focuses on indoor delivery and exposes REST API evidence, making integration into facility workflows important.
- **Telepresence session platform**: Ava Robotics is less about task dispatch and more about scheduled remote presence, enterprise compatibility, and support workflows.
- **Facility integration depth varies**: Relay and Ava show integration surfaces; BrainOS emphasizes fleet portal/reporting; ugo emphasizes robot-integrated automation and service capabilities.

## Common Aggregated Feature Structure

```mermaid
flowchart LR
  Root(("Service / Facilities FMS Feature Structure")):::root
  Root --> Robots["1. Service Robot Coverage"]:::robot
  Robots --> Clean["Cleaning / service robots"]:::robot
  Robots --> Deliver["Delivery robots"]:::robot
  Robots --> Presence["Telepresence / guidance robots"]:::robot
  Root --> Workflow["2. Service Workflow Management"]:::mission
  Workflow --> Requests["Requests / jobs / sessions"]:::mission
  Workflow --> Schedule["Scheduling / assignment"]:::mission
  Workflow --> Completion["Completion / exception state"]:::mission
  Root --> Facility["3. Facility Context"]:::map
  Facility --> Navigation["Indoor navigation"]:::map
  Facility --> Integrations["Elevators / doors / rooms"]:::map
  Facility --> Users["Staff / guest interaction"]:::map
  Root --> Monitoring["4. Monitoring and Reporting"]:::data
  Monitoring --> Health["Robot status and readiness"]:::data
  Monitoring --> Proof["Proof-of-work / reports"]:::data
  Monitoring --> Support["Remote support / intervention"]:::data
  Root --> Enterprise["5. Enterprise and Admin"]:::gov
  Enterprise --> API["APIs / platform integrations"]:::gov
  Enterprise --> Admin["Users / admin / support"]:::gov
  Enterprise --> Security["Security / compliance where relevant"]:::gov

classDef root fill:#f1efe7,stroke:#9b947f,color:#1d1d1d,stroke-width:2px
classDef robot fill:#fde8e8,stroke:#d66b74,color:#1d1d1d
classDef edge fill:#fff1d6,stroke:#d7a34d,color:#1d1d1d
classDef core fill:#e2f2ff,stroke:#2b8fcb,color:#1d1d1d
classDef runtime fill:#ece8ff,stroke:#8d79d6,color:#1d1d1d
classDef ui fill:#9fb8ba,stroke:#78979a,color:#1d1d1d
classDef data fill:#bdd1cf,stroke:#8aa9a7,color:#1d1d1d
classDef mission fill:#b6c7b2,stroke:#8da388,color:#1d1d1d
classDef map fill:#d6c994,stroke:#b8aa73,color:#1d1d1d
classDef traffic fill:#8e4a33,stroke:#6e3323,color:#ffffff
classDef gov fill:#d7d4cf,stroke:#aaa49b,color:#1d1d1d
```

## Aggregated Feature List (Domain Superset + Commonality)

Legend: &#10003; present | &#9680; partial / implied | &#10005; not evident. "Common core" = present (&#10003;/&#9680;) across all four products in this domain.

| Feature group / sub-feature | ugo Platform | BrainOS | Relay Robotics | Ava Robotics | Common core? |
|---|:---:|:---:|:---:|:---:|:---:|
| **Service robot coverage** |  |  |  |  |  |
| — Cleaning / facility-service robots | &#9680; | &#10003; | &#10005; | &#10005; | — |
| — Delivery robots | &#9680; | &#10005; | &#10003; | &#10005; | — |
| — Telepresence robots | &#9680; | &#10005; | &#10005; | &#10003; | — |
| — Guidance / humanoid / reception robots | &#10003; | &#10005; | &#10005; | &#9680; | — |
| — Robot readiness / battery / connectivity | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Dock / charger / home-base state | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| **Request and workflow management** |  |  |  |  |  |
| — Staff / user request intake | &#10003; | &#9680; | &#10003; | &#10003; | &#9989; |
| — API-triggered job / session request | &#9680; | &#9680; | &#10003; | &#9680; | &#9989; |
| — Scheduled / recurring service tasks | &#10003; | &#10003; | &#9680; | &#10003; | &#9989; |
| — Cleaning run workflow | &#9680; | &#10003; | &#10005; | &#10005; | — |
| — Delivery pickup/dropoff workflow | &#9680; | &#10005; | &#10003; | &#10005; | — |
| — Telepresence session booking / joining | &#10005; | &#10005; | &#10005; | &#10003; | — |
| — No-code / configurable service automation | &#10003; | &#9680; | &#9680; | &#9680; | &#9989; |
| **Facility context and navigation** |  |  |  |  |  |
| — Indoor maps / rooms / service points | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Elevators / doors / access context | &#9680; | &#9680; | &#10003; | &#9680; | &#9989; |
| — Room / station / destination management | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Facility schedule / calendar context | &#9680; | &#9680; | &#9680; | &#10003; | &#9989; |
| — Guest / patient / visitor interaction context | &#10003; | &#9680; | &#10003; | &#10003; | &#9989; |
| **Human interaction and notifications** |  |  |  |  |  |
| — Staff-facing UI | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Guest / user-facing interaction | &#10003; | &#9680; | &#10003; | &#10003; | &#9989; |
| — Arrival / completion notifications | &#9680; | &#9680; | &#10003; | &#10003; | &#9989; |
| — Handoff confirmation | &#9680; | &#9680; | &#10003; | &#9680; | &#9989; |
| — Audio/video telepresence controls | &#9680; | &#10005; | &#10005; | &#10003; | — |
| **Monitoring and support** |  |  |  |  |  |
| — Fleet portal / dashboard | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Active job / session status | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Remote support / intervention | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Diagnostics / logs / maintenance state | &#9680; | &#10003; | &#9680; | &#9680; | &#9989; |
| — Simple operator workflow for non-robotic staff | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| **Proof-of-work and reporting** |  |  |  |  |  |
| — Service completion record | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Cleaning proof-of-work / coverage report | &#9680; | &#10003; | &#10005; | &#10005; | — |
| — Delivery completion / handoff proof | &#9680; | &#10005; | &#10003; | &#10005; | — |
| — Telepresence session history | &#10005; | &#10005; | &#10005; | &#10003; | — |
| — Utilization / service-volume analytics | &#9680; | &#10003; | &#9680; | &#9680; | &#9989; |
| **Enterprise integration and admin** |  |  |  |  |  |
| — REST API / integration documentation | &#9680; | &#9680; | &#10003; | &#9680; | &#9989; |
| — Helpdesk / facility-management integration | &#9680; | &#9680; | &#9680; | &#9680; | &#9989; |
| — Calendar / meeting integration | &#10005; | &#10005; | &#10005; | &#10003; | — |
| — User / role / facility administration | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Security / privacy controls | &#9680; | &#9680; | &#9680; | &#10003; | &#9989; |
| — Telepresence session management as primary FMS workflow | &#10005; | &#10005; | &#10005; | &#10003; | — |

## Representative Visual Evidence

### Relay Robotics


![Relay REST API docs](03_Relay_Robotics/screenshots/ui_pages/ui_page_02_Relay_REST_API_docs.png)

## Domain-Level Takeaways

- Service/facilities FMS is workflow and usability driven. The operator is often facility staff, not a robotics engineer.
- Integration with building/facility systems is a major differentiator, especially for delivery and telepresence.
- Proof-of-work and service completion are central for cleaning/service robots.
- Public evidence often shows product/service pages more than deep admin consoles, so many UI details remain lower-confidence than in Meili or OTTO.
