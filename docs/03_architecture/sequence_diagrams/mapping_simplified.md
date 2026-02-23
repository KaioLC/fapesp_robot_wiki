```mermaid
sequenceDiagram
    autonumber

    participant external_ui as external_ui (admin)
    participant sd_server as sd_server
    participant cloud_db as cloud_db
    participant ext_access_agent as ext_access_agent (Robot Control Gateway)
    participant robot_api as robot_api
    participant gen_sm as gen_sm (async condition registry)
    participant comp_mgmt as comp_mgmt
    participant local_db as local_db
    participant bl_orch as bl_orch
    participant ros2_orch as ros2_orch
    participant localization as localization
    participant nav2 as nav2
    participant map_server as map_server
    participant local_maps as local_maps
    participant cloud_maps as cloud_maps
    Note over robot_api,gen_sm: Async model: modules publish/query condition flags via protobuf (no single global state transition)

    Note over external_ui,cloud_db: Prepare first mapping
    external_ui->>sd_server: Request "Start first mapping"
    sd_server->>cloud_db: Validate admin access
    cloud_db-->>sd_server: Access granted
    sd_server->>ext_access_agent: Request mapping preparation
    ext_access_agent->>robot_api: Check mapping readiness
    robot_api->>gen_sm: Query conditions(wifi_done, first_map_done, low_battery, hardware_fault)
    gen_sm-->>robot_api: Condition snapshot
    robot_api->>local_db: Read setup gates + mapping defaults
    robot_api->>bl_orch: Run prechecks
    bl_orch->>ros2_orch: Check stack readiness
    ros2_orch->>localization: Check localization
    ros2_orch->>nav2: Check navigation
    ros2_orch->>map_server: Check map capture
    robot_api->>comp_mgmt: Switch to AP mode
    comp_mgmt->>gen_sm: Publish condition(network_ap_mode=true)
    robot_api->>gen_sm: Publish condition(first_mapping_ap_ready=true)
    sd_server-->>external_ui: Show "Connect to robot hotspot"

    Note over external_ui,map_server: Execute local mapping
    external_ui->>ext_access_agent: Start mapping session
    ext_access_agent->>robot_api: Start mapping
    robot_api->>gen_sm: Publish conditions(first_mapping_preparing=true, first_mapping_in_progress=false)
    robot_api->>bl_orch: Enter mapping mode
    bl_orch->>ros2_orch: Configure runtime
    ros2_orch->>map_server: Start capture
    robot_api->>gen_sm: Publish conditions(first_mapping_preparing=false, first_mapping_in_progress=true)
    loop Until operator finishes
        external_ui->>ext_access_agent: Send mapping command
        ext_access_agent->>robot_api: Forward command
        robot_api->>bl_orch: Validate command
        bl_orch->>ros2_orch: Execute command
        ros2_orch->>gen_sm: Query conditions(low_battery, hardware_fault, emergency_stop)
        gen_sm-->>ros2_orch: Condition snapshot
        alt blocking condition active
            ros2_orch-->>bl_orch: Reject/defer command + safety reason
        else safe to proceed
            ros2_orch->>nav2: Apply movement command
            ros2_orch->>map_server: Update coverage
            map_server-->>ros2_orch: Progress
            ros2_orch-->>bl_orch: Status
        end
        bl_orch-->>robot_api: Session update
        robot_api-->>ext_access_agent: Live mapping status
        ext_access_agent-->>external_ui: Render progress
    end

    Note over external_ui,cloud_maps: Finalize and sync
    external_ui->>ext_access_agent: Finish mapping
    ext_access_agent->>robot_api: Finalize mapping
    robot_api->>bl_orch: Stop mapping workflow
    bl_orch->>ros2_orch: Export map package
    ros2_orch->>map_server: Build map artifacts
    map_server->>local_maps: Save local map
    robot_api->>local_db: Mark first_map_done=true
    robot_api->>gen_sm: Publish conditions(first_mapping_in_progress=false, first_map_done=true)
    robot_api->>comp_mgmt: Switch back to infra Wi-Fi
    comp_mgmt->>gen_sm: Publish condition(network_ap_mode=false)
    ext_access_agent->>sd_server: Sync map
    sd_server->>cloud_maps: Store cloud backup
    sd_server-->>external_ui: Mapping complete
```
