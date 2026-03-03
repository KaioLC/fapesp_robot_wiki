``` mermaid
%% Executing task queue in BLOM
sequenceDiagram
  autonumber
  
  participant blom as bl_orch
  participant rosom as ros2_orch
  participant rosom_cl as ros2_orch (SMACC client)
  participant ldb as local_db
  participant rnav as robot_nav
  participant rnav_cl as robot_nav (SMACC client)
  
  loop While queue length >= 1
    blom->>blom: Decide next best goal
    blom->>rosom: Set next goal 
    rosom->>ldb: Get goal coordinates
    ldb->>rosom: Goal coordinates
    rosom_cl->>rosom: Get goal 
    rosom->>rosom_cl: Goal response 
    rosom_cl->>rnav_cl: Send navigate_to_pose action request
    rnav_cl->>rnav: Send navigate_to_pose action request
    rnav->>rnav_cl: navigate_to_pose action response
    alt Goal succeded 
      rnav_cl->>rnav_cl: EvCbSuccess 
    else Goal rejected
      rnav_cl->>rnav_cl: EvCbFailure
    end
  end
```
