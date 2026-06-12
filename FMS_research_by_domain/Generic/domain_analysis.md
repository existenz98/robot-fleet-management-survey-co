# Generic FMS Domain Analysis

Domain: Generic / cross-domain robot fleet management  
Products covered: InOrbit, Formant, Open-RMF, Meili FMS  
Analysis date: 2026-06-12

## Product Shortcuts

- **InOrbit**: [folder](01_InOrbit/) | [feature analysis](01_InOrbit/feature_analysis.md)
- **Formant**: [folder](02_Formant/) | [feature analysis](02_Formant/feature_analysis.md)
- **Open-RMF**: [folder](03_Open-RMF/) | [feature analysis](03_Open-RMF/feature_analysis.md)
- **Meili FMS**: [folder](04_Meili/) | [feature analysis](04_Meili/feature_analysis.md)


## Overall Statement

Generic FMS products are not designed around one narrow workflow such as warehouse picking, drone patrol, or hotel delivery. Their main value is providing a reusable operations layer for mixed robots, many sites, and many customer workflows. In this category, the strongest recurring themes are interoperability, developer/integration tooling, fleet observability, remote operations, map/site context, and a web-based operator or integrator surface.

This domain is also split into two architectural styles. InOrbit, Formant, and Meili look like packaged robot operations platforms with cloud/web UI, APIs, and productized operator workflows. Open-RMF is different: it is closer to open-source coordination middleware for multi-fleet traffic, scheduling, and facility integration. Meili is the most visibly feature-complete in the saved materials for mission, map, zone, and traffic primitives. InOrbit and Formant are stronger in RobOps/data/support/developer platform positioning. Open-RMF is strongest in facility-level interoperability and traffic/schedule coordination.

## Products In This Domain

| Product | Main Generic-FMS Role | Strongest Evidence Areas | Architecture Style |
|---|---|---|---|
| InOrbit | Enterprise RobOps platform for mixed robot fleets | Developer portal, robot data APIs, incident/support workflows, fleet analytics | Cloud/web RobOps platform with robot adapters/agents |
| Formant | Cloud robot operations and data platform | Teleoperation, data streams, Developer Hub, APIs, white-label UI | Cloud data/operations platform with robot-side integration |
| Open-RMF | Open-source multi-fleet coordination framework | Fleet adapters, facility model, traffic/schedule coordination, task dispatch | Middleware / framework integrated by SIs and robot vendors |
| Meili FMS | Vendor-agnostic mobile robot FMS | Mission management, maps, zones, VDA5050, traffic control, UI workflows | Productized FMS with web UI, API, agent, cloud/on-prem runtime |

## Domain Reference Architecture

```mermaid
flowchart LR
  Robots["Robots and Assets<br/>AMRs, AGVs, mobile robots, sensors, facility devices"]:::robot
  Adapters["Integration Layer<br/>robot agent, fleet adapter, ROS/ROS2, VDA5050, vendor APIs"]:::edge
  Core["Generic FMS Core<br/>fleet state, missions, maps, traffic, events"]:::core
  Runtime["Deployment Runtime<br/>cloud, on-prem, site server, container or OSS runtime"]:::runtime
  UI["Operator and Developer Surfaces<br/>dashboard, map UI, admin, API docs, SDK/CLI"]:::ui
  External["External Systems<br/>WMS, ERP, MES, BMS, security, BI, customer apps"]:::external

  Robots --> Adapters --> Core
  Runtime --> Core
  Core --> UI
  Core <--> External

  Core -. telemetry / events / history .-> UI
  UI -. commands / configuration .-> Core
  External -. task requests / data exchange .-> Core

  classDef robot fill:#fff7f7,stroke:#d66b74,color:#1d1d1d
  classDef edge fill:#fff8e8,stroke:#d7a34d,color:#1d1d1d
  classDef core fill:#f4fbff,stroke:#2b8fcb,color:#1d1d1d
  classDef runtime fill:#f8f6ff,stroke:#8d79d6,color:#1d1d1d
  classDef ui fill:#f3faef,stroke:#81aa62,color:#1d1d1d
  classDef external fill:#eef0f3,stroke:#9aa3ad,color:#1d1d1d
```

## Architectural Differences

