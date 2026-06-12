# Open-RMF Feature Analysis

Product: Open-RMF  
Company: Open Robotics / Open-RMF community  
Domain: Generic / open-source multi-fleet coordination  
Analysis date: 2026-06-11

## Evidence Legend

- **Confirmed**: explicitly shown in saved product documentation, API/developer docs, PDFs, collected reference materials, or official pages.
- **Claimed**: stated in marketing, partner pages, or source material, but not deeply documented in saved materials.
- **Inferred**: reasonable interpretation from source context, product positioning, screenshots, or related implementation docs.

## Research Thinking And Summarization

Open-RMF is not a packaged commercial FMS; it is an open-source framework/reference architecture for multi-fleet coordination, traffic scheduling, task dispatch, and building infrastructure integration.

Its value for this survey is architectural: fleet adapters, traffic negotiation, task allocation, and doors/lifts/building interfaces are common primitives mature FMS products often need.

## Key Sources Used

- `Open-RMF docs.html`
- `Open-RMF docs.url`
- `Open-RMF official.html`
- `Open-RMF official.url`
- `OpenRMF free_fleet GitHub.html`
- `OpenRMF free_fleet GitHub.url`
- `OpenRMF ICRA 2024 tutorial.html`
- `OpenRMF ICRA 2024 tutorial.url`
- `OpenRMF readthedocs interfacing.html`
- `OpenRMF readthedocs interfacing.url`
- `OpenRMF ROSCon 2022 workshop.html`
- `OpenRMF ROSCon 2022 workshop.url`
- `The_Construct_What_is_Robot_Fleet_Management.pdf`
- `The_Construct_What_is_Robot_Fleet_Management.url`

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
  subgraph FMS["Open-RMF FMS / Operations Core"]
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
  Root(("Open-RMF Feature Structure")):::root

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

- **Open-source multi-fleet coordination framework**. **Evidence: Confirmed**.
- **Reference architecture for heterogeneous fleets**. **Evidence: Confirmed**.
- **Not a packaged commercial operator UI by itself**. **Evidence: Confirmed**.
- **Fleet adapters connect vendor fleets**. **Evidence: Confirmed**.
- **Multiple robot fleets through adapters**. **Evidence: Confirmed**.
- **AMR/mobile robot focus**. **Evidence: Confirmed**.
- **Quadruped/humanoid/drone possible if adapter exists**. **Evidence: Inferred**.

### 2. Protocols, APIs, And Integration Standards

- **ROS 2 ecosystem**. **Evidence: Confirmed**.
- **Fleet adapter APIs**. **Evidence: Confirmed**.
- **free_fleet bridge/reference implementation**. **Evidence: Confirmed**.
- **Building/facility integration interfaces**. **Evidence: Confirmed**.

### 3. Deployment Architecture And Runtime Topology

- **Integrator-deployed open-source stack**. **Evidence: Confirmed**.
- **ROS 2-based deployment**. **Evidence: Confirmed**.
- **On-site infrastructure deployment**. **Evidence: Inferred**.

### 4. UI Surface, Visualization, And Operator Experience

- **RMF dashboard / visual tools**: Open-RMF includes web/dashboard tooling for schedule, traffic, robot states, and facility-level coordination. **Evidence: Confirmed**.
- **Facility visualization**: UI concepts center on maps, lanes, doors, lifts, robots, and task state in built environments. **Evidence: Confirmed**.
- **Developer/operator hybrid UI**: The visible UI is more engineering-oriented than polished enterprise SaaS, matching Open-RMF's open-source middleware role. **Evidence: Inferred**.
- **Task dispatch visibility**: Operators can see task and fleet state through RMF panels and dashboards where deployed. **Evidence: Confirmed / Inferred**.
- **UI quality assessment**: Functionally strong for traffic/facility reasoning; visual polish depends heavily on the integrator's final application. **Evidence: Inferred from saved docs/screenshots**.

### 5. Fleet Overview, Monitoring, And Analytics

