# Innovation Union / Chuanglian Feature Analysis

Product: Innovation Union / Chuanglian  
Company: Innovation Union / Chuanglian Technology  
Domain: Security / inspection / heterogeneous robot cluster management  
Analysis date: 2026-06-11

## Evidence Legend

- **Confirmed**: explicitly shown in saved product documentation, API/developer docs, PDFs, collected reference materials, or official pages.
- **Claimed**: stated in marketing, partner pages, or source material, but not deeply documented in saved materials.
- **Inferred**: reasonable interpretation from source context, product positioning, screenshots, or related implementation docs.

## Research Thinking And Summarization

Chuanglian has a strong local evidence set: cluster control platform PDF, solution PDFs, meeting notes, PPTX, and a company report. Materials emphasize robot dog inspection, heterogeneous cluster control, AI algorithm libraries, complex task orchestration, and deployment engineering.

The FMS capability appears as a vertical solution/control platform combining robot fleet/cluster management, robot dog/drone coordination, navigation integration, AI detection, and domain-specific inspection workflows.

## Key Sources Used

- `collected_reference_materials/innovation_union_company_analysis_report.docx`
- `collected_reference_materials/【创联科技具身智能教育行业解决方案】.pdf`
- `collected_reference_materials/【创联科技具身智能集群管控平台】202508.pdf`
- `collected_reference_materials/具身智能综合解决方案2026-创联科技.pdf`
- `collected_reference_materials/创联科技 Meeting 202512.pptx`
- `collected_reference_materials/创联科技 Meeting 202512.txt`
- `collected_reference_materials/创联科技隧道巡检解决方案2025.pdf`
- `collected_reference_materials/北京宏途创联科技有限公司.url`
- `collected_reference_materials/工厂巡检机器狗解决方案（创联科技）.pdf`
- `Innovation Union official.html`
- `Innovation Union official.url`
- `Innovation Union robot platform page.html`
- `Innovation Union robot platform page.url`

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
  subgraph FMS["Innovation Union / Chuanglian FMS / Operations Core"]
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
  Root(("Innovation Union / Chuanglian Feature Structure")):::root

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

- **Heterogeneous robot cluster management platform**. **Evidence: Confirmed**.
- **Security/inspection and industrial patrol scenarios**. **Evidence: Confirmed**.
- **Robot dog-centered deployments**. **Evidence: Confirmed**.
- **Quadruped/robot dog support**. **Evidence: Confirmed**.
- **Drone + robot dog coordination in notes**. **Evidence: Confirmed**.
- **Wheeled/humanoid coordination in notes**. **Evidence: Confirmed**.
- **Composite dog-carrying-drone concept**. **Evidence: Confirmed**.

### 2. Protocols, APIs, And Integration Standards

- **Multiple navigation algorithms integrated**. **Evidence: Confirmed**.
- **Large-model/agent scheduling library mentioned**. **Evidence: Confirmed**.

### 3. Deployment Architecture And Runtime Topology

- **SaaS/cluster-management wording in notes**. **Evidence: Confirmed**.
- **On-site deployments with service support**. **Evidence: Confirmed**.
- **Local partner/service engineer model**. **Evidence: Confirmed**.

### 4. UI Surface, Visualization, And Operator Experience

- **Embodied-intelligence cluster-control UI**: Saved Chinese solution PDFs describe a cluster management/control platform for multiple embodied robot types. **Evidence: Confirmed**.
- **Scenario-oriented operation screens**: Materials focus on education, patrol/inspection, tunnel inspection, and multi-robot solution workflows. **Evidence: Confirmed**.
- **Map/task control surface**: Fleet control and inspection scenarios imply task, route, and spatial monitoring screens; current source set is stronger on solution slides than raw UI manuals. **Evidence: Inferred**.
- **Multi-robot visualization**: Product positioning supports group control/monitoring, likely with device cards and map/status display. **Evidence: Inferred**.
- **UI quality assessment**: Source evidence is slide/PDF-heavy, so functional scope is clearer than pixel-level UI polish. **Evidence: Inferred from saved PDFs**.

### 5. Fleet Overview, Monitoring, And Analytics

