```mermaid
sequenceDiagram
    autonumber
    actor adm as Admin
    participant app as Robot App
    participant server as Socialdroids Server
    participant robot_api as Robot Control API
    participant stp_mdl as Setup Module
    participant local_db as Local Database

    stp_mdl->>local_db:query wifi setup status (wifi_profile)
    local_db-->>stp_mdl:wifi_profile=none
    stp_mdl->>stp_mdl:turn on hotspot/AP
    adm->>app:connect device to robot Wi-Fi
    app->>app:identify network SSID
    app->>robot_api:retrieve robot status
    robot_api->>stp_mdl:get network status
    stp_mdl-->>robot_api:not configured
    robot_api-->>app:needs wi-fi setup
    app->>app:start Wi-Fi setup routine
    app->>adm:ask network SSID and password
    adm-->>app:network selected, password inserted
    app->>robot_api:connect robot to Wi-Fi (SSID, password)
    app->>app:connect to server and wait for robot availability
    app->>server:connect to server
    server-->>app:connection established
    robot_api->>stp_mdl:connect to network (SSID,password)
    stp_mdl->>stp_mdl:turn off hotspot
    stp_mdl->>stp_mdl:connect to wi-fi
    stp_mdl-->>robot_api:connection successfull
    robot_api->>server:connect to server
    server-->>robot_api:connection established
    stp_mdl->>local_db:
    robot_api->>server:robot status
```
