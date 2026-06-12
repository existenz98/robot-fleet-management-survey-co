# Warehouse / Intralogistics FMS Domain Analysis

Domain: Warehouse / intralogistics / industrial AMR orchestration  
Products covered: Geek+ RMS, LocusONE, OTTO Fleet Manager, MiR Fleet / MiR Fleet Enterprise  
Analysis date: 2026-06-12

## Product Shortcuts

- **Geek+ RMS**: [folder](01_GeekPlus_RMS/) | [feature analysis](01_GeekPlus_RMS/feature_analysis.md)
- **LocusONE**: [folder](02_LocusONE/) | [feature analysis](02_LocusONE/feature_analysis.md)
- **OTTO Fleet Manager**: [folder](03_OTTO_Fleet_Manager/) | [feature analysis](03_OTTO_Fleet_Manager/feature_analysis.md)
- **MiR Fleet / MiR Fleet Enterprise**: [folder](04_MiR_Fleet/) | [feature analysis](04_MiR_Fleet/feature_analysis.md)


## Overall Statement

Warehouse and intralogistics FMS products are built around throughput, task execution, WMS/WES integration, robot assignment, map/facility configuration, traffic control, and exception handling. Unlike Generic FMS, these systems are usually tied to specific warehouse processes such as picking, moving, sorting, replenishment, or material transport.

The main architectural pattern is an execution layer between enterprise warehouse systems and mobile robots. WMS/WES/MES/ERP systems provide orders or work requests; the FMS converts them into robot missions, manages traffic and maps, monitors execution, and reports progress back to enterprise systems. The products differ mainly in how broad their warehouse suite is and whether they are native to one robot family or open to wider integration.

## Products In This Domain

| Product | Main Warehouse-FMS Role | Strongest Evidence Areas | Architecture Style |
|---|---|---|---|
| Geek+ RMS | Warehouse robotics management inside broader Geek+ software suite | One-stop software suite, warehouse workflows, partner ecosystem | Vendor warehouse robotics suite with RMS/WES-style modules |
| LocusONE | Fulfillment orchestration for Locus robot family and workers | WMS integration, human/robot workflow coordination, Locus robot family | Warehouse workflow platform centered on Locus robots and associates |
| OTTO Fleet Manager | Industrial AMR material-movement fleet manager | Facility maps, POIs, traffic rules, tablet UI, MES/ERP/WMS API integration | Industrial AMR FMS with workflow and facility configuration |
| MiR Fleet | Native MiR AMR fleet manager | MiR Fleet PC/interface, setup/config UI, MiR robot fleet administration | OEM-native AMR fleet console and local/site fleet runtime |

## Domain Reference Architecture

```mermaid
flowchart LR
  Enterprise["Warehouse Systems<br/>WMS, WES, MES, ERP, orders, inventory"]:::external
  Execution["Warehouse FMS Core<br/>workflow engine, task allocation, prioritization, exceptions"]:::core
  Facility["Facility Model and Traffic<br/>maps, stations, zones, routes, congestion, safety"]:::map
  RobotControl["Site Runtime and Robot Control<br/>fleet PC, site server, robot controller, chargers"]:::edge
  Assets["Warehouse Execution Assets<br/>AMRs, AGVs, carts, forklifts, workers, stations"]:::robot
  OpsUI["Operations UI and Analytics<br/>supervisor dashboard, map, throughput, exception review"]:::ui

  Enterprise --> Execution
  Execution --> Facility
  Execution --> RobotControl
  RobotControl --> Assets
  Assets -. status / completion / faults .-> RobotControl
  RobotControl -. live fleet state .-> Execution
  Facility -. routes / rules / capacity .-> Execution
  Execution --> OpsUI
  OpsUI -. intervention / configuration .-> Execution
  Execution -. progress / completion / performance .-> Enterprise

  classDef external fill:#eef0f3,stroke:#9aa3ad,color:#1d1d1d
  classDef core fill:#f4fbff,stroke:#2b8fcb,color:#1d1d1d
  classDef map fill:#fff6d8,stroke:#b8aa73,color:#1d1d1d
  classDef edge fill:#fff8e8,stroke:#d7a34d,color:#1d1d1d
  classDef robot fill:#fff7f7,stroke:#d66b74,color:#1d1d1d
  classDef ui fill:#f3faef,stroke:#81aa62,color:#1d1d1d
```

