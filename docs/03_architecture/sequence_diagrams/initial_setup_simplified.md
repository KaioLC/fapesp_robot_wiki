```mermaid
sequenceDiagram
    autonumber

    participant external_ui as external_ui (onboarding device)
    participant sd_server as sd_server
    participant cloud_db as cloud_db
    participant ext_access_agent as ext_access_agent (Robot Control Gateway)
    participant robot_api as robot_api
    participant gen_sm as gen_sm (async condition registry)
    participant comp_mgmt as comp_mgmt
    participant local_db as local_db
    Note over robot_api,gen_sm: Async model: modules publish/query condition flags via protobuf (no single global state transition)

    Note over robot_api,local_db: First-time setup starts
    gen_sm->>gen_sm: Initialize default conditions(wifi_done=false, first_map_done=false, wifi_disconnected=true)
    comp_mgmt->>gen_sm: Query conditions(wifi_done, first_map_done, network_ap_mode)
    gen_sm-->>comp_mgmt: Condition snapshot
    comp_mgmt->>comp_mgmt: Detect setup pending and enable hotspot
    comp_mgmt->>local_db: Read provisioning profile
    comp_mgmt->>gen_sm: Publish condition(network_ap_mode=true, onboarding_required=true)
    comp_mgmt-->>ext_access_agent: Local onboarding endpoint ready
    robot_api->>gen_sm: Query conditions(wifi_done, first_map_done, network_ap_mode)
    gen_sm-->>robot_api: Condition snapshot
    robot_api-->>ext_access_agent: Report setup_required=true

    Note over external_ui,robot_api: Onboarding over hotspot
    external_ui->>ext_access_agent: Open local onboarding
    ext_access_agent->>robot_api: Request onboarding payload
    robot_api->>gen_sm: Query conditions(network_ap_mode, onboarding_required, hardware_fault)
    gen_sm-->>robot_api: Condition snapshot
    robot_api-->>ext_access_agent: Return onboarding payload + active conditions
    external_ui->>ext_access_agent: Submit Wi-Fi credentials
    ext_access_agent->>robot_api: Forward credentials
    robot_api->>comp_mgmt: Forward Wi-Fi credentials
    comp_mgmt->>local_db: Persist Wi-Fi profile
    comp_mgmt->>local_db: Update setup_progress(wifi_done=true, first_map_done=false)
    comp_mgmt->>gen_sm: Publish conditions(network_ap_mode=false, wifi_disconnected=false, wifi_done=true, internet_reachable=true, onboarding_required=false)
    robot_api-->>ext_access_agent: Onboarding complete

    Note over external_ui,cloud_db: Admin continues setup from cloud
    ext_access_agent->>sd_server: Open cloud tunnel
    external_ui->>sd_server: Login and open robot setup
    sd_server->>cloud_db: Validate admin access
    cloud_db-->>sd_server: Access granted
    sd_server->>ext_access_agent: Request robot setup status
    ext_access_agent->>robot_api: Read setup status
    robot_api->>gen_sm: Query conditions(wifi_done, first_map_done, low_battery, hardware_fault)
    gen_sm-->>robot_api: Condition snapshot
    robot_api->>local_db: Load pending setup tasks
    local_db-->>robot_api: pending_tasks=[first_mapping, admin_config]
    robot_api-->>ext_access_agent: Return conditions + pending tasks
    ext_access_agent-->>sd_server: Return setup status
    sd_server-->>external_ui: Show next step (first mapping)
```
