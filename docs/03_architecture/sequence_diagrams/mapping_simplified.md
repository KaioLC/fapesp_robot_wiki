```mermaid
sequenceDiagram
    autonumber

    participant external_ui as external_ui (admin)
    participant sd_server as sd_server
    participant cloud_db as cloud_db
    participant ext_access_agent as ext_access_agent (Robot Control Gateway)
    participant robot_api as robot_api
    participant gen_sm as gen_sm (general state machine)
    participant comp_mgmt as comp_mgmt
    participant local_db as local_db
    participant bl_orch as bl_orch
    participant ros2_orch as ros2_orch
    participant localization as localization
    participant nav2 as nav2
    participant map_server as map_server
    participant local_maps as local_maps
    participant cloud_maps as cloud_maps

    Note over external_ui,cloud_db: Admin starts first mapping from cloud
    external_ui->>sd_server: Request "Start first mapping"
    sd_server->>cloud_db: Validate admin access
    cloud_db-->>sd_server: Access granted
    sd_server->>ext_access_agent: Ask robot to prepare mapping
    ext_access_agent->>robot_api: Request mapping readiness
    robot_api->>local_db: Check setup gates
    local_db-->>robot_api: wifi_done=true, first_map_done=false
    robot_api->>gen_sm: Confirm setup state
    robot_api->>bl_orch: Run mapping prechecks
    bl_orch->>ros2_orch: Check ROS2 mapping stack
    ros2_orch->>localization: Verify localization readiness
    ros2_orch->>nav2: Verify navigation readiness
    ros2_orch->>map_server: Verify map capture readiness
    robot_api->>comp_mgmt: Switch to AP mode
    comp_mgmt-->>robot_api: Hotspot active
    robot_api->>gen_sm: Move to mapping-ready state
    robot_api-->>ext_access_agent: AP mapping endpoint ready
    ext_access_agent-->>sd_server: Return AP instructions
    sd_server-->>external_ui: Show "Connect to robot hotspot"

    Note over external_ui,map_server: Local mapping execution
    external_ui->>ext_access_agent: Start mapping session
    ext_access_agent->>robot_api: Start first mapping
    robot_api->>bl_orch: Enter mapping mode
    bl_orch->>ros2_orch: Configure mapping runtime
    ros2_orch->>map_server: Start map capture
    robot_api->>gen_sm: Move to mapping-in-progress
    loop Until operator finishes
        external_ui->>ext_access_agent: Send mapping commands
        ext_access_agent->>robot_api: Forward command
        robot_api->>bl_orch: Validate and execute
        bl_orch->>ros2_orch: Apply command
        ros2_orch->>nav2: Execute movement
        ros2_orch->>map_server: Update coverage
        map_server-->>ros2_orch: Coverage/progress
        ros2_orch-->>bl_orch: Progress summary
        bl_orch-->>robot_api: Status update
        robot_api-->>ext_access_agent: Live mapping status
        ext_access_agent-->>external_ui: Live mapping status
    end

    Note over external_ui,cloud_maps: Finalize map and sync
    external_ui->>ext_access_agent: Finish mapping
    ext_access_agent->>robot_api: Finalize mapping
    robot_api->>bl_orch: Stop mapping workflow
    bl_orch->>ros2_orch: Export final map package
    ros2_orch->>map_server: Build map artifacts
    map_server->>local_maps: Save map locally
    local_maps-->>robot_api: map_id + metadata
    robot_api->>local_db: Mark first_map_done=true
    robot_api->>gen_sm: Move to mapping-done setup state
    robot_api->>comp_mgmt: Switch back to infra Wi-Fi
    comp_mgmt-->>robot_api: Wi-Fi restored
    robot_api-->>ext_access_agent: Mapping complete
    ext_access_agent->>sd_server: Sync map to cloud
    sd_server->>cloud_maps: Store map backup
    cloud_maps-->>sd_server: Backup complete
    sd_server-->>external_ui: Mapping complete
```
