# DroneDeploy Robotics / Rocos Feature Analysis

Product: DroneDeploy Robotics / Rocos  
Company: DroneDeploy / Rocos  
Domain: Inspection / field robotics / reality capture  
Analysis date: 2026-06-11

## Evidence Legend

- **Confirmed**: explicitly shown in saved product documentation, API/developer docs, PDFs, collected reference materials, or official pages.
- **Claimed**: stated in marketing, partner pages, or source material, but not deeply documented in saved materials.
- **Inferred**: reasonable interpretation from source context, product positioning, screenshots, or related implementation docs.

## Research Thinking And Summarization

DroneDeploy Robotics/Rocos is a robotics portal for remote robot and sensor operations in job-site, inspection, and reality-capture contexts. It differs from warehouse AMR FMS products because the main value is remote mission execution, fleet visibility, and data collection in dynamic field environments.

The saved docs and product page support a heterogeneous job-site automation interpretation, but detailed traffic-control and map-editor features are less evidenced than in AMR FMS products.

## Key Sources Used

- `DroneDeploy automation docs.html`
- `DroneDeploy automation docs.url`
- `DroneDeploy Robotics Portal docs.html`
- `DroneDeploy Robotics Portal docs.url`
- `DroneDeploy robotics product.html`
- `DroneDeploy robotics product.url`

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
  subgraph FMS["DroneDeploy Robotics / Rocos FMS / Operations Core"]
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
  Root(("DroneDeploy Robotics / Rocos Feature Structure")):::root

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

- **Robotics portal for field/site automation**. **Evidence: Confirmed**.
- **Heterogeneous robots and sensors by positioning**. **Evidence: Confirmed**.
- **Reality capture / construction / inspection workflows**. **Evidence: Confirmed**.
- **Ground robots and sensors by Rocos/Robotics positioning**. **Evidence: Confirmed**.
- **DroneDeploy ecosystem includes drones and reality capture**. **Evidence: Confirmed**.

### 2. Protocols, APIs, And Integration Standards

- **Developer/API docs saved**. **Evidence: Confirmed**.
- **Robotics portal automation docs**. **Evidence: Confirmed**.
- **Robot/sensor integration**. **Evidence: Inferred**.

### 3. Deployment Architecture And Runtime Topology

- **Cloud robotics portal**. **Evidence: Confirmed**.
- **Remote job-site automation**. **Evidence: Confirmed**.
- **Robot/site edge integration**. **Evidence: Inferred**.

### 4. UI Surface, Visualization, And Operator Experience

- **Primary operations UI**: DroneDeploy/Rocos provides a domain-specific fleet operations surface rather than a generic robotics developer console. **Evidence: Confirmed / Inferred**.
- **Workflow-centered screens**: The UI is expected to organize work around field inspection operators supervising distributed robots and drones. **Evidence: Inferred from product positioning and saved materials**.
- **Map / location context**: Robot location, route/task context, or facility/site context is operationally important for this product category. **Evidence: Inferred**.
- **Configuration and supervision**: The UI likely exposes robot readiness, task state, operator actions, and deployment configuration at a supervisor level. **Evidence: Confirmed / Inferred**.
- **UI quality assessment**: Strongest for its vertical domain; current evidence is more detailed on workflow scope than on every screen-level control. **Evidence: Inferred from saved screenshots/materials**.

### 5. Fleet Overview, Monitoring, And Analytics

- **Fleet status monitoring**: Tracks robot/device availability, readiness, active work, and operational state for field inspection operators supervising distributed robots and drones. **Evidence: Confirmed / Inferred**.
- **Task/workflow monitoring**: Monitoring is organized around the product's primary workflow rather than raw robot telemetry alone. **Evidence: Confirmed / Inferred**.
- **Operational health and exceptions**: Likely surfaces connectivity, task exceptions, robot readiness, and intervention needs for deployed operations. **Evidence: Inferred**.
- **Domain analytics**: Analytics are best understood through the product's target domain: throughput, proof-of-work, inspection coverage, service completion, or session usage. **Evidence: Inferred**.
- **Evidence boundary**: Current sources support monitoring scope; exact metric catalogs and dashboard widgets should be validated when deeper manuals are available. **Evidence: Inferred**.

### 6. Mission / Task Management

- **Remote robot mission execution**. **Evidence: Confirmed**.
- **Automation docs for robotic workflows**. **Evidence: Confirmed**.

### 7. Map, Site, And Spatial Features

- **Job-site/reality-capture spatial context**. **Evidence: Confirmed**.

### 9. Operations Governance, Reporting, And Support

- **Data/workflow management for job sites**. **Evidence: Confirmed**.


## Detailed Feature Notes

### UI Quality Assessment

- **Information density**: Medium to high. DroneDeploy/Rocos-style robotics portals combine site context, robots/sensors, mission status, and collected reality-capture data. **Evidence: Inferred from product/docs pages**.
- **Operator workflow clarity**: Strong for field/site data capture and remote robotic inspection; less oriented toward warehouse-style traffic control. **Evidence: Inferred**.
- **Visual sophistication**: Likely map/media/data rich because DroneDeploy’s core value is spatial data and reality capture. **Evidence: Inferred**.
- **Configuration depth**: Medium to high for job-site automation; detailed low-level robot protocols are less visible in saved materials. **Evidence: Inferred**.

### Product-Specific Feature Detail

- **Robot scope**: Best analyzed as a field robotics and sensor operations platform rather than a classic AMR FMS. **Evidence: Confirmed**.
- **Mission model**: Field missions likely center on inspection, data capture, and site monitoring. **Evidence: Inferred**.
- **Data workflow**: Data capture and cloud review are key product differentiators. **Evidence: Inferred**.
- **Best-fit use cases**: construction sites, industrial inspection, reality capture, and remote robotics operations. **Evidence: Inferred**.
### Image-Derived Feature Observations

- **Robotics Portal onboarding flow**: Captured docs show portal concepts such as selecting platform and connecting an internet-connected device, adding detail to onboarding/device connection features. **Evidence: Confirmed from captured documentation UI**.
- **Aerial and ground robot inspection workflow**: Product-page visuals explicitly frame inspection automation across aerial and ground robots, strengthening the supported-robot and inspection-domain feature categories. **Evidence: Confirmed from captured product page**.
- **Connection/setup state as workflow step**: The portal image implies setup-state tracking for robot/platform/device connection, which should be considered part of deployment and integration features. **Evidence: Inferred from captured documentation UI**.

### Visual Evidence From Saved Sources

Only UI, architecture, feature-diagram, API/docs UI, or feature-relevant page visuals are displayed here. Pure robot/product beauty shots and unrelated marketing images were intentionally removed from the analysis view.

#### Architecture / Feature Related Visuals

![DroneDeploy Robotics / Rocos architecture / feature related visuals 1: DroneDeploy automation docs](screenshots/image_01_DroneDeploy_automation_docs.png)

#### Captured Product / Documentation Page Screenshots


