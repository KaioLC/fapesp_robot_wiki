``` mermaid
%% Executing task queue in BLOM
sequenceDiagram
  autonumber
  
  participant blom as bl_om
  participant bssm as bs_sm
  participant rosom as ros_om
  participant ldb as local_db
  participant gsm as general_sm
  participant rnav as robot_nav
  participant rapi as robot_api
  
  par Executing task queue
    blom->>bssm: Get current state
    bssm-->>blom: Current state
    loop While queue length >= 1
      blom->>bssm: Set state to "Starting Task"
      bssm-->>blom: State set
      blom->>rapi: Business state update (SSE)
      loop While task locations length >= 1
        blom->>rosom: Decide best next location
        rosom->>gsm: Check current state (eg: battery status)
        alt Case robot is not suitable for task
          rosom-->>blom: Robot not suitable for task (eg: not enough battery)
          blom->>bssm: Set state to "Robot not suitable for task"
          blom->>rapi: Business state update (SSE)
          blom->>blom: Decide next step according to robot state (eg: dock)
        else Robot OK for executing task
          rosom->>rnav: Send navigate_to_pose action request
          rnav-->>rosom: navigate_to_pose action response
          blom->>bssm: Set state to according to response (eg: Goal sent, Failed to send goal)
          bssm-->>blom: State set
          loop Monitor navigation status
            rosom->>rnav: Get navigation status
            rnav-->>rosom: Navigation status
            rosom-->>blom: Navigation status
            blom->>bssm: Set business state according to status (eg: On Task, Failed to reach goal, Reached)
            bssm-->>blom: State set
          end
          blom->>blom: Decide next step according to navigation status (eg: remove location from queue, add to queue again, etc)
          blom->>bssm: Update business state
          bssm-->>blom: State set
          blom->>rapi: Business state update (SSE)
        end
      end
    end
  and Checking general_sm state
    loop
      rosom->>gsm: Get current robot state
      gsm-->>rosom: Current robot state
      alt Robot state not OK
        %% Criar diagrama de emergencia caso necessario
        rosom->>rosom: Execute emergency protocol 
        rosom->>blom: Robot emergency state warning
      end
    end
  end
```
