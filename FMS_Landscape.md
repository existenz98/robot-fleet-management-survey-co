# Robot Fleet Management Systems Landscape

Updated: 2026-06-12

This is the top-level navigation and synthesis file for the current FMS research set. The detailed evidence and feature analysis lives in the domain and product analysis files linked below.

The survey focuses on **FMS software capability**, not the vendor's core business. Robot OEMs, navigation companies, system integrators, security vendors, service-robot vendors, and pure software companies are all included when they provide a meaningful robot fleet management, orchestration, operations, or robot-management platform.

## Domain Analysis Index

| Domain | Domain Analysis | Products Covered | Main Lens |
|---|---|---:|---|
| Generic / cross-domain robot operations | [Generic domain analysis](FMS_research_by_domain/Generic/domain_analysis.md) | 4 | Mixed-vendor robot operations, adapters, APIs, fleet state, missions, maps, traffic, observability |
| Security / patrol / remote guarding | [Security domain analysis](FMS_research_by_domain/Security/domain_analysis.md) | 4 | Patrol, command center, live video, incident evidence, anomaly detection, dock/readiness, SOC/VMS integration |
| Warehouse / intralogistics | [Warehouse / Intralogistics domain analysis](FMS_research_by_domain/Warehouse_Intralogistics/domain_analysis.md) | 4 | WMS/WES integration, task execution, traffic, facility model, throughput, exceptions |
| Inspection / field robotics | [Inspection / Field Robotics domain analysis](FMS_research_by_domain/Inspection_Field/domain_analysis.md) | 4 | Field robots, drones, payload data, mission supervision, spatial site model, inspection evidence |
| Service / facilities | [Service / Facilities domain analysis](FMS_research_by_domain/Service_Facilities/domain_analysis.md) | 4 | Cleaning, delivery, telepresence, service requests, facility integrations, proof-of-work |

## Current Curated Product Set

### Generic / Cross-Domain Robot Operations

| Product | Analysis | Folder | Role In Landscape |
|---|---|---|---|
| InOrbit | [feature analysis](FMS_research_by_domain/Generic/01_InOrbit/feature_analysis.md) | [folder](FMS_research_by_domain/Generic/01_InOrbit/) | Enterprise RobOps platform for mixed fleets, observability, APIs, incidents, analytics |
| Formant | [feature analysis](FMS_research_by_domain/Generic/02_Formant/feature_analysis.md) | [folder](FMS_research_by_domain/Generic/02_Formant/) | Cloud robot operations/data platform with developer tools and remote operations |
| Open-RMF | [feature analysis](FMS_research_by_domain/Generic/03_Open-RMF/feature_analysis.md) | [folder](FMS_research_by_domain/Generic/03_Open-RMF/) | Open-source coordination middleware for multi-fleet traffic, tasks, and facility integration |
| Meili FMS | [feature analysis](FMS_research_by_domain/Generic/04_Meili/feature_analysis.md) | [folder](FMS_research_by_domain/Generic/04_Meili/) | Productized vendor-agnostic mobile robot FMS with missions, maps, zones, VDA5050, traffic |

### Security / Patrol / Remote Guarding

| Product | Analysis | Folder | Role In Landscape |
|---|---|---|---|
| Boston Dynamics Orbit | [feature analysis](FMS_research_by_domain/Security/01_Boston_Dynamics_Orbit/feature_analysis.md) | [folder](FMS_research_by_domain/Security/01_Boston_Dynamics_Orbit/) | OEM-native Spot/BD robot operations and inspection management |
| Asylon DroneCore / RSOC | [feature analysis](FMS_research_by_domain/Security/02_Asylon/feature_analysis.md) | [folder](FMS_research_by_domain/Security/02_Asylon/) | Robotic security operations, docked assets, remote security operations center workflow |
| FlytBase | [feature analysis](FMS_research_by_domain/Security/03_FlytBase/feature_analysis.md) | [folder](FMS_research_by_domain/Security/03_FlytBase/) | Drone-in-a-box command center with map/video supervision and dock readiness |
| Innovation Union / Chuanglian | [feature analysis](FMS_research_by_domain/Security/04_Innovation_Union_Chuanglian/feature_analysis.md) | [folder](FMS_research_by_domain/Security/04_Innovation_Union_Chuanglian/) | Heterogeneous embodied robot cluster-control, robot dogs, AI detection, inspection/security |

### Warehouse / Intralogistics

