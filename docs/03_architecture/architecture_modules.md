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
    Observability["observability<br/>logs + metrics + recording"]
  end

  subgraph R1["Business Layer"]
    direction LR
    BLO["Business Orchestrator<br/>mission logic + queues"]
    RobotAPI["Robot API<br/>external endpoints + robot state"]
  end

  subgraph R2["Robot Back-End Layer"]
    direction LR
    Ros2Orch["ROS2 Orchestrator<br/>actions + lifecycle"]
    SetupMGMT["Setup Management Module<br/>wifi selection, hotspot, robot snapshot retriever"]
    LocalMaps["Local Maps<br/>file storage"]
    LocalDB["Local DB<brObservability
loObservability
loObservability
lo/>navigation parameters, current settings"]
  end

  subgraph R3["ROS2 Stack"]
    direction LR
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
RobotScreen -->|"REST"| RobotAPI
RobotScreen <-->|"WS"| RobotAPI
ExternalUI -->|"REST"| SDServer

%% Hotspot or local mode
ExternalUI -->|"local WS when near robot"| RobotAPI

%% =========================
%% CLOUD FLOWS
%% =========================
SDServer -->|"persist status + outbox"| CloudDB
SDServer -->|"push updates WS or SSE"| ExternalUI

%% Map backup flow
SDServer -->|"index map metadata"| CloudDB

%% =========================
%% SUPERVISION
%% =========================
Systemd -->|"supervise"| RobotAPI
Systemd -->|"supervise"| SetupMGMT
Systemd -->|"supervise"| Observability
Systemd -->|"supervise"| Ros2Orch
Systemd -->|"supervise"| Nav2
Systemd -->|"supervise"| Localization
Systemd -->|"supervise"| SdComm
Systemd -->|"supervise"| Sllidar

RobotAPI <-->|"RPC"| Business
RobotAPI <-->|"RPC"| Ros2Orch
RobotAPI <-->|"RPC"| SetupMGMT
RobotAPI <-->|"SQL"| LocalMaps
RobotAPI <-->|"SQL"| LocalDB

Business <-->|"SQL"| LocalDB
SetupMGMT <-->|"SQL"| LocalDB

Ros2Orch <-->|"ROS2"| MapServer
Ros2Orch <-->|"ROS2"| Nav2
Ros2Orch <-->|"ROS2"| Localization

Nav2 <-->|"ROS2"| Sllidar
Nav2 <-->|"ROS2"| SdComm

%% =========================
%% HARDWARE LINKS
%% =========================
Sllidar -->|"laser scan"| Localization
Firmware <--> SdComm
Firmware <--> HW
Sllidar <--> HW
```