- **Packaged RobOps platforms**: InOrbit and Formant emphasize cloud operations, developer onboarding, telemetry/data access, support workflows, and external APIs. They look strongest when the customer needs a central operations layer over many robots and deployments.
- **Productized mobile-robot FMS**: Meili is closer to a classical AMR fleet manager. It exposes concrete FMS primitives: missions, presets, schedules, maps, zones, traffic control, VDA5050, and robot/vendor adapters.
- **Open-source coordination middleware**: Open-RMF is less like a packaged SaaS console and more like an interoperability framework. Its architecture centers on fleet adapters, facility infrastructure, traffic/schedule negotiation, and task dispatch. The final UI and enterprise packaging often depends on the integrator.
- **Cloud vs on-prem emphasis**: InOrbit and Formant are strongest as cloud/web platforms. Meili has explicit cloud/on-prem/container runtime evidence. Open-RMF is deployable as open-source middleware in an integrator-controlled runtime.
- **Robot-side integration style**: All four need a robot adapter/agent layer, but they differ in maturity and openness. Meili shows agent and protocol docs; InOrbit/Formant show developer/API portals; Open-RMF formalizes adapters as part of the architecture.
- **Operations center focus**: Formant and InOrbit are stronger for observability, remote support, data streams, and RobOps. Meili is stronger for dispatch/map/zone/traffic workflows. Open-RMF is strongest for multi-fleet coordination inside facilities.

## Common Aggregated Feature Structure

```mermaid
flowchart LR
  Root(("Generic FMS Feature Structure")):::root

  Root --> Scope["1. Product Scope and Robot Coverage"]:::scope
  Scope --> Mixed["Mixed robot / vendor support"]:::scope
  Scope --> AMR["AMR / AGV / mobile robots"]:::scope
  Scope --> Adapter["Adapter-based expansion"]:::scope
  Scope --> Boundary["Robot form-factor evidence boundary"]:::scope

  Root --> Integrations["2. Protocols and Integrations"]:::protocol
  Integrations --> RobotProto["ROS / ROS2 / VDA5050 / vendor APIs"]:::protocol
  Integrations --> Enterprise["REST / WebSocket / MQTT / webhooks"]:::protocol
  Integrations --> Facility["Facility systems and external platforms"]:::protocol
  Integrations --> DevTools["SDK / CLI / developer portal"]:::protocol

  Root --> Deployment["3. Deployment Architecture"]:::deploy
  Deployment --> Cloud["Cloud / SaaS"]:::deploy
  Deployment --> OnPrem["On-prem / site runtime"]:::deploy
  Deployment --> Edge["Robot/site edge agent"]:::deploy
  Deployment --> OSSRuntime["Open-source or container runtime"]:::deploy

  Root --> UI["4. UI and Visualization"]:::ui
  UI --> Dashboard["Web dashboard / operations console"]:::ui
  UI --> MapView["Map / facility / spatial view"]:::ui
  UI --> DevPortal["Developer/API documentation UI"]:::ui
  UI --> Teleop["Teleoperation / remote support where offered"]:::ui
  UI --> Quality["UI quality and workflow clarity"]:::ui

  Root --> Monitoring["5. Monitoring and Analytics"]:::monitor
  Monitoring --> State["Robot state and fleet health"]:::monitor
  Monitoring --> Telemetry["Telemetry and events"]:::monitor
  Monitoring --> Incident["Incident/support workflow"]:::monitor
  Monitoring --> Reports["Analytics / reports / productivity"]:::monitor

  Root --> Mission["6. Mission and Task Management"]:::mission
  Mission --> Dispatch["Dispatch / task request"]:::mission
  Mission --> Schedule["Schedules / queues / workflows"]:::mission
  Mission --> Presets["Presets / reusable actions"]:::mission
  Mission --> Runtime["Runtime intervention and exception handling"]:::mission

  Root --> Site["7. Map, Site, and Facility Setup"]:::map
  Site --> Maps["Maps / facility model"]:::map
  Site --> Routes["Routes / lanes / points"]:::map
  Site --> Zones["Zones / areas / POIs"]:::map
  Site --> Infra["Doors / lifts / facility context where integrated"]:::map

  Root --> Traffic["8. Traffic and Coordination"]:::traffic
  Traffic --> ScheduleDB["Schedule / route negotiation"]:::traffic
  Traffic --> Collision["Collision avoidance / traffic rules"]:::traffic
  Traffic --> MultiFleet["Multi-robot or multi-fleet coordination"]:::traffic
  Traffic --> VDAFlow["VDA5050 / path / node-edge logic where supported"]:::traffic

  Root --> Governance["9. Governance and Support"]:::gov
  Governance --> Audit["Audit logs / history"]:::gov
  Governance --> Roles["Users / roles / organization admin"]:::gov
  Governance --> Support["Support / escalation / remote troubleshooting"]:::gov
  Governance --> Security["Security and compliance evidence"]:::gov

classDef root fill:#f1efe7,stroke:#9b947f,color:#1d1d1d,stroke-width:2px
classDef scope fill:#e5ad78,stroke:#c9894e,color:#1d1d1d
classDef protocol fill:#aebac5,stroke:#8292a0,color:#1d1d1d
classDef deploy fill:#b7b0c8,stroke:#8f86a4,color:#1d1d1d
classDef ui fill:#9fb8ba,stroke:#78979a,color:#1d1d1d
classDef monitor fill:#bdd1cf,stroke:#8aa9a7,color:#1d1d1d
classDef mission fill:#b6c7b2,stroke:#8da388,color:#1d1d1d
classDef map fill:#d6c994,stroke:#b8aa73,color:#1d1d1d
classDef traffic fill:#8e4a33,stroke:#6e3323,color:#ffffff
classDef gov fill:#d7d4cf,stroke:#aaa49b,color:#1d1d1d
```

