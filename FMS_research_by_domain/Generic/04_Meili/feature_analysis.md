# Meili FMS Feature Analysis

Product: Meili FMS  
Company: Meili Robots  
Domain: Generic / cross-domain mobile robot fleet management  
Analysis date: 2026-06-11

## Evidence Legend

- **Confirmed**: explicitly shown in product documentation, API/developer docs, or the provided Meili deck.
- **Claimed**: stated in marketing, partner pages, or summary material, but not deeply documented in the saved materials.
- **Inferred**: reasonable interpretation from screenshots, nav structure, or related implementation docs.

## Research Thinking And Summarization

Meili FMS is a strong example of a generic, vendor-agnostic mobile robot FMS. Its positioning is not limited to a single robot form factor or one vertical workflow. The repeated theme across the deck and documentation is interoperability: one dashboard for mixed mobile robot fleets, with ROS/ROS2, VDA5050, MQTT, WebSocket, REST API, and OPC UA integration surfaces.

The feature depth is unusually visible because Meili publishes detailed tutorials for missions, maps, zones, traffic control, VDA5050, audit logs, multi-floor operation, and API integration. The docs show not only high-level feature names but also specific operating concepts: mission presets, scheduled missions with one-time and recurring schedules, looped missions, mission priority, auto-confirmation, map upload, path/station editing, zone types, action-zone triggered presets, capacity zones, speed-limit zones, charging zones, transition zones, traffic-control safety boxes, VDA5050 nodes/edges, pause messages, heat maps, and mission timeout behavior.

The product seems especially mature in three areas: mission/task orchestration, site/map configuration, and traffic/zone logic. Its security/patrol feature set is not domain-specific in the same way as a security command center, but the primitives are applicable to patrol workflows. The materials do not show rich video surveillance, evidence management, incident case management, or AI detection workflows, so those should not be assumed for Meili unless later sources prove them.

For the broader survey, the feature tree should not only describe "what operators can do" but also "what kind of system this is": supported robot categories, named robot/vendor integrations, protocols, UI surface, UI maturity, runtime/deployment topology, and whether it is suitable for cloud, on-prem, laptop-scale, or on-robot operation. This revised Meili pilot uses that broader interpretation.

## Key Sources Used

- `collected_reference_materials/20260429 - Meili Code License Deck.pdf`
- `Meili docs.html`
- `Meili product.html`
- `Meili FMS API.html`
- `Meili VDA5050 tutorial.html`
- `docs_missions.html`
- `docs_mission_presets.html`
- `docs_mission_schedules.html`
- `docs_mission_timeouts.html`
- `docs_maps_upload.html`
- `docs_maps_path_station_editor.html`
- `docs_maps_editor.html`
- `docs_heat_maps.html`
- `docs_zones.html`
- `docs_action_zones.html`
- `docs_capacity_zones.html`
- `docs_speed_limit_zones.html`
- `docs_transition_zones.html`
- `docs_charging_zones.html`
- `docs_resting_zones.html`
- `docs_audit_logs.html`
- `docs_multifloor.html`
- `docs_vda_traffic_control.html`
- `docs_traffic_control.html`
- `docs_external_status_update.html`

## FMS System Architecture

