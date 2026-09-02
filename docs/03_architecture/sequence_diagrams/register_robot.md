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
    adm->>app: register new robot
    app->>server: create new pending robot register
    server-->>app: pending robot register token
    app->>adm: ask connection to robot Wi-Fi
    adm->>app:connect device to robot Wi-Fi
    loop While robot api does not respond
        app->>robot_api: healthcheck
    end
    app->>robot_api:retrieve robot status
    robot_api->>stp_mdl:get network status
    stp_mdl-->>robot_api:not configured
    robot_api-->>app:needs wi-fi setup
    app->>app:start Wi-Fi setup routine with register token
    app->>robot_api: get available networks
    app->>adm:ask desired network and password
    adm-->>app:network selected, password inserted
    app->>robot_api:connect robot to Wi-Fi (SSID, password, register token)
    loop While robot api is responding
        app->>robot_api: healthcheck
    end
    app->>app:connect to server and wait for robot availability
    app->>server:connect to server
    server-->>app:connection established
    robot_api->>stp_mdl:connect to network (SSID,password,register token)
    stp_mdl->>stp_mdl:turn off hotspot
    stp_mdl->>stp_mdl:connect to wi-fi
    stp_mdl-->>robot_api:connection successfull
    robot_api->>server: register connection with register token
    server-->>robot_api:connection established and robot registered
    stp_mdl->>local_db:save wifi profile
    robot_api->>server:robot status
```
