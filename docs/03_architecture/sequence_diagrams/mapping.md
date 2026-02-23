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

    rect transparent
        Note over external_ui,cloud_db: Preconditions: Robot already onboarded, cloud admin session available
        external_ui->>sd_server: Open onboarding and request "Start first mapping"
        sd_server->>cloud_db: Validate session + admin role + robot access
        cloud_db-->>sd_server: Access granted

        sd_server->>ext_access_agent: Request AP mapping preparation (reverse tunnel)
        ext_access_agent->>robot_api: Request first-mapping readiness
        robot_api->>gen_sm: Query conditions(wifi_done, first_map_done, low_battery, hardware_fault)
        gen_sm-->>robot_api: Condition snapshot
        robot_api->>local_db: Read setup_progress for initial setup gates
        local_db-->>robot_api: wifi_done=true, first_map_done=false
        robot_api->>local_db: Read mapping defaults + setup constraints
        local_db-->>robot_api: map_profile, safety_limits, naming_rules
        robot_api->>bl_orch: Run mapping prechecks (no teleop)
        bl_orch->>ros2_orch: Query ROS2 stack readiness
        ros2_orch->>localization: Check localization pipeline status
        localization-->>ros2_orch: Ready
        ros2_orch->>nav2: Check navigation stack status
        nav2-->>ros2_orch: Ready
        ros2_orch->>map_server: Check map capture capability
        map_server-->>ros2_orch: Ready
        ros2_orch-->>bl_orch: Readiness summary(OK)
        bl_orch-->>robot_api: Prechecks passed
        robot_api->>gen_sm: Publish condition update(mapping=true)
        comp_mgmt->>gen_sm: Query conditions(mapping, network_ap_mode, hardware_fault)
        gen_sm-->>comp_mgmt: Condition snapshot
        comp_mgmt->>comp_mgmt: Detect mapping=true and switch INFRA_TO_AP
        comp_mgmt->>gen_sm: Publish condition update(network_ap_mode=true, wifi_disconnected=true)
        comp_mgmt-->>robot_api: AP active(ssid, passphrase, local_ip)
        robot_api->>gen_sm: Publish condition update(first_mapping_ap_ready=true)
        robot_api-->>ext_access_agent: AP mode prepared + local endpoint
        ext_access_agent-->>sd_server: AP mode prepared + connection instructions
        sd_server-->>external_ui: Show "Connect to robot hotspot" instructions
    end

    rect transparent
        Note over external_ui,ext_access_agent: App connection manager switches Cloud to Local (AP)
        external_ui->>external_ui: Detect cloud unreachability or AP SSID
        external_ui->>ext_access_agent: Probe local health endpoint (http://192.168.4.1/health)
        ext_access_agent-->>external_ui: Local gateway healthy
        external_ui->>ext_access_agent: Bind session to local control channel
    end

    rect transparent
        Note over external_ui,map_server: Start first mapping session over local AP route
        external_ui->>ext_access_agent: Confirm start mapping(map_name, resolution, notes)
        ext_access_agent->>robot_api: Start first mapping
        robot_api->>gen_sm: Publish condition update(first_mapping_preparing=true, first_mapping_in_progress=false)
        robot_api->>local_db: Create mapping session(status=preparing)
        robot_api->>bl_orch: Enter mapping mode
        bl_orch->>ros2_orch: Configure ROS2 for first mapping
        ros2_orch->>localization: Set mapping localization mode
        localization-->>ros2_orch: Mode active
        ros2_orch->>nav2: Enable mapping-safe navigation profile
        nav2-->>ros2_orch: Profile active
        ros2_orch->>map_server: Start occupancy grid capture
        map_server-->>ros2_orch: Capture started
        ros2_orch-->>bl_orch: Mapping mode active
        bl_orch-->>robot_api: Mapping mode active
        robot_api->>gen_sm: Publish condition update(first_mapping_preparing=false, first_mapping_in_progress=true)
        robot_api-->>ext_access_agent: Mapping session started
        ext_access_agent-->>external_ui: Mapping controls enabled
    end

    rect transparent
        Note over external_ui,nav2: Mapping execution loop (teleop never crosses cloud server)
        loop until operator finishes mapping
            external_ui->>ext_access_agent: Send mapping command(goal/teleop)
            ext_access_agent->>robot_api: Forward mapping command
            robot_api->>bl_orch: Validate command against mapping policy
            bl_orch->>ros2_orch: Execute command in mapping mode
            ros2_orch->>gen_sm: Query conditions(low_battery, hardware_fault, emergency_stop)
            gen_sm-->>ros2_orch: Condition snapshot
            alt blocking condition active
                ros2_orch-->>bl_orch: Reject/defer command + safety reason
                bl_orch-->>robot_api: Safety status update
            else no blocking condition
                ros2_orch->>nav2: Apply navigation/teleop command
                nav2-->>ros2_orch: Command result + progress
                ros2_orch->>map_server: Query map coverage snapshot
                map_server-->>ros2_orch: coverage_pct + map_health
                ros2_orch-->>bl_orch: Progress update
            end
            bl_orch-->>robot_api: Session progress update
            robot_api-->>ext_access_agent: Live mapping status
            ext_access_agent-->>external_ui: Render live progress
        end
    end

    rect transparent
        Note over external_ui,cloud_maps: Finish mapping locally, then sync when infra returns
        external_ui->>ext_access_agent: Finish mapping and save final map
        ext_access_agent->>robot_api: Finalize first mapping session
        robot_api->>bl_orch: Stop mapping workflow
        bl_orch->>ros2_orch: Stop capture and export artifacts
        ros2_orch->>map_server: Generate map package(yaml + image + metadata)
        map_server-->>ros2_orch: Map package generated
        ros2_orch->>local_maps: Persist map package as first-map baseline
        local_maps-->>ros2_orch: map_id + local_path + checksum
        ros2_orch-->>bl_orch: Mapping finalized
        bl_orch-->>robot_api: Final map result(map_id, coverage, quality)
        robot_api->>local_db: Store map metadata + session summary
        robot_api->>local_db: Update setup_progress(wifi_done=true, first_map_done=true)
        robot_api->>gen_sm: Publish condition update(mapping=false, first_mapping_in_progress=false, first_map_done=true)
        robot_api->>comp_mgmt: Switch network mode AP_TO_INFRA
        comp_mgmt->>comp_mgmt: Disable hotspot and reconnect configured Wi-Fi
        comp_mgmt-->>robot_api: Infra restored (or pending retry)

        alt infrastructure restored
            comp_mgmt->>gen_sm: Publish condition update(network_ap_mode=false, wifi_disconnected=false, internet_reachable=true)
            robot_api-->>ext_access_agent: Mapping completed + sync allowed
            ext_access_agent->>sd_server: Push map metadata and sync request (reverse tunnel)
            sd_server->>cloud_maps: Backup map package
            cloud_maps-->>sd_server: Backup completed
            sd_server-->>external_ui: Mapping completed and synced, initial setup still in progress
        else infrastructure not restored yet
            comp_mgmt->>gen_sm: Publish condition update(network_ap_mode=false, wifi_disconnected=true, internet_reachable=false)
            robot_api-->>ext_access_agent: Mapping completed + sync deferred
            ext_access_agent-->>external_ui: Mapping completed locally, cloud sync pending, initial setup still in progress
        end
    end
```
