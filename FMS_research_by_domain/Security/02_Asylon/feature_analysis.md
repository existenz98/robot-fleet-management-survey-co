# Asylon DroneCore / RSOC Feature Analysis

Product: Asylon DroneCore / RSOC  
Company: Asylon Robotics  
Domain: Security / patrol / public safety robotics  
Analysis date: 2026-06-11

## Evidence Legend

- **Confirmed**: explicitly shown in saved product documentation, API/developer docs, PDFs, collected reference materials, or official pages.
- **Claimed**: stated in marketing, partner pages, or source material, but not deeply documented in saved materials.
- **Inferred**: reasonable interpretation from source context, product positioning, screenshots, or related implementation docs.

## Research Thinking And Summarization

Asylon is a security robotics platform combining autonomous drones, DroneDog, docking/charging infrastructure, and a remote security operations center model.

Its FMS-like capability centers on security missions, robotic patrol, remote monitoring, escalation, and human-in-the-loop operations rather than general AMR traffic control.

## Key Sources Used

- `Asylon DroneDog.html`
- `Asylon DroneDog.url`
- `Asylon government platform.html`
- `Asylon government platform.url`
- `Caltrans robot guards report page.html`
- `Caltrans robot guards report page.url`
- `Caltrans_mobile_robot_teams_security_evaluation_Asylon.pdf`
- `Caltrans_mobile_robot_teams_security_evaluation_Asylon.url`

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
  subgraph FMS["Asylon DroneCore / RSOC FMS / Operations Core"]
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
  Root(("Asylon DroneCore / RSOC Feature Structure")):::root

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

- **Security robotics command/operations platform**. **Evidence: Confirmed**.
- **Drone and robot-dog security workflows**. **Evidence: Confirmed**.
- **Remote security operations center model**. **Evidence: Confirmed**.
- **Drones/UAVs**. **Evidence: Confirmed**.
- **DroneDog / quadruped security robot**. **Evidence: Confirmed**.
- **Mobile security robot teams in external evaluation**. **Evidence: Confirmed**.

### 3. Deployment Architecture And Runtime Topology

- **RSOC service model**. **Evidence: Confirmed**.
- **Robots deployed at customer sites**. **Evidence: Confirmed**.
- **Drone docking/charging infrastructure**. **Evidence: Confirmed**.

### 4. UI Surface, Visualization, And Operator Experience

- **DroneCore operations UI**: Asylon's software supports remote security robot/drone operations, docking workflows, and alarm-response workflows. **Evidence: Confirmed**.
- **Security operations orientation**: UI evidence points toward patrol, live remote operation, response coordination, and unmanned security workflows. **Evidence: Confirmed / Inferred**.
- **Map/video operations surface**: Security drone operations imply map and video-based situational awareness; exact UI controls vary by deployment. **Evidence: Inferred**.
- **Docking/base-station visibility**: Drone-in-a-box and robotic security operations require base station readiness and mission state visibility. **Evidence: Confirmed / Inferred**.
- **UI quality assessment**: Strong for security operations and remote response; less evidence for generic warehouse-style traffic editing. **Evidence: Inferred from saved materials and screenshots**.

### 5. Fleet Overview, Monitoring, And Analytics

- **Autonomous security patrol monitoring**: Tracks drone/robot readiness, patrol execution, and response workflows for perimeter/security operations. **Evidence: Confirmed**.
- **Dock and robot health**: DroneCore-style deployments require monitoring aircraft/robot and docking infrastructure state. **Evidence: Confirmed / Inferred**.
- **Remote response visibility**: Monitoring is tied to human operator response and remote intervention. **Evidence: Confirmed / Inferred**.
- **Security event context**: Patrol and alarm-response use cases imply events are analyzed around sites, routes, and security triggers. **Evidence: Inferred**.
- **Analytics depth**: Stronger evidence for operational monitoring than for broad business intelligence reporting. **Evidence: Inferred**.

### 6. Mission / Task Management

- **Autonomous patrol/security missions**. **Evidence: Confirmed**.
- **Perimeter security workflows**. **Evidence: Confirmed**.
- **Human-in-the-loop escalation**. **Evidence: Confirmed**.

### 7. Map, Site, And Spatial Features

- **Site/perimeter patrol context**. **Evidence: Confirmed**.

### 9. Operations Governance, Reporting, And Support

- **Security operations center review/escalation**. **Evidence: Confirmed**.
- **External Caltrans evaluation**. **Evidence: Confirmed**.


## Detailed Feature Notes

### UI Quality Assessment

- **Information density**: Likely high for security operators, because the product combines robotic assets, human monitoring, alarms, and security response. **Evidence: Inferred from RSOC/government pages and Caltrans report**.
- **Operator workflow clarity**: Strong for security patrol and escalation, because Asylon’s model includes remote security operations center services. **Evidence: Confirmed**.
- **Visual sophistication**: Public saved materials do not expose enough UI detail to judge polish deeply; analysis should treat UI quality as operationally promising but visually under-evidenced. **Evidence: Inferred**.
- **Security command-center suitability**: Stronger than generic FMS because RSOC/security operations are core to the product. **Evidence: Confirmed**.

### Product-Specific Feature Detail

- **Robot scope**: Asylon combines drones and DroneDog/robot-dog assets for perimeter or facility security. **Evidence: Confirmed**.
- **Human-in-the-loop operations**: RSOC model is central; human analysts/operators monitor, validate, and escalate events. **Evidence: Confirmed**.
- **Operational evaluation**: Caltrans report gives deployment/evaluation context that is stronger than pure marketing. **Evidence: Confirmed**.
- **Best-fit use cases**: perimeter security, public safety, infrastructure security, and remote robotic patrol. **Evidence: Confirmed / Inferred**.
### Image-Derived Feature Observations

- **Security platform portal positioning**: Captured pages frame Asylon as a unified security platform / RSOC-style operation, supporting features for remote security operations and centralized oversight. **Evidence: Inferred from captured product pages**.
- **Reporting / research documentation evidence**: The Caltrans report capture supports a feature-evidence trail around patrol/reporting outcomes, though not necessarily a live product UI. **Evidence: Inferred from captured documentation page**.
- **Docked robotic security workflow**: Product visuals emphasize docked DroneDog-style deployment, supporting readiness/dock state as an important operational feature even where UI detail is limited. **Evidence: Inferred from saved product visuals**.

### Visual Evidence From Saved Sources

Only UI, architecture, feature-diagram, API/docs UI, or feature-relevant page visuals are displayed here. Pure robot/product beauty shots and unrelated marketing images were intentionally removed from the analysis view.

#### Captured Product / Documentation Page Screenshots


