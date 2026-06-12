# Inspection / Field Robotics FMS Domain Analysis

Domain: Inspection / field robotics / remote operations  
Products covered: DroneDeploy Robotics / Rocos, FlytBase, Karelics Cloud, FieldAI  
Analysis date: 2026-06-12

## Product Shortcuts

- **DroneDeploy Robotics / Rocos**: [folder](01_DroneDeploy_Rocos/) | [feature analysis](01_DroneDeploy_Rocos/feature_analysis.md)
- **FlytBase**: [folder](02_FlytBase/) | [feature analysis](02_FlytBase/feature_analysis.md)
- **Karelics Cloud**: [folder](03_Karelics/) | [feature analysis](03_Karelics/feature_analysis.md)
- **FieldAI**: [folder](04_FieldAI/) | [feature analysis](04_FieldAI/feature_analysis.md)


## Overall Statement

Inspection and field-robotics FMS products manage robots as mobile data-capture and autonomy assets in outdoor, industrial, construction, infrastructure, or remote environments. Compared with warehouse FMS, this domain cares less about order fulfillment and more about site coverage, mission supervision, spatial context, robot connectivity, inspection data, remote operation, autonomy state, and evidence/reporting.

The products in this category differ significantly. DroneDeploy/Rocos emphasizes cloud robotics and inspection portals across aerial and ground robots. FlytBase is a drone-in-a-box autonomy platform with strong map/video command UI. Karelics is a mobile robot fleet software offering with limited detailed UI evidence but clear fleet-management positioning. FieldAI is autonomy/FMS-adjacent: its visuals and materials emphasize field autonomy and spatial intelligence more than a conventional fleet dashboard.

## Products In This Domain

| Product | Main Inspection-FMS Role | Strongest Evidence Areas | Architecture Style |
|---|---|---|---|
| DroneDeploy Robotics / Rocos | Cloud robotics operations and inspection portal | Robotics portal, device/platform onboarding, aerial and ground inspection | Cloud inspection operations platform with robot/device connectors |
| FlytBase | Drone dock autonomy and remote inspection/security command | Map UI, multi-panel command center, drone program scaling | Cloud/dock drone FMS with map/video supervision |
| Karelics Cloud | Mobile robot fleet management for industrial/field robots | Fleet management positioning, map/dashboard page visuals | Cloud fleet software / integrator-oriented operations platform |
| FieldAI | Autonomy platform for field robots | Spatial intelligence, field autonomy, general robot intelligence | Autonomy layer with FMS-adjacent supervision and deployment tooling |

## Domain Reference Architecture

```mermaid
flowchart LR
  Assets["Inspection Assets<br/>drones, ground robots, field robots, cameras, lidar, thermal payloads"]:::robot
  FieldEdge["Field Edge and Connectivity<br/>dock, robot adapter, LTE/5G/Wi-Fi, local autonomy, offline sync"]:::edge
  Mission["Mission Supervision Core<br/>planning, scheduling, remote intervention, autonomy state"]:::core
  Spatial["Spatial Site Model<br/>map, asset locations, route, coverage, digital twin context"]:::map
  Evidence["Inspection Data Workflow<br/>media, telemetry, findings, anomaly review, reports"]:::data
  Customer["Customer Systems<br/>asset management, GIS, BIM, inspection database, exports"]:::external
  UI["Operator UI<br/>mission map, live status, payload view, review/annotation portal"]:::ui

  Assets --> FieldEdge --> Mission
  Mission --> Spatial
  Mission --> Evidence
  Spatial --> Evidence
  Evidence --> Customer
  Mission --> UI
  Evidence --> UI
  UI -. supervision / annotation .-> Mission
  UI -. finding review .-> Evidence

  classDef robot fill:#fff7f7,stroke:#d66b74,color:#1d1d1d
  classDef edge fill:#fff8e8,stroke:#d7a34d,color:#1d1d1d
  classDef core fill:#f4fbff,stroke:#2b8fcb,color:#1d1d1d
  classDef map fill:#fff6d8,stroke:#b8aa73,color:#1d1d1d
  classDef data fill:#edf7f6,stroke:#8aa9a7,color:#1d1d1d
  classDef external fill:#eef0f3,stroke:#9aa3ad,color:#1d1d1d
  classDef ui fill:#f3faef,stroke:#81aa62,color:#1d1d1d
```