## Aggregated Feature List (Domain Superset + Commonality)

Legend: &#10003; present | &#9680; partial / implied | &#10005; not evident. "Common core" = present (&#10003;/&#9680;) across all four products in this domain.

| Feature group / sub-feature | InOrbit | Formant | Open-RMF | Meili FMS | Common core? |
|---|:---:|:---:|:---:|:---:|:---:|
| **Robot and hardware support** |  |  |  |  |  |
| — Mixed-vendor / heterogeneous fleet | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Wheeled AMR / AGV support | &#10003; | &#9680; | &#10003; | &#10003; | &#9989; |
| — Other robot forms through adapters | &#10003; | &#10003; | &#9680; | &#9680; | &#9989; |
| — Manual / RTLS-tracked asset support | &#10005; | &#10005; | &#9680; | &#10003; | — |
| — Robot model, vendor, and category metadata | &#10003; | &#10003; | &#9680; | &#10003; | &#9989; |
| **Robot-side integration and runtime** |  |  |  |  |  |
| — On-robot agent / adapter | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Fleet adapter abstraction | &#9680; | &#9680; | &#10003; | &#10003; | &#9989; |
| — Local site gateway / bridge | &#9680; | &#9680; | &#10003; | &#10003; | &#9989; |
| — Offline buffer / reconnect behavior | &#9680; | &#9680; | &#9680; | &#9680; | &#9989; |
| **Protocols, APIs, and developer tooling** |  |  |  |  |  |
| — ROS / ROS2 integration | &#9680; | &#9680; | &#10003; | &#10003; | &#9989; |
| — VDA5050 support | &#10005; | &#10005; | &#9680; | &#10003; | — |
| — MQTT / WebSocket robot messaging | &#9680; | &#9680; | &#9680; | &#10003; | &#9989; |
| — REST API / enterprise API | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Webhooks / event export | &#10003; | &#10003; | &#9680; | &#10003; | &#9989; |
| — SDK / CLI / developer tooling | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Developer portal / API documentation UI | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| **Deployment architecture** |  |  |  |  |  |
| — Cloud / SaaS operations plane | &#10003; | &#10003; | &#9680; | &#10003; | &#9989; |
| — On-prem / customer-managed runtime | &#9680; | &#9680; | &#10003; | &#10003; | &#9989; |
| — Docker / Kubernetes / containerized deployment | &#9680; | &#9680; | &#10003; | &#10003; | &#9989; |
| — Open-source middleware runtime | &#10005; | &#10005; | &#10003; | &#10005; | — |
| **UI and visualization** |  |  |  |  |  |
| — Web operations dashboard | &#10003; | &#10003; | &#9680; | &#10003; | &#9989; |
| — Fleet list / robot status pages | &#10003; | &#10003; | &#9680; | &#10003; | &#9989; |
| — Live map / facility spatial view | &#9680; | &#9680; | &#10003; | &#10003; | &#9989; |
| — Mission creation / dispatch UI | &#9680; | &#9680; | &#10003; | &#10003; | &#9989; |
| — Map editor / zone editor | &#10005; | &#10005; | &#9680; | &#10003; | — |
| — Traffic visualization | &#10005; | &#10005; | &#10003; | &#10003; | — |
| — Teleoperation / remote support UI | &#10003; | &#10003; | &#9680; | &#9680; | &#9989; |
| — Admin / user / role management UI | &#10003; | &#10003; | &#9680; | &#10003; | &#9989; |
| **Monitoring, data, and analytics** |  |  |  |  |  |
| — Robot health, battery, connectivity, mode | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Telemetry streams and event history | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Incident / alert workflow | &#10003; | &#10003; | &#9680; | &#10003; | &#9989; |
| — Audit logs / operator history | &#9680; | &#9680; | &#9680; | &#10003; | &#9989; |
| — Utilization / productivity analytics | &#10003; | &#10003; | &#9680; | &#10003; | &#9989; |
| — Heat maps / spatial analytics | &#9680; | &#9680; | &#9680; | &#10003; | &#9989; |
| **Mission and task management** |  |  |  |  |  |
| — Manual dispatch / task request | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — API-driven task dispatch | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Mission templates / presets | &#9680; | &#9680; | &#9680; | &#10003; | &#9989; |
| — Ordered actions / action customization | &#9680; | &#9680; | &#9680; | &#10003; | &#9989; |
| — Scheduling / recurrence | &#9680; | &#9680; | &#10003; | &#10003; | &#9989; |
| — Runtime pause / resume / cancel / intervention | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Manual or auto confirmation steps | &#9680; | &#9680; | &#10005; | &#10003; | — |
| **Maps, sites, and facility setup** |  |  |  |  |  |
| — Multi-site / organization structure | &#10003; | &#10003; | &#9680; | &#10003; | &#9989; |
| — Map upload / facility model | &#9680; | &#9680; | &#10003; | &#10003; | &#9989; |
| — Routes, lanes, POIs, stations | &#9680; | &#9680; | &#10003; | &#10003; | &#9989; |
| — Zones: speed, restricted, action, charging, resting | &#10005; | &#10005; | &#9680; | &#10003; | — |
| — Facility resources: doors, lifts, chargers | &#9680; | &#9680; | &#10003; | &#9680; | &#9989; |
| **Traffic and coordination** |  |  |  |  |  |
| — Multi-robot coordination | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Multi-fleet traffic negotiation | &#10005; | &#10005; | &#10003; | &#10003; | — |
| — Collision / route conflict avoidance | &#10005; | &#10005; | &#10003; | &#10003; | — |
| — Resource reservation / schedule negotiation | &#10005; | &#10005; | &#10003; | &#9680; | — |
| **Governance, support, and security** |  |  |  |  |  |
| — User / role / organization administration | &#10003; | &#10003; | &#9680; | &#10003; | &#9989; |
| — API credential management | &#10003; | &#10003; | &#9680; | &#10003; | &#9989; |
| — Support / escalation / troubleshooting workflow | &#10003; | &#10003; | &#9680; | &#9680; | &#9989; |
| — Security and compliance controls | &#9680; | &#9680; | &#9680; | &#9680; | &#9989; |
| — Open-source extensibility as product model | &#10005; | &#10005; | &#10003; | &#10005; | — |

