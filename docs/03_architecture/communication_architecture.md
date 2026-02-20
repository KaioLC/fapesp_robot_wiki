```mermaid
flowchart TB

    subgraph L0["Communication Rules (Legend)"]
        rule_rpc["gRPC + protobuf\nUse for synchronous request/response:\n- state transition requests\n- readiness/health queries\n- immediate snapshots\nWith deadlines + typed errors."]
        rule_queue["Redis Streams / RabbitMQ\nUse for asynchronous durable delivery:\n- commands\n- state/telemetry events\n- offline-tolerant messages\nWith ACK + retry + idempotency."]
    end

    subgraph L1["Presentation Layer"]
        external_ui["external_ui"]
        robot_screen["robot_screen"]
    end

    subgraph L2["Cloud Layer"]
        sd_server["sd_server"]
        cloud_db[("cloud_db")]
        robot_outbox[("robot_outbox queue")]
        robot_status[("robot_status latest + history")]
    end

    subgraph L3["Robot Service Layer"]
        systemd["systemd (watchdog/restart)"]
        ext_access_agent["ext_access_agent"]
        robot_api["robot_api"]
        internal_rpc["internal RPC (gRPC + protobuf)"]
        internal_queue["internal queue (Redis Streams / RabbitMQ)"]
        state_bus["local state bus (pub/sub topics)"]
    end

    subgraph L4["Robot Domain Layer"]
        gen_sm["gen_sm"]
        biz_sm["biz_sm"]
        comp_mgmt["comp_mgmt"]
        bl_orch["bl_orch"]
        ros2_orch["ros2_orch"]
        ros2_state_guard["ros2_orch state guard"]
        observability["observability"]
        local_db[("local_db")]
    end

    subgraph L5["ROS2 / Bridge / HW Signals"]
        nav2["nav2"]
        localization["localization"]
        sd_comm_serial["sd_comm_serial"]
    end

    %% State ownership and transitions
    comp_mgmt -->|"gRPC request_transition(WIFI_NOT_PROVISIONED, network/platform states)"| gen_sm
    ros2_orch -->|"gRPC request_transition(LOW_BATTERY, ECU critical faults)"| gen_sm
    bl_orch -->|"gRPC request_transition(task/business events)"| biz_sm
    gen_sm -->|"publish gen_state_changed"| internal_queue
    biz_sm -->|"publish biz_state_changed"| internal_queue
    internal_queue -->|"fanout events"| state_bus
    state_bus -->|"subscribe"| robot_api
    state_bus -->|"subscribe"| ext_access_agent
    state_bus -->|"subscribe"| bl_orch
    state_bus -->|"subscribe"| ros2_orch
    gen_sm -.->|"protobuf contracts"| internal_rpc
    biz_sm -.->|"protobuf contracts"| internal_rpc
    internal_rpc -.-> rule_rpc
    internal_queue -.-> rule_queue

    %% Command arbitration by state (inside ros2_orch)
    bl_orch -->|"enqueue navigate/execute command"| internal_queue
    internal_queue -->|"deliver command"| ros2_state_guard
    state_bus -->|"gen_state_changed"| ros2_state_guard
    ros2_state_guard -->|"normal states: forward request"| ros2_orch
    ros2_state_guard -->|"LOW_BATTERY: ignore non-docking requests"| bl_orch
    ros2_state_guard -->|"LOW_BATTERY: force docking goal"| ros2_orch
    ros2_orch -->|"send docking/goal actions"| nav2

    %% Liveness supervision (process-level only)
    systemd -->|"watchdog + restart if down"| ext_access_agent
    systemd -->|"watchdog + restart if down"| robot_api
    systemd -->|"watchdog + restart if down"| ros2_orch
    systemd -->|"watchdog + restart if down"| nav2
    systemd -->|"watchdog + restart if down"| localization

    %% Robot telemetry uplink
    comp_mgmt -->|"gRPC platform snapshot"| robot_api
    ros2_orch -->|"gRPC pose/nav/task snapshot"| robot_api
    sd_comm_serial -->|"ECU values (battery, faults, robot values)"| ros2_orch
    robot_api -->|"status events (push)"| ext_access_agent
    ext_access_agent -->|"mTLS WebSocket tunnel"| sd_server
    sd_server -->|"persist telemetry"| cloud_db
    cloud_db --> robot_status
    sd_server -->|"SSE/WebSocket updates"| external_ui
    robot_api -->|"SSE (local screen)"| robot_screen
    sd_server -.->|"periodic full snapshot pull (reconcile)"| ext_access_agent

    %% Order downlink with offline tolerance
    external_ui -->|"HTTPS create order"| sd_server
    sd_server -->|"enqueue order(status=QUEUED)"| robot_outbox
    robot_outbox -->|"deliver when tunnel online"| sd_server
    sd_server -->|"command_id + idempotency_key"| ext_access_agent
    ext_access_agent -->|"forward order"| robot_api
    robot_api -->|"dedupe by command_id + persist"| local_db
    robot_api -->|"ACK(command_id)"| ext_access_agent
    ext_access_agent -->|"ACK(command_id)"| sd_server
    sd_server -->|"mark delivered/executing/completed"| robot_outbox

    %% Cross-cutting logs
    systemd --> observability
    robot_api --> observability
    ext_access_agent --> observability
    ros2_orch --> observability
    observability --> local_db
```