## Architectural Differences

- **Cloud robotics portal**: DroneDeploy/Rocos is strongest as a cloud operations and inspection portal with onboarding/device connection workflows.
- **Drone dock command platform**: FlytBase is strongest for autonomous drone operations, dock readiness, map/video command UI, and scaling drone programs.
- **Fleet software for mobile robots**: Karelics appears closer to a robot fleet management platform for industrial/field robots, but current evidence is lighter on detailed screen-level controls.
- **Autonomy-first platform**: FieldAI is different from the others because the primary value is autonomy and field intelligence. Fleet management is more about supervising autonomous capability than configuring warehouse-style missions.

## Common Aggregated Feature Structure

```mermaid
flowchart LR
  Root(("Inspection / Field FMS Feature Structure")):::root
  Root --> Assets["1. Robot and Payload Coverage"]:::robot
  Assets --> Ground["Ground robots"]:::robot
  Assets --> Aerial["Drones"]:::robot
  Assets --> Payloads["Cameras / lidar / sensors"]:::robot
  Root --> Mission["2. Mission and Autonomy"]:::mission
  Mission --> Plan["Mission planning"]:::mission
  Mission --> Remote["Remote supervision"]:::mission
  Mission --> Autonomy["Autonomy state / navigation"]:::mission
  Root --> Site["3. Site and Spatial Context"]:::map
  Site --> Maps["Maps / site model"]:::map
  Site --> Coverage["Coverage / inspection area"]:::map
  Site --> Location["Robot location / route"]:::map
  Root --> Data["4. Inspection Data"]:::data
  Data --> Media["Images / video / point clouds"]:::data
  Data --> Review["Review / reports"]:::data
  Data --> Anomaly["Anomaly / finding context"]:::data
  Root --> Ops["5. Operations and Deployment"]:::ui
  Ops --> Portal["Web portal / dashboard"]:::ui
  Ops --> Connect["Device onboarding"]:::ui
  Ops --> Dock["Dock / field connectivity"]:::edge
  Ops --> Integrate["APIs / export"]:::ui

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

| Feature group / sub-feature | DroneDeploy / Rocos | FlytBase | Karelics Cloud | FieldAI | Common core? |
|---|:---:|:---:|:---:|:---:|:---:|
| **Robot and payload coverage** |  |  |  |  |  |
| — Ground robot / mobile robot support | &#10003; | &#10005; | &#10003; | &#10003; | — |
| — Drone / aerial asset support | &#10003; | &#10003; | &#10005; | &#9680; | — |
| — Field / outdoor robot support | &#10003; | &#10003; | &#9680; | &#10003; | &#9989; |
| — Payload support: camera / thermal / lidar / sensors | &#10003; | &#10003; | &#9680; | &#10003; | &#9989; |
| — Device / robot onboarding | &#10003; | &#10003; | &#10003; | &#9680; | &#9989; |
| **Field edge and connectivity** |  |  |  |  |  |
| — Cloud operations portal | &#10003; | &#10003; | &#10003; | &#9680; | &#9989; |
| — Dock / charging / launch-station support | &#9680; | &#10003; | &#9680; | &#9680; | &#9989; |
| — LTE / 5G / Wi-Fi field connectivity | &#10003; | &#10003; | &#9680; | &#9680; | &#9989; |
| — Offline data capture / sync | &#9680; | &#9680; | &#9680; | &#9680; | &#9989; |
| — Robot autonomy runtime / local autonomy | &#9680; | &#10003; | &#9680; | &#10003; | &#9989; |
| **Mission supervision and autonomy** |  |  |  |  |  |
| — Mission planning / route planning | &#10003; | &#10003; | &#10003; | &#9680; | &#9989; |
| — Scheduling / recurring inspection | &#10003; | &#10003; | &#9680; | &#9680; | &#9989; |
| — Remote supervision / intervention | &#10003; | &#10003; | &#10003; | &#9680; | &#9989; |
| — Return-to-home / return-to-dock | &#9680; | &#10003; | &#9680; | &#9680; | &#9989; |
| — Autonomy state / navigation confidence | &#9680; | &#10003; | &#9680; | &#10003; | &#9989; |
| — Coverage tracking / inspected-area progress | &#10003; | &#10003; | &#9680; | &#10003; | &#9989; |
| **Spatial site model** |  |  |  |  |  |
| — Map / site model | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Geofences / no-go or no-fly areas | &#9680; | &#10003; | &#9680; | &#9680; | &#9989; |
| — Asset-location association | &#10003; | &#9680; | &#9680; | &#10003; | &#9989; |
| — Digital twin / 3D / spatial intelligence | &#9680; | &#9680; | &#10005; | &#10003; | — |
| — Route / path / location history | &#10003; | &#10003; | &#10003; | &#9680; | &#9989; |
| **Inspection data workflow** |  |  |  |  |  |
| — Image / video capture | &#10003; | &#10003; | &#9680; | &#10003; | &#9989; |
| — Thermal / sensor data capture | &#9680; | &#10003; | &#9680; | &#9680; | &#9989; |
| — Point cloud / lidar / spatial data | &#9680; | &#9680; | &#10005; | &#10003; | — |
| — Finding / anomaly annotation | &#10003; | &#9680; | &#9680; | &#10003; | &#9989; |
| — Inspection review portal | &#10003; | &#10003; | &#9680; | &#9680; | &#9989; |
| — Proof-of-inspection / report export | &#10003; | &#10003; | &#9680; | &#9680; | &#9989; |
| **Operator UI and visualization** |  |  |  |  |  |
| — Web dashboard / portal | &#10003; | &#10003; | &#10003; | &#9680; | &#9989; |
| — Mission map / live location | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Payload/media review UI | &#10003; | &#10003; | &#9680; | &#9680; | &#9989; |
| — Multi-panel command-center UI | &#9680; | &#10003; | &#10005; | &#10005; | — |
| — Device onboarding / admin UI | &#10003; | &#10003; | &#9680; | &#9680; | &#9989; |
| **Integrations, governance, and support** |  |  |  |  |  |
| — API / data export | &#10003; | &#10003; | &#9680; | &#9680; | &#9989; |
| — Asset-management / GIS / BIM integration | &#10003; | &#9680; | &#9680; | &#9680; | &#9989; |
| — Users / roles / project permissions | &#10003; | &#10003; | &#9680; | &#9680; | &#9989; |
| — Logs / diagnostics / support workflow | &#10003; | &#10003; | &#9680; | &#9680; | &#9989; |
| — Autonomy-first spatial-intelligence product model | &#10005; | &#10005; | &#10005; | &#10003; | — |

## Representative Visual Evidence

### FlytBase

![FlytBase map view](02_FlytBase/screenshots/image_02_FlytBase_official.jpg)

![FlytBase command-center UI](02_FlytBase/screenshots/image_03_FlytBase_official.png)

### Karelics

![Karelics fleet management page](03_Karelics/screenshots/ui_pages/ui_page_01_Karelics_official.png)

## Domain-Level Takeaways

- Inspection/field FMS is data-capture and autonomy-heavy, not throughput-heavy.
- The best comparison dimensions are mission supervision, site/spatial context, payload/media handling, inspection review, and field connectivity.
- Drone and ground robot products share some FMS concepts, but dock/readiness is much more important for drone-in-a-box systems.
- Autonomy-first systems like FieldAI need a separate lens: autonomy capability can be the product, while FMS UI may be less visible.
