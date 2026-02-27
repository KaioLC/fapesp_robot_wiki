``` mermaid
%% Executing task queue in BLOM
sequenceDiagram
  autonumber
  
  participant blom as bl_om
  participant rosom as ros_om
  participant ldb as local_db
  participant rnav as robot_nav
  
  loop While queue length >= 1
    blom->>blom: Decide next best location 
    blom->>rosom: Set next location
    rosom->>ldb: Get location coordinates
    rosom->>rnav: Send navigate_to_pose action request
    rnav->>rosom: navigate_to_pose action response
    alt Goal accepted
      rosom->>rosom: EvGoalAccepted
    else Goal rejected
      rosom->>rosom: EvGoalRejected
    end
  end
```
