# MiR Fleet / MiR Fleet Enterprise Feature Analysis

Product: MiR Fleet / MiR Fleet Enterprise  
Company: Mobile Industrial Robots  
Domain: Warehouse / manufacturing AMR FMS  
Analysis date: 2026-06-11

## Evidence Legend

- **Confirmed**: explicitly shown in saved product documentation, API/developer docs, PDFs, collected reference materials, or official pages.
- **Claimed**: stated in marketing, partner pages, or source material, but not deeply documented in saved materials.
- **Inferred**: reasonable interpretation from source context, product positioning, screenshots, or related implementation docs.

## Research Thinking And Summarization

MiR Fleet is a mature AMR fleet manager for MiR robots. Saved official pages, Fleet Enterprise documentation, server getting-started guide, reference guide, and specifications provide a solid evidence base.

The platform is strongest in centralized MiR robot management, mission dispatch, map/robot setup, user/admin configuration, API documentation, fleet server operation, and factory/warehouse AMR coordination.

## Key Sources Used

- `MiR Fleet API client GitHub.html`
- `MiR Fleet API client GitHub.url`
- `MiR Fleet official.html`
- `MiR Fleet official.url`
- `MiR Fleet product page duplicate official.html`
- `MiR Fleet product page duplicate official.url`
- `MiR_Fleet_Enterprise_Documentation_1.2.pdf`
- `MiR_Fleet_Enterprise_Documentation_1.2.url`
- `MiR_Fleet_Reference_Guide_SW250.pdf`
- `MiR_Fleet_Reference_Guide_SW250.url`
- `MiR_Fleet_Server_Getting_Started_2020.pdf`
- `MiR_Fleet_Server_Getting_Started_2020.url`
- `MiR_Fleet_Specifications_2.72.pdf`
- `MiR_Fleet_Specifications_2.72.url`

## FMS System Architecture

```mermaid
flowchart LR
  subgraph Robots["Robots / Field Assets"]
    R1["Primary robot types"]
    R2["Supported vendors / models"]
    R3["External devices / sensors"]
  end
  subgraph Edge["Robot / Site Edge"]
    Agent["Robot agent / adapter"]
    Site["Site network / dock / gateway"]
  end
  subgraph FMS["MiR Fleet / MiR Fleet Enterprise FMS / Operations Core"]
    Core["Fleet management core"]
    Mission["Mission / task manager"]
    Map["Map / site context"]
    Data["Telemetry / data / reports"]
    API["APIs / integrations"]
  end
  subgraph Runtime["Runtime / Deployment"]
    Cloud["Cloud / SaaS if evidenced"]
    OnPrem["On-prem / site server if evidenced"]
    Unknown["Deployment evidence boundary"]
  end
  subgraph Operator["Operator Surfaces"]
    WebUI["Web UI / dashboard"]
    Mobile["Mobile / tablet if evidenced"]
    External["External enterprise systems"]
  end
  R1 --> Agent
  R2 --> Agent
  R3 --> Site
  Agent --> Core
  Site --> Core
  Core --> Mission
  Core --> Map
  Core --> Data
  Core --> API
  Cloud --> Core
  OnPrem --> Core
  Unknown -.-> Core
  WebUI --> Core
  Mobile --> Core
  API --> External

  class R1,R2,R3 robots
  class Agent,Site edge
  class Core,Mission,Map,Data,API fms
  class Cloud,OnPrem,Unknown runtime
  class WebUI,Mobile,External operator

  style Robots fill:#fde8e8,stroke:#d66b74,stroke-width:1px,color:#1d1d1d
  style Edge fill:#fff1d6,stroke:#d7a34d,stroke-width:1px,color:#1d1d1d
  style FMS fill:#e2f2ff,stroke:#2b8fcb,stroke-width:2px,color:#1d1d1d
  style Runtime fill:#ece8ff,stroke:#8d79d6,stroke-width:1px,color:#1d1d1d
  style Operator fill:#e6f4df,stroke:#81aa62,stroke-width:1px,color:#1d1d1d

  classDef robots fill:#fff7f7,stroke:#d66b74,color:#1d1d1d
  classDef edge fill:#fff8e8,stroke:#d7a34d,color:#1d1d1d
  classDef fms fill:#f4fbff,stroke:#2b8fcb,color:#1d1d1d
  classDef runtime fill:#f8f6ff,stroke:#8d79d6,color:#1d1d1d
  classDef operator fill:#f3faef,stroke:#81aa62,color:#1d1d1d
```

## Visual Feature Structure - Outline Chart