- **Robot cluster monitoring**: The cluster-control platform materials support monitoring groups of embodied robots rather than isolated devices. **Evidence: Confirmed**.
- **Inspection/patrol state tracking**: Tunnel and inspection solutions indicate mission status, robot state, and inspection result context. **Evidence: Confirmed / Inferred**.
- **Multi-scenario operations**: Monitoring spans education/demo, inspection, patrol, and industry solution contexts. **Evidence: Confirmed**.
- **Command-and-control orientation**: Feature evidence is strongest for supervising and controlling robot groups, with analytics depth less explicit in current materials. **Evidence: Inferred**.
- **Robot-type breadth**: Materials suggest broad embodied robot coverage; exact protocol-level status schema should be validated in later source work. **Evidence: Confirmed / Inferred**.

### 6. Mission / Task Management

- **Complex task orchestration**. **Evidence: Confirmed**.
- **Large-model agent-based scheduling**. **Evidence: Confirmed**.
- **Inspection patrol missions**. **Evidence: Confirmed**.
- **Robot/drone cooperation tasks**. **Evidence: Confirmed**.

### 7. Map, Site, And Spatial Features

- **Satellite/RTK/Bluetooth/vision/lidar navigation mentioned**. **Evidence: Confirmed**.
- **Wild/outdoor navigation scenarios**. **Evidence: Confirmed**.
- **Autonomous exploration/construction mapping evidence boundary**. **Evidence: Inferred**.

### 8. Traffic Control, Coordination, And Routing

- **Multi-robot coordination**. **Evidence: Inferred**.

### 9. Operations Governance, Reporting, And Support

- **AI detection library: smoke/fire, safety, equipment, environment**. **Evidence: Confirmed**.
- **Voice interaction library**. **Evidence: Confirmed**.
- **Deployment/support process emphasis**. **Evidence: Confirmed**.


## Detailed Feature Notes

### UI Quality Assessment

- **Information density**: High. The collected materials describe heterogeneous robot cluster management, AI algorithms, navigation integration, complex task orchestration, and security/inspection workflows, all of which imply a dense operations UI. **Evidence: Inferred from collected PDFs/notes**.
- **Operator workflow clarity**: Strong for deployment-oriented inspection scenarios, especially robot-dog patrol, industrial inspection, tunnel/pipeline inspection, and AI event detection. **Evidence: Confirmed**.
- **Visual sophistication**: The product appears solution/operations driven; visual polish should be judged from the local PPT/PDF screenshots rather than public website alone. **Evidence: Inferred**.
- **Security command-center suitability**: Strong, because inspection/security AI, patrol operations, and heterogeneous robot coordination are core themes. **Evidence: Confirmed**.

### Product-Specific Feature Detail

- **Robot scope**: Robot dogs are central; notes also mention drones, wheeled/humanoid coordination, and composite robot-dog/drone concepts. **Evidence: Confirmed**.
- **AI scope**: The company claims a large AI algorithm library covering smoke/fire, personnel safety, equipment state, and environmental detection. **Evidence: Confirmed**.
- **Task orchestration**: Large-model agent scheduling and complex task decomposition are key differentiators. **Evidence: Confirmed**.
- **Deployment maturity**: Meeting notes emphasize moving from demo to stable deployment, with practical service engineering as a company strength. **Evidence: Confirmed**.

### Image-Derived Feature Observations

- **Agent/task decomposition workflow**: The extracted PDF visual appears to show a multi-step task/agent process diagram, supporting the feature category for large-model agent scheduling and complex task decomposition. **Evidence: Inferred from PDF feature diagram**.
- **Cluster-control platform positioning**: Captured pages show robot cluster/embodied-intelligence platform messaging, strengthening the interpretation that multi-robot group control is core. **Evidence: Inferred from captured product pages**.
- **Heterogeneous robot scope**: Page captures show robot dog/humanoid style platform imagery together, supporting broad embodied robot coverage while protocol details remain less visible. **Evidence: Inferred from captured product pages**.

### Visual Evidence From Saved Sources

Only UI, architecture, feature-diagram, API/docs UI, or feature-relevant page visuals are displayed here. Pure robot/product beauty shots and unrelated marketing images were intentionally removed from the analysis view.

#### Architecture / Feature Related Visuals

![Innovation Union / Chuanglian architecture / feature related visuals 1: visual](screenshots/pdf_images/pdf_image_01__p1_9.png)

#### Captured Product / Documentation Page Screenshots


