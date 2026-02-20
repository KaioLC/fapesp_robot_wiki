```mermaid
flowchart TB

%% =========================
%% LAYER 1 — PRESENTATION
%% =========================
subgraph L1["Presentation Layer"]
  direction LR
  RobotScreen["Robot Screen Module<br/>multi-device UI"]
  ExternalUI["External Access Interface<br/>dashboard web / mobile"]
end

%% =========================
%% LAYER 2 — CLOUD
%% =========================
subgraph L2["Cloud Layer"]
  direction LR
  SDServer["SocialDroids Server<br/>auth, routing, audit"]
  CloudDB["Cloud Database<br/>robot status + outbox queue"]
  CloudMaps["Cloud Maps Backup<br/>object storage"]
end

SDServer --- CloudDB
SDServer --- CloudMaps

%% =========================
%% LAYER 3 — ROBOT COMPUTER
%% =========================
subgraph L3["Single Robot Computer"]
  direction TB

  subgraph R0["Supervisor"]
    direction LR
    Systemd["systemd<br/>start + monitor + restart"]
  end

  subgraph R1["Robot Services"]
    direction LR
    ExtAgent["External Access Agent<br/>secure tunnel + local hotspot access"]
    RobotAPI["Robot API<br/>external endpoints + robot state"]
    CompMgmt["Computer Management<br/>wifi + hotspot"]
    Obs["Observability<br/>logs + metrics + recordings"]
  end

  subgraph R2["Business Layer"]
    direction LR
    BLO["Business Orchestrator<br/>mission logic + queues"]
    BizSM["Business State Machine<br/>domain states"]
  end

  subgraph R3["Platform State"]
    direction LR
    GenSM["General State Machine<br/>platform states + priority"]
    StateBus["State Bus<br/>pubsub state updates"]
  end

  subgraph R4["Internal Communication"]
    direction LR
    InternalRPC["Internal RPC<br/>gRPC + protobuf"]
    InternalQueue["Internal Queue<br/>durable commands + events"]
  end

  subgraph R5["Local Data"]
    direction LR
    LocalDB["Local Database<br/>settings + mission + history"]
    LocalMaps["Local Maps Store<br/>maps + masks + assets"]
  end

  subgraph R6["ROS2 Runtime"]
    direction LR
    Ros2Guard["ROS2 State Guard<br/>enforce safety priority"]
    Ros2Orch["ROS2 Orchestrator<br/>actions + lifecycle"]
    MapServer["Map Server"]
    Nav2["Nav2 Stack"]
    Localization["Localization<br/>AMCL / SLAM"]
  end

  subgraph R7["Bridge and Hardware"]
    direction LR
    SdComm["sd robot comm serial<br/>ECU signals"]
    Sllidar["sllidar driver"]
    Firmware["Firmware"]
    HW["Robot Hardware"]
  end
end

%% =========================
%% EXTERNAL ACCESS PATHS
%% =========================
RobotScreen -->|"local HTTP"| RobotAPI
ExternalUI -->|"HTTPS"| SDServer

%% Hotspot or local mode
ExternalUI -->|"local WS when near robot"| ExtAgent
ExtAgent -->|"local proxy"| RobotAPI

%% Cloud remote mode
ExtAgent <-->|"secure tunnel WS"| SDServer

%% =========================
%% CLOUD FLOWS
%% =========================
SDServer -->|"persist status + outbox"| CloudDB
SDServer -->|"push updates WS or SSE"| ExternalUI

%% Map backup flow
ExtAgent -->|"upload maps"| CloudMaps
SDServer -->|"index map metadata"| CloudDB

%% =========================
%% SUPERVISION
%% =========================
Systemd -->|"supervise"| ExtAgent
Systemd -->|"supervise"| RobotAPI
Systemd -->|"supervise"| CompMgmt
Systemd -->|"supervise"| Obs
Systemd -->|"supervise"| Ros2Orch
Systemd -->|"supervise"| Nav2
Systemd -->|"supervise"| Localization
Systemd -->|"supervise"| SdComm
Systemd -->|"supervise"| Sllidar

%% =========================
%% INTERNAL COMMUNICATION RULES
%% =========================
%% Sync calls
RobotAPI -->|"RPC"| InternalRPC
BLO -->|"RPC"| InternalRPC
CompMgmt -->|"RPC"| InternalRPC
Ros2Orch -->|"RPC"| InternalRPC

%% Durable commands/events
BLO -->|"enqueue commands"| InternalQueue
RobotAPI -->|"status events"| InternalQueue

%% =========================
%% STATE MODEL
%% =========================
%% State transitions are requests, not forced by systemd
CompMgmt -->|"request transition"| InternalRPC
InternalRPC --> GenSM

BLO -->|"request transition"| InternalRPC
InternalRPC --> BizSM

%% Critical state source
SdComm -->|"battery + faults"| Ros2Orch
Ros2Orch -->|"request LOW BATTERY"| InternalRPC
InternalRPC --> GenSM

%% State publication
GenSM -->|"publish"| StateBus
BizSM -->|"publish"| StateBus

StateBus -->|"subscribe"| RobotAPI
StateBus -->|"subscribe"| BLO
StateBus -->|"subscribe"| ExtAgent
StateBus -->|"subscribe"| Ros2Guard

%% =========================
%% COMMAND PATH TO ROS2 WITH PRIORITY
%% =========================
InternalQueue -->|"deliver commands"| Ros2Guard
Ros2Guard -->|"normal states forward"| Ros2Orch
Ros2Guard -->|"critical states override"| Ros2Orch
Ros2Guard -->|"block unsafe commands"| BLO

Ros2Orch -->|"actions and services"| Nav2
Ros2Orch -->|"load switch map"| MapServer
Ros2Orch -->|"reset pose"| Localization

LocalMaps -->|"provide map files"| MapServer
RobotAPI <-->|"read write"| LocalDB
RobotAPI <-->|"read write"| LocalMaps
BLO <-->|"persist queue and progress"| LocalDB

%% =========================
%% TELEMETRY
%% =========================
RobotAPI -->|"robot state stream"| ExtAgent
ExtAgent -->|"uplink events"| SDServer

Obs -->|"write logs"| LocalDB
Obs -->|"write artifacts"| LocalMaps

%% =========================
%% HARDWARE LINKS
%% =========================
Sllidar -->|"laser scan"| Localization
Firmware <--> SdComm
Firmware <--> HW
Sllidar <--> HW
```