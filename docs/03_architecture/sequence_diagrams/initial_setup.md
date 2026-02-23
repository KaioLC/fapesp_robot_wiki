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

    rect transparent
        Note over robot_api,local_db: Initial setup entry (services already up)
        gen_sm->>gen_sm: Initialize default conditions(wifi_done=false, first_map_done=false, wifi_disconnected=true)
        comp_mgmt->>local_db: Read provisioning + network profile
        local_db-->>comp_mgmt: setup_progress={wifi_done:false, first_map_done:false}
        comp_mgmt->>gen_sm: Query conditions(wifi_done, first_map_done, network_ap_mode, hardware_fault)
        gen_sm-->>comp_mgmt: Condition snapshot
        comp_mgmt->>comp_mgmt: Detect setup pending and enable robot hotspot
        comp_mgmt->>local_db: Store AP runtime metadata(SSID, passphrase, local_ip)
        comp_mgmt->>gen_sm: Publish condition update(network_ap_mode=true, onboarding_required=true, onboarding_local_route=true)
        comp_mgmt->>ext_access_agent: Report network_mode=AP + reachable_endpoint
        ext_access_agent->>ext_access_agent: Expose local onboarding API and realtime channel
        robot_api->>gen_sm: Query conditions(wifi_done, first_map_done, network_ap_mode, hardware_fault)
        gen_sm-->>robot_api: Condition snapshot
        robot_api-->>ext_access_agent: Report setup_required=true + active conditions
    end

    rect transparent
        Note over external_ui,ext_access_agent: Local onboarding through AP route
        external_ui->>external_ui: Detect robot hotspot and switch connection mode to local
        external_ui->>ext_access_agent: Probe local health endpoint
        ext_access_agent-->>external_ui: Local gateway healthy
        external_ui->>ext_access_agent: Request onboarding status
        ext_access_agent->>robot_api: Get onboarding status
        robot_api->>gen_sm: Query conditions(network_ap_mode, wifi_disconnected, hardware_fault)
        gen_sm-->>robot_api: Condition snapshot
        robot_api-->>ext_access_agent: Return expected setup payload + active conditions
        ext_access_agent-->>external_ui: Return onboarding payload

        external_ui->>ext_access_agent: Submit Wi-Fi credentials + locale/timezone seed
        ext_access_agent->>robot_api: Forward onboarding configuration
        robot_api->>comp_mgmt: Forward onboarding configuration
        comp_mgmt->>comp_mgmt: Validate credentials + configure WLAN client
        comp_mgmt->>local_db: Persist Wi-Fi profile + setup draft settings
        comp_mgmt->>comp_mgmt: Disable hotspot and connect to configured Wi-Fi
        comp_mgmt->>gen_sm: Publish condition update(network_ap_mode=false, wifi_disconnected=false, wifi_done=true)
        comp_mgmt->>gen_sm: Publish condition update(internet_reachable=true, onboarding_required=false)
        comp_mgmt->>ext_access_agent: Report network_mode=INFRA + reachable_endpoint
        comp_mgmt->>local_db: Update setup_progress(wifi_done=true, first_map_done=false)
        comp_mgmt-->>robot_api: Network online + IP + DNS + NTP sync status

        robot_api->>gen_sm: Query conditions(wifi_done, first_map_done, internet_reachable)
        gen_sm-->>robot_api: Condition snapshot
        robot_api-->>ext_access_agent: Onboarding completed + cloud route available
        ext_access_agent-->>external_ui: Local onboarding done, switch app route to cloud
    end

    rect transparent
        Note over external_ui,cloud_db: First admin access through server via robot gateway tunnel
        ext_access_agent->>sd_server: Establish reverse tunnel + heartbeat
        external_ui->>sd_server: Admin login + open robot onboarding
        sd_server->>cloud_db: Validate user and role(admin)
        cloud_db-->>sd_server: Authenticated

        sd_server->>ext_access_agent: Read robot active conditions + capabilities
        ext_access_agent->>robot_api: Read robot active conditions + capabilities
        robot_api->>gen_sm: Query conditions(wifi_done, first_map_done, low_battery, hardware_fault)
        gen_sm-->>robot_api: Condition snapshot
        robot_api->>local_db: Read setup_progress and pending initial tasks
        local_db-->>robot_api: setup_progress + pending_tasks=[first_mapping, admin_config]
        robot_api-->>ext_access_agent: Return active conditions + pending setup checklist
        ext_access_agent-->>sd_server: Return condition snapshot + setup checklist

        sd_server-->>external_ui: Grant admin session + show next steps
        Note over external_ui,sd_server: Next diagrams cover mapping in AP mode and additional admin configuration.
    end
```
