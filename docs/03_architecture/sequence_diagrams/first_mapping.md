```mermaid
sequenceDiagram
    autonumber
    actor adm as Admin
    participant app as Robot App
    participant robot_api as Robot Control API
    participant stp_mdl as Setup Module
    participant local_db as Local Database
    participant stp_mdl_cl as Setup Module (SMACC Client)
    participant ros2_orch as Ros2 Orchestration Module
    participant ros2_orch_cl as Ros2 Orchestration Module<br>(SMACC Client)
    participant ros2_stack as Ros2 Stack

    stp_mdl->>local_db:query initial setup status (maps)
    local_db-->>stp_mdl:maps=0
    stp_mdl->>stp_mdl_cl:RobotInitialSetup
    stp_mdl_cl->>stp_mdl_cl:EvtRobotInitialSetup
    stp_mdl_cl->>stp_mdl:turn on hotspot/AP
    adm->>app:connect device to robot Wi-Fi
    app->>app:identify network SSID
    app->>robot_api:retrieve robot status
    robot_api->>stp_mdl:get network status
    stp_mdl-->>robot_api:AP for mapping
    robot_api-->>app:waiting for mapping start
    app-->>adm:robot waiting for first mapping
    adm->>app:start mapping
    app->>robot_api:start mapping
    robot_api->>ros2_orch:start mapping
    ros2_orch->>ros2_orch_cl: start mapping
    ros2_orch_cl->>ros2_orch_cl:EvtMappingStart
    ros2_orch_cl->>ros2_orch:Raise mapping stack (SLAM, cartographer, etc.)
    ros2_orch->>ros2_stack:Raise mapping stack (SLAM, cartographer, etc.)

    loop Control Robot
    adm->>app:send teleop command
    app->>robot_api:send teleop command
    robot_api->>ros2_orch:send teleop command
    ros2_orch->>ros2_stack:send teleop command
    end

    adm->>app:finish mapping
    app->>robot_api:finish mapping
    robot_api->>ros2_orch:finish mapping
    ros2_orch->>ros2_orch_cl: finish mapping
    ros2_orch_cl->>ros2_orch_cl:EvtFinishMapping
    ros2_orch_cl->>ros2_orch:Save Map
    ros2_orch_cl->>ros2_orch:Load Map
    stp_mdl->>stp_mdl:disable hotspot
    stp_mdl->>stp_mdl:reconnect to wifi profile (if exists)
    
```