```mermaid
flowchart LR
  Root(("MiR Fleet / MiR Fleet Enterprise Feature Structure")):::root

  Root --> Scope["1. Product Scope and Robot Coverage"]:::scope
  Scope --> ScopeRobot["Robot types"]:::scope
  ScopeRobot --> ScopeAMR["Wheeled AMR / AGV"]:::scope
  ScopeRobot --> ScopeOther["Other forms only if evidenced"]:::scope
  Scope --> ScopeVendor["Named vendors / models"]:::scope
  Scope --> ScopeDomain["Domain fit"]:::scope
  Scope --> ScopeBoundary["Evidence boundary"]:::scope

  Root --> Protocols["2. Protocols and Integrations"]:::protocol
  Protocols --> RobotProto["Robot protocols"]:::protocol
  RobotProto --> ROS["ROS / ROS2"]:::protocol
  RobotProto --> VDA["VDA5050 / vendor APIs"]:::protocol
  Protocols --> Enterprise["Enterprise interfaces"]:::protocol
  Enterprise --> ApiSet["REST / WebSocket / MQTT"]:::protocol
  Enterprise --> OpcSet["OPC UA / Webhooks / WMS"]:::protocol
  Protocols --> DevTools["Developer tools"]:::protocol

  Root --> Deploy["3. Deployment Architecture"]:::deploy
  Deploy --> Cloud["Cloud / SaaS"]:::deploy
  Deploy --> OnPrem["On-prem / site server"]:::deploy
  Deploy --> Edge["Robot or edge agent"]:::deploy
  Deploy --> DeployEvidence["Laptop / embedded deployment evidence"]:::deploy

  Root --> UI["4. UI and Visualization"]:::ui
  UI --> WebUI["Web UI / dashboard"]:::ui
  UI --> Spatial["Map and spatial display"]:::ui
  UI --> OpsScreens["Mission / operations screens"]:::ui
  UI --> UIQuality["UI quality assessment"]:::ui
  UI --> VisualEvidence["3D / mobile / video evidence"]:::ui

  Root --> Monitoring["5. Fleet Monitoring and Analytics"]:::monitor
  Monitoring --> Status["Robot status and health"]:::monitor
  Monitoring --> Telemetry["Telemetry and events"]:::monitor
  Monitoring --> Reports["Reports / productivity"]:::monitor
  Monitoring --> Proof["Proof-of-work if applicable"]:::monitor

  Root --> Mission["6. Mission and Task Management"]:::mission
  Mission --> Dispatch["Dispatch"]:::mission
  Mission --> Scheduling["Scheduling and recurrence"]:::mission
  Mission --> Presets["Presets / workflows"]:::mission
  Mission --> Runtime["Runtime handling"]:::mission

  Root --> Maps["7. Maps and Site Setup"]:::map
  Maps --> Upload["Map upload / site model"]:::map
  Maps --> Routes["Routes / paths / points"]:::map
  Maps --> POI["Zones / areas / POIs"]:::map
  Maps --> Floors["Multi-floor / facility context"]:::map

  Root --> Traffic["8. Traffic and Coordination"]:::traffic
  Traffic --> Routing["Path planning / routing"]:::traffic
  Traffic --> Collision["Collision avoidance"]:::traffic
  Traffic --> Rules["Traffic rules / congestion"]:::traffic
  Traffic --> MultiRobot["Multi-robot coordination"]:::traffic

  Root --> Governance["9. Governance and Support"]:::gov
  Governance --> Audit["Audit / logs"]:::gov
  Governance --> Roles["User roles / administration"]:::gov
  Governance --> Support["Support / escalation"]:::gov
  Governance --> Security["Security / compliance"]:::gov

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


## Feature List

### 1. Product Scope And Supported Robot Types

- **Vendor-native fleet management for MiR AMRs**. **Evidence: Confirmed**.
- **MiR Fleet and MiR Fleet Enterprise**. **Evidence: Confirmed**.
- **Centralized AMR control for industrial sites**. **Evidence: Confirmed**.
- **MiR AMR robots**. **Evidence: Confirmed**.
- **MiR fleet server/enterprise robot fleet**. **Evidence: Confirmed**.

### 2. Protocols, APIs, And Integration Standards

- **MiR Fleet API documentation/reference**. **Evidence: Confirmed**.
- **MiR client/API GitHub reference**. **Evidence: Confirmed**.
- **REST/API style integration**. **Evidence: Inferred**.

### 3. Deployment Architecture And Runtime Topology

- **MiR Fleet Server deployment**. **Evidence: Confirmed**.
- **MiR Fleet Enterprise software deployment**. **Evidence: Confirmed**.
- **On-site industrial server model**. **Evidence: Confirmed**.

### 4. UI Surface, Visualization, And Operator Experience

- **Primary operations UI**: MiR Fleet provides a domain-specific fleet operations surface rather than a generic robotics developer console. **Evidence: Confirmed / Inferred**.
- **Workflow-centered screens**: The UI is expected to organize work around MiR AMR fleet administrators and operators. **Evidence: Inferred from product positioning and saved materials**.
- **Map / location context**: Robot location, route/task context, or facility/site context is operationally important for this product category. **Evidence: Inferred**.
- **Configuration and supervision**: The UI likely exposes robot readiness, task state, operator actions, and deployment configuration at a supervisor level. **Evidence: Confirmed / Inferred**.
- **UI quality assessment**: Strongest for its vertical domain; current evidence is more detailed on workflow scope than on every screen-level control. **Evidence: Inferred from saved screenshots/materials**.

### 5. Fleet Overview, Monitoring, And Analytics

- **Fleet status monitoring**: Tracks robot/device availability, readiness, active work, and operational state for MiR AMR fleet administrators and operators. **Evidence: Confirmed / Inferred**.
- **Task/workflow monitoring**: Monitoring is organized around the product's primary workflow rather than raw robot telemetry alone. **Evidence: Confirmed / Inferred**.
- **Operational health and exceptions**: Likely surfaces connectivity, task exceptions, robot readiness, and intervention needs for deployed operations. **Evidence: Inferred**.
- **Domain analytics**: Analytics are best understood through the product's target domain: throughput, proof-of-work, inspection coverage, service completion, or session usage. **Evidence: Inferred**.
- **Evidence boundary**: Current sources support monitoring scope; exact metric catalogs and dashboard widgets should be validated when deeper manuals are available. **Evidence: Inferred**.

### 6. Mission / Task Management

- **Mission management**. **Evidence: Confirmed**.
- **Mission queue/control**. **Evidence: Confirmed**.
- **Robot assignment**. **Evidence: Confirmed**.
- **API-driven mission control**. **Evidence: Inferred**.

### 7. Map, Site, And Spatial Features

- **Map and site setup for MiR robots**. **Evidence: Confirmed**.
- **Fleet server/map configuration**. **Evidence: Confirmed**.

### 8. Traffic Control, Coordination, And Routing

- **Fleet coordination for MiR AMRs**. **Evidence: Confirmed**.
- **Traffic management likely part of fleet product**. **Evidence: Inferred**.

### 9. Operations Governance, Reporting, And Support

- **User/admin management**. **Evidence: Confirmed**.
- **Reference-guide administration**. **Evidence: Confirmed**.
- **Audit/security details partly in manuals**. **Evidence: Inferred**.


## Detailed Feature Notes

### UI Quality Assessment

- **Information density**: Medium to high. MiR Fleet manuals indicate an administrative/operator interface for robot, map, mission, user, and fleet server management. **Evidence: Confirmed / Inferred from manuals**.
- **Operator workflow clarity**: Strong for MiR robot administrators and site operators because manuals describe fleet server setup, reference functions, and API access. **Evidence: Confirmed**.
- **Visual sophistication**: Functional industrial fleet UI; visual polish should be assessed from the manuals rather than marketing pages. **Evidence: Inferred**.
- **Configuration depth**: High inside the MiR ecosystem, especially for fleet server, missions, users/admin, and API operations. **Evidence: Confirmed**.

### Product-Specific Feature Detail

- **Robot scope**: MiR Fleet is vendor-native for MiR AMRs. **Evidence: Confirmed**.
- **Server model**: MiR Fleet Server / Fleet PC materials make deployment architecture more concrete than for many products. **Evidence: Confirmed**.
- **API availability**: Reference guides and client resources make API control a supported feature area. **Evidence: Confirmed**.
- **Best-fit use cases**: factories, warehouses, and industrial sites already standardizing on MiR AMRs. **Evidence: Confirmed / Inferred**.
### Image-Derived Feature Observations

- **Fleet interface / PC deployment packaging**: PDF visuals show MiR Fleet PC/interface packaging and multi-device imagery, supporting a deployable fleet-console product rather than only cloud portal. **Evidence: Confirmed from PDF visuals**.
- **Configuration/setup web UI**: Captured pages show setup/configuration-style UI and documentation views, reinforcing administration and installation features. **Evidence: Inferred from captured UI pages**.
- **API/client evidence**: GitHub/API-client capture supports developer/API access around MiR Fleet. **Evidence: Confirmed from captured documentation/repository page**.

### Visual Evidence From Saved Sources

Only UI, architecture, feature-diagram, API/docs UI, or feature-relevant page visuals are displayed here. Pure robot/product beauty shots and unrelated marketing images were intentionally removed from the analysis view.

#### Architecture / Feature Related Visuals


#### Captured Product / Documentation Page Screenshots


