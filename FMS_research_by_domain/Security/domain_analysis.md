# Security FMS Domain Analysis

Domain: Security / patrol / remote guarding / inspection-security robotics  
Products covered: Boston Dynamics Orbit, Asylon DroneCore / RSOC, FlytBase, Innovation Union / Chuanglian  
Analysis date: 2026-06-12

## Product Shortcuts

- **Boston Dynamics Orbit**: [folder](01_Boston_Dynamics_Orbit/) | [feature analysis](01_Boston_Dynamics_Orbit/feature_analysis.md)
- **Asylon DroneCore / RSOC**: [folder](02_Asylon/) | [feature analysis](02_Asylon/feature_analysis.md)
- **FlytBase**: [folder](03_FlytBase/) | [feature analysis](03_FlytBase/feature_analysis.md)
- **Innovation Union / Chuanglian**: [folder](04_Innovation_Union_Chuanglian/) | [feature analysis](04_Innovation_Union_Chuanglian/feature_analysis.md)


## Overall Statement

Security-oriented FMS products manage robots as remote sensing, patrol, inspection, and response assets. Compared with Generic FMS, this domain puts more emphasis on site security workflows: patrol scheduling, video or payload review, anomaly/event detection, remote operator intervention, docking/readiness, evidence review, and command-center style situational awareness.

The products in this category are not architecturally identical. Boston Dynamics Orbit is a native robot-OEM platform for Spot inspection and enterprise robot operations. Asylon is a security-operations platform around DroneDog/docked security robots and RSOC workflows. FlytBase is a drone/dock autonomy and command platform with strong map/video supervision. Chuanglian is a heterogeneous embodied-intelligence cluster-control platform with robot-dog/security/inspection and AI-detection themes.

## Products In This Domain

| Product | Main Security-FMS Role | Strongest Evidence Areas | Architecture Style |
|---|---|---|---|
| Boston Dynamics Orbit | Native Spot/BD robot operations and inspection management | Inspection analytics UI, anomaly localization, fleet performance, enterprise admin | OEM-native robot FMS with cloud/web operations and inspection review |
| Asylon DroneCore / RSOC | Robotic security operations platform | Security patrol, remote operations, docked DroneDog workflows, RSOC positioning | Security command platform around robot/dock readiness and remote response |
| FlytBase | Drone-in-a-box command and autonomy platform | Map-first drone operations, live supervision, multi-panel command UI, dock readiness | Drone/dock cloud platform with web command center |
| Innovation Union / Chuanglian | Embodied robot cluster-control and security/inspection solution | Robot dog patrol, AI detection library, task decomposition, heterogeneous robot control | Cluster-control platform for robot dogs, humanoids, drones, and inspection robots |

## Domain Reference Architecture

```mermaid
flowchart LR
  Assets["Security Assets<br/>robot dogs, drones, inspection robots, cameras, payload sensors"]:::robot
  Edge["Site Edge and Readiness<br/>dock, charger, robot adapter, secure network, onboard autonomy"]:::edge
  Command["Security FMS Command Core<br/>patrol scheduling, live dispatch, alarm response, fleet readiness"]:::core
  Evidence["Evidence and Intelligence<br/>video, images, thermal data, AI detection, incident record"]:::data
  UI["Security Operator UI<br/>map, live video, alert queue, patrol status, incident review"]:::ui
  External["Security Ecosystem<br/>SOC, VMS, alarm, access control, dispatch, reports"]:::external

  Assets --> Edge --> Command
  Command --> Evidence
  Evidence --> UI
  UI --> Command
  Command <--> External
  External -. alarms / response requests .-> Command
  Evidence -. reports / exported proof .-> External

  classDef robot fill:#fff7f7,stroke:#d66b74,color:#1d1d1d
  classDef edge fill:#fff8e8,stroke:#d7a34d,color:#1d1d1d
  classDef core fill:#f4fbff,stroke:#2b8fcb,color:#1d1d1d
  classDef data fill:#edf7f6,stroke:#8aa9a7,color:#1d1d1d
  classDef ui fill:#f3faef,stroke:#81aa62,color:#1d1d1d
  classDef external fill:#eef0f3,stroke:#9aa3ad,color:#1d1d1d
```

