# Robot Fleet Management Systems Landscape

Date: 2026-06-11

This document lists known robot fleet management systems (FMS) and robot operations platforms, grouped by primary use case domain. The ordering inside each domain is an informed preliminary ranking based on public feature depth, deployment maturity, interoperability, scale, and market visibility. It is not a formal analyst ranking.

The focus here is software capability only. A company may be a robot OEM, integrator, autonomy vendor, security solution vendor, or pure software vendor; it is included if it offers a meaningful FMS, robot management platform, orchestration layer, or robot operations console.

## Generic / Cross-Domain Robot Operations Platforms

These platforms are relevant when the FMS is intended to manage mixed robot types, mixed vendors, multiple sites, remote operations, or general robot observability rather than one narrow workflow.

| Rank | Company / Product | Notes |
|---:|---|---|
| 1 | [InOrbit](https://www.inorbit.ai/) | One of the strongest generic robot operations/orchestration platforms. Hardware-agnostic, focused on observability, optimization, interoperability, analytics, remote operations, and enterprise robot operations at scale. |
| 2 | [Formant](https://formant.io/) | Broad robot management and operations platform. Strong for robot data, monitoring, analytics, remote operation workflows, incident management, and enterprise robot operations. |
| 3 | [Open-RMF](https://www.open-rmf.org/) | Open-source reference architecture for multi-fleet coordination, traffic scheduling, task allocation, and building infrastructure integration such as doors, lifts, and facility systems. Important as a feature reference even when not a commercial product. |
| 4 | [Meili FMS](https://meilirobots.com/) | Universal mobile robot FMS for mixed-vendor fleets. Strong stated feature set: mission management, traffic control, map editor, IoT integrations, RTLS/connectivity, multi-floor, charging, audit logs, ROS/VDA5050 support, white labeling. |
| 5 | [Freedom Robotics](https://docs.freedomrobotics.ai/docs/zone-management) | Cloud robot monitoring and management platform with fleets/zones, remote access, diagnostics, telemetry, and developer-friendly integrations. Useful for generic fleet monitoring and operations feature extraction. |
| 6 | [Transitive Robotics / TransAct](https://transitiverobotics.com/) | Framework for building custom robot fleet management systems, dashboards, cloud portals, WebRTC video, teleoperation, and robot operations tools. Relevant for build-vs-buy and modular FMS architecture. |
| 7 | [MOV.AI Robotics Engine](https://www.mov.ai/) | ROS-based platform with development tools, deployment tooling, navigation, and fleet management. Stronger for AMR builders/integrators than pure end-user fleet operations, but feature-rich. |
| 8 | [AWS IoT RoboRunner](https://aws.amazon.com/about-aws/whats-new/2022/11/aws-iot-roborunner-generally-available/) | Historically important cloud service for robot fleet interoperability and work orchestration. Current product status should be verified before treating it as an active product reference. |

## Security / Patrol / Inspection / Public Safety

These systems are closest to security-operations use cases: patrol, surveillance, inspection, remote monitoring, alarms, AI detection, robot dog or mobile robot operations, and security command-center workflows.

| Rank | Company / Product | Notes |
|---:|---|---|
| 1 | [Boston Dynamics Orbit](https://bostondynamics.com/products/orbit/) | Mature robot fleet management and analytics platform for Spot, Stretch, and future BD robots. Strong in live robot views, fleet health, dashboards, multi-site visibility, inspection workflows, and facility data review. |
| 2 | [Asylon DroneCore / RSOC](https://asylonrobotics.com/government/) | Security-focused command software combining autonomous drones, robot dogs, fixed security systems, and human operators. Strong domain relevance for robotic security operations, escalation, and human-in-the-loop monitoring. |
| 3 | [FlytBase / FlytBase One](https://flytbase.com/) | Drone autonomy and fleet operations platform expanding toward a unified layer for drones, docks, robots, sensors, cameras, AI detection, and real-time response. Highly relevant for security and inspection programs that include aerial robotics. |
| 4 | [Innovation Union / Chuanglian Technology](https://www.iuindustry.com/) | Collected materials indicate heterogeneous robot cluster management, complex task orchestration, AI algorithm library, robot dog/drone coordination, navigation algorithm integration, and deployment engineering. |
| 5 | 58 / Robot Dog Intelligent Management System | Available screenshots show a security command console with satellite/GIS view, robot map/localization, visible and thermal video, alarms, people/event list, and patrol controls. Product/company identity should be clarified later. |
| 6 | DOGU | Security robot solution with AI security robot, planner, autonomous robot, monitoring system, SOS/security AI themes. |
| 7 | ugo | Robot-integrated end-to-end platform for security, inspection, guidance, no-code automation, map creation, AI, report generation, LLM communication, and future agentic mode. |
| 8 | dConstruct d.ASH / Robot Management Platform | Navigation stack plus tablet/workstation robot management platform for patrol and surveillance. Available proposal material mentions waypoint missions, teleoperation, live video, SLAM-on-the-go, mission authoring, robot status, and path planning. |
| 9 | FieldAI | Strong autonomy/navigation company for field robotics. Collected materials are meeting-oriented rather than FMS-specific, but relevant for robot autonomy integration, deployment validation, and field robot operations. |
| 10 | Deep Robotics | Known quadruped vendor likely to have robot management/control software, but public FMS detail remains limited. |
| 11 | Alpha Robotics / Chuanshanjia | Collected materials indicate service/security robot company background. Include as a candidate, but public FMS detail needs extraction or research. |
| 12 | Ava Robotics | Workplace, telepresence, healthcare, clean room, and security robot provider. Public FMS detail appears thinner, but still relevant for remote robot management workflows. |
| 13 | Relay Robotics | Service robot operations in hospitality, healthcare, and real estate. Worth checking for delivery/service robot fleet operations features. |

## Warehouse / Manufacturing / Intralogistics AMR & AGV FMS

These are among the most mature FMS domains because warehouses and factories operate large robot fleets with clear task allocation, traffic control, charging, congestion, WMS/MES/ERP integration, and performance metrics.

| Rank | Company / Product | Notes |
|---:|---|---|
| 1 | [Geek+ RMS](https://www.geekplus.com/resources/news/geekplus_rms_upgrade) | Very large-scale warehouse robot management system. Public claims include coordinating 5,000+ robots and processing 10,000 tasks per second. Strong reference for high-volume scheduling, storage/picking/sorting workflows, and enterprise warehouse scale. |
| 2 | [LocusONE](https://locusrobotics.com/locusone) | Enterprise warehouse orchestration platform coordinating AMRs, human associates, workflows, and WMS integrations. Strong for task allocation, labor/robot orchestration, performance management, and multi-form-factor warehouse automation. |
| 3 | [OTTO Fleet Manager](https://ottomotors.com/fleet-manager/) | Mature industrial AMR FMS for material handling. Strong on workflow triggering, task execution, traffic flow, scaling from small to large fleets, and factory integration. |
| 4 | [MiR Fleet / MiR Fleet Enterprise](https://mobile-industrial-robots.com/products/software/mir-fleet) | Mature AMR fleet platform for centralized control, traffic optimization, fleet scalability, cybersecurity, and enterprise AMR management. |
| 5 | [Vecna Robotics Pivotal](https://www.vecnarobotics.com/the-vecna-system/pivotal-software-suite/) | Material handling FMS with fleet management, congestion balancing, charging optimization, real-time monitoring, command center, remote teleoperation, and support operations. |
| 6 | [BlueBotics ANT server](https://bluebotics.com/autonomous-navigation-technology/ant-server-fleet-software/) | Advanced AGV/AMR mission and fleet management software. Strong feature set: mission scheduling, traffic control, real-time monitoring, vehicle charging, simulation, equipment integration, and multi-brand/VDA5050 support. |
| 7 | [KINEXON Fleet Manager](https://kinexon.com/solutions/amr-agv-fleet-management) | Vendor-independent AMR/AGV orchestration with VDA5050 orientation, real-time control, traffic rules, and mixed legacy/new robot support. |
| 8 | [SYNAOS Intralogistics Management Platform](https://www.synaos.com/en/platform/mrfm) | Vendor-agnostic AMR/AGV control and orchestration platform using VDA5050, focused on intralogistics and shop-floor material flow. |
| 9 | [KUKA.AMR Fleet Manager](https://www.kuka.com/en-us/products/amr-autonomous-mobile-robotics/amr-fleet-management-software) | Heterogeneous AMR fleet management with AI-based process planning, optimization, simple start-up, and integration into existing customer systems. |
| 10 | [ABB AMR Studio Fleet Manager](https://www.abb.com/global/en/areas/robotics/products/software/amr-studio-suite/amr-studio-fleet-manager) | Server-based fleet and traffic manager for AMR systems, with order distribution and traffic management algorithms. |
| 11 | [Addverb Movect](https://addverb.com/automated-warehouse-robots/software/fleet-management-system/) | Warehouse FMS for centralized control, monitoring, coordination, traffic/congestion optimization, simulation, visual debugging, and robot utilization. |
| 12 | [Seegrid Fleet Central / Supervisor](https://seegrid.com/fleet-central/) | AMR command center for real-time visibility, job assignment, workflow adaptation, and material movement operations. |
| 13 | [Kollmorgen NDC Solutions](https://www.kollmorgen.com/en-us/products/autonomous-mobile-solutions) | Mature AGV/AMR platform used by vehicle builders, with software for fleet management, routing, and vehicle control integration. |
| 14 | [idealworks AnyFleet](https://www.idealworks.com/en/blog/vda-5050-3-0-0-pre-release-paves-the-way-for-standardization-of-autonomous-robots) | Intelligent automation platform for homogeneous and heterogeneous fleets, VDA5050-oriented, especially relevant in production/logistics environments. |

## Construction / Job Site / Reality Capture / Field Inspection

These platforms are relevant where robots operate in less structured, changing environments such as construction sites, industrial sites, energy sites, or large outdoor areas.

| Rank | Company / Product | Notes |
|---:|---|---|
| 1 | [DroneDeploy Robotics Portal / Rocos](https://docs-automate.dronedeploy.com/) | Cloud platform and developer tooling for centralized management and operation of heterogeneous robots and sensors. Strong for job-site automation, drones, ground robots, reality capture, scheduling, and mission execution. |
| 2 | [FlytBase / FlytBase One](https://flytbase.com/) | Also relevant here because autonomous drones, docks, robots, sensors, cameras, and AI detection are common in inspection and industrial site monitoring. |
| 3 | [Karelics Cloud](https://karelics.fi/) | Robot fleet management and robotic data/operations center for construction robots. Useful for construction-site robot operations, safety, efficiency, and remote fleet management. |
| 4 | FieldAI | Strong field autonomy relevance, especially unstructured navigation and robot deployment in changing environments. |
| 5 | dConstruct | Reality capture, navigation, autonomous robot automation, mapping, and surveillance/inspection deployments. |

## Service Robots / Hospitality / Healthcare / Commercial Facilities

These systems are less generic than enterprise FMS platforms, but they contain useful features around delivery workflows, remote support, user-friendly operations, charging, reports, and facilities integration.

| Rank | Company / Product | Notes |
|---:|---|---|
| 1 | ugo | Collected evidence of an end-to-end platform for security, inspection, guidance, no-code automation, report generation, map creation, AI, and LLM/agentic functions. |
| 2 | BrainOS Fleet Management Tools | Fleet monitoring and performance tools for BrainOS-powered service robots. Useful for metrics, usage tracking, cleaning/service robot operations, and remote monitoring. |
| 3 | Relay Robotics | Service robot operations for hospitality, healthcare, and real estate. Worth researching for delivery, dispatch, elevator integration, charging, and remote support features. |
| 4 | Ava Robotics | Telepresence/workplace robot management, with relevance for remote expert, healthcare, hybrid work, clean room, and security operations. |
| 5 | Alpha Robotics / Chuanshanjia | Service robot vendor with collected company materials. Include for potential FMS, dispatch, service workflow, and robot operations features. |
| 6 | RightHand Robotics RightPick Control Center | Narrower warehouse-picking robot fleet visibility and remote access. Useful only if including robotic workcell fleet management, not just mobile robots. |

## Remote Intervention / Human-in-the-Loop Operations

These are not always full FMS products, but they represent an important feature family: exception handling, remote assistance, human operator escalation, incident triage, and teleoperation.

| Rank | Company / Product | Notes |
|---:|---|---|
| 1 | [Cognicept](https://www.robotics247.com/article/kabam_robotics_merges_with_cognicept_systems_to_increase_presence_in_facilities_management_security/Robot_Operating_System) | Human-in-the-loop remote intervention OS for robot fleets. Relevant for tracking, guiding, identifying, and fixing robot issues remotely. |
| 2 | Vecna Pivotal Command Center | Strong in 24/7 monitoring, support, remote teleoperation, and edge-case resolution for AMR fleets. |
| 3 | Asylon RSOC | Security-specific remote operations center with human analysts who monitor, intervene, escalate, and direct response. |
| 4 | InOrbit Total Support / Robot Operations | Remote support and robot operations tooling layered on top of a generic robot orchestration platform. |
| 5 | Freedom Robotics | Useful generic remote access, diagnostics, and fleet support features. |

## Standards / Interoperability References

These are not FMS products by themselves, but they should influence the final feature tree because many serious FMS platforms now expose or depend on these concepts.

| Item | Why It Matters |
|---|---|
| [VDA5050](https://bluebotics.com/vda-5050-explained-agv-communication-standard/) | Standard interface between AGV/AMR fleet managers and vehicles. Important for heterogeneous fleet support, especially in warehouse/factory domains. |
| ROS / ROS 2 | Common robot software foundation. Relevant for adapters, telemetry, command/control, navigation integration, and developer ecosystem. |
| MQTT / IoT messaging | Common communication pattern for robot telemetry, command dispatch, and fleet-cloud connectivity. |
| Open-RMF Fleet Adapters | Practical pattern for integrating vendor fleets into a multi-fleet coordinator. |

## Candidate Expansion List

If expanding the survey later, the highest-value additions would be:

1. InOrbit
2. Open-RMF
3. Freedom Robotics
4. Transitive Robotics
5. DroneDeploy / Rocos
6. FlytBase
7. Asylon
8. MiR Fleet
9. OTTO Fleet Manager
10. Vecna Pivotal
11. BlueBotics ANT server
12. KINEXON Fleet Manager
13. SYNAOS
14. Geek+ RMS
15. LocusONE
16. Addverb Movect