```mermaid
flowchart LR
  subgraph Robots["Mobile Robots / Devices"]
    AMR["AMR / AGV"]
    ROSRobot["ROS / ROS2 Robot"]
    VDARobot["VDA5050 Robot"]
    Device["IoT / OPC UA Device"]
    RTLS["RTLS / Non-automated Vehicle"]
  end

  subgraph Edge["Robot / Site Edge"]
    Agent["Meili Agent"]
    MQTT["MQTT Client"]
    WS["WebSocket Client"]
  end

  subgraph FMS["Meili FMS"]
    Core["Fleet Management Core"]
    Mission["Mission Manager"]
    Traffic["Traffic Control"]
    Map["Map / Zone Manager"]
    Audit["Audit Logs"]
    API["REST API / Webhooks"]
  end

  subgraph Runtime["Deployment Runtime"]
    Cloud["Cloud Deployment"]
    OnPrem["On-prem Deployment"]
    Docker["Docker Containers"]
    K8s["Kubernetes"]
  end

  subgraph Operator["Operator / Integrator Surfaces"]
    WebUI["Web UI"]
    CLI["Meili CLI"]
    SDK["Meili SDK"]
    External["External Systems"]
  end

  AMR --> Agent
  ROSRobot --> Agent
  VDARobot --> MQTT
  Device --> FMS
  RTLS --> FMS
  Agent --> Core
  MQTT --> Core
  WS --> Core
  Core --> Mission
  Core --> Traffic
  Core --> Map
  Core --> Audit
  Core --> API
  Cloud --> FMS
  OnPrem --> FMS
  Docker --> FMS
  K8s --> FMS
  WebUI --> FMS
  CLI --> API
  SDK --> API
  API --> External

  class AMR,ROSRobot,VDARobot,Device,RTLS robots
  class Agent,MQTT,WS edge
  class Core,Mission,Traffic,Map,Audit,API fms
  class Cloud,OnPrem,Docker,K8s runtime
  class WebUI,CLI,SDK,External operator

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
  Root(("Meili FMS Feature Structure")):::root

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

### 1. Product Scope, Supported Robot Types, And Vendor Coverage

#### 1.1 Product category

- **Single platform for mixed mobile robot fleets**: Meili positions itself as one platform for an entire fleet, including single-vendor and mixed-vendor fleets. **Evidence: Confirmed**.
- **Bridge between different robot types and brands**: Documentation states that Meili FMS collates fleets onto one platform and bridges communication between robot types/brands. **Evidence: Confirmed**.
- **Multiple kinds of mobile robots**: The deck describes Meili as capable of handling different kinds of mobile robots. **Evidence: Confirmed**.
- **Generic FMS, not tied to one robot OEM**: Materials position Meili as a universal FMS rather than a robot manufacturer's native fleet console. **Evidence: Confirmed**.

#### 1.2 Robot mobility / form-factor support

- **Wheeled AMR / AGV support**: The docs and vendor examples are primarily AMR/AGV-oriented, including MiR and VDA5050 vehicles. **Evidence: Confirmed**.
- **Mixed mobile robot support**: Marketing/deck language says different kinds of mobile robots can be handled, but the saved docs mostly show AMR/AGV use cases. **Evidence: Claimed**.
- **Non-autonomous vehicle/device visibility**: Deck states RTLS/connectivity can connect non-automated vehicles and devices. **Evidence: Confirmed**.

#### 1.3 Named vendor / robot integrations

- **MiR integration**: Docs navigation includes MiR vendor integration and an external MiR Go ecosystem page describes Meili FMS. **Evidence: Confirmed**.
- **FRED integration**: Docs navigation includes FRED. **Evidence: Confirmed**.
- **WEWO integration**: Docs navigation includes WEWO. **Evidence: Confirmed**.
- **Youibot integration**: Docs navigation includes Youibot. **Evidence: Confirmed**.
- **Generic ROS/ROS2 agent integration**: Docs include ROS/ROS2 agent setup, allowing robots with appropriate ROS integration to connect. **Evidence: Confirmed**.

### 2. Protocols, APIs, And Integration Standards

#### 2.1 Robot interoperability protocols

- **ROS1 support**: Deck states compatibility with ROS1. **Evidence: Confirmed**.
- **ROS2 support**: Deck states compatibility with ROS2, and docs include ROS2 agent setup navigation. **Evidence: Confirmed**.
- **VDA5050 support**: Deck and docs include VDA5050 setup, connection, messages, and VDA5050 traffic control. **Evidence: Confirmed**.
- **Vendor adapter examples**: Docs navigation includes AMR/AGV vendors such as MiR, FRED, WEWO, and Youibot. **Evidence: Confirmed**.

#### 2.2 Enterprise / application integration protocols

- **REST API**: Deck states REST API integration and saved `Meili FMS API.html` provides an API surface. **Evidence: Confirmed**.
- **WebSocket**: Deck states WebSocket integration and docs navigation includes WebSocket client. **Evidence: Confirmed**.
- **MQTT**: Deck states MQTT integration; VDA5050 setup uses MQTT-style connection concepts. **Evidence: Confirmed**.
- **OPC UA**: Deck states OPC UA integration and docs include OPC UA devices. **Evidence: Confirmed**.
- **Webhooks**: Docs navigation includes Webhooks under get-started features. **Evidence: Confirmed**.
- **External mission-status update**: Docs include a tutorial for updating mission status on an external system. **Evidence: Confirmed**.

#### 2.3 Non-robot device / external asset connectivity

- **RTLS and connectivity support**: Deck states RTLS/connectivity for connecting non-automated vehicles and devices. **Evidence: Confirmed**.
- **IoT device integration**: Deck states IoT integrations; action-zone docs explicitly mention IoT devices such as gates or doors. **Evidence: Confirmed**.
- **OPC UA devices**: Docs navigation includes OPC UA devices. **Evidence: Confirmed**.

#### 2.4 Developer tooling

- **Meili CLI**: Docs navigation includes Meili CLI. **Evidence: Confirmed**.
- **Meili SDK**: Docs navigation includes Meili SDK. **Evidence: Confirmed**.
- **Integration skeleton**: Docs navigation includes an integration skeleton. **Evidence: Confirmed**.
- **On-robot agent**: Missions docs require Meili Agent for mission dispatch; docs include on-robot agent sections. **Evidence: Confirmed**.

### 3. Deployment Architecture And Runtime Topology

#### 3.1 Deployment modes

- **Cloud deployment**: Deck states cloud-based deployment is possible. **Evidence: Confirmed**.
- **On-premise deployment**: Deck states on-premise deployment is possible. **Evidence: Confirmed**.
- **Kubernetes deployment/scaling**: Deck states deploy and scale with Kubernetes. **Evidence: Confirmed**.
- **Docker containers**: Deck states deployment with Docker containers. **Evidence: Confirmed**.
- **Partner/end-user deployment ownership**: Deck states partners can own the end-user deployment and support channel. **Evidence: Claimed**.

#### 3.2 Edge / robot-side components

- **On-robot Meili Agent**: Mission dispatch requires the Meili Agent to be installed and running. **Evidence: Confirmed**.
- **Agent-mediated map updates**: Map editor states vehicles need to be connected using Meili Agent to receive map updates automatically. **Evidence: Confirmed**.

#### 3.3 Laptop / workstation runtime

- **Browser-accessible web application**: Docs repeatedly refer to Meili FMS web application. **Evidence: Confirmed**.

#### 3.4 Network dependency assumptions

- **Network-connected robot fleet**: Agent, MQTT/WebSocket/API, live map, and map-update features imply networked deployment. **Evidence: Inferred**.
- **Offline robot operation mode**: Docs describe vehicle offline/reconnect behavior for tasks, but not a full offline FMS operation mode. **Evidence: Confirmed for reconnect behavior; standalone offline FMS is not evidenced in current sources**.


### 4. UI Surface, Visualization, And Operator Experience

#### 4.1 UI technology / access surface

- **Web UI**: Documentation refers to the Meili FMS web application and shows web dashboard screenshots. **Evidence: Confirmed**.
- **API documentation UI**: Saved API page is rendered through a ReDoc-style API documentation page. **Evidence: Confirmed**.

#### 4.2 Map visualization type

- **2D map display**: Screenshots show 2D occupancy-grid/SVG-style map and station/path editing. **Evidence: Confirmed**.
- **Live robot positions on map**: Missions docs state robots can be seen live on the map. **Evidence: Confirmed**.
- **Path/station graph visualization**: Path/station editor and VDA5050 node/edge docs show graph-like map representation. **Evidence: Confirmed**.
- **Heat-map visualization**: Docs and screenshots show heat-map generation and results. **Evidence: Confirmed**.

#### 4.3 UI screenshot evidence

Mission page / live map:

![Meili mission page](screenshots/mission_page.png)

Mission overview cards:

![Meili missions overview](screenshots/missions_overview.png)

Create mission form:

![Meili create new mission](screenshots/create_new_mission.png)

Mission schedules:

![Meili mission schedules](screenshots/mission_schedules.png)

Map upload:

![Meili map upload](screenshots/map_uploader.png)

Map editor / obstacles:

![Meili map editor obstacles](screenshots/map_editor_obstacles.png)

Map editor / zones:

![Meili map editor zones](screenshots/map_editor_zones.png)

Heat-map result:

![Meili heat map result](screenshots/heat_map_result.png)

Action-zone preset assignment:

![Meili action zone presets](screenshots/action_zone_presets.png)

VDA5050 nodes and edges:

![Meili VDA nodes and edges](screenshots/vda_nodes_edges.png)

#### 4.3.1 Additional architecture / feature related visuals

Only feature-relevant product/documentation visuals are shown here; unrelated marketing imagery was removed.

![Meili additional feature visual 1: 20260429 Meili Code License Deck](screenshots/pdf_images/pdf_image_04_20260429_Meili_Code_License_Deck_p2_1.png)

![Meili additional feature visual 2: docs action definitions](screenshots/ui_pages/ui_page_01_docs_action_definitions.png)

![Meili additional feature visual 3: docs action presets](screenshots/ui_pages/ui_page_02_docs_action_presets.png)

![Meili additional feature visual 4: docs action zones](screenshots/ui_pages/ui_page_03_docs_action_zones.png)

#### 4.3.2 Image-Derived Feature Observations

- **Action definition and action preset management**: Captured documentation pages show action-definition and action-preset tables/forms, adding more detail to the existing developer/action configuration feature set. **Evidence: Confirmed from captured documentation UI**.
- **Action-zone behavior configuration**: The additional action-zone visual shows entry/exit preset concepts and path/zone context, reinforcing that zones can trigger operational behavior rather than merely marking map regions. **Evidence: Confirmed from saved UI/docs images**.
- **Operator console density**: The mission/map screenshots show dense side navigation, live map content, cards, and forms; UI should be evaluated as operations-console style rather than lightweight dashboard style. **Evidence: Inferred from UI screenshots**.

#### 4.4 UI feature coverage

- **Mission page**: Dedicated mission page with live map, mission creation, mission overview, run mission, stop/delete mission, and status filtering. **Evidence: Confirmed**.
- **Mission schedule page**: Dedicated page for scheduled missions with execution time, actions, and details. **Evidence: Confirmed**.
- **Mission preset page**: Dedicated page for reusable mission presets. **Evidence: Confirmed**.
- **Action definition / preset pages**: Dedicated UI areas for action definitions and presets. **Evidence: Confirmed**.
- **Map upload UI**: UI supports image/YAML upload. **Evidence: Confirmed**.
- **Path and station editor**: UI supports map graph editing. **Evidence: Confirmed**.
- **Map obstacle editor**: UI supports adding, erasing, and clearing obstacles. **Evidence: Confirmed**.
- **Zone editor**: UI supports adding and editing action/capacity/speed/forbidden/charging/resting/transition zones. **Evidence: Confirmed**.
- **Heat-map UI**: UI supports generating and viewing heat maps. **Evidence: Confirmed**.
- **Audit-log UI**: Docs include audit logs page. **Evidence: Confirmed**.

#### 4.5 UI quality assessment

- **Information density**: Medium. The UI appears dashboard-like and operations-focused, with side navigation, map area, cards, and forms. **Evidence: Inferred from screenshots**.
- **Operator workflow clarity**: Strong for map-based mission dispatch, map editing, and zone configuration because docs show step-by-step UI flows. **Evidence: Inferred from screenshots/docs**.
- **Visual sophistication**: Functional rather than cinematic; no evidence of 3D/UE-style visualization. **Evidence: Inferred from screenshots**.
- **Configuration depth**: High. The UI exposes many configuration primitives: mission fields, schedules, zones, maps, traffic parameters, heat maps, and API-oriented integrations. **Evidence: Confirmed**.
- **Security command-center suitability**: Partial. UI has maps, missions, and alerts/timeouts, but no visible video wall, incident case panel, or guard command-center layout in current materials. **Evidence: Inferred; video wall and incident case panels are not evidenced in current sources**.

### 5. Fleet Overview And Monitoring

#### 5.1 Central dashboard

- **Centralized dashboard across deployments**: Deck states "centralized dashboard across deployments." **Evidence: Confirmed**.
- **Fleet overview / productivity view**: Deck lists "Overview" to get a bird's-eye view of fleet productivity. **Evidence: Confirmed**.
- **Live robots on map**: Missions docs state that once agent and maps are ready, robots can be seen live on the map on the Missions page. **Evidence: Confirmed**.

#### 5.2 Mission status overview

- **Mission status cards**: Missions page shows cards with short information about missions and status. **Evidence: Confirmed**.
- **Mission detail drilldown**: Missions docs say more details are available through an info button on each card. **Evidence: Confirmed**.
- **Mission filtering by status**: Missions docs state missions can be filtered by status. **Evidence: Confirmed**.

#### 5.3 Analytics and bottleneck visibility

- **Heat maps**: Docs show heat-map visualization and generation. **Evidence: Confirmed**.
- **Connection heat maps**: Docs describe heat maps for connection/disconnection events to identify unstable or weak network areas. **Evidence: Confirmed**.
- **Location heat maps**: Docs describe heat maps showing where vehicles spend time and which paths are most used. **Evidence: Confirmed**.
- **Bottleneck analysis**: Docs say location heat maps can visualize possible bottlenecks and support route improvements. **Evidence: Confirmed**.

### 6. Mission Management

#### 6.1 Basic mission dispatch

- **Move-to-point mission from map view**: User can click a station and select a robot to send it to that point. **Evidence: Confirmed**.
- **Run existing mission preset**: The Run Mission menu supports selecting a mission preset, target robot, and parameters. **Evidence: Confirmed**.
- **Create new mission from UI**: Docs show a New Mission flow. **Evidence: Confirmed**.

#### 6.2 Mission structure

- **Mission name**: New mission form includes mission name. **Evidence: Confirmed**.
- **Mission description**: New mission form includes description. **Evidence: Confirmed**.
- **Ordered action list**: Mission actions are selected from a dropdown and executed in order of addition. **Evidence: Confirmed**.
- **Target station and floor per action**: Mission action configuration requires target station and floor. **Evidence: Confirmed**.
- **Extra action parameters**: Additional parameters may be required depending on action type. **Evidence: Confirmed**.
- **Mission note**: New mission form includes mission note. **Evidence: Confirmed**.

#### 6.3 Robot assignment

- **Specific robot assignment**: New mission form allows selecting a robot. **Evidence: Confirmed**.
- **Vehicle category selection**: New mission form supports optional vehicle category selection. **Evidence: Confirmed**.
- **Target robot selection when running preset**: Run Mission flow includes selecting target robot. **Evidence: Confirmed**.

#### 6.4 Mission priority

- **Mission priority field**: New mission form includes priority. **Evidence: Confirmed**.
- **Preset priority**: Mission preset creation includes priority, where higher priority executes sooner. **Evidence: Confirmed**.

#### 6.5 Mission confirmation

- **Manual mission completion confirmation**: UI can require user confirmation after robot reaches destination. **Evidence: Confirmed**.
- **Auto-confirmation option**: Mission and preset forms include auto-confirmation, removing manual completion confirmation. **Evidence: Confirmed**.

#### 6.6 Looped missions

- **Looped mission option**: Mission form can re-execute a mission after completion. **Evidence: Confirmed**.
- **Looped preset option**: Mission presets can be configured to execute in a loop. **Evidence: Confirmed**.

#### 6.7 Mission scheduling

- **Schedule for later**: Mission creation supports scheduling for later execution. **Evidence: Confirmed**.
- **Run only once**: Scheduled mission can execute once at selected date and time. **Evidence: Confirmed**.
- **Run on several occasions**: Scheduled mission can execute multiple times. **Evidence: Confirmed**.
- **Weekday selection**: Recurring schedule supports selecting weekdays. **Evidence: Confirmed**.
- **Time selection**: Recurring schedule supports selecting times. **Evidence: Confirmed**.
- **Repetition interval**: Recurring schedule supports repetition interval selection. **Evidence: Confirmed**.
- **Scheduled missions overview**: Dedicated Mission Schedules page lists scheduled missions, execution time, actions, and details. **Evidence: Confirmed**.

#### 6.8 Mission presets

- **Create mission preset**: Presets page supports creating preconfigured action sets. **Evidence: Confirmed**.
- **Edit mission preset**: Docs show editing an existing mission preset. **Evidence: Confirmed**.
- **Delete mission preset**: Docs show deleting mission presets with confirmation. **Evidence: Confirmed**.
- **Save mission as preset**: New mission flow can save the mission as a new preset. **Evidence: Confirmed**.
- **Preset title**: Mission preset form includes title. **Evidence: Confirmed**.
- **Preset priority**: Mission preset form includes priority. **Evidence: Confirmed**.
- **Preset auto-confirmation**: Mission preset form includes auto-confirmation. **Evidence: Confirmed**.
- **Preset loop mode**: Mission preset form includes looped mission. **Evidence: Confirmed**.

#### 6.9 Mission action automation

- **Autogenerate movement actions**: Missions can autogenerate move-to-point actions when needed. **Evidence: Confirmed**.
- **Autogenerate everywhere**: System creates a move action whenever an action has a different station from the previous one. **Evidence: Confirmed**.
- **Autogenerate nowhere**: System leaves the mission as configured. **Evidence: Confirmed**.
- **Autogenerate for zone presets**: System generates movement actions when robot passes through zones requiring extra logic. **Evidence: Confirmed**.

#### 6.10 Mission timeout and task health

- **Alert timeout**: Notification is sent if a task does not change status within a specified time. **Evidence: Confirmed**.
- **Mission timeout**: After a configured period, action must be taken regarding the task. **Evidence: Confirmed**.
- **Timeout state prompt**: Task can move to `await_terminate` and prompt the user to decide what happens. **Evidence: Confirmed**.
- **Offline/reconnect behavior**: Docs describe offline task behavior and state that when a vehicle reconnects it resumes task execution. **Evidence: Confirmed**.

### 7. Action Management

#### 7.1 Action definitions

- **Configurable action definitions**: Docs include action definitions as a first-class tutorial section. **Evidence: Confirmed**.
- **Custom stations, paths, and actions**: Deck lists customization for stations, paths, and actions. **Evidence: Confirmed**.

#### 7.2 Action presets

- **Action presets**: Docs include action presets as a first-class section. **Evidence: Confirmed**.
- **Action presets used by zones**: Action zones can attach entry/exit mission presets, which may include custom actions. **Evidence: Confirmed**.

### 8. Map And Site Configuration

#### 8.1 Map upload

- **Map file upload**: Docs show uploading maps into Meili FMS. **Evidence: Confirmed**.
- **Occupancy-grid image formats**: Supported image formats include PNG, PGM, and JPEG. **Evidence: Confirmed**.
- **YAML map metadata**: Map upload requires YAML with occupancy-grid parameters. **Evidence: Confirmed**.
- **Redirect to path/station editor after upload**: After map upload, user is redirected to path and station editing. **Evidence: Confirmed**.

#### 8.2 Path and station editor

- **Path editing**: Docs include path and station editor. **Evidence: Confirmed**.
- **Station editing**: Docs include path and station editor. **Evidence: Confirmed**.
- **Custom paths and stations**: Deck lists custom stations and paths. **Evidence: Confirmed**.

#### 8.3 Map editor

- **Obstacle addition**: Map editor supports adding obstacles to the map. **Evidence: Confirmed**.
- **Obstacle erasing**: Map editor supports erasing obstacles. **Evidence: Confirmed**.
- **Clear/revert map edits**: Map editor supports clearing edits and restoring original map. **Evidence: Confirmed**.
- **Send map updates to robot**: Map editor supports sending map updates to connected robots through Meili Agent. **Evidence: Confirmed**.
- **Add zones on map**: Map editor supports adding zones on the SVG map. **Evidence: Confirmed**.

#### 8.4 Heat maps

- **Create custom heat map**: UI supports generating custom heat maps from form parameters. **Evidence: Confirmed**.
- **View previous heat maps**: Docs state previously generated heat maps can be viewed. **Evidence: Confirmed**.
- **Filter heat map by mission**: Heat-map generation can optionally specify a mission. **Evidence: Confirmed**.
- **Filter heat map by floor**: Heat maps are generated one floor at a time. **Evidence: Confirmed**.
- **Filter heat map by vehicle(s)**: Heat-map generation can specify one or more vehicles. **Evidence: Confirmed**.
- **Color scheme selection**: Heat-map generation includes color scheme selection. **Evidence: Confirmed**.
- **Heat-map footprint setting**: Heat-map generation includes footprint parameter. **Evidence: Confirmed**.

### 9. Zone Management

#### 9.1 Zone framework

- **Map zones as automation primitives**: Docs describe zoning as a way to streamline operations, customize behavior, and enable automation based on vehicle position. **Evidence: Confirmed**.
- **Zone position/dimension editing**: Zone position, rotation, and dimensions can be modified by the user. **Evidence: Confirmed**.
- **Tag zones**: Informational map labels that do not influence vehicle behavior. **Evidence: Confirmed**.

#### 9.2 Action zones

- **Location-triggered mission presets**: Action zones trigger mission presets based on vehicle location. **Evidence: Confirmed**.
- **Entry action preset**: Preset can run when robot enters the action zone. **Evidence: Confirmed**.
- **Exit action preset**: Preset can run when robot exits the action zone. **Evidence: Confirmed**.
- **Auto-created action stations**: When an action zone intersects a path, entry and exit action stations are created. **Evidence: Confirmed**.
- **IoT device use case**: Docs state action zones are useful with gates/doors, allowing FMS to open/close them as a vehicle approaches. **Evidence: Confirmed**.

#### 9.3 Capacity zones

- **Area capacity limit**: Capacity zones limit how many vehicles can operate in an area. **Evidence: Confirmed**.
- **Traffic-light behavior**: When the vehicle limit is reached, upcoming vehicles are stopped at entry stations. **Evidence: Confirmed**.
- **Auto-created entry/exit stations**: Capacity zone intersections create entry/exit stations for stopping robots when needed. **Evidence: Confirmed**.

#### 9.4 Speed-limit zones

- **Area speed limit**: Speed-limit zones restrict vehicle speed inside specified areas. **Evidence: Confirmed**.
- **Speed value in meters per second**: Speed-limit parameter is configured in m/s. **Evidence: Confirmed**.
- **Path-level application**: Paths inside the zone inherit the speed limit, and new paths inside the zone also receive it. **Evidence: Confirmed**.

#### 9.5 Forbidden zones

- **Access restriction**: Forbidden zones restrict vehicle access to specific map regions. **Evidence: Confirmed**.
- **Path/station deactivation**: Map editor notes that elements inside a forbidden zone become deactivated/grey. **Evidence: Confirmed**.

#### 9.6 Charging zones

- **Automated charging operations**: Zone overview lists charging zones to automate vehicle charging operations. **Evidence: Confirmed**.
- **Charging rules, locations, and battery thresholds**: Deck lists fleet charging configuration for rules, locations, and thresholds. **Evidence: Confirmed**.

#### 9.7 Resting zones

- **Idle-state area designation**: Zone overview lists resting zones for vehicle idle states. **Evidence: Confirmed**.

#### 9.8 Transition zones

- **Multi-floor transition support**: Transition zones enable robots to move between floors. **Evidence: Confirmed**.
- **Transition groups**: Transition-zone docs point to transition groups in multifloor documentation. **Evidence: Confirmed**.

### 10. Traffic Control And Path Planning

#### 10.1 Traffic-control algorithms

- **Multi-robot collision avoidance**: VDA5050 traffic-control docs state multiple robots from multiple vendors can perform missions on the same floor while avoiding collisions. **Evidence: Confirmed**.
- **Best-path selection**: VDA5050 traffic-control docs state the system takes the best path. **Evidence: Confirmed**.
- **Predicted-position compensation**: Traffic-control docs describe prediction algorithms to compensate for network delays. **Evidence: Confirmed**.
- **Safety box generation**: Traffic-control docs describe safety boxes based on vehicle dimensions plus safety margin. **Evidence: Confirmed**.
- **Intersection detection and management**: Traffic-control docs describe detecting/managing intersections using the safety box. **Evidence: Confirmed**.

#### 10.2 VDA5050 route model

- **Node and edge interpretation**: Docs explain VDA nodes as stations, waypoints, or traversal nodes, and edges as paths connecting them. **Evidence: Confirmed**.
- **Intermediate node traversal**: Docs explain that waypoints, traversal nodes, and other stations become intermediate nodes in route orders. **Evidence: Confirmed**.
- **Subtasks sent as separate order updates**: Docs state subtasks on different stations are sent with separate order update messages. **Evidence: Confirmed**.

#### 10.3 Traffic behavior configuration

- **Multiple robots allowed on same path**: VDA docs list this as a configurable option. **Evidence: Confirmed**.
- **One robot per path**: VDA docs list a mode to allow only one robot per path. **Evidence: Confirmed**.
- **Pause/resume instant messages**: In collision situations, FMS can send VDA5050 `startPause` and `stopPause` instant messages. **Evidence: Confirmed**.
- **Path cost multiplier**: Path cost multiplier can be used to avoid paths already used by other robots. **Evidence: Confirmed**.
- **Wait until path clears**: If one-path mode has only one available path, FMS waits until path clears before sending mission. **Evidence: Confirmed**.
- **Safety distance threshold / collision parameter settings**: Traffic-control docs mention changing safety-distance and collision-detection parameters in site settings. **Evidence: Confirmed**.

#### 10.4 Free roaming

- **Free roaming option**: If allowed by robot manufacturer, site settings can allow missions between not-connected stations. **Evidence: Confirmed**.
- **Robot autonomy delegation**: For free roaming, order contains final node only and navigation is left to robot autonomy. **Evidence: Confirmed**.

### 11. Multi-Floor Operations

#### 11.1 Multi-level facility support

- **Multiple map levels**: Docs contain dedicated multifloor and multiple map levels sections. **Evidence: Confirmed**.
- **Add new floor**: Docs navigation includes adding a new floor. **Evidence: Confirmed**.
- **Map IDs**: Docs navigation includes map IDs for multifloor operation. **Evidence: Confirmed**.

#### 11.2 Floor transitions

- **Transition zones**: Transition zones support moving between floors. **Evidence: Confirmed**.
- **Floor change process**: Docs navigation includes a floor-change process. **Evidence: Confirmed**.
- **Step-by-step scenario**: Docs navigation includes a sample scenario for multifloor use. **Evidence: Confirmed**.

### 12. Charging And Energy Management

#### 12.1 Charging setup

- **Fleet charging rules**: Deck lists charging rules. **Evidence: Confirmed**.
- **Charging locations**: Deck lists charging locations. **Evidence: Confirmed**.
- **Battery thresholds**: Deck lists battery thresholds. **Evidence: Confirmed**.

#### 12.2 Charging automation

- **Charging zones**: Zone docs list charging zones for automated vehicle charging operations. **Evidence: Confirmed**.

### 13. Audit, Safety, And Operations Governance

#### 13.1 Audit logs

- **Audit logs**: Deck lists audit logs and docs contain an audit logs page. **Evidence: Confirmed**.
- **Event log orientation**: Deck says users stay up to date with event logs. **Evidence: Confirmed**.

#### 13.2 Emergency and safety events

- **Emergency stops**: Deck lists emergency stops under audit logs and safety. **Evidence: Confirmed**.
- **Traffic-control safety parameters**: Safety distance and collision-detection parameters are configurable. **Evidence: Confirmed**.
- **Task timeout escalation**: Mission timeouts include alert timeout, mission timeout, and user action prompt. **Evidence: Confirmed**.

### 14. Customization And Commercialization

#### 14.1 Functional customization

- **Custom stations**: Deck lists custom stations. **Evidence: Confirmed**.
- **Custom paths**: Deck lists custom paths. **Evidence: Confirmed**.
- **Custom actions**: Deck lists custom actions. **Evidence: Confirmed**.
- **Custom heat maps**: Heat-map docs support custom heat map generation based on form details. **Evidence: Confirmed**.

#### 14.2 White labeling

- **White-label rebranding**: Deck lists white labeling and says Meili FMS can be rebranded. **Evidence: Confirmed**.

#### 14.3 Ownership / channel model

- **Partner-controlled end-user deployment**: Deck says the partner/customer has ownership of end-user deployment. **Evidence: Claimed**.
- **Partner support channel**: Deck says partners own the support channel to end users. **Evidence: Claimed**.
- **Latest deploy-ready FMS access**: Deck says access to latest deploy-ready Meili FMS and new features. **Evidence: Claimed**.
