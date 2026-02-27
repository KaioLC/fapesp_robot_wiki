``` mermaid
sequenceDiagram
    autonumber

    participant user as user
    participant eai as external_ai
    participant sds as sd_server
    participant db as Database
    participant eaa as external_aa
    participant robot_api as robot_api
    participant blom as bl_om

    user->>eai: User login information
    eai->>sds: Authentication request
    sds->>db: Compare user information
    db-->>sds: Return auth result
    alt login match
      sds-->>eai: Open dashboard
      %% Request enviada
      user->>eai: Request new order
      eai->>sds: Request new order
      sds->>eaa: Request new order
      eaa->>robot_api: Request new order
      robot_api->>blom: Request new order
      %% Request recebida pelo robo
      blom-->>robot_api: 202 Accepted (Order received)
      robot_api-->>eaa: Return request received
      eaa-->>sds: Return request received 
      blom->>blom: Add request to queue
      blom-->>robot_api: Request accepted 
    else login does not match
      sds-->>eai: Login rejected
    end
```
