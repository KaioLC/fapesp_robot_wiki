``` mermaid
sequenceDiagram
    autonumber

    participant user as user
    participant eai as external_ai
    participant sds as sd_server
    participant db as Database
    participant ldb as local_db
    participant eaa as external_aa
    participant robot_api as robot_api
    participant blom as bl_om
    participant bssm as bs_sm
    participant gsm as general_sm

    user->>eai: User login information
    eai->>sds: Authentication request
    sds->>db: Compare user information
    db-->>sds: Return auth result
    alt login match
      sds-->>eai: Open dashboard
      %% Verifica se o usuario tem pedidos
      %%(eg: place in queue, no orders, etc)
      eai->>sds: Request user orders 
      sds->>eaa: Request user orders
      eaa->>robot_api: Request user orders
      robot_api->>blom: Request user orders
      blom-->>robot_api: User orders
      robot_api-->>eaa: User orders
      eaa-->>sds: User orders
      sds-->>eai: User orders information 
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
      %% BLOM valida coordenadas
      blom->>ldb: Request all order locations
      ldb-->>blom: Order locations response
      alt Valid locations response
        blom->>blom: Add request to queue
        blom-->>robot_api: Request accepted 
        blom-->>robot_api: User orders 
        robot_api-->>eaa: Request accepted 
        robot_api-->>eaa: User orders 
        eaa-->>sds: Request accepted 
        eaa-->>sds: User orders
        sds-->>eai: "Robot accepted the request"
        %% eg: executing task and one task in queue
        sds-->>eai: User orders information 
      else Invalid locations response
        blom-->>robot_api: Request rejected
        blom-->>robot_api: User orders 
        robot_api-->>eaa: Request rejected
        robot_api-->>eaa: User orders 
        eaa-->>sds: Request rejected
        eaa-->>sds: User orders
        sds-->>eai: "Robot rejected the request"
        %% eg: executing task and no tasks in queue
        sds-->>eai: User orders information 
      end
    else login does not match
      sds-->>eai: Login rejected
    end
```