## Architectural Differences

- **Broad warehouse suite**: Geek+ is positioned as a one-stop software suite for warehouse robotics, likely spanning RMS/WES-style functions.
- **Human/robot fulfillment orchestration**: LocusONE is especially focused on coordinating robots, associates, workflows, and WMS integration.
- **Industrial AMR workflow engine**: OTTO Fleet Manager is strong on facility mapping, points of interest, traffic rules, workflow setup, and API integration with MES/ERP/WMS.
- **OEM-native fleet console**: MiR Fleet is narrower but concrete for MiR AMR fleets, local/site fleet administration, and fleet PC/interface deployment.
- **Open vs native robot scope**: Geek+, LocusONE, and MiR are strongly tied to their robot ecosystems. OTTO is also native to OTTO AMRs but exposes industrial API/integration themes.

## Common Aggregated Feature Structure

```mermaid
flowchart LR
  Root(("Warehouse FMS Feature Structure")):::root
  Root --> Integrations["1. WMS / WES / ERP Integration"]:::ui
  Integrations --> Orders["Order and task intake"]:::ui
  Integrations --> Status["Execution status feedback"]:::ui
  Integrations --> API["APIs / connectors"]:::ui
  Root --> Workflow["2. Workflow and Task Management"]:::mission
  Workflow --> Picking["Picking / moving / sorting"]:::mission
  Workflow --> Assignment["Robot and worker assignment"]:::mission
  Workflow --> Exceptions["Exceptions and intervention"]:::mission
  Root --> Facility["3. Facility Model"]:::map
  Facility --> Maps["Maps / POIs / routes"]:::map
  Facility --> Zones["Zones / areas"]:::map
  Facility --> Floors["Multi-area / site context"]:::map
  Root --> Traffic["4. Traffic and Routing"]:::traffic
  Traffic --> Rules["Traffic rules"]:::traffic
  Traffic --> Congestion["Congestion / route planning"]:::traffic
  Traffic --> Safety["Safety and coordination"]:::traffic
  Root --> Monitoring["5. Monitoring and Analytics"]:::data
  Monitoring --> Health["Fleet status and health"]:::data
  Monitoring --> Throughput["Throughput / productivity"]:::data
  Monitoring --> Reports["Reports / dashboards"]:::data
  Root --> Deployment["6. Runtime and Governance"]:::gov
  Deployment --> Site["Cloud / site server / fleet PC"]:::gov
  Deployment --> Users["Users / admin / support"]:::gov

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

| Feature group / sub-feature | Geek+ RMS | LocusONE | OTTO Fleet Manager | MiR Fleet | Common core? |
|---|:---:|:---:|:---:|:---:|:---:|
| **Warehouse system integration** |  |  |  |  |  |
| — WMS / WES integration | &#10003; | &#10003; | &#10003; | &#9680; | &#9989; |
| — MES / ERP / production-system integration | &#9680; | &#9680; | &#10003; | &#9680; | &#9989; |
| — Order / wave / work request intake | &#10003; | &#10003; | &#10003; | &#9680; | &#9989; |
| — Execution status feedback to enterprise systems | &#10003; | &#10003; | &#10003; | &#9680; | &#9989; |
| — REST API / connector layer | &#9680; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Inventory / SKU / location context | &#10003; | &#10003; | &#9680; | &#10005; | — |
| **Warehouse workflow coverage** |  |  |  |  |  |
| — Goods movement / material transport | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Picking / fulfillment workflow | &#10003; | &#10003; | &#9680; | &#10005; | — |
| — Sorting / replenishment workflow | &#10003; | &#10003; | &#9680; | &#10005; | — |
| — Line-side / production delivery | &#9680; | &#9680; | &#10003; | &#10003; | &#9989; |
| — Station / POI delivery workflow | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Human / robot workflow coordination | &#9680; | &#10003; | &#9680; | &#9680; | &#9989; |
| **Task orchestration and exceptions** |  |  |  |  |  |
| — Task allocation / robot assignment | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Batching / priority / queue management | &#10003; | &#10003; | &#10003; | &#9680; | &#9989; |
| — Workflow templates / reusable jobs | &#9680; | &#10003; | &#10003; | &#9680; | &#9989; |
| — Exception handling / manual intervention | &#10003; | &#10003; | &#10003; | &#9680; | &#9989; |
| — Failed pickup/drop or station unavailable handling | &#9680; | &#10003; | &#10003; | &#9680; | &#9989; |
| **Facility model and configuration** |  |  |  |  |  |
| — Warehouse map / facility model | &#10003; | &#9680; | &#10003; | &#10003; | &#9989; |
| — POIs / stations / pickup-drop locations | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Zones / operating areas / restricted areas | &#10003; | &#9680; | &#10003; | &#10003; | &#9989; |
| — Chargers / staging / parking areas | &#10003; | &#9680; | &#10003; | &#10003; | &#9989; |
| — Multi-area / multi-site operation | &#10003; | &#10003; | &#10003; | &#9680; | &#9989; |
| **Traffic and routing** |  |  |  |  |  |
| — Multi-robot traffic coordination | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Route planning / lane rules | &#10003; | &#9680; | &#10003; | &#10003; | &#9989; |
| — Congestion avoidance / bottleneck handling | &#10003; | &#9680; | &#10003; | &#9680; | &#9989; |
| — Speed / safety zones | &#9680; | &#9680; | &#10003; | &#10003; | &#9989; |
| — Resource coordination: doors, lifts, stations, chargers | &#9680; | &#9680; | &#10003; | &#9680; | &#9989; |
| **Fleet monitoring and operations UI** |  |  |  |  |  |
| — Supervisor dashboard | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Live fleet status / battery / faults | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Map / traffic UI | &#9680; | &#9680; | &#10003; | &#10003; | &#9989; |
| — Workflow configuration UI | &#9680; | &#10003; | &#10003; | &#9680; | &#9989; |
| — Worker handheld / station UI | &#9680; | &#10003; | &#9680; | &#10005; | — |
| **Analytics, reporting, and optimization** |  |  |  |  |  |
| — Throughput / productivity reporting | &#10003; | &#10003; | &#10003; | &#9680; | &#9989; |
| — Robot utilization / uptime | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Exception / bottleneck reporting | &#10003; | &#10003; | &#10003; | &#9680; | &#9989; |
| — Fleet sizing / route optimization insight | &#9680; | &#9680; | &#10003; | &#9680; | &#9989; |
| **Deployment, admin, and support** |  |  |  |  |  |
| — Site server / fleet PC / local runtime | &#10003; | &#9680; | &#10003; | &#10003; | &#9989; |
| — Cloud management / analytics layer | &#10003; | &#10003; | &#10003; | &#9680; | &#9989; |
| — Users / roles / admin | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |
| — Maintenance / diagnostics / logs | &#10003; | &#9680; | &#10003; | &#10003; | &#9989; |
| — Native robot-family lock-in | &#10003; | &#10003; | &#10003; | &#10003; | &#9989; |

## Representative Visual Evidence

### Geek+ RMS

![Geek+ one-stop software suite](01_GeekPlus_RMS/screenshots/image_01_GeekPlus_official.jpg)

![Geek+ software page](01_GeekPlus_RMS/screenshots/ui_pages/ui_page_03_GeekPlus_software_partner_page.png)

### OTTO Fleet Manager

![OTTO tablet map UI](03_OTTO_Fleet_Manager/screenshots/pdf_images/pdf_image_02_OTTO_Fleet_Manager_Brochure_FEB2024_p1_2.png)


## Domain-Level Takeaways

- Warehouse FMS is the most execution-system-like domain: integration with WMS/WES/MES/ERP is central.
- The useful feature set is less about generic robot support and more about throughput, task assignment, traffic, facility configuration, and exception handling.
- Product scope is often tied to the vendor's robot family, which can improve feature depth but reduce cross-vendor openness.
- UI evidence is often more guarded publicly than in generic/developer platforms; brochures and product pages reveal the architecture more than detailed screens.