- **Robot state monitoring**: RMF represents robot/fleet state for participating fleets and exposes traffic/schedule information. **Evidence: Confirmed**.
- **Schedule and traffic observability**: Fleet monitoring is tightly tied to the RMF schedule database and negotiated routes. **Evidence: Confirmed**.
- **Facility resource status**: Doors, lifts, lanes, and other infrastructure can be part of the monitored operational state. **Evidence: Confirmed / Inferred**.
- **Analytics depth**: RMF is stronger as coordination middleware than as a packaged analytics/reporting suite. **Evidence: Inferred**.
- **Integrator extensibility**: Monitoring can be extended by adapters, APIs, and downstream dashboards built by system integrators. **Evidence: Confirmed / Inferred**.

### 6. Mission / Task Management

- **Task dispatch**. **Evidence: Confirmed**.
- **Task allocation**. **Evidence: Confirmed**.
- **Fleet-level task execution**. **Evidence: Confirmed**.

### 7. Map, Site, And Spatial Features

- **Site/facility graph concepts**. **Evidence: Confirmed**.
- **Doors and lift/lane infrastructure interfaces**. **Evidence: Confirmed**.

### 8. Traffic Control, Coordination, And Routing

- **Traffic negotiation**. **Evidence: Confirmed**.
- **Conflict avoidance**. **Evidence: Confirmed**.
- **Shared-space coordination**. **Evidence: Confirmed**.
- **Multi-robot schedule planning**. **Evidence: Confirmed**.

### 9. Operations Governance, Reporting, And Support

- **Open-source governance rather than enterprise audit**. **Evidence: Confirmed**.


## Detailed Feature Notes

### UI Quality Assessment

- **Information density**: Depends on implementation. Open-RMF is a framework, so UI quality depends on the dashboard or integrator-built application layered on top. **Evidence: Confirmed**.
- **Operator workflow clarity**: Strong at the system architecture level: fleet adapters, task dispatch, traffic negotiation, and building integration are clearly separated concepts. **Evidence: Confirmed**.
- **Configuration depth**: Very high for integrators; lower for non-technical end users unless packaged by an integrator. **Evidence: Inferred**.
- **Commercial readiness**: Open-RMF is better treated as a reference architecture or middleware, not a turnkey SaaS FMS. **Evidence: Confirmed**.

### Product-Specific Feature Detail

- **Fleet adapter model**: Open-RMF’s main FMS idea is connecting separate vendor fleets through adapters, allowing multi-fleet task and traffic coordination. **Evidence: Confirmed**.
- **Building integration**: It is especially relevant for doors, lifts, lanes, and facility infrastructure interfaces. **Evidence: Confirmed**.
- **Traffic coordination**: Stronger than most commercial marketing docs because traffic negotiation is a core architectural concern. **Evidence: Confirmed**.
- **Best-fit use cases**: airports, hospitals, campuses, or facilities where multiple robot vendors must share corridors, lifts, and tasks. **Evidence: Inferred**.
### Image-Derived Feature Observations

- **Fleet-adapter architecture**: The Open-RMF docs diagram shows fleet adapters and task/robot coordination concepts, reinforcing that adapter-based interoperability is a central architecture feature. **Evidence: Inferred from architecture image**.
- **Facility visualization and schedule/traffic tools**: Saved visuals show floor/map-style interfaces and tabular panels, supporting features for facility-level robot state, route/schedule visibility, and traffic coordination. **Evidence: Inferred from saved UI images**.
- **Workshop/tutorial-driven deployment model**: Captured tutorial and docs pages show that Open-RMF relies heavily on integrator documentation and examples; developer education should be counted as part of deployment enablement. **Evidence: Inferred from captured documentation UI**.
- **Simulation/digital facility context**: Feature visuals include facility and virtual environment imagery, supporting RMF’s role in coordinating robots within a modeled building environment. **Evidence: Inferred from saved visuals**.

### Visual Evidence From Saved Sources

Only UI, architecture, feature-diagram, API/docs UI, or feature-relevant page visuals are displayed here. Pure robot/product beauty shots and unrelated marketing images were intentionally removed from the analysis view.

#### UI / Operations Screens

![Open-RMF ui / operations screens 1: Open RMF official](screenshots/image_03_Open_RMF_official.png)

#### Architecture / Feature Related Visuals

![Open-RMF architecture / feature related visuals 1: Open RMF docs](screenshots/image_01_Open_RMF_docs.png)


#### Captured Product / Documentation Page Screenshots


