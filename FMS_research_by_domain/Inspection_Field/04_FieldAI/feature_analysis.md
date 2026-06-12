# FieldAI Feature Analysis

Product: FieldAI  
Company: FieldAI  
Domain: Field autonomy / inspection operations  
Analysis date: 2026-06-11

## Evidence Legend

- **Confirmed**: explicitly shown in saved product documentation, API/developer docs, PDFs, collected reference materials, or official pages.
- **Claimed**: stated in marketing, partner pages, or source material, but not deeply documented in saved materials.
- **Inferred**: reasonable interpretation from source context, product positioning, screenshots, or related implementation docs.

## Research Thinking And Summarization

FieldAI is primarily represented as a field autonomy/navigation company rather than a fully documented FMS product. The collected source materials are strategy and deployment focused and mention product/integration, deployment best practices, mapping/localization, validation, and platform discussions.

For the FMS survey, FieldAI is useful as an autonomy layer that may integrate with fleet management, but the saved materials do not expose a complete FMS feature set such as mission scheduler, map editor, user management, or traffic-control UI.

## Key Sources Used

- `collected_reference_materials/fieldai_visit_slides.pdf`
- `FieldAI official deep snapshot.html`
- `FieldAI official deep snapshot.url`
- `FieldAI official.html`
- `FieldAI official.url`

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
  subgraph FMS["FieldAI FMS / Operations Core"]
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
  Root(("FieldAI Feature Structure")):::root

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

- **Field autonomy / navigation platform**. **Evidence: Confirmed**.
- **Deployment and integration focus**. **Evidence: Confirmed**.
- **Potential FMS-adjacent system**. **Evidence: Confirmed**.
- **Field robots/new platforms discussed**. **Evidence: Confirmed**.
- **Deep Robotics/new platform integration mentioned**. **Evidence: Inferred**.

### 2. Protocols, APIs, And Integration Standards

- **Integration approach discussed**. **Evidence: Confirmed**.

### 3. Deployment Architecture And Runtime Topology

- **Field deployment best practices**. **Evidence: Confirmed**.
- **Validation/FAT standards discussed**. **Evidence: Confirmed**.

### 4. UI Surface, Visualization, And Operator Experience

- **Field autonomy operations surface**: FieldAI materials focus on deploying and supervising robots in complex field environments. **Evidence: Confirmed / Inferred**.
- **Spatial/mission context**: The UI likely emphasizes live robot state, site context, autonomy status, and mission outcomes rather than manual route programming. **Evidence: Inferred**.
- **Multi-platform robotics orientation**: FieldAI is positioned around autonomy that can support multiple robot embodiments. **Evidence: Confirmed / Inferred**.
- **Operator abstraction**: Expected UI pattern is high-level supervision of autonomy rather than detailed AMR traffic rule editing. **Evidence: Inferred**.
- **UI quality assessment**: Evidence supports advanced autonomy scope but limited concrete UI screenshots; treat UI details as lower-confidence than product scope. **Evidence: Inferred**.

### 5. Fleet Overview, Monitoring, And Analytics

- **Autonomy fleet monitoring**: Supervises robots operating in field environments, with emphasis on autonomy state and mission execution. **Evidence: Confirmed / Inferred**.
- **Robot status and mission telemetry**: Monitoring likely includes health, location, task state, and autonomy progress. **Evidence: Inferred**.
- **Field operations context**: Analytics are more likely around mission success and operational coverage than warehouse productivity. **Evidence: Inferred**.
- **Multi-robot / multi-platform potential**: Product positioning supports broad robot applicability, though exact fleet dashboard features need deeper vendor evidence. **Evidence: Inferred**.
- **Evidence strength boundary**: Current saved material is strong on autonomy positioning but lighter on packaged FMS UI manuals. **Evidence: Inferred**.

### 6. Mission / Task Management

- **Initial run missions/troubleshooting in agenda**. **Evidence: Confirmed**.

### 7. Map, Site, And Spatial Features

- **Localization and mapping mentioned**. **Evidence: Confirmed**.
- **Autonomous field mapping/navigation relevance**. **Evidence: Confirmed**.

### 9. Operations Governance, Reporting, And Support

- **Testing/validation standards**. **Evidence: Confirmed**.
- **Ready-to-ship standards discussed**. **Evidence: Confirmed**.


## Detailed Feature Notes

### UI Quality Assessment

- **Information density**: Not assessable as a FMS UI from current materials; saved sources focus on autonomy, integration, validation, and deployment meetings. **Evidence: Inferred**.
- **Operator workflow clarity**: Strong likely at autonomy/deployment workflow level, but not evidenced as a full FMS operator console. **Evidence: Inferred**.
- **Visual sophistication**: Public/saved materials do not expose a fleet UI. **Evidence: Inferred**.
- **Configuration depth**: Likely high for autonomy/navigation integration, but FMS configuration depth is not visible. **Evidence: Inferred**.

### Product-Specific Feature Detail

- **Core capability**: Field autonomy, localization, mapping, validation, and deployment approach are the strongest evidenced areas. **Evidence: Confirmed**.
- **FMS role**: Best treated as FMS-adjacent autonomy software unless additional FieldAI fleet management materials are found. **Evidence: Inferred**.
- **Best-fit use cases**: unstructured field navigation, outdoor inspection, and autonomy integration with other fleet/operator systems. **Evidence: Inferred**.
### Image-Derived Feature Observations

- **3D perception / environment representation**: Saved visuals include point-cloud or terrain-like imagery, supporting feature categories around spatial understanding, autonomy state, and field-environment modeling. **Evidence: Inferred from feature visuals**.
- **General robot intelligence positioning**: Captured product pages emphasize general robot intelligence and field deployment, supporting the idea that the software is autonomy/FMS-adjacent rather than a conventional dispatch-only FMS. **Evidence: Inferred from captured product pages**.
- **Field mission supervision emphasis**: The visuals focus on complex physical environments, so monitoring should include autonomy progress and environmental context, not only robot status. **Evidence: Inferred from saved visuals**.

### Visual Evidence From Saved Sources

Only UI, architecture, feature-diagram, API/docs UI, or feature-relevant page visuals are displayed here. Pure robot/product beauty shots and unrelated marketing images were intentionally removed from the analysis view.

#### UI / Operations Screens


#### Captured Product / Documentation Page Screenshots