## Architectural Differences

- **OEM-native inspection FMS**: Orbit is strongest when the robot fleet is Boston Dynamics Spot/Stretch. It has strong inspection-review and enterprise-admin evidence, but is not presented as a generic multi-vendor FMS.
- **Security operations platform**: Asylon is organized around robotic security service, dock readiness, patrol/response operations, and RSOC-style remote supervision.
- **Drone command platform**: FlytBase uses a map/video/dock architecture. Its main assets are drones and docking stations, with web command-center style supervision.
- **Embodied AI cluster control**: Chuanglian emphasizes heterogeneous robots, robot dogs, AI detection, and large-model task decomposition. Its evidence is solution/PDF-heavy rather than polished web-UI-manual heavy.
- **Video/evidence depth varies**: Orbit and FlytBase have the clearest visual evidence for inspection/video/map UI. Asylon and Chuanglian show strong security solution positioning but fewer detailed UI screens in current materials.

## Common Aggregated Feature Structure

```mermaid
flowchart LR
  Root(("Security FMS Feature Structure")):::root
  Root --> Assets["1. Robot and Sensor Coverage"]:::robot
  Assets --> RobotDog["Robot dog / patrol robot"]:::robot
  Assets --> Drones["Drones / docks"]:::robot
  Assets --> Payloads["Cameras / thermal / AI payloads"]:::robot
  Root --> Command["2. Command and Monitoring UI"]:::ui
  Command --> Map["Map / live site view"]:::ui
  Command --> Video["Video / payload panels"]:::ui
  Command --> Alerts["Alert and event panels"]:::ui
  Root --> Missions["3. Patrol and Inspection Missions"]:::mission
  Missions --> Patrol["Patrol routes / schedules"]:::mission
  Missions --> Response["Alarm response / remote operation"]:::mission
  Missions --> Review["Inspection review workflow"]:::mission
  Root --> AI["4. Detection and Analytics"]:::data
  AI --> Anomaly["Anomaly / thermal / visual detection"]:::data
  AI --> Reports["Reports / evidence / trends"]:::data
  Root --> Docking["5. Readiness and Infrastructure"]:::edge
  Docking --> Dock["Dock / charger state"]:::edge
  Docking --> Network["Site network / secure connectivity"]:::edge
  Root --> Governance["6. Enterprise Governance"]:::gov
  Governance --> Admin["Users / admin / support"]:::gov
  Governance --> Integrations["SOC / alarm / VMS integrations"]:::gov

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

| Feature group / sub-feature | Boston Dynamics Orbit | Asylon | FlytBase | Chuanglian | Common core? |
|---|:---:|:---:|:---:|:---:|:---:|
| **Robot and sensor coverage** |  |  |  |  |  |
| — Ground patrol / inspection robot support | &#10003; | &#10003; | &#10005; | &#10003; | — |
| — Drone / docked UAV support | &#10005; | &#9680; | &#10003; | &#10003; | — |
| — Robot dog support | &#10003; | &#10003; | &#10005; | &#10003; | — |
| — Fixed cameras / alarm / external sensor context | &#9680; | &#9680; | &#9680; | &#10003; | &#9989; |
| — Payload support: RGB / thermal / audio / gas / lidar | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Robot / payload readiness tracking | &#10003; | &#10003; | &#10003; | &#9680; | &#9989; |
| **Site edge, dock, and connectivity** |  |  |  |  |  |
| — Dock / charger / base station state | &#10003; | &#10003; | &#10003; | &#9680; | &#9989; |
| — Secure site network / gateway | &#9680; | &#10003; | &#10003; | &#9680; | &#9989; |
| — Robot adapter / vendor SDK integration | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Remote operations center support | &#9680; | &#10003; | &#9680; | &#9680; | &#9989; |
| **Command center UI** |  |  |  |  |  |
| — Web command dashboard | &#10003; | &#10003; | &#10003; | &#9680; | &#9989; |
| — Live map / patrol site view | &#10003; | &#9680; | &#10003; | &#9680; | &#9989; |
| — Live video / payload panel | &#10003; | &#10003; | &#10003; | &#9680; | &#9989; |
| — Multi-panel command-center layout | &#9680; | &#9680; | &#10003; | &#9680; | &#9989; |
| — Mobile / field operator access | &#10003; | &#9680; | &#9680; | &#9680; | &#9989; |
| **Patrol, inspection, and response missions** |  |  |  |  |  |
| — Patrol route execution | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Patrol scheduling / recurring patrols | &#10003; | &#10003; | &#10003; | &#9680; | &#9989; |
| — Alarm response dispatch | &#9680; | &#10003; | &#10003; | &#9680; | &#9989; |
| — Return-to-dock / recharge cycle | &#10003; | &#10003; | &#10003; | &#9680; | &#9989; |
| — Remote operator takeover / intervention | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Multi-site remote guarding workflow | &#9680; | &#10003; | &#10003; | &#9680; | &#9989; |
| **Detection, evidence, and analytics** |  |  |  |  |  |
| — Anomaly / event detection | &#10003; | &#9680; | &#9680; | &#10003; | &#9989; |
| — Thermal / visual inspection analytics | &#10003; | &#9680; | &#9680; | &#10003; | &#9989; |
| — AI detection / classification library | &#9680; | &#9680; | &#9680; | &#10003; | &#9989; |
| — Video / image evidence capture | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Incident case / review workflow | &#10003; | &#10003; | &#9680; | &#9680; | &#9989; |
| — Patrol / inspection reports | &#10003; | &#10003; | &#10003; | &#9680; | &#9989; |
| — Response time / coverage analytics | &#10003; | &#9680; | &#9680; | &#9680; | &#9989; |
| **Security ecosystem integration** |  |  |  |  |  |
| — SOC / command-center workflow | &#9680; | &#10003; | &#9680; | &#9680; | &#9989; |
| — VMS / alarm / dispatch integration | &#9680; | &#9680; | &#9680; | &#9680; | &#9989; |
| — Evidence export / report export | &#10003; | &#10003; | &#10003; | &#9680; | &#9989; |
| — User / role / enterprise administration | &#10003; | &#9680; | &#10003; | &#9680; | &#9989; |
| — Audit / operator history | &#10003; | &#9680; | &#9680; | &#9680; | &#9989; |
| **Single-product / less-common differentiators** |  |  |  |  |  |
| — Branded RSOC robotic security service model | &#10005; | &#10003; | &#10005; | &#10005; | — |
| — Large-model task decomposition / embodied AI positioning | &#10005; | &#10005; | &#10005; | &#10003; | — |
| — Drone-in-a-box program scaling emphasis | &#10005; | &#10005; | &#10003; | &#10005; | — |
| — Native Spot inspection analytics depth | &#10003; | &#10005; | &#10005; | &#10005; | — |

## Representative Visual Evidence

### Boston Dynamics Orbit

![Orbit inspection analytics UI](01_Boston_Dynamics_Orbit/screenshots/image_02_Boston_Dynamics_Orbit.png)


### FlytBase

![FlytBase command-center UI](03_FlytBase/screenshots/image_03_FlytBase_official.png)

![FlytBase map view](03_FlytBase/screenshots/image_02_FlytBase_official.jpg)

### Innovation Union / Chuanglian

![Chuanglian feature diagram](04_Innovation_Union_Chuanglian/screenshots/pdf_images/pdf_image_01__p1_9.png)


## Domain-Level Takeaways

- Security FMS is less about generic fleet dispatch and more about situational awareness, patrol/inspection workflow, evidence, and response.
- Video and payload handling are major differentiators, but not every product exposes detailed UI evidence.
- Dock/base-station readiness should be treated as a first-class fleet-management feature for drone/robot-dog security systems.
- AI detection and anomaly review are increasingly central features in this domain.