| Product | Analysis | Folder | Role In Landscape |
|---|---|---|---|
| Geek+ RMS | [feature analysis](FMS_research_by_domain/Warehouse_Intralogistics/01_GeekPlus_RMS/feature_analysis.md) | [folder](FMS_research_by_domain/Warehouse_Intralogistics/01_GeekPlus_RMS/) | Warehouse robotics management inside broader Geek+ software suite |
| LocusONE | [feature analysis](FMS_research_by_domain/Warehouse_Intralogistics/02_LocusONE/feature_analysis.md) | [folder](FMS_research_by_domain/Warehouse_Intralogistics/02_LocusONE/) | Fulfillment orchestration across Locus robots, associates, workflows, and WMS integration |
| OTTO Fleet Manager | [feature analysis](FMS_research_by_domain/Warehouse_Intralogistics/03_OTTO_Fleet_Manager/feature_analysis.md) | [folder](FMS_research_by_domain/Warehouse_Intralogistics/03_OTTO_Fleet_Manager/) | Industrial AMR material-movement FMS with facility mapping, traffic, workflows, APIs |
| MiR Fleet / MiR Fleet Enterprise | [feature analysis](FMS_research_by_domain/Warehouse_Intralogistics/04_MiR_Fleet/feature_analysis.md) | [folder](FMS_research_by_domain/Warehouse_Intralogistics/04_MiR_Fleet/) | OEM-native AMR fleet console and local/site fleet runtime |

### Inspection / Field Robotics

| Product | Analysis | Folder | Role In Landscape |
|---|---|---|---|
| DroneDeploy Robotics / Rocos | [feature analysis](FMS_research_by_domain/Inspection_Field/01_DroneDeploy_Rocos/feature_analysis.md) | [folder](FMS_research_by_domain/Inspection_Field/01_DroneDeploy_Rocos/) | Cloud robotics and inspection portal for aerial/ground robots and devices |
| FlytBase | [feature analysis](FMS_research_by_domain/Inspection_Field/02_FlytBase/feature_analysis.md) | [folder](FMS_research_by_domain/Inspection_Field/02_FlytBase/) | Drone dock autonomy and remote inspection/security command platform |
| Karelics Cloud | [feature analysis](FMS_research_by_domain/Inspection_Field/03_Karelics/feature_analysis.md) | [folder](FMS_research_by_domain/Inspection_Field/03_Karelics/) | Mobile robot fleet-management platform for industrial/field robotics |
| FieldAI | [feature analysis](FMS_research_by_domain/Inspection_Field/04_FieldAI/feature_analysis.md) | [folder](FMS_research_by_domain/Inspection_Field/04_FieldAI/) | Autonomy-first field robotics platform with FMS-adjacent supervision and deployment tooling |

### Service / Facilities

| Product | Analysis | Folder | Role In Landscape |
|---|---|---|---|
| ugo Platform | [feature analysis](FMS_research_by_domain/Service_Facilities/01_ugo/feature_analysis.md) | [folder](FMS_research_by_domain/Service_Facilities/01_ugo/) | Service/humanoid robot operations platform with no-code automation and facility workflows |
| BrainOS Fleet Management Tools | [feature analysis](FMS_research_by_domain/Service_Facilities/02_BrainOS/feature_analysis.md) | [folder](FMS_research_by_domain/Service_Facilities/02_BrainOS/) | Cleaning/service robot fleet monitoring and proof-of-work style reporting |
| Relay Robotics ROC / API | [feature analysis](FMS_research_by_domain/Service_Facilities/03_Relay_Robotics/feature_analysis.md) | [folder](FMS_research_by_domain/Service_Facilities/03_Relay_Robotics/) | Indoor delivery robot operations platform with REST API integration evidence |
| Ava Robotics Platform | [feature analysis](FMS_research_by_domain/Service_Facilities/04_Ava_Robotics/feature_analysis.md) | [folder](FMS_research_by_domain/Service_Facilities/04_Ava_Robotics/) | Telepresence and enterprise mobility operations platform |

## How To Read The Research Set

Each **domain analysis** contains:

- A domain-specific reference architecture.
- Architectural differences among the four products.
- A grouped capability matrix for the domain superset and common-core detection.
- Representative visual evidence.
- Domain-level takeaways.

Each **product feature analysis** contains:

- Research thinking and summarization.
- Product-specific FMS system architecture.
- Visual feature-structure chart.
- Detailed feature list with evidence strength.
- Visual evidence and image-derived feature observations where available.

## Cross-Domain Observations

- **Generic FMS** products are strongest for interoperability, developer tooling, observability, APIs, and reusable robot operations across domains.
- **Security FMS** products are strongest when patrol, video/payload evidence, incident review, and SOC-style workflows are first-class concepts.
- **Warehouse FMS** products are the most mature around task execution, traffic, facility configuration, WMS/WES/MES integration, throughput, and exceptions.
- **Inspection / field robotics FMS** products emphasize mission supervision, payload/media data, spatial site context, autonomy state, and proof-of-inspection.
- **Service / facilities FMS** products emphasize simple staff-facing workflows, service completion, facility integration, delivery/cleaning/session states, and remote support.

## Related Files

- Earlier broad candidate list: [FMS_landscape_by_domain.md](FMS_landscape_by_domain.md)
- Research inventory: [FMS_research_by_domain/_inventory.txt](FMS_research_by_domain/_inventory.txt)
