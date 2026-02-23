```mermaid
sequenceDiagram
    autonumber

    participant external_ui as external_ui (onboarding device)
    participant sd_server as sd_server
    participant cloud_db as cloud_db
    participant ext_access_agent as ext_access_agent (Robot Control Gateway)
    participant robot_api as robot_api
    participant gen_sm as gen_sm (general state machine)
    participant comp_mgmt as comp_mgmt
    participant local_db as local_db

    Note over robot_api,local_db: Robot starts first-time setup
    robot_api->>local_db: Read setup progress
    local_db-->>robot_api: wifi_done=false, first_map_done=false
    robot_api->>gen_sm: Confirm first-turn-on state
    robot_api->>comp_mgmt: Enable hotspot mode
    comp_mgmt-->>ext_access_agent: AP endpoint available

    Note over external_ui,robot_api: Local onboarding via robot hotspot
    external_ui->>ext_access_agent: Open local onboarding
    ext_access_agent->>robot_api: Request onboarding status
    robot_api-->>ext_access_agent: Waiting for Wi-Fi credentials
    external_ui->>ext_access_agent: Submit Wi-Fi credentials
    ext_access_agent->>robot_api: Forward Wi-Fi data
    robot_api->>comp_mgmt: Connect to configured Wi-Fi
    comp_mgmt-->>robot_api: Network connected
    robot_api->>local_db: Mark wifi_done=true
    robot_api->>gen_sm: Move to Wi-Fi-complete setup state
    robot_api-->>ext_access_agent: Onboarding complete

    Note over external_ui,cloud_db: Admin resumes setup from cloud
    ext_access_agent->>sd_server: Open cloud tunnel
    external_ui->>sd_server: Login and open robot setup
    sd_server->>cloud_db: Validate admin access
    cloud_db-->>sd_server: Access granted
    sd_server->>ext_access_agent: Request robot setup status
    ext_access_agent->>robot_api: Read current progress
    robot_api->>local_db: Load setup checklist
    local_db-->>robot_api: wifi_done=true, first_map_done=false
    robot_api-->>ext_access_agent: Return setup checklist
    ext_access_agent-->>sd_server: Return setup checklist
    sd_server-->>external_ui: Show next step (first mapping)
```