## Representative Visual Evidence

### InOrbit: Developer Portal and RobOps Features

![InOrbit developer API UI](01_InOrbit/screenshots/image_03_InOrbit_developer_docs.png)

![InOrbit incident workflow visual](01_InOrbit/screenshots/pdf_images/pdf_image_02_InOrbit_2_pager_summary_Key_Features_p1_2.png)

![InOrbit developer portal page](01_InOrbit/screenshots/ui_pages/ui_page_01_InOrbit_developer_docs.png)

### Open-RMF: Adapter Architecture and Facility Coordination

![Open-RMF adapter architecture](03_Open-RMF/screenshots/image_01_Open_RMF_docs.png)

![Open-RMF facility visualization](03_Open-RMF/screenshots/image_03_Open_RMF_official.png)


### Meili: Productized FMS UI, Missions, Zones, and VDA5050

![Meili mission page](04_Meili/screenshots/mission_page.png)

![Meili action zone presets](04_Meili/screenshots/action_zone_presets.png)

![Meili VDA nodes and edges](04_Meili/screenshots/vda_nodes_edges.png)

## Domain-Level Takeaways

- **The common useful core** is robot integration, fleet state, web UI, API/developer tooling, task/mission handling, and site/spatial context.
- **The biggest split** is operations-platform vs coordination-middleware vs productized AMR FMS. InOrbit/Formant are stronger as RobOps/data platforms; Open-RMF is stronger as facility coordination middleware; Meili is stronger as an out-of-the-box AMR FMS.
- **Traffic control is not universal** in Generic FMS. It is deep in Open-RMF and Meili, but not equally visible in InOrbit/Formant.
- **Developer tooling is a major generic-FMS differentiator**. The more generic the product, the more important adapters, APIs, SDKs, docs, and integration skeletons become.
- **UI evidence varies heavily**. Meili has the most concrete operator screenshots. InOrbit/Formant show strong platform/developer surfaces. Open-RMF visuals are more technical and integrator-oriented.
